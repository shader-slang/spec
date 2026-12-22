SP #043: Optional constraints
=================

A generic declaration can only use what its constraints promise. This proposal lets a declaration
state a constraint that a type argument *may* satisfy, with `where optional T : IFoo`, and test
it with `if (T is IFoo)`. Inside the `if`, `T` is known to conform to `IFoo`. One declaration then
covers the type arguments that conform and those that do not, where a program today needs a
separate overload for every combination.

An earlier version of this proposal ([spec PR 25](https://github.com/shader-slang/spec/pull/25))
introduced the syntax and the `if` check. It did not say what an optional constraint means when
the generic is used from other generic code, on a type pack, on an interface, on an extension,
during type-argument inference, or in a differentiable function. This proposal defines those
cases. The use that requires all of them is the differentiable function interface
`IDifferentiableFunc`: it should accept functions whose parameters are not all differentiable, and
it should allow differentiating with respect to the function object itself.

Status
------

Status: Design Review

Implementation: [PR 7422](https://github.com/shader-slang/slang/pull/7422) (the `where optional`
syntax and the `if (T is I)` check; the rest of this proposal is not implemented)

Author: Julius Ikkala, Yong He

Reviewer: TBD

Background
----------

If a generic function should behave differently depending on whether a type parameter implements
an interface, the function has to be written twice:

```slang
interface IDroppable
{
    [mutating] void drop();
}

void release<T>(inout T value)
{
    // `T` owns nothing: there is nothing to do.
}

void release<T>(inout T value)
    where T : IDroppable
{
    value.drop();
}
```

The two bodies usually differ in a few lines only, and the number of copies doubles with every
parameter. A `HashMap<K, V>` that drops its keys and values when an entry is erased needs four
versions to cover all combinations of `K : IDroppable` and `V : IDroppable`. A struct cannot be
overloaded at all, so for a type the copies need different names.

An interface has the same problem and no way around it. The differentiable function interface is
declared with required constraints today:

```slang
interface IDifferentiableFunc<TR : IDifferentiable, each TP : IDifferentiable>
    : IFunc<TR, expand each TP>
{
    [Differentiable]
    TR operator()(expand each TP p);
}
```

A function object for `float pow(float x, int n)` cannot implement it, because `int` is not
differentiable. Removing the constraints does not help: generic code differentiates only with
respect to values whose types it knows to be differentiable, so a requirement whose parameter
types are unconstrained is never differentiated with respect to them. What the interface has to
say is "each parameter is differentiable if its type is", for every parameter separately, and the
same for the result and for the function object itself. With required constraints that would be
one interface for every combination.

Related Work
------------

**C++** decides such questions when a template is instantiated, with SFINAE, `if constexpr`, or a
`requires` expression. This works because a template is checked for each instantiation. A Slang
generic is checked once, before it is specialized, so its body cannot be allowed to mean
different things depending on facts that are only known later.

**Rust** has no optional bounds. A program either duplicates the function with different bounds,
or declares a trait with default methods and implements it for every type, so that the bound can
be required unconditionally and the optional behavior is the default method.

**Swift** has no optional constraints either. A program writes overloads, or constrained
extensions. Which overload a call inside generic code selects is decided from the constraints
that the calling generic declares, not from the type it is later specialized with. This proposal
follows the same principle ([R4]).

**C#** tests the type of a value when the program runs (`if (x is IDisposable d)`). The test is
not connected to the constraints of a generic, and it costs a run-time check.

Proposed Approach
-----------------

A constraint in a `where` clause can be marked `optional`:

```slang
void release<T>(inout T value)
    where optional T : IDroppable
{
    value.drop();           // error: `T` may not conform to `IDroppable`

    if (T is IDroppable)
    {
        value.drop();       // OK: `T : IDroppable` holds in this block
    }
}

struct File : IDroppable { ... }

void test(inout File f, inout int i)
{
    release(f);     // `T` is `File`; the constraint is satisfied, `drop` is called
    release(i);     // `T` is `int`;  the constraint is not satisfied, nothing happens
}
```

Each optional constraint is tested on its own, so two parameters need one declaration, not four:

```slang
struct HashMap<K, V>
    where optional K : IDroppable
    where optional V : IDroppable
{
    [mutating]
    void erase(int slot)
    {
        if (K is IDroppable)
            keys[slot].drop();
        if (V is IDroppable)
            values[slot].drop();
    }
}
```

What a programmer needs to know:

- **An optional constraint never rejects a type argument.** It takes no part in inferring type
  arguments or in choosing between overloads: `release(i)` above infers `T` as `int`.
- **`T is I` is true when the constraint is satisfied.** Written as the condition of an `if`, it
  makes `T : I` available in the block.
- **Each use of the generic decides the constraint** from what is known where the use is written.
  A generic that passes its own optionally constrained parameter on *forwards* the constraint:
  it is decided when that generic is used.
- **Generic code sees only the conformances that it declares.** A generic function that declares
  nothing about `T : IDroppable` and calls `release` with a `T` gets the behavior for a type that
  is not droppable, whatever it is specialized with.
- **The type arguments alone decide what a type means.** Naming a *type* such as
  `HashMap<T, int>` in that situation is an error instead. `HashMap<File, int>` has to be the
  same type wherever it is written, so a generic that names `HashMap<T, int>` has to declare the
  constraint on `T`, as required or as optional.
- **On a type pack, the constraint is optional for every element separately.**
- **An interface can state an optional constraint on `This`**, the type that implements it.
- **Differentiation follows the constraint.** A value is differentiated when its type conforms to
  `IDifferentiable`, and an optional constraint leaves that open until the generic is used.

With these, the differentiable function interface can say what it means:

```slang
interface IDifferentiableFunc<TR, each TP> : IFunc<TR, expand each TP>
    where optional TR : IDifferentiable
    where optional TP : IDifferentiable
    where optional This : IDifferentiable
{
    [Differentiable]
    TR operator()(expand each TP p);
}

// `n` is not differentiable. The call is differentiable with respect to `x`.
struct Pow : IDifferentiableFunc<float, float, int>
{
    [Differentiable]
    float operator()(float x, int n) { ... }
}

// A function object with a differentiable member.
struct Scale : IDifferentiableFunc<float, float>, IDifferentiable
{
    float factor;

    [Differentiable]
    float operator()(float x) { return factor * x; }
}

[Differentiable]
TR apply<TR, T, F>(F f, T x)
    where F : IDifferentiableFunc<TR, T>
    where optional TR : IDifferentiable
    where optional T : IDifferentiable
{
    return f(x);
}
```

`apply` is one declaration. Used with `Scale` it is differentiable with respect to `x` and to
`f`, and the derivative with respect to `f` carries the derivative of `factor`. Used with a
function object that takes an `int`, `x` is an ordinary `int` that is not differentiated.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to. In the numbered rules, the words
*must*, *must not*, *should*, *should not* and *may* have the meaning that
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) gives them. A rule about the form of a
program is a requirement on the program, and a compiler must report an error for a program that
does not meet it. A rule about the meaning of a construct is a requirement on the compiler. The
examples and the text between the rules explain the rules and add no requirements.

### Terms

- An **optional constraint** is a constraint that a `where optional` clause declares. In
  `where optional T : IFoo`, `T` is its **subject** and `IFoo` is its **interface**.
- A **reference** to a generic declaration is a place where the declaration is used with generic
  arguments, whether they are written or inferred: a call, the name of a type, a base in an
  inheritance clause, an access to a member.
- A reference **decides** every optional constraint of the declaration it refers to. The
  outcome is that the constraint is **satisfied** or **unsatisfied** ([R1]).
- A conformance is **established** at a place in the program if the rules for required
  constraints accept it there: through a conformance that a type or an extension declares and
  that is visible, through a required constraint of an enclosing generic declaration, or through
  an enclosing `if` ([U2]).

### Declaring an optional constraint

> *`where-clause`* =<br>
> &nbsp;&nbsp;&nbsp;&nbsp;**`'where'`** [**`'optional'`**] *`type`* **`':'`** *`type`* (**`','`** *`type`*)\*<br>
> &nbsp;&nbsp;&nbsp;&nbsp;| ...the other forms of a `where` clause, unchanged...

**[S1]** `optional` applies to every interface that the clause lists:
`where optional T : IFoo, IBar` declares two optional constraints. A `where optional` clause may
appear wherever a `where` clause may appear, and after the header of any interface declaration
([I1]).

**[S2]** The constraint of a `where optional` clause must be a conformance constraint, of the
form *subject* `:` *interface*. A program must not mark an equality constraint (`==`), a
`nonempty(...)` constraint or a `countof(...)` constraint as `optional`.

**[S3]** The subject must be a type parameter or a type pack parameter of the declaration that
carries the clause, or `This` in an interface declaration. The interface may mention other
generic parameters, as in `where optional T : IBox<U>`.

**[S4]** A parameter may have required and optional constraints at the same time, and any number
of each.

**[S5]** Optional constraints are not used by the compiler to resolve overloaded declarations
([V2]). Two declarations that differ only in their optional constraints are therefore in
conflict in the same way as two declarations that do not differ at all, and a program must not
contain both.

### Using the constraint inside the declaration

A declaration with *n* optional constraints stands for the 2<sup>n</sup> declarations that a
programmer would otherwise write by hand, one for every combination of constraints that are
satisfied and unsatisfied. Its body is checked once, before any reference has decided the
constraints. The rules of this section say what the body is allowed to do with a constraint
whose decision is not known, and the next section says how a reference makes the decision.

**[U1]** `T is I` is an expression of type `bool` when an optional constraint with subject `T`
and interface `I` is in scope ([F1]). Its value must be `true` if the constraint is satisfied
and `false` if it is unsatisfied.

**[U2]** `if (T is I) A else B` is dedicated syntax: its condition is the expression `T is I` of
[U1] and nothing else. The constraint `T : I` is established in `A`, and nothing is established
in `B`. No other form of the condition is recognized: a condition that is written in any other
way establishes nothing. Checks may be nested to establish several constraints.

The subject of this syntax is the subject of an optional constraint that is in scope. The
future direction, which this proposal does not take, is to allow any type as the subject,
as in `if (Wrapper<T> is IDroppable)` or `if (T[4] is IDifferentiable)`. The test is then
decided in the way [R1] decides an optional constraint with that subject and interface: it is
`true` in case 1, forwarded in case 2 and `false` in case 3, and the `if` establishes the
conformance in `A`. Until then, a program gets the same effect from a helper generic with an
optional constraint on a single parameter, as `printOne` in [P3] shows.

**[U3]** In `A`, the constraint may be used for everything a required constraint can be used
for: looking up the members of `I` on `T` and on values of type `T`, passing `T` where a generic
requires `T : I`, and establishing conformances that follow from it, such as that of `T[4]` to
`IDifferentiable` from that of `T`.

**[U4]** Outside of such an `if`, the declaration must not rely on the constraint: it must not
look up a member through the constraint, and it must not pass `T` where `T : I` is required. It
may pass `T` where the constraint is optional, which forwards the constraint ([R1]).

**[U5]** When the constraint is unsatisfied, the statements of `A` must not be executed.

### Deciding the constraint at a reference

**[R1]** A reference substitutes its generic arguments into the subject and the interface of the
optional constraint, giving a type `S` and an interface `I`. It must decide the constraint as
follows.

1. If `S : I` is established at the reference, the constraint is satisfied.
2. Otherwise, if `S : I` would be established if optional constraints that are in scope at the
   reference were satisfied, the constraint is **forwarded** ([F1]). The decision is made for
   each use of the declarations around the reference: the constraint is satisfied in exactly
   those uses in which the optional constraints that are satisfied establish `S : I`.
3. Otherwise, the constraint is unsatisfied.

```slang
void releaseBoth<A, B>(inout A a, inout B b)
    where A : IDroppable            // required
    where optional B : IDroppable
{
    release(a);         // case 1: satisfied
    release(b);         // case 2: forwarded, decided where `releaseBoth` is used
    int i = 0;
    release(i);         // case 3: unsatisfied
}
```

**[R2]** A reference must decide the constraint once, where it is written. Specializing the code
around the reference must not change a decision made by case 1 or case 3.

**[R3]** A reference to a member of an extension must decide the optional constraints of the
extension together with those of the member. An optional constraint of an extension must not
restrict the types that the extension applies to.

**[R4] Generic code sees only what it declares.** Case 3 of [R1] also applies when `S` mentions
a generic parameter of the code around the reference. The constraint must then be decided as
unsatisfied, whatever that code is specialized with:

```slang
void releaseAny<T>(inout T value)
{
    release(value);     // unsatisfied: `releaseAny` declares nothing about `T : IDroppable`
}
```

`releaseAny<File>` does not call `drop`. The rule is the one that generic code already follows:
a call in a generic body selects its overload from the constraints the generic declares, and a
generic function is differentiated only with respect to values whose types it constrains to be
differentiable. A generic that wants the behavior to follow its type argument declares the
constraint as optional itself, and case 2 applies.

### Forwarding

Case 2 of [R1] lets a generic pass an optional constraint on to the declarations it uses. The
rules of this section say which constraints a reference can forward from, and in what form a
decision reaches the declaration.

**[F1]** An optional constraint is **in scope** at a reference if it is one of the following:

- an optional constraint of a generic declaration around the reference;
- inside the pattern of an `expand`, the constraint of the pack element that is being expanded
  ([P2]);
- a constraint that an interface declares on `This`, for a type whose conformance to that
  interface is established at the reference ([I3]).

In case 2, `S : I` must be derived by the rules that derive a conformance from required
constraints, with the optional constraints in scope taking the place of required constraints. A
derivation consists of steps of three kinds:

- *A constraint in scope* gives the conformance of its subject to its interface.
- *A declared conformance.* A type or an extension declares a conformance under required
  constraints, as `extension<T> Wrapper<T> : IDroppable where T : IDroppable` does, and as the
  core module does for the conformance of an array `T[N]` to `IDifferentiable`. The step gives
  the declared conformance from the conformances that these required constraints ask for.
- *Inheritance* gives the conformance to a base interface from the conformance to an interface
  that inherits from it.

The forwarded constraint must be satisfied in exactly the uses in which, for at least one
derivation, the optional constraints that the derivation relies on are all satisfied.

```slang
struct Wrapper<T>
{
    T value;
}

// `Wrapper<T>` is droppable when `T` is.
extension<T> Wrapper<T> : IDroppable
    where T : IDroppable
{
    [mutating] void drop() { value.drop(); }
}

void releaseWrapped<T>(inout Wrapper<T> wrapped)
    where optional T : IDroppable
{
    release(wrapped);   // forwarded: `Wrapper<T> : IDroppable` follows from `T : IDroppable`
}
```

`releaseWrapped<File>` calls `drop` on the wrapper, and `releaseWrapped<int>` does nothing.

**[F2]** A reference must pass each decision to the declaration as an implicit generic argument,
next to the conformances that it passes for the required constraints. The argument is an
**optional conformance**: the conformance of `S` to `I` if the constraint is satisfied, and the
value *none* if it is unsatisfied. `T is I` tests whether the argument is a conformance, and the
block of an `if (T is I)` uses that conformance.

**[F3]** The decision of a forwarded constraint must be the optional conformance that the
derivation of [F1] gives when it is applied to the optional conformances in scope. A step gives
a conformance if every conformance that it needs is present, and *none* otherwise.

A decision is one value. It is not accompanied by a flag that says whether the constraint is
satisfied, so the condition under which a forwarded constraint is satisfied and the conformance
that a checked block uses cannot disagree. A conformance that takes several steps to derive,
such as that of `Wrapper<T>` above, has to be passed in any case. When a generic is specialized,
the compiler knows every optional conformance: `T is I` is a constant, and a block whose
constraint is unsatisfied costs nothing when the program runs. In code that is not specialized,
an optional conformance is passed at run time in the way a conformance is, and `T is I` compares
it with *none*.

**[F4]** If `S : I` can be derived in more than one way, the reference must use a derivation
that is at least as general as every other one: each optional constraint that it relies on can
itself be derived, by the steps of [F1], from the optional constraints that the other
derivation relies on. A program must not contain a reference for which no derivation is of this
kind.

Consider this example:

```slang
interface IDroppable
{
    [mutating] void drop();
}

interface IFile : IDroppable {}
interface ISocket : IDroppable {}

struct Log : IFile                  // a file
{
    [mutating] void drop() { ... }
}

struct Tcp : ISocket                // a socket
{
    [mutating] void drop() { ... }
}

struct Pipe : IFile, ISocket        // both
{
    [mutating] void drop() { ... }
}

void release<T>(inout T value)
    where optional T : IDroppable
{
    if (T is IDroppable)
        value.drop();
}

void close<T>(inout T value)
    where optional T : IFile
    where optional T : ISocket
{
    release(value);     // error: `T : IDroppable` follows from `T : IFile`
                        // and, separately, from `T : ISocket`
}

void closeDroppable<T>(inout T value)
    where optional T : IDroppable
    where optional T : IFile
    where optional T : ISocket
{
    release(value);     // OK: forwarded from `T : IDroppable`
}
```

The call in `close` has to decide `T : IDroppable`. Two derivations give it: one takes it from
`T : IFile` by inheritance, the other from `T : ISocket` by inheritance. The first gives a
conformance for `Log` and for `Pipe`, the second for `Tcp` and for `Pipe`. A decision is one
optional conformance ([F2]), computed by one derivation. If the call used the first derivation,
`close` would not drop a `Tcp`, although `Tcp` is droppable; if it used the second, `close`
would not drop a `Log`; and if the compiler picked whichever constraint is written first, the
behavior of `close` would change when its two `where` clauses are exchanged. A decision that is
right for all three types would have to try one derivation and then the other when the program
runs, which is a kind of conformance that Slang does not have. This proposal does not add one,
so the call is an error: neither derivation is as general as the other, because a file is not
necessarily a socket and a socket is not necessarily a file.

In `closeDroppable`, the constraint `T : IDroppable` in scope is a third derivation, and it is
at least as general as the other two: `T : IDroppable` can be derived from `T : IFile`, and
from `T : ISocket`, by inheritance. Whenever one of the other derivations gives a conformance,
this one does as well. The call uses it, and `closeDroppable` drops a `Log`, a `Tcp` and a
`Pipe`. A generic that meets this error declares the optional constraint that the reference
needs.

### A type is determined by its type arguments

A reference to a generic declaration has more arguments than the ones the program writes. For
every constraint of the declaration, it has an implicit argument as well: the conformance that
satisfies a required constraint, and the optional conformance of [F2] for an optional one. With
the declaration of `HashMap` above, the type that a program writes as `HashMap<File, int>` is,
in full:

```
HashMap<File, int, conformance of File to IDroppable, none>
```

A type is identified by the declaration it refers to together with this full list of arguments.
The Slang compiler calls the pair the *declaration reference* of the type, and two types are the
same type when their declaration references are equal. The implicit arguments of required
constraints never separate two types that have the same type arguments, because a type conforms
to an interface in one way only. An optional constraint has a second possible argument, *none*.
If two references with the same type arguments could decide an optional constraint differently,
they would be two types that are written the same.

Consider this example, and suppose that [R4] applied to the field of `Cache`:

```slang
struct Cache<K>
{
    HashMap<K, int> map;    // suppose `K : IDroppable` is decided as unsatisfied here
}

void test(Cache<File> cache)
{
    HashMap<File, int> map = cache.map;
}
```

Inside `Cache`, the type of the field is `HashMap<K, int, none, none>`. In `Cache<File>` it
becomes `HashMap<File, int, none, none>`, a map that does not drop its keys. The variable in
`test` has the type `HashMap<File, int, conformance of File to IDroppable, none>`, a map that
does. The two are different types, so the compiler has to reject the initialization, with a
message that names the same type twice: `expected 'HashMap<File, int>', got 'HashMap<File, int>'`.
This is what the compiler does today
([issue 9367](https://github.com/shader-slang/slang/issues/9367)). If the compiler accepted the
initialization instead, whether a key is dropped would depend on whether the code that erases it
is inside or outside of `Cache`.

The implicit arguments of a type therefore have to follow from its type arguments, wherever the
reference is written and however the type arguments came to be known. Case 1 of [R1] keeps it
so, because an established conformance is the one that every other reference finds. Case 2
keeps it so if the constraints that it forwards from settle whether `S : I` holds, because the
decision is then made when the type arguments are known. Case 3 keeps it so when no conformance
that the program declares can apply to `S`, whatever its generic parameters stand for, because
every reference then finds *none*. It does not keep it so when a declared conformance can apply
for some type arguments: the reference settles on *none* before the type argument is known. A
call has the same implicit arguments, and nothing compares two calls for identity, which is why
[R4] is acceptable for a function and not for a type.

**[R5] A type has one meaning.** A reference to a generic type (a struct, a class, an enum, an
interface, or an alias of one) must decide every optional constraint of that type in the way in
which a reference with the same type arguments decides it outside of all generic declarations.
A program must not contain a reference to a generic type in which

- case 3 of [R1] applies to an optional constraint, `S` or `I` mentions a generic parameter of
  a declaration around the reference, and a conformance that a type or an extension declares,
  and that is visible at the reference, can apply: some types substituted for these generic
  parameters give an `S` that conforms to `I` through it; or
- an optional constraint is forwarded, and the derivation applies the inheritance step of [F1]
  to a constraint in scope, so that it takes a conformance such as `K : IBase` from
  `where optional K : IDerived`; or
- an optional constraint is forwarded, and a conformance that a type or an extension declares,
  and that is visible at the reference, can apply where the derivation gives *none*: some types
  substituted for the generic parameters of the declarations around the reference give an `S`
  that conforms to `I` through it, and leave an optional constraint that the derivation relies
  on unsatisfied.

The rule covers the types that the source names, including the target type of an extension, and
the types of expressions, such as the result type of a call. It applies in the same way to a use
of a conformance that an extension with optional constraints declares.

The first form is the one of the example above:

```slang
struct Cache<K>
{
    HashMap<K, int> map;    // error: cannot decide `K : IDroppable` here
}

struct Cache<K>
    where optional K : IDroppable
{
    HashMap<K, int> map;    // OK: forwarded
}
```

The second `Cache` forwards the constraint. `Cache<File>` holds a `HashMap<File, int>` that
drops its keys and `Cache<int>` holds a `HashMap<int, int>` that does not. Both are the types
that these names denote outside of `Cache`.

The first form applies only when some conformance can satisfy the constraint. Consider a type
that never conforms to `IDroppable`:

```slang
struct Box<T>
{
    T value;
}

struct Shelf<K>
{
    HashMap<Box<K>, int> boxes;     // OK: unsatisfied for every `K`
    HashMap<K[2], int> pairs;       // OK: unsatisfied for every `K`
}
```

The program declares no conformance of `Box` or of an array to `IDroppable`, so no type argument
makes `Box<K>` or `K[2]` droppable. Case 3 decides both constraints as unsatisfied, which is the
decision that `HashMap<Box<File>, int>` gets outside of `Shelf`. In the first `Cache` above, the
subject is the parameter `K` itself, and any droppable type can be substituted for it, so that
reference is an error.

A constraint can be forwarded through an extension. Consider `Wrapper` of [F1] as the key of the
map:

```slang
struct Cache<K>
{
    HashMap<Wrapper<K>, int> map;   // error: cannot decide `Wrapper<K> : IDroppable` here
}

struct Cache<K>
    where optional K : IDroppable
{
    HashMap<Wrapper<K>, int> map;   // OK: forwarded through the extension
}
```

The reference to `HashMap` has to decide `Wrapper<K> : IDroppable`. The only conformance of
`Wrapper` to `IDroppable` is the one that the extension declares, and it requires
`K : IDroppable`. The first `Cache` declares nothing about that constraint, so case 3 applies
with a subject that mentions `K`. The conformance of the extension applies to `Wrapper<K>` for
every `K` that is droppable, so the reference is an error. In the second `Cache`,
`K : IDroppable` is an optional constraint in scope, and [F1] derives `Wrapper<K> : IDroppable`
from it with the conformance that the extension declares. The constraint of `HashMap` is
forwarded: its argument is the conformance of the extension, built from the conformance of `K`,
in the uses of `Cache` in which `K : IDroppable` is satisfied, and *none* in the others.
`Cache<File>` therefore holds a `HashMap<Wrapper<File>, int>` that drops its keys and
`Cache<int>` holds a `HashMap<Wrapper<int>, int>` that does not, which again are the types that
these names denote outside of `Cache`.

The second form of [R5] concerns a constraint that is weaker than the one the generic declares:

```slang
interface IResettable : IDroppable
{
    [mutating] void reset();
}

struct Pool<K>
    where optional K : IResettable
{
    HashMap<K, int> map;    // error: `K : IResettable` does not decide `K : IDroppable`
}
```

A type can conform to `IDroppable` without conforming to `IResettable`. For such a type
argument, `Pool` would decide `K : IDroppable` as unsatisfied, and a reference to the same
`HashMap` outside of `Pool` would decide it as satisfied. `Pool` has to declare
`where optional K : IDroppable` as well. A call is allowed to forward a constraint in this way,
because [R4] already lets a call take the unsatisfied behavior for a conformance that the
generic does not declare.

The third form concerns a type that can conform to the interface through more than one declared
conformance. Consider this example:

```slang
interface IDroppable
{
    [mutating] void drop();
}

interface IResettable : IDroppable
{
    [mutating] void reset();
}

struct File : IDroppable            // droppable, not resettable
{
    [mutating] void drop() { ... }
}

struct Wrapper<T>
{
    T value;
}

// (1) `Wrapper<T>` is resettable, and therefore droppable, when `T` is resettable.
extension<T> Wrapper<T> : IResettable
    where T : IResettable
{
    [mutating] void reset() { value.reset(); }
}

// (2) `Wrapper<T>` is droppable when `T` is droppable.
extension<T> Wrapper<T> : IDroppable
    where T : IDroppable
{
    [mutating] void drop() { value.drop(); }
}

struct HashMap<K, V>
    where optional K : IDroppable
{
    ...     // drops a key when it erases an entry, if `K is IDroppable`
}

struct Pool<K>
    where optional K : IResettable
{
    HashMap<Wrapper<K>, int> map;   // error: extension (2) can apply where
                                    // `K : IResettable` is unsatisfied
}

struct DroppablePool<K>
    where optional K : IResettable
    where optional K : IDroppable
{
    HashMap<Wrapper<K>, int> map;   // OK: forwarded from `K : IDroppable` through extension (2)
}

void test(Pool<File> pool)
{
    HashMap<Wrapper<File>, int> map = pool.map;
}
```

The field of `Pool` has to decide `Wrapper<K> : IDroppable`. The only optional constraint in
scope is `K : IResettable`, and [F1] derives the conformance from it: extension (1) gives
`Wrapper<K> : IResettable`, and inheritance gives `Wrapper<K> : IDroppable`. This derivation
gives a conformance in the uses of `Pool` in which `K` is resettable, and *none* in all others.
`Wrapper<K>` is droppable for more type arguments than these, because extension (2) makes it
droppable whenever `K` is droppable. `File` is droppable and not resettable. In `Pool<File>`,
the derivation gives *none*, so the field is a `HashMap<Wrapper<File>, int>` that does not drop
its keys. The variable in `test` is written outside of `Pool`, where `Wrapper<File>` conforms
to `IDroppable` through extension (2), so it is a `HashMap<Wrapper<File>, int>` that does. The
root cause is that the derivation follows one declared conformance, while the type argument can
conform through another one that the derivation does not account for.

`DroppablePool` declares `K : IDroppable` as optional as well. The derivation through
extension (2) relies on that constraint alone. It is at least as general as the derivation
through extension (1), because `K : IDroppable` follows from `K : IResettable`, so the reference
uses it ([F4]). Each extension applies only to a `K` that is droppable, and for such a `K` this
derivation gives a conformance. No declared conformance applies where it gives *none*, and the
field has the type that its name denotes outside of `DroppablePool`, whether `K` is `File`, a
resettable type, or `int`.

Declaring a constraint does not help when a conformance applies to type arguments that no
constraint on the generic parameter describes:

```slang
interface IDroppable
{
    [mutating] void drop();
}

struct Wrapper<T>
{
    T value;
}

// (1) `Wrapper<T>` is droppable when `T` is droppable.
extension<T> Wrapper<T> : IDroppable
    where T : IDroppable
{
    [mutating] void drop() { value.drop(); }
}

// (2) `Wrapper<int>` is droppable, although `int` is not.
extension Wrapper<int> : IDroppable
{
    [mutating] void drop() { ... }
}

struct HashMap<K, V>
    where optional K : IDroppable
{
    ...     // drops a key when it erases an entry, if `K is IDroppable`
}

struct Cache<K>
    where optional K : IDroppable
{
    HashMap<Wrapper<K>, int> map;   // error: extension (2) can apply where
                                    // `K : IDroppable` is unsatisfied
}

void test(Cache<int> cache)
{
    HashMap<Wrapper<int>, int> map = cache.map;
}
```

The derivation in `Cache` goes through extension (1) and relies on `K : IDroppable`. `int` is
not droppable, so in `Cache<int>` the derivation gives *none* and the field is a map that does
not drop its keys. Outside of `Cache`, `Wrapper<int>` conforms to `IDroppable` through
extension (2), and the variable in `test` is a map that does. The root cause is the same as in
`Pool`: the type argument conforms through a declared conformance that the derivation does not
account for. Here, no constraint that `Cache` could declare on `K` describes the type arguments
of extension (2), so `Cache` cannot forward the constraint. A program with these two extensions
requires `K : IDroppable` in `Cache`, which makes `Cache<int>` an error and lets case 1 of [R1]
decide the constraint.

The target type of an extension is a reference to a type as well. An extension of a type that
has optional constraints therefore declares these constraints again, as optional or as required,
for the generic parameters that its target mentions:

```slang
extension<K, V> HashMap<K, V>       // error: cannot decide the constraints of `HashMap` here
{
    int getCount() { ... }
}

extension<K, V> HashMap<K, V>
    where optional K : IDroppable
    where optional V : IDroppable
{
    int getCount() { ... }          // OK: a member of every `HashMap`
}
```

By [R3], the optional constraints do not restrict the second extension. It applies to every
`HashMap`, and its members are allowed to test both constraints.

**[R6]** A generic type alias may name a type without declaring the optional constraints of that
type. A reference to the alias must decide them, in the way a reference to the aliased type with
the same arguments does.

**[R7]** The members of a generic type must use the decisions of the reference to the type.

**[R8]** If a conformance that would satisfy an optional constraint of a type is visible at some
references to the type and not at others, so that the same type arguments are decided
differently, the behavior is unspecified.

### Inference and overload resolution

**[V1]** Optional constraints must not be used to infer generic arguments. A generic parameter
that appears only in optional constraints therefore cannot be inferred: a reference must give
it explicitly, unless the parameter has a default value.

**[V2]** An optional constraint must not make a declaration inapplicable, and a declaration must
be ranked among overload candidates as if its optional constraints were not written.

### Type packs

**[P1]** An optional constraint whose subject is a type pack parameter declares one optional
constraint for every element of the pack. A reference must decide them one by one, each by
[R1]. For a pack argument that is the expansion of a pattern, the decision made for the pattern
applies to every element it produces.

**[P2]** Inside the pattern of an `expand`, the constraint of the element that is being expanded
is in scope with the subject `each P`, so that a reference in the pattern forwards it ([F1]). A
lambda expression inside the pattern must not refer to the element that is being expanded,
neither to its type `each P` nor to its value. A pattern that needs several statements for an
element calls a generic that has an optional constraint on a single type ([P3]); a lambda
expression inside that generic is not restricted.

**[P3]** A program must not apply `is` to a type pack `P` or to its element `each P`. Code that
has to treat the elements differently passes each element to a generic with an optional
constraint on a single type:

```slang
interface IPrintable
{
    void print();
}

void printOne<T>(T value)
    where optional T : IPrintable
{
    if (T is IPrintable)
        value.print();
}

void printAll<each T>(expand each T values)
    where optional T : IPrintable
{
    expand printOne(each values);   // each element forwards its own constraint
}
```

### Interfaces and `This`

**[I1]** An interface declaration, generic or not, may declare `where optional This : I`.

**[I2]** A type that conforms to the interface must decide the constraint where it declares the
conformance, and the decision is part of the conformance. A conformance belongs to its type, so
[R5] applies to this decision as it applies to a reference to a type: the decision must follow
from the type alone. A generic type for which the program declares no conformance to `I`
therefore decides the constraint as unsatisfied for all of its type arguments.

**[I3]** Wherever `T : IFoo` is established and `IFoo` declares `where optional This : I`, an
optional constraint `T : I` is in scope ([F1]). It may be tested with `if (T is I)`, and a
reference forwards it by [R1]. Its decision must be the one that `T` made when it conformed to
`IFoo`. Inside the interface, the same holds for `This`.

```slang
interface IResource
    where optional This : IDroppable
{
    int getSize();
}

void discard<T : IResource>(inout T resource)
{
    if (T is IDroppable)        // answered by the conformance of `T` to `IResource`
        resource.drop();
}
```

### Automatic differentiation

**[A1]** A `[Differentiable]` function is differentiated with respect to a parameter, its result
or `this` when the type of that value is differentiable. When the type is differentiable only
through an optional constraint, the value must be differentiated in the uses where the
constraint is satisfied, and it must be treated as non-differentiable in the others. The
signature of the derivative follows. For `apply` above,
`fwd_diff(apply<float, float, Scale>)` takes differential pairs for `f` and `x`, and for a
function object that takes an `int` the derivative takes a plain `int` for `x`.

**[A2]** A `[Differentiable]` function must satisfy the rules of differentiation in the uses
where its optional constraints are satisfied. Outside of a check, a value whose type is
optionally differentiable is therefore subject to the rules for a differentiable value: where
passing a differentiable value to a non-differentiable function requires `no_diff`, passing this
value requires it as well. The value may be passed where the differentiability is equally
optional, as `x` is passed to `f` in `apply`.

**[A3]** A `[Differentiable]` requirement of an interface is, for each conforming type,
differentiable with respect to the values whose types are differentiable under the decisions of
that conformance. To satisfy the requirement, a method must be differentiable with respect to
those values. `Pow` above satisfies `IDifferentiableFunc<float, float, int>` with a method that
is differentiable with respect to `x`. If the interface declares
`where optional This : IDifferentiable`, the requirement is differentiable with respect to
`this` for the conforming types that are differentiable.

**[A4]** A program must not name `fwd_diff(f)` or `bwd_diff(f)` where the signature of the
derivative depends on an optional constraint in scope ([F1]) whose decision is not the same in
every use of the generic declarations around the name. The derivative may be named in the block
of an `if` that checks the constraint ([U2]), where the constraint is satisfied in every use.

Two kinds of constraints in scope have a decision that changes from use to use. The first is an
optional constraint of a generic declaration around the name, which a reference to `f` forwards.
The second is a constraint that an interface declares on `This`, when the conforming type is a
generic parameter ([I3]). A signature that depends only on decisions made by case 1 or case 3 of
[R1], or on the conformance of a type that is not a generic parameter, is the same in every use.

Consider a differentiable function with one optional constraint, and three functions that name
its derivative:

```slang
[Differentiable]
float weigh<T>(T x, float w)
    where optional T : IDifferentiable
{ ... }

void wrapper<T>(T x, float w)
    where optional T : IDifferentiable
{
    // error: `T : IDifferentiable` is forwarded here, and the derivative takes `x` as a
    // `DifferentialPair<T>` or as a `T` depending on it
    let r = fwd_diff(weigh<T>)(x, diffPair(w));

    if (T is IDifferentiable)
    {
        // OK: the constraint is established in this block (case 1)
        let d = fwd_diff(weigh<T>)(diffPair(x), diffPair(w));
    }
}

void concrete(float x, int n, float w)
{
    let a = fwd_diff(weigh<float>)(diffPair(x), diffPair(w));   // OK: case 1
    let b = fwd_diff(weigh<int>)(n, diffPair(w));               // OK: case 3
}

void plain<T>(T x, float w)
{
    // OK: `plain` declares nothing about `T : IDifferentiable`, so the constraint is
    // unsatisfied by case 3 ([R4]), and the derivative takes `x` as a `T`
    let d = fwd_diff(weigh<T>)(x, diffPair(w));
}
```

The first reference in `wrapper` forwards the constraint of `weigh`: it is decided where
`wrapper` is used. The derivative takes `x` as a `DifferentialPair<T>` in the uses in which `T`
is differentiable and as a `T` in the others, so the call has no single type that the body of
`wrapper` could be checked against. In the other four references the decision is known where
the reference is written: the constraint is established inside the `if`, `T` is a concrete type
in `concrete`, and `plain` declares nothing about the constraint, so [R4] decides it as
unsatisfied.

The rule also covers a function object whose type is a generic parameter. `IDifferentiableFunc`
declares `where optional This : IDifferentiable`, so `F : IDifferentiable` is in scope wherever
`F : IDifferentiableFunc<float, float>` is established, and its decision is the one of the type
that `F` stands for:

```slang
void run<F>(F f, float x)
    where F : IDifferentiableFunc<float, float>
{
    // error: the derivative takes `f` as a `DifferentialPair<F>` or as an `F` depending on
    // `F : IDifferentiable`
    let r = fwd_diff(apply<float, float, F>)(f, diffPair(x));

    if (F is IDifferentiable)
    {
        // OK: the constraint is satisfied in every use that reaches this block
        let d = fwd_diff(apply<float, float, F>)(diffPair(f), diffPair(x));
    }
}
```

`fwd_diff(apply<float, float, Scale>)` is allowed everywhere: `Scale` decided the constraint
where it declared its conformance to the interface.

### The differentiable function interfaces

The interfaces of [SP 009](009-ifunc.md) are redefined as follows.

```slang
interface IDifferentiableMutatingFunc<TR, each TP> : IMutatingFunc<TR, expand each TP>
    where optional TR : IDifferentiable
    where optional TP : IDifferentiable
    where optional This : IDifferentiable
{
    [Differentiable]
    [mutating]
    TR operator()(expand each TP p);
}

interface IDifferentiableFunc<TR, each TP>
    : IFunc<TR, expand each TP>, IDifferentiableMutatingFunc<TR, expand each TP>
    where optional TR : IDifferentiable
    where optional TP : IDifferentiable
    where optional This : IDifferentiable
{
    [Differentiable]
    TR operator()(expand each TP p);
}
```

Code that names these interfaces with type arguments that satisfy the previous required
constraints keeps its meaning, with one exception: a function object whose type conforms to
`IDifferentiable` is now differentiated, so the derivative of a function that takes it expects a
differential pair for it.

### What this proposal leaves out

- Optional equality constraints, and optional constraints whose subject is not a generic
  parameter or `This`, such as an associated type.
- A test in any form other than `if (T is I)`, and a test whose subject is not the subject of
  an optional constraint in scope. The text after [U2] gives the future direction for the
  subject.
- The `as` operator. `if (T is I)` already covers what `as` would provide, and it also allows
  calling `[mutating]` methods.
- Declarations that exist only when a constraint is satisfied, such as a field or an associated
  type.
- A test for each element of a type pack that does not go through a helper ([P3]).
- Optional constraints on a generic method that is, or implements, an interface requirement.
- Testing a value of an interface type against an optional constraint when the program runs.

Alternatives Considered
-----------------------

**Naming an optional constraint.** A `where optional` clause gives every constraint a name, and
the program tests the name instead of repeating the subject and the interface:

```slang
void release<T>(inout T value)
    where optional T : IDroppable as droppable, IPrintable as printable
{
    if (satisfied(droppable))
        value.drop();
}

interface ISized
{
    int getSize();
}

// `sum` adds its arguments.
int totalSize<each T>(expand each T values)
    where optional T : ISized as sized
{
    return sum(expand (satisfied(each sized) ? (each values).getSize() : 0));
}

interface IResource
    where optional This : IDroppable as droppable
{ ... }

void discard<T : IResource>(inout T resource)
{
    if (satisfied(T.droppable))
        resource.drop();
}
```

Every interface of a clause gets a name of its own. `satisfied(w)` is recognized only as the
whole condition of an `if` statement or of a conditional expression `?:`, and the constraint is
established in the branch that is taken when it is satisfied. It is not supported as an operand
of `&&` or of any other operator; a program that needs several constraints nests the `if`
statements. The name of a constraint on a type pack stands for the constraints of all elements.
It can be used only inside the pattern of an `expand`, where `each sized` is the constraint of
the element that is being expanded and `satisfied(each sized)` tests it. The name of a
constraint that an interface declares on `This` is reached through the conforming type, as in
`T.droppable`, and the use names the interface as well when two interfaces of `T` declare the
same name.

A name refers directly to one constraint. The elements of a pack are tested without a helper
generic ([P3]). A name also carries over to a subject that is not a generic parameter, such as
`where optional Wrapper<T> : IDroppable as droppable`, when a later version allows one. The cost
is one more naming syntax in the language. This proposal, as the first version of the feature,
keeps `T is I`.

**Making [R5] apply to functions as well.** Every generic function that calls a function with an
optional constraint would have to declare that constraint, even when it has no interest in it. A
generic helper that maps a function over an array would have to mention `IDifferentiable`
because `map` is able to differentiate. For a call, the unsatisfied behavior is a sound and
predictable default; for a type it is not, which is why the two are treated differently.

**Letting a forwarded constraint try several derivations.** [F4] rejects a reference such as the
one in `close`, where each of two derivations gives a conformance for type arguments that the
other one does not cover. The decision could instead be a conformance that tries the derivations
in turn when the program runs. It would be a new kind of conformance that nothing else in the
language needs, and the generic can declare the constraint that the reference needs. It can be
added later without changing the meaning of a program that is valid under this proposal.

**Attaching `optional` to the interface, as in `T : maybe IFoo`.** It is shorter and works in
the `<T : ...>` position. Optionality is a property of the constraint, not of the interface, and
the form in the `where` clause extends to other kinds of constraints later. The short form can
be added as sugar.

**A generic blanket extension that implements the interface for every type**, as a Rust program
would write:

```slang
extension<T> T : IDroppable
{
    [mutating] void drop() {}
}
```

The constraint could then be required unconditionally. This alternative is rejected. An
extension of this form adds its members to every type, so the set of declarations that a lookup
has to search grows quickly. Slang supported extensions of this form in the past. They caused
too many problems, the experience of implementing them was poor, and the language has abandoned
the pattern.

**Writing the optional constraint of an interface as an optional base**, as in
`interface IResource : optional IDroppable`. It reads well for `This`, and it is a second syntax
for the same thing that `where optional` already expresses for every other subject.

**Allowing `P is I` on a pack to mean that every element conforms.** It covers the case where
all elements conform or none is used, and it is easy to mistake for a test of each element. It
can be added later without changing the meaning of a program.
