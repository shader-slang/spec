SP #000: Class deinitializers
=================

This proposal adds *deinitializers* to classes. A class may declare a `__deinit` block, and the
code in it runs when the last reference to an object of the class is released. A deinitializer
lets a class own something that the compiler does not manage for it, such as a file, a native
allocation, or a handle to an object of a C API, and give it back at a well-defined time.

A deinitializer is only useful if a programmer can tell when it runs. No proposal and no chapter
of the specification has so far said when an object of a class stops existing, or what happens
when it does. This proposal therefore also defines what it means to *destroy* an object, how
destroy relates to the deinitializer, and when the references that variables, temporaries,
parameters and fields hold are released.

Status
------

Status: Design Review

Implementation: [PR 14953](https://github.com/shader-slang/slang/pull/14953) (draft)

Author: Yong He

Reviewer: TBD

Background
----------

A `class` in Slang declares a reference type. An object of a class is created with `new`, a value
of the class type is a reference to an object, and copying the value copies the reference, so
that several variables and fields can refer to one object. Classes are available on CPU host
targets only.

Objects are reference counted: an object is freed once nothing refers to it any more. None of
this is specified yet. The class chapter of the specification is still to be written, and the
only statement that the language makes on the subject is a note that "Slang does not provide any
equivalent to C++ destructors which run automatically when an instance goes out of scope."

Two things are missing.

**A class cannot own a resource.** Nothing in the language runs when an object goes away, so a
class cannot wrap a file, a socket, a native allocation or a graphics API handle and guarantee
that it is given back. A `defer` statement cleans up at the end of a scope, but an object can be
stored in a field, returned, and shared, and then no single scope knows when it is no longer
needed. The cleanup has to follow the object, not a scope.

**The time at which an object stops existing is not defined.** Today a reference is released
after its last use, as early as the compiler can manage. A program cannot observe that as long
as destroying an object only frees memory. Once destroying an object runs code of the
program, the time matters:

```slang
void update()
{
    let lock = new LockGuard(mutex);    // acquires the mutex
    counter++;                          // does not use `lock`
}                                       // the mutex must be released here, not before `counter++`
```

Related Work
------------

**Swift** classes are reference counted and may declare `deinit { ... }`, without a parameter
list. A program cannot call a deinitializer. The stored properties of the object are released
after the body has run. If the deinitializer leaves a strong reference to `self` behind, the
runtime ends the program with a fatal error when it deallocates the object ("object deallocated
with non-zero retain count"). Swift does not tie the lifetime of an object to the scope of a
variable: the optimizer may release an object after its last use, and the standard library has
`withExtendedLifetime` for code that depends on an object staying alive.

**C++** runs the body of a destructor, then destroys the members in the reverse order of their
declarations. Automatic variables are destroyed at the end of their scope in the reverse order of
their declarations, and temporaries at the end of the full expression, which is what makes the
RAII idiom dependable. `std::shared_ptr` adds reference counting on top. A destructor that stores
`this` somewhere leaves a dangling pointer; the language does not detect it.

**Rust** runs `Drop::drop`, then drops the fields in the order of their declarations. Local
variables are dropped at the end of their scope in the reverse order of their declarations. A
program cannot call `Drop::drop` directly, and the borrow checker rules out a `drop` that lets
`self` escape.

**C# and Java** finalizers are run by the garbage collector at an unspecified time, possibly
never, and may "resurrect" the object by storing a reference to it. Both languages added a
second, deterministic mechanism for resources (`IDisposable` with `using`, `AutoCloseable` with
try-with-resources) because finalizers could not provide that.

**Python** runs `__del__` when the reference count of an object drops to zero in CPython, and
allows resurrection. CPython bounds the nesting of deallocations (its "trashcan" mechanism) so
that freeing a deeply nested structure does not overflow the stack; objects beyond the bound are
deallocated later.

This proposal follows Swift for the declaration and C++ for lifetimes that follow scopes. It
recommends Swift's run-time check of an escaping reference to implementations, without requiring
it. Like CPython, it does not let the depth of
an object graph limit destruction.

Proposed Approach
-----------------

A class declares what to do when an object goes away with a `__deinit` block:

```slang
class File
{
    NativeHandle handle;

    __init(String path)
    {
        handle = openFile(path);
    }

    __deinit
    {
        closeFile(handle);
    }
}
```

A program never calls the deinitializer. It runs when the last reference to the object is
released, wherever that happens:

```slang
void writeLog(String message)
{
    let file = new File("log.txt");
    write(file, message);
}   // `file` goes out of scope. It held the last reference, so the file is closed here.
```

What a programmer needs to know:

- **Destroy.** When the last reference to an object is released, the object is *destroyed*, right
  then: its deinitializer runs, then the references in its fields are released, then its memory
  is freed.
- **The deinitializer sees a complete object.** All fields still hold their values while it runs.
- **Nothing else about the order inside destroy is promised.** In particular, the order in which
  the fields of an object are released is unspecified. Objects may be nested to any depth, such
  as a long linked list, and are still destroyed without running out of stack.
- **`this` must not outlive the deinitializer.** The deinitializer may use `this` like any method
  does, but when it returns, nothing may still refer to the object. A deinitializer that leaves
  `this` in a global variable or in another object is an error in the program. The language does
  not guarantee what happens then; an implementation is encouraged to detect the error when the
  program runs and to end the program.
- **Local variables hold their objects until the end of their scope.** The variables of a scope
  are released in the reverse order of their declarations, at the point where a `defer` statement
  would run. Assigning a variable releases what it held before. The rule is the same whatever
  the type of the variable is, including an interface type and a generic type parameter.
- **Temporaries live until the end of the full expression.** A value that no variable holds,
  such as the result of a call that is used as an operand, is released when the whole
  expression around it has been evaluated, as in C++. In `useHandle(makeFile().handle)` the
  file is still open while `useHandle` runs. The exceptions are the temporaries of an operand
  that is evaluated conditionally and of the pattern of an `expand`: they are released as soon
  as that operand or that element has been computed.
- **Cycles are not collected**, and global variables are not released when the program ends.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- An **object** is an instance of a class, created by a `new` expression.
- A **reference** is a value of a class type. It refers to one object.
- A **holder** is something that keeps a reference: a local variable, a parameter, a field of an
  object, a global variable, or a temporary value that an expression produces. A value of a
  struct, tuple, array or `Optional` type holds the references that its fields or elements hold;
  an `Optional` that is `none` holds nothing.
- To **release** a reference is to end one holder's hold on it. An object stays alive as long as
  at least one holder holds a reference to it. The release that ends the last hold is said to
  release the **last reference**.
- To **destroy** an object is to perform the sequence of steps defined in [Destroy](#destroy). It
  is what happens to an object when its last reference is released.
- The **deinitializer** of a class is the block that its `__deinit` declaration introduces. It
  is the first step of destroy, and the only step that the programmer writes.
- To **free** an object is to give its memory back. It is the last step of destroy.

"Destroy" and "deinitialize" are different things. Every object of every class is destroyed when
its last reference is released, whether or not its class declares a deinitializer. The
deinitializer is the part of destroy that the class contributes.

### Declaring a deinitializer

> *`deinit-decl`* =<br>
> &nbsp;&nbsp;&nbsp;&nbsp;**`'__deinit'`** *`block-stmt`*

**[D1]** A deinitializer is declared with the keyword `__deinit` followed directly by a block. It
has no parameter list, because nothing calls it, and the block is required. `__deinit() { ... }`
and `__deinit;` are errors.

**[D2]** A deinitializer may only be declared directly in the body of a `class`. It is an error
to declare one in a `struct`, in an `interface`, at module scope, or in an `extension`, including
an extension of a class: the deinitializer is part of how the class itself is destroyed, and code
outside the class declaration must not be able to change that.

**[D3]** A class may declare at most one deinitializer.

**[D4]** A deinitializer cannot be `static`. It runs on the object that is being destroyed.

**[D5]** A deinitializer cannot have a visibility modifier (`public`, `internal` or `private`). A
visibility modifier restricts which code may refer to a declaration, and no code can refer to a
deinitializer ([D6]). Writing one is an error rather than ignored, so that `private __deinit`
cannot be read as a limit on which code may destroy an object.

**[D6]** A deinitializer has no name. No expression can call it or refer to it; in particular
`object.__deinit()` is an error. The only thing that runs a deinitializer is the destruction of
an object.

**[D7]** The block is the body of a method of the class that returns nothing and throws nothing.
`this` and the members of the class are available as in any method, the deinitializer may assign
to the fields of the object, and it may leave early with a plain `return;`. Returning a value is
an error. An error thrown inside the block must be caught inside the block: a `try` expression
without an enclosing handler in the deinitializer is an error, because there is no caller to
propagate to.

**[D8]** A class that declares no deinitializer is destroyed in the same way, without the step
that runs the deinitializer.

### Destroy

**[X1] Trigger.** An object is destroyed when its last reference is released, and only then. The
language has no operation that destroys an object explicitly. Destroy is synchronous: when an
operation of the program, such as an assignment or the end of a scope, releases the last
reference to an object, the object and every object that is destroyed as a consequence are
destroyed before the operation completes. When a scope ends, for example, everything that its
variables kept alive, directly or through other objects, is gone before the next statement runs.
Rule [X7] covers a release that happens while another object is being destroyed.

**[X2] Steps.** Destroying an object performs these steps in order:

1. The deinitializer of the class runs, with `this` referring to the object.
2. The references that the fields of the object hold are released.
3. The object is freed.

For a class without a deinitializer, step 1 does nothing.

**[X3] The deinitializer sees a complete object.** Because the fields are released after the
deinitializer has run, every field still holds its value during step 1, and every object that a
field refers to is still alive.

**[X4] At most once.** The deinitializer of an object runs at most once. This holds even when
code that the deinitializer runs copies `this` and releases the copy again, which rule [X5]
permits.

**[X5] Using `this` in a deinitializer.** A deinitializer may use `this` in every way a method
may: it can call methods of the object, pass `this` to functions, and copy it into variables.
It may even store `this` in a global variable, provided that the reference is gone again by the
time the deinitializer returns.

**[X6] No reference may escape.** When the deinitializer returns, no holder may hold a reference
to the object. A deinitializer that stores `this` in a global variable or in a field of another
object, and leaves it there, violates this rule. The rule is a requirement on the program: this
proposal does not guarantee what happens when a program violates it.

An implementation is encouraged to detect the violation when the deinitializer returns, and to
end the program with an error message that names the class, rather than to free an object that
something still refers to. This is a recommendation, not a guarantee that a program can rely
on.

There is no "resurrection": an object whose destroy has begun never becomes an ordinary live
object again. The violation cannot be detected at compile time in general, because any function
that the deinitializer passes `this` to may store it.

**[X7] Destroy inside destroy.** A release that happens while an object is being destroyed,
whether in its deinitializer or in step 2, can release the last reference to another object,
which is then destroyed as well. Two things are guaranteed:

- **The deinitializer of an object runs before the fields of the object are released.** It
  therefore runs before the deinitializer of any object that only this object refers to.
- **Depth is not limited.** Destroying a structure of any depth, such as a linked list of any
  length, does not exhaust the call stack.

Everything else about the order is unspecified: the order in which the fields of an object are
released, the order in which the objects that become unreferenced during a destroy are
themselves destroyed, and whether an object whose last reference a deinitializer releases is
destroyed before the deinitializer continues or after it has returned. All of these objects are
destroyed before the operation that started the outermost destroy completes ([X1]). A class that
needs its parts shut down in a particular order does so explicitly in its deinitializer, for
example by calling a method on each part.

**[X8] The class of the object decides.** Destroy performs the steps of the class that the
object was created from, whatever the type of the reference that was released: a reference of
the class type, of an interface type that the class conforms to, or of a generic type parameter.

### When a reference is released

Every holder releases the reference it holds exactly once. These rules say when.

**[L1] Local variables.** A local variable holds its references until the scope that declares it
ends. They are released exactly where a `defer` statement written immediately after the
declaration of the variable would run its statement. From the rules of `defer` it follows that:

- the variables of a scope are released in the reverse order of their declarations;
- a release is interleaved with the `defer` statements of the scope according to where the
  variable and the `defer` statements were declared;
- the variables are released on every way out of the scope: when control reaches its end, on
  `break` and `continue`, on `return`, and when an error is thrown out of it;
- a statement that leaves several scopes releases the variables of the innermost scope first;
- the operand of a `return` statement is evaluated before any variable is released;
- a variable declared in the body of a `do` statement is released after the `catch` handler has
  run, if a handler runs. (This is the rule that `defer` has today. Should `defer` change, local
  variables change with it.)

**[L2] Scopes.** A block is a scope, and so is each iteration of the body of a loop. A variable
declared by the initializer of a `for` statement belongs to the statement: it lives until the
loop is left. The value that `if (let x = e)` tests is held until the `if` statement ends. A
function body is a scope.

**[L3] Assignment to a variable.** `v = e` evaluates `e`, gives `v` the new value, and then
releases the references that `v` held before. The release is part of the assignment, so by [X1] an
object that it destroys is destroyed before the next statement runs. Assigning a variable to itself
destroys nothing. Assigning `none` to an `Optional` variable releases what it held.

**[L4] Assignment to a part.** An assignment to a field or an element of a variable, `v.f = e` or
`v[i] = e`, releases only what that part held.

**[L5] Assignment to other locations.** An assignment to a global variable, to a field of an
object, or through an `inout` parameter works like [L3]. The location holds the new value before
the old one is released, so a deinitializer that runs because of the release and reads the
location finds the new value. A variable that is passed as an `out` argument gives up the
references it held; they are released no later than when the callee stores the new value.

**[L6] Copies.** Each holder counts. When one variable is initialized or assigned from another,
both hold a reference, and the object stays alive until both have released it.

**[L7] Temporaries.** A reference that an expression produces and that no variable, field or
other location takes over is a temporary: for example the result of a call, of a `new`
expression or of the getter of a property that is used as an operand of another expression, or
is ignored. A temporary is released when the full expression that contains it has been
evaluated, and not before; the two exceptions follow below. The temporaries of a full
expression are released in the reverse order of their creation.

A full expression is an expression that is not an operand of another expression: the expression
of an expression statement, the initial value of a variable, the operand of `return` or `throw`,
the condition of an `if`, `while`, `do` or `switch` statement, and the condition and the step
of a `for` statement. A default value of a parameter is evaluated as part of the full
expression that contains the call. It follows that:

- a temporary is released before the next statement runs;
- a temporary of a condition is released before the body runs, and for a loop each time the
  condition has been evaluated;
- the temporaries of the operand of `return` are released when the value to return has been
  computed, before the `defer` statements of the function run and its variables are released
  ([L1]);
- when an error is thrown out of a full expression, the temporaries that it has created are
  released on the way out.

Two kinds of temporaries are released before the end of the full expression:

- **Operands that are evaluated conditionally.** The second and the third operand of `?:` and
  the right operand of `&&` and `||` are evaluated only on some paths, and an operand that is
  not evaluated creates no temporary. A temporary that is created while such an operand is
  evaluated is released when that operand has been evaluated: in
  `useHandle(flag ? makeFile().handle : 0)` the file is closed before `useHandle` runs. The
  value of the operand itself is not released there. It becomes the value of the `?:`
  expression, and when it is a temporary, it lives until the end of the full expression: in
  `useHandle((flag ? makeFile() : other).handle)` the file is open while `useHandle` runs.
- **Patterns of `expand`.** The pattern of an `expand` expression is evaluated once for each
  element of the pack. A temporary that the pattern creates while it computes an element is
  released when that element has been computed.

**[L8] Parameters and arguments.** The caller keeps each argument alive for the whole call, even
if the callee overwrites the variable or field that the argument was read from. Inside the
callee, a parameter that is received by value is a local variable ([L1]) of the function body,
declared before the variables of the body. A reference that the callee assigns to the parameter,
or to a part of it, is therefore released when the function returns, after the variables of the
body.

**[L9] Returning.** `return e` gives the caller a reference of its own. Returning the value of a
local variable therefore does not destroy the object: the caller holds it when the variable is
released. A returned reference that the caller does not store is a temporary of the caller
([L7]).

**[L10] Fields and global variables.** A field holds its reference until it is assigned or the
object that contains it is destroyed ([X2], step 2). A global variable holds its reference until
it is assigned.

**[L11] Aggregates.** A variable of a struct, tuple, array or `Optional` type releases every
reference inside it when it is released. The order among the references inside one value is
unspecified.

**[L12] Earlier release when nothing can tell.** A program can observe when an object is
destroyed only if destroying it runs code of the program. That is the case when the class of the
object declares a deinitializer, or when the object holds, directly or through other objects, a
reference to an object of such a class or a reference to a COM interface. When destroying the
objects that a variable or a temporary holds cannot run code of the program, it may be released
earlier than [L1], [L3] and [L7] say, at any point after its last use.

### Objects that are never destroyed

**[N1] Cycles.** Objects that refer to each other in a cycle keep each other alive. When nothing
else refers to them any more, they are never destroyed and their deinitializers never run. The
language has no weak references and no cycle collector; a program has to break a cycle itself,
for example by assigning `none` to a field.

**[N2] Global variables at the end of the program.** The references that global variables hold
are not released when the program ends. An object that is still referred to by a global variable
at that point is not destroyed. A program that needs such an object destroyed assigns the
variable before it ends.

### COM interfaces, modules, and targets

**[C1] COM references.** A class may implement a COM interface. References to the object as the
class and references to it as the COM interface count together, and the release of the last
reference of either kind destroys the object. A class that holds a COM reference in a field
counts as observable for [L12], because releasing the reference can run arbitrary code.

**[M1] Modules.** The deinitializer belongs to its class and has no visibility ([D5]): a module
that imports a class destroys its objects exactly as the defining module does.

**[T1] Targets.** Deinitializers add no requirement of their own: they work wherever objects of
classes do.

### What this proposal leaves out

- Slang code cannot start threads, and this proposal makes no rule about them.
- Classes cannot inherit from other classes today. A proposal that adds class inheritance has to
  say how the deinitializers and fields of a base and a derived class are ordered.
- Structs have no deinitializers; see the alternatives.

Alternatives Considered
-----------------------

**Other spellings.** `__deinit()` with an empty parameter list would mirror `__init()`, but a
parameter list suggests that arguments can be passed and that the function can be called, and
neither is true. Swift made the same choice. `~ClassName()` would be familiar from C++ but
repeats the name of the class, which `__init` does not do either.

**A compile-time check for an escaping `this`.** To reject every deinitializer that could let
`this` escape, the compiler would have to reject every call that passes `this` to a function,
including method calls, or track ownership through function signatures, which Slang does not
have.

**Guaranteeing a run-time error for an escaping `this`.** Swift ends the program when a
deinitializer leaves a reference to the object behind, and this proposal recommends the same.
Making it a guarantee would oblige every implementation, on every target, to perform the check
and to end the program in a specified way, and programs do not need that: a correct program
never violates the rule. The proposal therefore states the requirement on the program and
leaves the response to the implementation.

**Resurrection.** C# and Python let an object survive its finalizer if a reference to it was
stored. The object has then been deinitialized, so its resources are gone, and it is still
reachable; the finalizer either runs a second time later or never again, and both surprise.

**Releasing after the last use everywhere.** This is what Swift does and what Slang did before
this proposal. It makes guard objects unusable without an explicit "keep alive" call, and makes
the order of deinitializers depend on optimization. The proposal ties lifetimes to scopes where a
program can tell the difference and keeps the early release where it cannot ([L12]), so code that
does not use deinitializers pays nothing for them.

**Releasing a temporary after its last use.** A temporary could be released as soon as the
expression is done with it. `useHandle(makeFile().handle)` would then close the file before
`useHandle` runs, because reading `handle` is the last use of the object. A class that wraps a
native handle invites exactly this code, so the proposal follows C++ and keeps a temporary
until the end of the full expression.

**Keeping the temporaries of conditional operands and of `expand` patterns until the end of the
full expression.** C++ does this for `?:`, `&&` and `||`. Which of these temporaries exist at
the end of the full expression, and for `expand` how many, is known only when the program runs,
so every such expression would have to record what it evaluated, also in code that turns out
to hold no class reference. Releasing them when the operand or the element has been computed
needs no record. What a program loses is small: a temporary that is created inside such an
operand and is still needed after it can be given a name in a variable.

**Weaker rules for generic code.** A variable whose type is an interface or a generic type
parameter could be allowed to release its object any time after its last use, or a generic could
be required to declare that it accepts class types. Either way, a guard would behave differently
depending on whether the code around it is generic. The proposal has one rule for every local
variable.

**Specifying the order in which fields and nested objects are destroyed.** C++ destroys the
members of an object in the reverse order of their declarations, each one completely before the
next; Swift and Rust release fields first to last. An order that is specified across nested
objects has to be depth first, which means recursion, and then a long linked list overflows the
stack unless its author writes a loop in the destructor. This proposal promises what programs
most often rely on, that the deinitializer runs while the fields are intact, and leaves the rest
open, so that a structure of any depth can be destroyed with a bounded amount of stack, as
CPython does.

**Releasing fields before the deinitializer runs.** The deinitializer could then not use the
objects that the fields refer to, which is the common case: closing a handle through a field.

**Deinitializers for structs.** A struct is a value: it is copied on assignment and on every
call. A deinitializer would have to run for every copy, or the language would need rules for
moving values and for types that cannot be copied. A struct that has to own a resource can hold
an object of a class that does.

**Deinitializers in extensions.** An extension in another module could then change what
destroying any object of the class does. The steps of destroy belong to the class declaration.

**Releasing global variables when the program ends.** The order across modules would have to be
defined, and a deinitializer could then run after the global variables it uses were released.
The operating system reclaims memory and handles when a process ends; a program that needs more
can assign the variable.

**A deinitializer that throws.** There is no caller to receive the error: a release can happen
at the end of any scope and inside any assignment.
