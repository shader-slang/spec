SP #047: `IEnumerable` and the `for`-`in` loop
=================

This proposal adds a loop that visits the elements of a sequence one after the other,
`for (x in sequence)`, and the interface that makes a type a sequence: `IEnumerable<T>`. A
sequence hands out its elements through a *cursor*, a value that records how far a traversal
has come; the sequence reads the element at a cursor and moves the cursor on. Arrays conform,
and so do the containers of the `collections` module (SP #045). The loop is part of Slang 202c.

Status
------

Status: Design Review

Implementation: [PR 15256](https://github.com/shader-slang/slang/pull/15256)

Author: Yong He

Reviewer: TBD

Background
----------

A Slang program visits the elements of an array by counting:

```slang
for (int i = 0; i < values.getCount(); i++)
    total += values[i];
```

Counting needs a number for every element. An array has one, and so has a list. Other sequences
have none that is cheap: the entries of a hash table are not numbered, the nodes of a linked
list are reached from their predecessors, and the values of a range or of a generator are
computed when they are asked for. A table can number its entries, but then it has to renumber
the entries that follow one that is removed, which makes a removal take time in proportion to
the size of the table. SP #045 gave the dictionary `keys[i]` and `values[i]` for lack of
anything else, and paid that price.

What such a sequence can do cheaply is hand out its elements in order. The language needs a way
for a type to say that it can, and a loop that uses it.

The way has to be cheap for an array as well. Arrays are values in Slang, and on a GPU an array
often lives in a buffer: a loop over it has to read each element where the array is stored, as
the counting loop above does.

Related Work
------------

**Swift** has `Sequence` with `makeIterator()`, and `IteratorProtocol` with a mutating `next()`
that returns an optional element. `for x in sequence` calls the two. The element type is an
associated type of both protocols. `Collection` adds positions: an associated type `Index`,
`startIndex`, `index(after:)` and a subscript that takes an index. An index means something only
together with its collection, and a mutation of the collection can invalidate it.

**Rust** has `IntoIterator` with `into_iter()`, and `Iterator` with `next()` that returns an
`Option`. `for x in sequence` calls the two, and the loop takes the sequence by value, by
reference or by mutable reference, depending on what the program writes. An iterator over a
container borrows the container, so the compiler rejects a loop whose body modifies it.

**C#** has `IEnumerable<T>` with `GetEnumerator()`, and `IEnumerator<T>` with `MoveNext()` and
`Current`. `foreach (var x in sequence)` calls them. The loop also accepts a type that has the
methods without implementing the interface. A collection that is modified during a loop over it
throws an exception at the next step.

**C++** has the range-based `for (auto x : range)`, which calls `begin()` and `end()` and
advances an iterator from the one to the other. A modification of a container during the loop
can invalidate the iterators, and the behavior is then undefined. The Flux library builds its
sequences on cursors instead: the sequence, and not the cursor, reads an element and advances.

**Python** has `__iter__` and `__next__`, which raises `StopIteration` at the end, and
`for x in sequence`.

This proposal takes the syntax with `in` and the optional result from Swift. It differs from the
iterators of Swift, Rust and C# in who reads the elements: the sequence does, at a cursor, as
with the indices of a Swift `Collection` (see *Alternatives Considered*).

Proposed Approach
-----------------

A loop over an array:

```slang
int values[4] = { 1, 2, 3, 4 };
int total = 0;
for (value in values)
    total += value;
```

A function that accepts every sequence of `int`:

```slang
int sum<S : IEnumerable<int>>(S sequence)
{
    int total = 0;
    for (value in sequence)
        total += value;
    return total;
}
```

A type of a program that is a sequence:

```slang
// The integers from `first` up to, but not including, `end`.
struct IntRange : IEnumerable<int>
{
    int first;
    int end;

    // A cursor is the next integer that the range hands out.
    typealias Cursor = int;

    Cursor makeCursor() { return first; }

    Optional<int> readAndMoveNext(inout Cursor cursor)
    {
        if (cursor >= end)
            return none;
        cursor++;
        return cursor - 1;
    }
}

let six = sum(IntRange(0, 4));
```

What a programmer needs to know:

- **`for (x in sequence)` runs its body once for each element**, in the order of the sequence.
  `x` is the element. It is a new variable in each iteration, and the body cannot assign to it.
  The loop takes the name alone: `for (let x in sequence)` and `for (var x in sequence)` are
  errors.
- **`break` and `continue` work as in every loop.**
- **The loop is part of Slang 202c.** A module in an earlier language version cannot use it.
- **A type is a sequence by conforming to `IEnumerable<T>`.** It declares a type `Cursor`, a
  method `makeCursor()` that returns a cursor at the first element, and a method
  `readAndMoveNext` that returns the element at a cursor and moves the cursor to the next
  element, or returns `none` when no element is left. The loop accepts no other type: a type
  that has the two methods and does not conform is not a sequence.
- **Arrays are sequences**, and so are `ArrayList` and `Dictionary` of SP #045.
- **A loop reads its sequence until the loop ends, and nothing may write to the sequence
  meanwhile.** The body must not assign to the sequence or to one of its elements, and it must
  not add an element or remove one. The behavior of a program that does is undefined.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### The interface

```slang
interface IEnumerable<T>
{
    associatedtype Cursor;
    Cursor makeCursor();
    Optional<T> readAndMoveNext(inout Cursor cursor);
}
```

**[I1]** The interface is a declaration of the core module, in every language version. `T` is
the *element type*. A *sequence* is a value of a type that conforms to `IEnumerable<T>`.

**[I2] Cursors.** A *cursor* of a sequence is a value of the associated type `Cursor`. It
records a position in a traversal of the sequence: it is *at* an element, or it is *past the
last element*. A cursor does not hold the elements, and a program reads an element through the
sequence.

**[I3] `makeCursor`.** `makeCursor()` returns a cursor at the first element of the sequence, or
past the last element when the sequence has none. Every call returns such a cursor, and the
cursors of a sequence are independent of each other.

**[I4] `readAndMoveNext`.** When `cursor` is at an element, `readAndMoveNext(cursor)` returns
that element and moves `cursor` to the element after it, or past the last element when there is
none. When `cursor` is past the last element, the method returns `none` and leaves `cursor`
there.

**[I5] Validity.** A cursor is *valid for* a value of the sequence type, and not for a variable
that holds one. Neither method of the interface is `[mutating]`, so the value of the sequence
is all that they depend on.

- `makeCursor()` returns a cursor that is valid for the value that the method is called on.
- `readAndMoveNext` leaves its cursor valid for the value that the method is called on.
- A copy of a sequence is the same value as the sequence, until one of the two is written to.
  A cursor that is valid for the one is valid for the other.

The interface makes a cursor valid for nothing else. In particular, it does not make a cursor
valid for every sequence whose elements are equal to those of that value. A type can arrange
equal elements in more than one way, as a hash table does, and its cursors can depend on the
arrangement. A copy has the arrangement of its original. A sequence that a program builds
separately need not have it, and neither need a variable after a write to it: an assignment to
the variable or to one of its elements and an operation that adds or removes an element are
writes, and it makes no difference whether a write leaves the elements as they were or a later
write restores them.

```slang
void example<S : IEnumerable<int>>(S a, S b)
{
    var cursor = a.makeCursor();
    let copy = a;
    let first = copy.readAndMoveNext(cursor);   // `copy` has the value of `a`
    let second = b.readAndMoveNext(cursor);     // in error, also when `b` has the elements of `a`
}
```

`readAndMoveNext` has the precondition that `cursor` is valid for the value that the method is
called on. A program that calls the method with another cursor is in error. Whether such a call
ends the program or has undefined behavior is up to the implementation; ending the program is
preferred, and an implementation *should* end it where it detects the error.

**[I6]** A type that conforms can make its cursors valid for more values than [I5] does, for
example for every sequence with equal elements. A program that depends on that is a program for
that type.

### The loop

```
for-in-statement:
    'for' '(' binding-pattern 'in' expression ')' statement

binding-pattern:
    identifier
```

**[L1] Syntax.** A statement that begins with `for (`, an identifier and `in` is a `for`-`in`
loop, unless the token after `in` is `=`, `;` or `,`. The expression is the *sequence
expression*, and the statement is the *body*. `in` keeps its other uses: it is not a reserved
word, and `for (int in = 0; in < n; in++)`, `for (int in; ...)` and `for (int in, step = 1;
...)` are ordinary `for` loops that declare a variable named `in`.

What stands in front of `in` is a *binding pattern*: syntax that names the immutable variables
that a value is bound to. The binding pattern of this proposal is one identifier, the *loop
variable*, which is bound to the whole value. The loop is stated in terms of a binding pattern
so that a form that a later proposal adds to binding patterns becomes a form of the loop. The
form `[a, b, c]` of SP #011, which takes a tuple, an array or a struct apart, would give the
loop `for ([key, value] in table)`.

**[L2] Language version.** The `for`-`in` loop is part of Slang 202c. A module whose language
version (SP #012) is earlier and that contains a `for`-`in` loop is ill-formed, and the compiler
reports an error for the loop.

**[L3] `let` and `var`.** A statement that begins with `for (`, then `let` or `var`, an
identifier and `in` is ill-formed, unless the token after `in` is `=`, `;` or `,` as in [L1].
The compiler reports an error that says that the loop takes the name of its variable alone.
The loop variable is immutable without a keyword ([L6]), so `let` would add nothing. `var`
would declare a variable that the body can assign to, and because the loop variable holds a
copy of the element, such an assignment would read as a way to change the element.

**[L4] The sequence.** The type of the sequence expression conforms to `IEnumerable<T>` for
exactly one type `T`, which is the element type of the loop. The `makeCursor` and
`readAndMoveNext` of the loop are the methods of that conformance. The loop evaluates the
sequence expression once, before the first iteration, and calls `makeCursor()` on the sequence
once. It keeps the cursor in a variable that the program cannot name, and that variable goes
out of scope when the loop ends.

A loop is ill-formed, and the compiler reports an error, when the type of its sequence
expression

- conforms to `IEnumerable<T>` for no type `T` ([L10]), or
- conforms to `IEnumerable<T>` for more than one type `T`, as a type does that conforms to
  `IEnumerable<int>` and to `IEnumerable<float>`, whether it is a struct or a generic parameter
  with the two constraints.

A type that conforms for more than one `T` is a sequence of each of them all the same: a
generic function with the constraint `S : IEnumerable<int>` visits a value of that type as a
sequence of `int`.

**[L5] Iterations.** The loop then repeats the following. It calls `readAndMoveNext` on the
sequence with the cursor. When the result is `none`, the loop ends, and the statement after the
loop is executed. When the result holds a value, the loop initializes the loop variable with
that value and executes the body.

**[L6] The loop variable.** The loop variable has the type `T`. It is a new variable in each
iteration, it is immutable like a variable that `let` declares, and its scope is the body. It
hides a declaration of the same name around the loop. It holds a copy of the element: nothing
that the body does with it changes the sequence.

**[L7] Leaving the loop.** `break` in the body ends the loop, and `continue` ends the current
iteration and goes on with the next call of `readAndMoveNext`. A `for`-`in` loop can have a
label, which `break` and `continue` in a loop inside the body can name, and it accepts the
attributes that a `for` loop accepts.

**[L8] Equivalence.** A `for`-`in` loop

```slang
for (x in sequence)
    body
```

behaves as the following loop does, where `cursor` stands for a name that the program cannot
use and the two calls are calls of the methods of the conformance ([L4]), except that the
sequence expression is evaluated once:

```slang
for (var cursor = sequence.makeCursor();;)
{
    if (let x = sequence.readAndMoveNext(cursor))
        body
    else
        break;
}
```

**[L9] Access to the sequence.** When the sequence expression denotes an abstract storage
location, such as a variable, a field or an element of a buffer, the loop performs a read
access to that location. The access begins when the loop evaluates the sequence expression
([L4]) and ends when the loop ends.

An access that writes to that location, to a location that it contains or to one that contains
it conflicts with the read access of the loop when the two overlap in time. An assignment to
the sequence or to one of its elements, an operation that adds an element or removes one, and
passing the sequence or one of its elements as the argument of an `out` or `inout` parameter
are such accesses, whether the body performs them or a function that the body calls. The
behavior of a program in which an access conflicts with the read access of a loop is undefined.

The body can read the sequence, and it can write to a copy of it. Whether the loop reads the
elements from the storage location or from a copy of the sequence that it makes before the
first iteration cannot be observed, and an implementation is free to do either.

**[L10] No sequence without the conformance.** The loop goes by the conformance and not by the
names of the methods. A loop over a sequence expression whose type has methods named
`makeCursor` and `readAndMoveNext` and does not conform to `IEnumerable<T>` is ill-formed
([L4]).

### Arrays

**[A1]** An array type `T[N]` conforms to `IEnumerable<T>`. A traversal visits the elements in
the order of their indices, `N` of them.

**[A2]** An array states nothing about its cursors beyond [I5], and [L9] applies to a loop over
an array:

```slang
int values[3] = { 1, 2, 3 };
for (value in values)
    values[2] = 30;     // undefined behavior: a write to `values` during the loop
```

**[A3]** The cursor type of an array is unspecified. A program refers to it as the associated
type `Cursor`.

### Targets

**[T1]** The loop and the interface are available on every target, and so is the conformance of
arrays. A conformance of another type is available where that type is.

### What this proposal leaves out

Each item below is left out to keep this proposal small. Later proposals can add them.

- A loop variable that can be assigned, and a loop variable that refers to the element in the
  sequence, so that the body can modify the element in place.
- A binding pattern that takes a tuple, an array or a struct apart, as `let [a, b, c] = tuple;`
  of SP #011 does. The loop would get it as `for ([key, value] in table)` ([L1]).
- A type for a range of integers, and a syntax for one, such as `0..<n`.
- Conformances of vectors, matrices, strings and buffer types.
- Operations on sequences, such as `map`, `filter`, counting the elements or collecting them
  into a container.
- An interface for a sequence that can be visited backwards or from an index.
- A check, at compile time or at run time, that a sequence is not written to during a loop.
- A cursor type that cannot be copied. The loop makes one cursor and passes it to
  `readAndMoveNext`, and it never copies the cursor, so the loop does not stand in the way of
  such a type.
- A way to declare that a type parameter of an interface is determined by the type that
  conforms, as an associated type is. With it, `IEnumerable<T>` could say that a type conforms
  for one element type only.
- The derivative of a `for`-`in` loop under automatic differentiation.

Alternatives Considered
-----------------------

**An iterator that hands out the elements by itself.** This is the design of Swift, Rust and
C#, and of the first draft of this proposal: `IEnumerable<T>` had one method, `makeIterator()`,
and the iterator conformed to `IIterator<T>`, whose one method `next()` returned the next
element or `none`. The loop kept the iterator and never went back to the sequence.

An iterator that works without its sequence has to reach the elements on its own, so it either
refers to the sequence or holds it. Rust and C++ iterators refer to it, and Swift's iterator of
an array holds the array, which is cheap there because an array is a reference to storage that
is copied on write. Neither is open to Slang. A struct cannot refer to a variable or to a field
of a buffer, and pointers do not exist on every target. So the iterator of an array `T[N]` has
to contain a `T[N]`, and `makeIterator()` copies the array into it. A loop over an array of 256
elements in a constant buffer then copies 256 elements before its first iteration, also when it
leaves after the first one, where the counting loop reads only the elements that it visits. A
compiler can remove such a copy in some cases and not in others, for example when the body
writes to the array, and a programmer cannot tell from the source which case a loop is. For a
language whose arrays are values and whose programs run on GPUs, the loop over an array would
be one to avoid, and generic code over `IEnumerable<T>` would be slower for an array than the
same code over `IArray<T>`.

The copy came with a property that this proposal gives up: a loop over an iterator that holds
its sequence visits the elements that the sequence had when the loop began, so the body could
modify the sequence, and the first draft promised that. The promise is what requires the copy.
With a cursor the sequence keeps its elements and the loop keeps a position, and the price is
the rule that nothing writes to the sequence meanwhile ([I5], [L9]). Swift has the same rule
for the indices of a collection, C++ for the iterators of its containers, and Rust enforces it
at compile time.

A cursor is also less than an iterator in one respect: it cannot be passed on without its
sequence. A function that goes on with a traversal takes the sequence and the cursor.

**The operations in an interface of the cursor**, as in `associatedtype Cursor : ICursor<T>`
with a `next()` of the cursor. A cursor that produces the elements without its sequence is the
iterator of the previous alternative, and it has to hold the sequence. A cursor interface whose
methods take the sequence as a parameter would have to name the sequence type, and the sequence
interface names the cursor type: two interfaces that refer to each other, for what two methods
of the sequence say.

**Internal iteration.** The sequence could take the body of the loop as a function instead of
handing out its elements:

```slang
interface IEnumerable<T>
{
    void forEach<F : IFunc<void, T>>(F body);
}
```

The sequence then runs the loop, which is simple to implement for a tree or a table, and needs
no cursor. But the body is a function, and not a part of the function that contains the loop.
`break`, `continue` and a `return` from the enclosing function need a convention, such as a
result that tells `forEach` to stop. The body reaches the variables of the enclosing function
only by capturing them, and a lambda cannot assign to a variable that it captures (SP #025),
so a loop that sums its elements could not be written this way. A traversal cannot stop and go
on later, so two sequences cannot be visited in step. With a cursor the loop is ordinary
control flow in the function that contains it, and `forEach` can be written on top of the
cursor interface where it is wanted, which does not hold the other way around.

**A cursor with separate operations**, such as `isAtEnd(cursor)`, `read(cursor)` and
`moveNext(cursor)`, or the `MoveNext()` and `Current` of C#. Reading then has a precondition,
that the cursor is at an element, and every use has to keep the calls in step. One method that
returns an optional element has no such state, and `if (let ...)` reads the element and tests
for the end in one step. It is also one call per element where the interface is dispatched at
run time.

**A pair of positions**, `begin()` and `end()`, as in C++. It is a cursor with a second position
to compare it with. A sequence that computes its elements, or that does not know where it ends
before it gets there, would have to make up an end position; `readAndMoveNext` says that the
traversal is over by returning `none`.

**The element type as an associated type.** Swift declares `associatedtype Element` and generic
code names the element type through the sequence: `S.Element`, and `where S.Element == int` for
a function that sums integers. This proposal makes the element type a parameter of the
interface instead, as the core module already does for `IArray<T>`: `S : IEnumerable<int>`
states the same requirement in one place, and the type of `readAndMoveNext` is `Optional<int>`
without a step through an equality constraint on an associated type. The price is that a type
can conform to `IEnumerable<int>` and to `IEnumerable<float>` at once, for example with one
`readAndMoveNext` whose result converts to the result type of both requirements. Generic code
that asks for one of the two is unaffected, and a loop over a sequence whose type conforms for
more than one element type is an error ([L4]).

**A keyword `foreach`.** C# has one. It would be a new reserved word, and programs that use the
name would break. `for` with `in` needs no reserved word ([L1]).

**`for (x : sequence)`.** C++ and Java write the loop this way. In Slang a colon after a name
introduces a type or a semantic, and a parser that reads `for (x :` could not tell a loop over a
sequence from a declaration without looking far ahead.

**A type annotation on the loop variable**, as in `for (int x in values)`. The type is that of
the element, and a loop that states it could only repeat it or ask for a conversion. The form
can be added later without changing the meaning of the loops of this proposal.

**`for (var x in sequence)` with a loop variable that the body can assign to.** The variable
would still be a copy of the element, and `x = 0` in the body would change nothing in the
sequence, which is not what the loop appears to say. The form is an error ([L3]). A loop whose
body modifies the elements of its sequence is a different feature, and this proposal reserves
no spelling for it. A later proposal would mark the loop variable the way a parameter is
marked, as in `for (inout x in sequence)`, rather than with `var`, and would add the operations
that a sequence needs for it, for example a subscript that takes a cursor and has a `ref`
accessor. Not every sequence can provide one, which is a question for that proposal.

**`for (let x in sequence)`.** An earlier draft accepted `let` in front of the loop variable,
with no effect. The form looks like `if (let x = e)` and means something else: the `if` binds
`x` only when `e` holds a value, and the loop binds its variable in every iteration. The loop
takes a binding pattern alone ([L1]), and the form is an error ([L3]).

**An interface with a count and a subscript.** This is what `IArray<T>` is, and generic code
for arrays keeps using it. It does not describe a sequence without cheap numbering, which is
the reason for this proposal.

**Detecting a write during a loop**, as C#, Java and Python do. A container would keep a count
of its modifications, a cursor would keep a copy of it, and every step would compare the two
and report a difference. That is a field in every container and every cursor, a test in every
step, and a way to report the failure that a GPU target does not have. This proposal makes the
write an error of the program without requiring that it is detected ([I5], [L9]); an
implementation is free to detect it, in a debug build for example.

**A cursor that is valid for every sequence with equal elements.** A sequence is a value, and
a rule in terms of values alone would let a cursor go on after a write that restores the
elements, or with another sequence whose elements are equal. A cursor would then have to be a
count of the elements that it has passed. That is what the cursor of an array is, but a hash
table that leaves gaps where entries were removed would have to search for the entry with that
count, or record enough to notice that its gaps have moved. [I5] therefore promises a cursor
for a value and its copies only, and [I6] lets a type promise more. Swift likewise ties an
index to the collection that it comes from, and lets a mutation of the collection invalidate
it.

**The loop in every language version.** The loop is new syntax, and a module states the language
that it is written in with its language version (SP #012). Slang 202c is the version that the
loop becomes part of ([L2]); the interface is a declaration of the core module and needs no
such rule ([I1]).

**Accepting a type that has the methods without the conformance.** C# does, and an earlier
draft of this proposal left the question open. A loop that goes by the names of two methods
makes a sequence of every type that happens to have them, and what the loop means then depends
on how two calls resolve and not on a declaration that says that the type is a sequence. Slang
states what a type can do with conformances, and the loop requires one ([L10]). A type that
lacks the conformance can get it from an extension.
