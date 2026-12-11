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
  is not droppable, whatever it is specialized with. Naming a *type* such as `HashMap<T, int>` in
  that situation is an error instead, because `HashMap<File, int>` must be one type.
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

The rules below are numbered so that they can be referred to.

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
`where optional T : IFoo, IBar` declares two optional constraints. The clause may appear wherever
a `where` clause may appear, and in addition after the header of any interface declaration
([I1]).

**[S2]** Only a conformance constraint, of the form *subject* `:` *interface*, can be optional.
An `optional` equality constraint (`==`), `nonempty(...)` constraint or `countof(...)` constraint
is an error.

**[S3]** The subject is a type parameter or a type pack parameter that the declaration carrying
the clause declares, or `This` in an interface declaration. The interface may mention other
generic parameters, as in `where optional T : IBox<U>`.

**[S4]** A parameter may have required and optional constraints at the same time, and any number
of each.

**[S5]** Optional constraints do not distinguish declarations. Two declarations that differ only
in their optional constraints are in conflict, in the same way as two declarations that do not
differ at all.

### What an optional constraint means

**[M1]** Once a reference has decided the optional constraints of a declaration, the declaration
means the following for that reference. A constraint that is satisfied acts as a required
constraint, and `T is I` is `true`. A constraint that is unsatisfied acts as if it had not been
written, and `T is I` is `false`. A declaration with *n* optional constraints therefore stands
for the 2<sup>n</sup> declarations that a programmer would otherwise write by hand.

The remaining rules say what the body of the declaration may do before the decision is known,
and how a reference makes the decision.

### Using the constraint inside the declaration

**[U1]** `T is I` is an expression of type `bool` when an optional constraint with subject `T`
and interface `I` is in scope. Its value is the decision of that constraint.

**[U2]** In `if (T is I) A else B`, the constraint `T : I` is established in `A`. The condition
has to be exactly this expression; a condition that combines it with anything else, such as
`T is I && ready`, is evaluated normally and establishes nothing. `B` learns nothing. Checks can
be nested to establish several constraints.

**[U3]** In `A`, the constraint can be used for everything a required constraint can be used
for: looking up the members of `I` on `T` and on values of type `T`, passing `T` where a generic
requires `T : I`, and establishing conformances that follow from it, such as that of `T[4]` to
`IDifferentiable` from that of `T`.

**[U4]** Outside of such an `if`, the declaration must not rely on the constraint. Looking up a
member through it, or passing `T` where `T : I` is required, is an error. Passing `T` where the
constraint is optional is allowed and forwards it ([R1]).

**[U5]** When the constraint is unsatisfied, the statements of `A` are not executed.

### Deciding the constraint at a reference

**[R1]** A reference substitutes its generic arguments into the subject and the interface of the
optional constraint, giving a type `S` and an interface `I`, and decides the constraint as
follows.

1. If `S : I` is established at the reference, the constraint is satisfied.
2. Otherwise, if `S : I` would be established if certain optional constraints that are in scope
   at the reference were satisfied, the constraint is **forwarded**. It is satisfied in exactly
   those uses of the enclosing declarations in which all of these constraints are satisfied.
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

**[R2]** A reference decides the constraint once, where it is written. Specializing the code
around the reference does not change a decision made by case 1 or case 3.

**[R3]** A reference to a member of an extension decides the optional constraints of the
extension together with those of the member. An optional constraint of an extension does not
restrict the types that the extension applies to.

**[R4] Generic code sees only what it declares.** In case 3, `S` may mention a generic parameter
of the code around the reference:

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

**[R5] A type has one meaning.** Rule [R4] must not make one type name mean two things. A
reference to a generic *type* (a struct, a class, an enum, an interface, or an alias of one)
that has an optional constraint is an error if case 3 applies and `S` or `I` mentions a generic
parameter of a declaration around the reference. This covers types that the source names and
the types of expressions, such as the result type of a call.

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

Without this rule, `Cache<File>` would hold a `HashMap<File, int>` whose keys are not dropped,
and it would be a different type from the `HashMap<File, int>` that code outside `Cache` names.
With it, the optional constraints of a type are decided by the type arguments alone. The same
restriction applies to a use of a conformance that an extension with optional constraints
declares.

**[R6]** A generic type alias does not restate the optional constraints of the type it names.
They are decided where the alias is referenced.

**[R7]** The members of a generic type use the decisions of the reference to the type.

**[R8]** If a conformance that would satisfy an optional constraint of a type is visible at some
references to the type and not at others, so that the same type arguments are decided
differently, the behavior is unspecified.

### Inference and overload resolution

**[V1]** Optional constraints are not used to infer generic arguments. A generic parameter that
appears only in optional constraints cannot be inferred and has to be given explicitly.

**[V2]** An optional constraint never makes a declaration inapplicable, and a declaration is
ranked among overload candidates as if its optional constraints were not written.

### Type packs

**[P1]** An optional constraint whose subject is a type pack parameter declares one optional
constraint for every element of the pack. A reference decides them one by one, each by [R1]. For
a pack argument that is the expansion of a pattern, the decision made for the pattern applies to
every element it produces.

**[P2]** Inside the pattern of an `expand`, the element type `each P` forwards the constraint of
the element that is being expanded ([R1], case 2).

**[P3]** `P is I` is an error when `P` is a type pack. Code that has to treat the elements
differently passes each element to a generic with an optional constraint on a single type:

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

**[I2]** A type that conforms to the interface decides the constraint where it declares the
conformance. The conformance is part of the type, so [R5] applies: the decision has to follow
from the type alone.

**[I3]** Wherever `T : IFoo` is established and `IFoo` declares `where optional This : I`, an
optional constraint `T : I` is in scope. It can be tested with `if (T is I)`, and it is forwarded
by [R1]. Its decision is the one that `T` made when it conformed to `IFoo`. Inside the interface,
the same holds for `This`.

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
through an optional constraint, [M1] applies: the value is differentiated in the uses where the
constraint is satisfied and treated as non-differentiable in the others. The signature of the
derivative follows. For `apply` above, `fwd_diff(apply<float, float, Scale>)` takes
differential pairs for `f` and `x`, and for a function object that takes an `int` the derivative
takes a plain `int` for `x`.

**[A2]** A `[Differentiable]` function must satisfy the rules of differentiation in the uses
where its optional constraints are satisfied. Outside of a check, a value whose type is
optionally differentiable is therefore subject to the rules for a differentiable value: where
passing a differentiable value to a non-differentiable function requires `no_diff`, passing this
value requires it as well. The value can be passed where the differentiability is equally
optional, as `x` is passed to `f` in `apply`.

**[A3]** A `[Differentiable]` requirement of an interface is, for each conforming type,
differentiable with respect to the values whose types are differentiable under the decisions of
that conformance. A method satisfies the requirement if it is differentiable with respect to
those values. `Pow` above satisfies `IDifferentiableFunc<float, float, int>` with a method that
is differentiable with respect to `x`. If the interface declares
`where optional This : IDifferentiable`, the requirement is differentiable with respect to
`this` for the conforming types that are differentiable.

**[A4]** `fwd_diff(f)` and `bwd_diff(f)` are errors where the signature of the derivative depends
on a constraint that is forwarded. The derivative can be named where the constraint has been
checked with `if`, or where the reference decides it by case 1 or case 3 of [R1].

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
- Conditions other than a single `T is I`, and the `as` operator. `if (T is I)` already covers
  what `as` would provide, and it also allows calling `[mutating]` methods.
- Declarations that exist only when a constraint is satisfied, such as a field or an associated
  type.
- A test for each element of a type pack that does not go through a helper ([P3]).
- Optional constraints on a generic method that is, or implements, an interface requirement.
- Testing a value of an interface type against an optional constraint when the program runs.

Alternatives Considered
-----------------------

**Deciding the constraint when the generic is specialized.** `releaseAny<File>` in [R4] would
then call `drop`, as a C++ template would. The decision would depend on a type that is not known
where the reference is checked, so the conformance would have to be found after checking: either
every generic that reaches an optional constraint, directly or through the functions it calls,
receives it as a hidden parameter, which makes the signature of a function depend on its body,
or conformances are searched again once all types are known. Slang decides everything else about
a generic body when the body is checked, and this proposal keeps it that way.

**Letting [R4] apply to types as well.** This is the simplest rule to state. `Cache<File>` in
[R5] would then hold a map that does not drop its keys, and two types that are both written
`HashMap<File, int>` would not be assignable to each other.

**Making [R5] apply to functions as well.** Every generic function that calls a function with an
optional constraint would have to declare that constraint, even when it has no interest in it. A
generic helper that maps a function over an array would have to mention `IDifferentiable`
because `map` is able to differentiate. For a call, the unsatisfied behavior is a sound and
predictable default; for a type it is not, which is why the two are treated differently.

**Attaching `optional` to the interface, as in `T : maybe IFoo`.** It is shorter and works in
the `<T : ...>` position. Optionality is a property of the constraint, not of the interface, and
the form in the `where` clause extends to other kinds of constraints later. The short form can
be added as sugar.

**An extension that implements the interface for every type**, as a Rust program would write:

```slang
extension<T> T : IDroppable
{
    [mutating] void drop() {}
}
```

The constraint can then be required unconditionally. Every type then has every such member,
which is visible in completion and in overload resolution, and the approach has no answer for
differentiation, where the question is whether a type has a differential at all.

**Writing the optional constraint of an interface as an optional base**, as in
`interface IResource : optional IDroppable`. It reads well for `This`, and it is a second syntax
for the same thing that `where optional` already expresses for every other subject.

**Allowing `P is I` on a pack to mean that every element conforms.** It covers the case where
all elements conform or none is used, and it is easy to mistake for a test of each element. It
can be added later without changing the meaning of a program.
