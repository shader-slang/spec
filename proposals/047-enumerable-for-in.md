SP #047: `IEnumerable` and the `for`-`in` loop
=================

This proposal adds a loop that visits the elements of a sequence one after the other,
`for (x in sequence)`, and the two interfaces that make a type a sequence: `IEnumerable<T>`,
which gives out an iterator, and `IIterator<T>`, whose only method returns the next element or
`none`. Arrays conform, and so do the containers of the `collections` module (SP #045).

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

Related Work
------------

**Swift** has `Sequence` with `makeIterator()`, and `IteratorProtocol` with a mutating `next()`
that returns an optional element. `for x in sequence` calls the two. The element type is an
associated type of both protocols.

**Rust** has `IntoIterator` with `into_iter()`, and `Iterator` with `next()` that returns an
`Option`. `for x in sequence` calls the two, and the loop takes the sequence by value, by
reference or by mutable reference, depending on what the program writes.

**C#** has `IEnumerable<T>` with `GetEnumerator()`, and `IEnumerator<T>` with `MoveNext()` and
`Current`. `foreach (var x in sequence)` calls them. The loop also accepts a type that has the
methods without implementing the interface. A collection that is modified during a loop over it
throws an exception at the next step.

**C++** has the range-based `for (auto x : range)`, which calls `begin()` and `end()` and
advances an iterator from the one to the other. A modification of a container during the loop
can invalidate the iterators, and the behavior is then undefined.

**Python** has `__iter__` and `__next__`, which raises `StopIteration` at the end, and
`for x in sequence`.

This proposal follows Swift: an iterator has one method that returns an optional element, and
the loop is written with `in`. It differs in where the element type is declared (see
*Alternatives Considered*).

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

    struct Iterator : IIterator<int>
    {
        int current;
        int end;

        [mutating]
        Optional<int> next()
        {
            if (current >= end)
                return none;
            current++;
            return current - 1;
        }
    }

    Iterator makeIterator() { return Iterator(first, end); }
}

let six = sum(IntRange(0, 4));
```

What a programmer needs to know:

- **`for (x in sequence)` runs its body once for each element**, in the order of the sequence.
  `x` is the element. It is a new variable in each iteration, and the body cannot assign to it.
- **`break` and `continue` work as in every loop.**
- **A type is a sequence by conforming to `IEnumerable<T>`.** It declares a type `Iterator`
  and a method `makeIterator()`. The iterator has one method, `next()`, which returns the next
  element, or `none` when there is none left.
- **Arrays are sequences**, and so are `ArrayList` and `Dictionary` of SP #045.
- **A loop over a value visits the elements that the value had when the loop began.** An array
  and a container are values, so the body of a loop can modify the array or the container that
  the loop runs over, and the loop is not affected.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### The interfaces

```slang
interface IIterator<T>
{
    [mutating] Optional<T> next();
}

interface IEnumerable<T>
{
    associatedtype Iterator : IIterator<T>;
    Iterator makeIterator();
}
```

**[I1]** The two interfaces are declarations of the core module. `T` is the *element type*.

**[I2] `next`.** An *iterator* is a value of a type that conforms to `IIterator<T>`. It produces
elements one at a time: `next()` returns the next element and advances the iterator, or returns
`none` when the iterator has produced every element.

**[I3]** Once `next()` has returned `none`, a later call *should* return `none` as well. The
loop of this proposal does not make such a call ([L3]). *Should* has the meaning that
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) gives it.

**[I4] `makeIterator`.** A *sequence* is a value of a type that conforms to `IEnumerable<T>`.
`makeIterator()` returns an iterator that produces the elements of the sequence, beginning with
the first. The type of that iterator is the associated type `Iterator`.

**[I5]** The interfaces do not say what an iterator produces when its sequence is modified
after the call of `makeIterator()`, or whether a second call of `makeIterator()` on the same
sequence produces the same elements again. Each conformance says so for its type; [A2] does for
arrays.

### The loop

```
for-in-statement:
    'for' '(' identifier 'in' expression ')' statement
```

**[L1] Syntax.** A statement that begins with `for (`, an identifier and `in` is a `for`-`in`
loop, unless the token after `in` is `=`, `;` or `,`. The identifier is the *loop variable*, the
expression is the *sequence expression*, and the statement is the *body*. `in` keeps its other
uses: it is not a reserved word, and `for (int in = 0; in < n; in++)`, `for (int in; ...)` and
`for (int in, step = 1; ...)` are ordinary `for` loops that declare a variable named `in`.

**[L2] The sequence.** The type of the sequence expression conforms to `IEnumerable<T>` for some
type `T`. The loop evaluates the sequence expression once and calls `makeIterator()` on the
result once, before the first iteration. It keeps the iterator in a variable that the program
cannot name, and that variable goes out of scope when the loop ends.

**[L3] Iterations.** The loop then repeats the following. It calls `next()` on the iterator.
When the result is `none`, the loop ends, and the statement after the loop is executed. When
the result holds a value, the loop initializes the loop variable with that value and executes
the body.

**[L4] The loop variable.** The loop variable has the type `T`. It is a new variable in each
iteration, it is immutable like a variable that `let` declares, and its scope is the body. It
hides a declaration of the same name around the loop. It holds a copy of the element: nothing
that the body does with it changes the sequence.

**[L5] Leaving the loop.** `break` in the body ends the loop, and `continue` ends the current
iteration and goes on with the next call of `next()`. A `for`-`in` loop can have a label, which
`break` and `continue` in a loop inside the body can name, and it accepts the attributes that a
`for` loop accepts.

**[L6] Equivalence.** A `for`-`in` loop

```slang
for (x in sequence)
    body
```

behaves as the following loop does, where `iterator` stands for a name that the program cannot
use:

```slang
for (var iterator = sequence.makeIterator();;)
{
    if (let x = iterator.next())
        body
    else
        break;
}
```

**[L7]** Whether a `for`-`in` loop accepts a sequence expression whose type does not conform to
`IEnumerable<T>` but has a method `makeIterator` is unspecified. A program must not rely on
either answer.

### Arrays

**[A1]** An array type `T[N]` conforms to `IEnumerable<T>`. Its iterator produces the elements
in the order of their indices, `N` of them.

**[A2]** An array is a value, and so is its iterator: the iterator produces the elements that
the array had when `makeIterator()` was called. An assignment to the array or to one of its
elements afterwards, in the body of a loop or elsewhere, does not change what the iterator
produces. Every call of `makeIterator()` returns an iterator that begins with the first
element.

```slang
int values[3] = { 1, 2, 3 };
for (value in values)
    values[2] = 30;     // the loop still visits 1, 2 and 3
```

**[A3]** The name of the iterator type of an array is unspecified. A program refers to it as
the associated type `Iterator`.

### Targets

**[T1]** The loop and the two interfaces are available on every target, and so is the
conformance of arrays. A conformance of another type is available where that type is.

### What this proposal leaves out

Each item below is left out to keep this proposal small. Later proposals can add them.

- A loop variable that can be assigned, and a loop variable that refers to the element in the
  sequence, so that the body can modify the element in place.
- A loop variable that takes a tuple or a struct apart, as in `for ((key, value) in table)`.
- A type for a range of integers, and a syntax for one, such as `0..<n`.
- Conformances of vectors, matrices, strings and buffer types.
- Operations on sequences, such as `map`, `filter`, counting the elements or collecting them
  into a container.
- An interface for a sequence that can be visited backwards or from an index.
- The derivative of a `for`-`in` loop under automatic differentiation.

Alternatives Considered
-----------------------

**The element type as an associated type.** Swift declares `associatedtype Element` in both
protocols and ties the two together with a constraint. Generic code then names the element type
through the sequence: `S.Element`, and `where S.Element == int` for a function that sums
integers. This proposal makes the element type a parameter of the interfaces instead, as the
core module already does for `IArray<T>`: `S : IEnumerable<int>` states the same requirement in
one place, and the type of `next()` is `Optional<int>` without a step through an equality
constraint between associated types. The price is that a type could in principle conform to
`IEnumerable<int>` and to `IEnumerable<float>`; one type `Iterator` cannot serve both, so in
practice a type has one element type.

**A keyword `foreach`.** C# has one. It would be a new reserved word, and programs that use the
name would break. `for` with `in` needs no reserved word ([L1]).

**`for (x : sequence)`.** C++ and Java write the loop this way. In Slang a colon after a name
introduces a type or a semantic, and a parser that reads `for (x :` could not tell a loop over a
sequence from a declaration without looking far ahead.

**A type annotation on the loop variable**, as in `for (int x in values)`. The type is that of
the element, and a loop that states it could only repeat it or ask for a conversion. The form
can be added later without changing the meaning of the loops of this proposal.

**An iterator with two operations**, `moveNext()` and `current`, as in C#. An iterator then has
a state in which `current` has no meaning, before the first step and after the last one, and
every use has to keep the two calls in step. One method that returns an optional element has no
such state, and `if (let ...)` reads the element and tests for the end in one step.

**A pair of positions**, `begin()` and `end()`, as in C++. It suits a sequence that is stored
in memory, and makes a sequence that computes its elements imitate one. It also lets a program
keep a position in a container that has changed since, which the language would have to rule
out or leave undefined.

**An interface with a count and a subscript.** This is what `IArray<T>` is, and generic code
for arrays keeps using it. It does not describe a sequence without cheap numbering, which is
the reason for this proposal.

**An iterator that reads the sequence while the loop runs**, so that a loop sees modifications
that its body makes. A loop over a container that is modified during the loop is then an error
that has to be detected (C#, Java, Python) or left undefined (C++). Arrays and the containers of
SP #045 are values, and a copy of a container takes constant time, so the iterator of each can
hold a copy and every loop is well defined ([A2]).

**Requiring the conformance in the loop.** [L7] leaves open whether a type that has the methods
without the conformance is accepted. Requiring the conformance would let the compiler report a
missing one in terms of the loop; accepting the methods is what C# does, and it lets a type
that cannot conform, for lack of a single element type for example, still be used in a loop.
The proposal promises neither until there is experience with the loop.
