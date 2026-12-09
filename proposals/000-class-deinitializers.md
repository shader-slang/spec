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

Objects are reference counted. Since
[slang#14831](https://github.com/shader-slang/slang/pull/14831) the compiler counts the
references explicitly in the code that it generates, and an object whose count drops to zero is
freed. All of this is implementation: the class chapter of the specification is still to be
written, and the only statement that the language makes on the subject is a note that "Slang does
not provide any equivalent to C++ destructors which run automatically when an instance goes out
of scope."

Two things are missing.

**A class cannot own a resource.** Nothing in the language runs when an object goes away, so a
class cannot wrap a file, a socket, a native allocation or a graphics API handle and guarantee
that it is given back. A `defer` statement cleans up at the end of a scope, but an object can be
stored in a field, returned, and shared, and then no single scope knows when it is no longer
needed. The cleanup has to follow the object, not a scope.

**The time at which an object stops existing is not defined.** The current implementation
releases a reference after its last use, as early as it can. A program cannot observe that as
long as destroying an object only frees memory. Once destroying an object runs code of the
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

This proposal follows Swift for the declaration and for the run-time check of an escaping
reference, and C++ for the order of destruction and for lifetimes that follow scopes.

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
  then: its deinitializer runs, then the references in its fields are released, the last field
  first, then its memory is freed.
- **The deinitializer sees a complete object.** All fields still hold their values while it runs.
- **`this` must not outlive the deinitializer.** The deinitializer may use `this` like any method
  does, but when it returns, nothing may still refer to the object. Storing `this` in a global
  variable or in another object is an error that is detected when the program runs, and ends it.
- **Local variables hold their objects until the end of their scope.** The variables of a scope
  are released in the reverse order of their declarations, at the point where a `defer` statement
  would run. Assigning a variable releases what it held before.
- **Temporaries are released as soon as the expression that uses them is done.**
- **Cycles are not collected**, and global variables are not released when the program ends.

Detailed Explanation
--------------------

The rules below are numbered. Each one is checked by a test of the implementation; the table in
[Test coverage](#test-coverage) names the test for each rule.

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

**[D8]** A class that declares no deinitializer is destroyed in the same way, without the steps
that concern the deinitializer.

### Destroy

**[X1] Trigger.** An object is destroyed when its last reference is released, and only then. The
language has no operation that destroys an object explicitly. Destroy is synchronous: the
operation that released the reference, such as an assignment or the end of a scope, does not
complete before the object is destroyed. The one exception is a release deep inside the destroy
of other objects, which rule [X9] describes.

**[X2] Steps.** Destroying an object performs these steps in order:

1. The deinitializer of the class runs, with `this` referring to the object.
2. The escape check of rule [X7] is performed.
3. The references that the fields of the object hold are released, in the reverse order of the
   field declarations.
4. The object is freed.

For a class without a deinitializer, steps 1 and 2 do nothing.

**[X3] The deinitializer sees a complete object.** Because the fields are released after the
deinitializer has run, every field still holds its value during step 1, and every object that a
field refers to is still alive.

**[X4] Order within a field.** A field whose type is a struct, a tuple, an array or an `Optional`
releases the references inside it from its last field or element to its first, and so on
recursively. A value of such a type that is held by a variable is released in the same order
(rule [L11]).

**[X5] At most once.** The deinitializer of an object runs at most once. This holds even when
code that the deinitializer runs copies `this` and releases the copy again, which rule [X6]
permits.

**[X6] Using `this` in a deinitializer.** A deinitializer may use `this` in every way a method
may: it can call methods of the object, pass `this` to functions, and copy it into variables.
It may even store `this` in a global variable, provided that the reference is gone again by the
time the deinitializer returns.

**[X7] No reference may escape.** When the deinitializer returns, no holder may hold a reference
to the object. If one does, for example because the deinitializer stored `this` in a global
variable or in a field of another object, that is a fatal run-time error:

- Destroy stops there. The fields of the object are not released and the object is not freed,
  since something still refers to it.
- The program ends. No further code of the program runs, and the program reports failure to its
  environment (the process exits with a nonzero code).
- An error message that names the class is written to the standard error stream. Output that the
  program had written before is not lost.

There is no "resurrection": an object whose destroy has begun cannot become an ordinary live
object again. The error cannot be detected at compile time in general, because any function that
the deinitializer passes `this` to may store it.

**[X8] Nested destroy.** A release that happens while an object is being destroyed, whether in
its deinitializer or in step 3, follows rule [X1] like any other release: if it releases the last
reference to another object, that object is destroyed before the release completes. As a
consequence:

- An object's deinitializer runs before the deinitializers of the objects that only it refers to.
- Releasing a field destroys the object that the field referred to, together with everything that
  this object referred to in turn, before the next field is released. An object graph is
  destroyed depth first.
- A deinitializer may release other objects, for example by assigning a field, and may create new
  ones. An object that it releases is destroyed before the deinitializer continues (subject to
  [X9]).

**[X9] Depth of nesting.** Destroying a long chain of objects, such as a linked list, must not
exhaust the call stack, however long the chain is. An implementation therefore bounds how deeply
destroys nest. When more destroys are in progress on a thread than an implementation-defined
bound (64 in the current implementation), the destroy of a further object is postponed instead of
nested: the object is destroyed after the destroys in progress have unwound to the outermost one,
and before the release that started the outermost one completes. Postponing never changes that an
object is destroyed after the object that held the last reference to it, and that every object
whose last reference was released is destroyed; it changes only the order relative to unrelated
objects, and only beyond the bound.

**[X10] The class of the object decides.** Destroy performs the steps of the class that the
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
function body is a scope, and inlining a function does not change when its variables are
released.

**[L3] Assignment to a variable.** `v = e` evaluates `e`, gives `v` the new value, and then
releases the references that `v` held before. The release is part of the assignment: an object
that it destroys is destroyed before the next statement runs. Assigning a variable to itself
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
other location takes over, such as the result of a call that is used as an argument or is
ignored, is released when its last use is done, and no later than the end of the evaluation of
the full expression that contains it. It is released before the next statement runs, and a
temporary in the condition of an `if` statement before the body runs. Where exactly inside the
full expression the release happens is unspecified.

**[L8] Parameters and arguments.** A function does not release its parameters. The caller keeps
each argument alive for the whole call, even if the callee overwrites the variable or field that
the argument was read from.

**[L9] Returning.** `return e` gives the caller a reference of its own. Returning the value of a
local variable therefore does not destroy the object: the caller holds it when the variable is
released. A returned reference that the caller does not store is a temporary of the caller
([L7]).

**[L10] Fields and global variables.** A field holds its reference until it is assigned or the
object that contains it is destroyed ([X2], step 3). A global variable holds its reference until
it is assigned.

**[L11] Aggregates.** A variable of a struct, tuple or array type releases the references inside
it from the last field or element to the first, recursively.

**[L12] Earlier release when nothing can tell.** A program can observe when an object is
destroyed only if destroying it runs code of the program. That is the case when the class of the
object declares a deinitializer, or when the object holds, directly or through other objects, a
reference to an object of such a class or a reference to a COM interface. When destroying the
objects that a variable holds cannot run code of the program, the implementation may release the
variable earlier than [L1] and [L3] say, at any point after its last use. The current
implementation does.

**[L13] Variables that are not yet scoped.** In the current implementation, the following hold
their references until an unspecified point between their last use and the end of the function,
not until the end of their scope:

- a local variable whose declared type is a generic type parameter or an interface type;
- what a function stores into a parameter of a struct type that it received by value.

Objects that only these refer to are destroyed before the function returns. A program should not
depend on the exact point; a later version is expected to give these the lifetime of [L1].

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
classes do. On a target that does not support them, a local variable that holds a class
reference is a use of the class even when the code never reads the variable, since the variable
holds its value until its scope ends.

### What this proposal leaves out

- Slang code cannot start threads, and this proposal makes no rule about them. The
  implementation counts references atomically, so that a host application may release a reference
  on another thread; destroy runs on the thread that releases the last reference.
- Classes cannot inherit from other classes today. A proposal that adds class inheritance has to
  say how the deinitializers and fields of a base and a derived class are ordered.
- Structs have no deinitializers; see the alternatives.

### Implementation

The parser turns `__deinit { ... }` into a member function with a name that a program cannot
write, so every rule of [D7] is the existing rule for a method, and [D6] needs no check of its
own. The front end generates a destroy function for every class, which a release that drops the
last reference calls. A pass that runs late in the compiler completes the function: it inserts
the call of the deinitializer, bracketed by two instructions that implement [X5] and [X7], and
the releases of the fields, in front of the instruction that frees the object. Before the
deinitializer runs, the count of the object is set to one, which stands for the reference that
destroy itself holds; code in the deinitializer can then retain and release `this` without the
count reaching zero a second time. After the deinitializer has returned, the count must be one
again. Any other value means that a reference is left.

For [L1] and [L3], the front end marks the value of each local variable that holds a class
reference at every exit of the scope of the variable, by the same mechanism that implements
`defer`, and in front of every assignment to the variable. The pass that inserts the releases
treats a mark as a use of the value, which postpones the release to that point, and ignores the
marks on values to which [L12] applies.

### Test coverage

The tests are part of the implementation PR. `deinit` stands for
`tests/cpu-program/class-deinit.slang`, which prints a line for every event and compares the
order of the lines; the quoted names are the sections of its output.

| Rule | Test |
| --- | --- |
| [D1] | `tests/diagnostics/class-deinit-syntax.slang` |
| [D2] [D3] [D4] [D5] [D6] | `tests/diagnostics/class-deinit.slang` |
| [D7] | `tests/diagnostics/class-deinit.slang` (early `return`, returned value, uncaught `try`); `deinit` "fields", "this in deinit", "release in deinit" (use of `this`, methods and fields) |
| [D8] | `deinit` "aggregate fields"; `tests/cpu-program/class-deinit-ir.slang` (`Plain`, `Owner`) |
| [X1] | every section of `deinit`; "live objects: 0" at the end shows that every object was destroyed |
| [X2] [X3] | `deinit` "fields"; `class-deinit-ir.slang` (the steps of the destroy function) |
| [X4] | `deinit` "aggregate fields"; `class-deinit-ir.slang` (`holdPair`, `holdList`) |
| [X5] [X6] | `deinit` "this in deinit" |
| [X7] | `tests/cpu-program/class-deinit-escape.slang` (exit code, message, earlier output kept, fields not released, no further code) |
| [X8] | `deinit` "nested owners", "release in deinit", "chain" |
| [X9] | `deinit` "chain" (200000 objects) |
| [X10] | `deinit` "other variables" (interface and generic), "COM reference" |
| [L1] | `deinit` "scope end", "defer", "nested scopes", "early return", "return operand", "throw", "do catch" |
| [L2] | `deinit` "nested scopes", "for initializer", "if let", "while and switch", "inlined callee" |
| [L3] | `deinit` "assignment", "assignment from variable", "assignment in branches", "optional" |
| [L4] | `deinit` "partial assignment" |
| [L5] | `deinit` "stored value", "parameters" |
| [L6] | `deinit` "copies" |
| [L7] | `deinit` "temporaries" |
| [L8] | `deinit` "parameters", "arguments" |
| [L9] | `deinit` "returned variable", "temporaries" |
| [L10] | `deinit` "fields", "stored value", "global" |
| [L11] | `deinit` "aggregate variables", "partial assignment" |
| [L12] | `class-deinit-ir.slang` (`holdPlain` is released early, `holdGuard` and `holdOwner` are not); `deinit` "COM field" |
| [L13] | `deinit` "other variables" |
| [N1] | `deinit` "cycle" |
| [N2] | `deinit` "global" |
| [C1] | `deinit` "COM reference", "COM field" |
| [M1] | `tests/cpu-program/class-deinit-import.slang` |
| [T1] | `tests/diagnostics/class-unsupported-target.slang` |

Alternatives Considered
-----------------------

**Other spellings.** `__deinit()` with an empty parameter list would mirror `__init()`, but a
parameter list suggests that arguments can be passed and that the function can be called, and
neither is true. Swift made the same choice. The compiler recognizes `__deinit()` and reports an
error that says to drop the parentheses. `~ClassName()` would be familiar from C++ but repeats
the name of the class, which `__init` does not do either.

**A compile-time check instead of a run-time error for an escaping `this`.** To reject every
deinitializer that could let `this` escape, the compiler would have to reject every call that
passes `this` to a function, including method calls, or track ownership through function
signatures, which Slang does not have. The run-time check costs one comparison per destroyed
object.

**Resurrection.** C# and Python let an object survive its finalizer if a reference to it was
stored. The object has then been deinitialized, so its resources are gone, and it is still
reachable; the finalizer either runs a second time later or never again, and both surprise.
Ending the program is the outcome that cannot leave it in a half-valid state.

**Leaving the escape undefined.** As in C++, the stored reference would simply dangle. That gives
a memory-safety hole in exchange for nothing but the removal of one comparison.

**Releasing after the last use everywhere.** This is what Swift does and what Slang did before
this proposal. It makes guard objects unusable without an explicit "keep alive" call, and makes
the order of deinitializers depend on optimization. The proposal ties lifetimes to scopes where a
program can tell the difference and keeps the early release where it cannot ([L12]), so code that
does not use deinitializers pays nothing for them.

**Releasing fields in declaration order.** Swift and Rust release fields first to last. Reverse
order matches the order in which the variables of a scope are released, and it is the order C++
programmers expect: a field declared later can depend on one declared earlier.

**Releasing fields before the deinitializer runs.** The deinitializer could then not use the
objects that the fields refer to, which is the common case: closing a handle through a field.

**Unbounded nesting of destroys.** Swift, C++ and Rust destroy recursively, and a long linked
list overflows the stack unless its author writes a loop in the destructor. Bounding the nesting
in the runtime, as CPython does, removes the problem for every program at the cost of [X9]: the
order is depth first only up to the bound.

**Destroying no object while another is being destroyed.** A simpler rule than [X8] and [X9]
would postpone every destroy that starts during another one. It is deterministic at any depth,
but then a deinitializer could not rely on `child = none;` destroying the child before it
continues, which is how a parent tears down its children in a particular order.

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
