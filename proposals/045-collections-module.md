SP #045: The `collections` module
=================

This proposal adds a standard module, `collections`, with two containers for code that runs on
the host: `ArrayList<T>`, a list that grows as elements are appended, and `Dictionary<K, V>`, a
table that finds a value by its key and keeps its entries in the order in which they were
added. A container is a *value*, like a struct or an array: a copy of a container has its own
elements, and a function cannot modify a container of its caller unless the caller passes it as
`inout` or `out`. Copying a container takes constant time, because the elements are copied only
when one of the copies is modified afterwards. Both containers are sequences in the sense of
SP #047: a loop `for (x in container)` visits the elements of a list, or the entries of a
dictionary, in their order.

The proposal also adds the interface `IHashable`, to which a type conforms so that its values
can be the keys of a dictionary. The builtin scalar types, enum types, vector, matrix, array,
tuple, `Optional` and pointer types, `String`, class types and the containers conform, and the
compiler writes the conformance of a struct from its fields.

Status
------

Status: Design Review

Implementation: [PR 15193](https://github.com/shader-slang/slang/pull/15193),
[PR 15194](https://github.com/shader-slang/slang/pull/15194),
[PR 15195](https://github.com/shader-slang/slang/pull/15195),
[PR 15200](https://github.com/shader-slang/slang/pull/15200)

Author: Yong He

Reviewer: Theresa Foley

Background
----------

Slang is used for more than shaders: the code that loads data, builds the inputs of a GPU
pipeline and calls into graphics APIs can be written in Slang and compiled for the host. Such
code needs a sequence whose length is known only when the program runs, and a table that maps
names or ids to values. The language has neither. An array `T[N]` has its size in its type, and
a program that needs more today builds its own storage from a class, or leaves Slang and calls
native code.

Two properties of the language shape what a container should be.

**The types of Slang are values.** A struct, an array, a vector, a tuple and an `Optional` are
all copied by an assignment, and a function modifies a variable of its caller only through an
`inout` or `out` parameter. Classes are the one exception, and they say so in their declaration.
A list that behaved like a reference would be the only aggregate for which this code modifies
`a`:

```slang
var b = a;
b.append(1);
```

**Values are copied all the time.** Passing an argument, returning a result and storing a field
all copy. A program cannot ask for a value to be moved, and cannot lend one for the duration of
a call. The compiler transfers a value without a copy where the language says so, as for an
`out` parameter, and it is free to pass an `inout` argument by copying it in and out. If every
copy of a list copied all of its elements, passing a list to a function that only reads it
would take time proportional to its length.

Related Work
------------

**Swift** has `Array` and `Dictionary` as structs with value semantics. They are implemented
with copy on write: a copy shares the storage of the original, and the first mutation of either
copies the storage if it is still shared. The standard library exposes the test that this needs
as `isKnownUniquelyReferenced`. A key type conforms to `Hashable`, which refines `Equatable`,
and the compiler writes the conformance of a struct whose stored properties all conform. The
subscript of a `Dictionary` returns an optional value, and assigning `nil` to it removes the
entry. An index of an `Array` that is out of range ends the program. The order of the entries
of a `Dictionary` is unspecified.

**C++** has `std::vector` and `std::unordered_map` as values whose copy constructor copies every
element right away. Programs avoid the cost with references and moves. A key needs `std::hash`
and `==`. `operator[]` with an index that is out of range is undefined behavior, and `at()`
throws.

**Rust** has `Vec` and `HashMap` as values that are moved by an assignment and not copied; a
copy is an explicit `clone()`, and the borrow checker lets a function read a container without
either. A key implements `Hash` and `Eq`. The floating-point types do not implement `Eq`,
because `NaN` is not equal to itself, and so cannot be keys.

**C#, Java and Python** make lists and dictionaries reference types: an assignment makes a
second reference to the same container. Keys provide `GetHashCode` and `Equals`, `hashCode` and
`equals`, or `__hash__` and `__eq__`; unless a class says otherwise, two references are the same
key when they refer to the same object. Java's `Double.equals` does not compare two values as
numbers: a `NaN` equals itself and `0.0` differs from `-0.0`, so that every value is a key that
can be found again. A Python `dict` keeps its entries in the order of their insertion; the hash
tables of C# and Java promise no order.

This proposal follows Swift: containers are values, the copy of the elements is deferred, and
the subscript of a dictionary returns an optional value. It follows Python in keeping the
entries of a dictionary in order. A Slang program can neither move a value nor lend it, so the
approaches of C++ and Rust would make every argument of a container type expensive.

Proposed Approach
-----------------

A program imports the module and uses the containers like any other type. The loops in the
example are `for`-`in` loops (SP #047), which are part of Slang 202c:

```slang
import slang.collections;

float average(ArrayList<float> samples)
{
    float sum = 0;
    for (sample in samples)
        sum += sample;
    return sum / samples.count;
}

void example()
{
    ArrayList<float> samples;
    samples.append(1.0);
    samples.append(3.0);
    samples[0] = 2.0;
    let mean = average(samples);        // passes a copy, in constant time

    Dictionary<String, int> ages;
    ages["Ada"] = 36;
    ages["Alan"] = 41;
    if (let age = ages["Ada"])          // the subscript returns an `Optional<int>`
        ages["Ada"] = age + 1;
    if (let age = ages["Grace"])
    {
        // not reached: there is no entry for "Grace", and the subscript returned `none`
    }
    ages["Alan"] = none;                // removes the entry

    int total = 0;
    for (entry in ages)                 // visits the entries in the order they were added
        total += entry.value;           // `entry.key` is the key
}
```

A container is a value:

```slang
ArrayList<int> a;
a.append(1);
a.append(2);

ArrayList<int> b = a;   // `b` is a copy of `a`
b[0] = 5;               // modifies `b` only: `a` is still [1, 2]
a.append(3);            // modifies `a` only: `b` is still [5, 2]
```

A struct is a key type once it says so:

```slang
struct Cell : IHashable     // the compiler writes `isIdenticalTo` and `getHashCode`
{
    int x;
    int y;
}

Dictionary<Cell, ArrayList<int>> itemsOfCell;
```

What a programmer needs to know:

- **A copy has its own contents.** Assigning a container, passing it to a function, returning it
  and storing it in a field all copy it. A modification of a container is never visible through
  another variable.
- **A copy is cheap.** It takes constant time. The elements are copied when a container is
  modified while a copy of it still exists, once, and a container that has no copies is
  modified in place.
- **A container holds its elements.** An element that is a reference to an object of a class
  keeps the object alive, and the container releases the reference when the element is removed
  or replaced, or when the container itself goes away.
- **An element of a list can be modified in place.** `points[i].x = 1` and
  `rows[i].append(7)` modify the element inside the list, and an element can be the argument
  of a `ref` or `inout` parameter. A value of a dictionary cannot: a program reads the value,
  changes the copy and writes it back with `dictionary[key] = value`.
- **An index has to be valid.** An index of a list has to be in range. This is a precondition
  of the operations that take an index: a program that performs one of them with an index that
  is out of range is in error, and the language does not say what happens then. An
  implementation *should* detect the error in a program that is compiled for debugging ([P2]).
  Looking up a key has no precondition: `dictionary[key]` is an `Optional`, and it is `none`
  when the dictionary has no entry for the key.
- **A key type conforms to `IHashable`.** The builtin scalar types, enum types, pointer types,
  `String` and the containers do, and so do vectors, matrices, arrays, tuples and `Optional`
  values whose element types do. So does every class type: a reference is a key by the
  identity of its object. A struct conforms by declaring it, and the compiler compares and
  hashes its fields. The relation that decides whether two keys are the same is not `==`: two
  floating-point keys are the same when their bits are.
- **The entries of a dictionary keep their order.** `for (entry in dictionary)` visits them in
  the order in which they were added, and `entry.key` and `entry.value` are the key and the
  value of an entry. The entries have no numbers: a program reaches an entry by its key or
  with a loop.
- **A loop must not add to its container or remove from it.** The body of a loop over a
  container can write an element of the list, or the value of an entry of the dictionary.
  It must not add an element or an entry to that container or remove one: the behavior of a
  program that does is undefined (SP #047).
- **Containers exist where classes do**: on host targets, and not in shader code.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- A **container** is a value of a type `ArrayList<T>` or `Dictionary<K, V>`.
- The **contents** of a list are its **elements**, in order. The contents of a dictionary are
  its **entries**, in order. An entry is a **key** together with a **value**.
- A program **writes** a variable, an element or the value of an entry when it stores a value
  there without reading the one that was there, as an assignment does. It **modifies** one
  when it reads the value and writes a part of it, or a value that is computed from it.
  `list[i] = x` writes an element. `list[i].x = 1`, `list[i] += 1` and `rows[i].append(7)`
  modify one.
- An operation **modifies a container** when it writes or modifies a part of the contents and
  keeps the rest. These are the operations that this proposal declares `[mutating]`, the `set`
  accessor of the subscript of a dictionary, and every write or modification through the `ref`
  accessor of the subscript of a list. An assignment to a variable of a container type writes
  the variable and modifies no container.
- Two containers **share** their contents from the time one is made as a copy of the other
  until one of them is modified, written or released. Sharing has no effect on the result of
  any operation. It only decides how long some operations take ([C2]).
- A **precondition** of an operation is a condition that has to be true when the operation
  begins. A program that performs an operation whose precondition is false is in error ([P1]).
  An operation for which this proposal states no precondition has none.
- A **postcondition** of an operation is a condition that is true when the operation
  completes, provided that its preconditions were true when it began. What a rule of this
  proposal says an operation does, returns or leaves as it is, is a postcondition of the
  operation.
- An **invariant** of a container is a condition that is true whenever no operation on the
  container is in progress.
- Two values of a type that conforms to `IHashable` are **identical** when `isIdenticalTo`
  returns `true` for them ([H1]).

### The module

**[M1]** The module is named `collections`. It is one of the standard modules that come with the
compiler, and a program imports it with `import slang.collections;`.

**[M2]** Every declaration of this proposal is a `public` declaration of that module. The
proposal adds nothing to the core module, and a program that does not import the module is not
affected by it.

### Containers are values

**[V1] Copies.** `ArrayList<T>` and `Dictionary<K, V>` are struct types, and a container is
copied wherever a value of a struct type is: when a variable is initialized or assigned, when an
argument is passed to an ordinary (`in`) parameter, when a result is returned, and when a value
is stored in a field, in an element of an array, or in another container. Right after the copy,
the two containers have the same contents. From then on, an operation on one of them has no
effect on the contents of the other. [V2] says what holds for `out` and `inout` parameters.

**[V2] Consequences.** The following all follow from [V1] and from the rules of the language
for parameters:

- A function that takes a container as an ordinary parameter cannot modify a container of its
  caller. A function modifies a container of its caller through an `inout` parameter, and gives
  its caller a new one through an `out` parameter.
- A container that a callee stores in an `out` parameter is transferred to the argument when
  the call returns. The compiler guarantees the transfer: no copy of the container is made for
  it, so the transfer by itself leaves nothing that shares the contents.
- An `inout` parameter has no such guarantee. The argument may be transferred to the parameter
  and back, or it may be copied to the parameter when the call begins and copied back when the
  call returns. The program sees the same contents either way. When the argument is copied,
  the argument and the parameter share during the call, so the first operation that modifies
  the container through the parameter copies the contents ([C2]).
- When one variable is passed both to an ordinary parameter and to an `inout` parameter of the
  same call, the ordinary parameter keeps the contents that the variable had when the call
  began, whatever the callee does through the `inout` parameter.
- A container in a field of a struct is copied when the struct is.
- A container in a field of an object of a class is not copied when a reference to the object
  is: there is one object and one container, and every reference to the object reaches it.

**[V3] Elements are copied as values.** A copy of a container holds copies of the elements. An
element that is a reference to an object of a class is copied as a reference, so the two
containers then refer to the same object, exactly as two copies of a struct with a field of a
class type do.

**[V4] Reading an element gives a copy.** The value that the `get` accessor of a subscript,
`removeLast` or `removeAt` returns is a value of its own, and so is the element or the entry
that a loop over a container visits ([A13], [D10]). Modifying it does not modify the
container:

```slang
var first = rows[0];    // `rows` is an ArrayList<ArrayList<int>>
first.append(7);        // `rows[0]` is as it was
rows[0] = first;        // writes the element
```

**[V5] An element of a list has a location.** `list[index]` has a `ref` accessor: it denotes
the element inside the list, and not a copy of it. An assignment to it writes the element. An
assignment to a part of an element, such as `points[i].x = 1`, and a call of a `[mutating]`
method on an element, such as `rows[i].append(7)`, modify the element in place, and an element
can be the argument of a `ref` or `inout` parameter. Each of these modifies the list ([C2]),
and none of them copies the element.

The location is in use until the assignment, the method or the call that uses it completes.
For that time the program must not copy the list, assign to it, or perform a `[mutating]`
operation on it.

A dictionary gives out no location: `dictionary[key]` has no `ref` accessor, and what a program
reads from it is a copy, as is the entry that a loop over a dictionary visits ([V4], [D5],
[D10]).

**[V6] A container is not a constant.** It is an error to declare a `static const` variable
whose type is a container type or contains one, as a struct with a field of a container type
does. The rule includes a variable whose type contains a container only once a type parameter
of a generic is replaced by a type. The contents of a container are created when the program
runs, so a container cannot be the value of a constant. A `static` variable that is not `const`
can hold a container:

```slang
static const ArrayList<int> primes = ArrayList<int>();   // error
static ArrayList<int> squares = ArrayList<int>();        // a list that the program fills in
```

### What operations cost

**[C1]** Copying a container takes constant time, whatever the number of its elements or
entries.

**[C2]** An operation that modifies a container that shares its contents with another
container takes additional time proportional to the number of elements or entries, once:
afterwards the container shares with no other. An operation that modifies a container that
shares with no other does not copy the contents.

**[C3]** A variable or a temporary shares for as long as it holds its container, whether or not
the program uses it again: a local variable until its scope ends, and a temporary until the
full expression that contains it has been evaluated ([L1] and [L7] of SP #042). [L12] of
SP #042 lets an implementation release a variable earlier when a program cannot tell. It does
not apply to a container, because a program can tell by what an operation on a copy costs. In
the following function `snapshot` shares the elements of `list` until the function returns, so
the `append` copies them:

```slang
void appendOne(inout ArrayList<int> list)
{
    let snapshot = list;
    list.append(1);     // copies the elements, although `snapshot` is not used afterwards
}
```

**[C4]** `count`, reading an element of a list and `removeLast` take constant time. `append`
takes constant time on average over a sequence of calls. `insert` and `removeAt` take time
proportional to the number of elements that follow `index`. `indexOf` and `lastIndexOf` take
time proportional to the number of elements that they examine. `containsKey`, `addIfNotExists`,
`remove`, and reading or writing a value with the subscript of a dictionary take constant time
on average, provided that few keys of the dictionary have the same hash code. Removing an
entry, with `remove` or by writing `none`, is among them: the entries keep their order ([D8]),
and a removal still does not take time in proportion to their number.

**[C5]** `makeCursor()` takes constant time ([A13], [D10]). A loop that visits all the
elements of a list, or all the entries of a dictionary, takes time proportional to their
number, apart from the time that its body takes.

### Elements and their lifetime

These rules use the terms of SP #042.

**[E1]** A container is a holder of every reference in its elements or entries, as an array is
of the references in its elements. Containers that share their contents each hold the
references.

**[E2]** An operation that removes an element or an entry from a container, or writes an element
or a value, ends the hold of that container on the old value as part of the operation.
`removeLast` and `removeAt` return the removed element, and the caller holds it from then on.
When this releases the last reference to an object, the object is destroyed before the
operation completes ([X1] of SP #042).

**[E3]** A container that is released, for example because the variable that holds it goes out
of scope, releases its elements or entries. The order among them is unspecified ([L11] of
SP #042).

### `ArrayList<T>`

```slang
public struct ArrayList<T> : IRWArray<T>, IEnumerable<T>
{
    public __init();

    public property int count { get; }
    public int getCount();      // required by `IRWArray<T>`; returns `count`
    public __subscript(int index) -> T { get; ref; }

    [mutating] public void append(T value);
    [mutating] public void insert(int index, T value);
    [mutating] public T removeLast();
    [mutating] public T removeAt(int index);
    [mutating] public void clear();

    public property int capacity { get; }
    [mutating] public void reserve(int minimumCapacity);

    [mutating] public TResult lendElementPointer<TResult, TFunc : IFunc<TResult, Ptr<T>, int>>(
        TFunc body);

    // `Cursor` is the cursor type that `IEnumerable<T>` requires ([A13]).
    public Cursor makeCursor();
    public Optional<T> readAndMoveNext(inout Cursor cursor);
}

extension<T : IHashable> ArrayList<T> : IHashable
{
    public Optional<int> indexOf(T value);
    public Optional<int> lastIndexOf(T value);
}
```

**[A1]** `ArrayList<T>()` is an empty list, and so is a variable of the type that is declared
without an initial value.

**[A2]** A list has `count` elements, numbered from zero in the order of the list. An *index* is
the number of an element: it is at least zero and less than `count`. `count` is a property that
a program reads and cannot assign.

**[A3]** `ArrayList<T>` conforms to `IRWArray<T>`, so generic code that is written for arrays
accepts a list. The interface requires a method `getCount()`. A list has it for that purpose,
and it returns `count`.

**[A4] Subscript.** `list[index]` has the precondition that `index` is an index of the list.
The `get` accessor returns the element. The `ref` accessor gives the location of the element
([V5]). An assignment `list[index] = value` writes the element through that location and
leaves the other elements and `count` as they are.

**[A5] `append`.** `list.append(value)` adds `value` as the new last element.

**[A6] `insert`.** `list.insert(index, value)` has the precondition that `index` is at least
zero and at most `count`. Afterwards `value` is the element at `index`, and the elements that
were at `index` and after it follow in their old order. With `index` equal to `count` it
appends.

**[A7] `removeLast`.** `list.removeLast()` has the precondition that the list is not empty. It
removes the last element and returns it.

**[A8] `removeAt`.** `list.removeAt(index)` has the precondition that `index` is an index of
the list. It removes that element and returns it. The elements after it keep their order, and
the index of each is one less than before.

**[A9] `clear`.** `list.clear()` removes all elements.

**[A10] Capacity.** A list may have room for more elements than it holds. The property
`capacity` is the number of elements the list can hold before `append` or `insert` has to
obtain more room. A program reads it and cannot assign it, and it is an invariant of a list
that `capacity` is at least `count`. `list.reserve(n)` asks for room for at least `n` elements
and leaves the elements as they are. A program can observe the capacity only through
`capacity` and through the time that operations take. After `reserve(n)`, appending elements
until the list holds `n` does not obtain more room, as long as the list is not copied in
between. The capacity is otherwise unspecified: in particular, a copy need not have the
capacity of the original, and an operation that copies the contents ([C2]) may leave the list
with another capacity.

**[A11] Searching.** A list whose element type conforms to `IHashable` has `indexOf` and
`lastIndexOf`. `list.indexOf(value)` returns the lowest index of an element that is identical
to `value` ([H1]), and `list.lastIndexOf(value)` returns the highest. Both return `none` when
the list has no such element. They examine the elements one after another.

**[A12] Lending the elements.** `list.lendElementPointer(body)` calls `body` with a pointer to
the element at index zero and with `count`, and returns what `body` returns. The elements are
adjacent in memory in the order of the list, so the element at index `i` is `pointer[i]`.
`body` can read and write the elements through the pointer and pass the pointer to native code.
The operation modifies the list ([C2]): a write through the pointer writes an element of this
list and of no copy that was made before the call.

The pointer is valid until `body` returns, and a program must not use it afterwards.

The list is *lent* until `body` returns. A lent list is empty: its `count` is zero, and a copy
of it that the program makes is an empty list. The pointer is therefore the only way to the
elements, and no copy of the list sees what `body` writes through it. When `body` returns, the
list holds the elements again, as `body` left them.

A lent list must be empty when `body` returns. A program that has added elements to the list
or has assigned a list with elements to it, so that the list is not empty at that time, ends
with an error message ([P3]). Room that a program reserves for a lent list ([A10]) need not
remain after `body` returns.

```slang
var samples = ArrayList<float>();
// ...
let written = samples.lendElementPointer(
    (Ptr<float> pointer, int count) => nativeFilter(pointer, count));
```

**[A13] Iteration.** `ArrayList<T>` conforms to `IEnumerable<T>` of SP #047, so
`for (element in list)` visits the elements in the order of the list, and generic code that is
written for sequences accepts a list. `list.makeCursor()` returns a cursor at the element with
the index zero, and `list.readAndMoveNext(cursor)` returns the elements one after the other and
then `none`. The type `ArrayList<T>.Cursor` is unspecified.

`readAndMoveNext` has the precondition that its cursor is valid ([I5] of SP #047): the cursor
comes from `makeCursor()` of this list, and no element was added to the list or removed from it
since. `append`, `insert`, `removeLast`, `removeAt`, `clear`, lending the elements ([A12]) and
assigning another list to the variable add or remove elements. Writing an element ([A4]) does
not.

The body of a loop over a list therefore must not add an element to that list or remove one
from it ([L9] of SP #047). It can add to another list:

```slang
ArrayList<float> flipped;
for (sample in samples)
{
    if (sample < 0)
        flipped.append(-sample);    // `samples.append(-sample)` would be undefined behavior
}
```

A loop may hold a copy of its list until the loop ends ([L9] of SP #047). The copy shares the
elements with the list ([C1]) and is a holder of every reference in them ([E1]), so writing
an element of the list in the body can take the additional time of [C2].

### `IHashable`

```slang
public typealias HashCode = uint;

public interface IHashable
{
    bool isIdenticalTo(This other);
    HashCode getHashCode();
}

public HashCode combineHash(HashCode first, HashCode second);
```

**[H1]** A type conforms to `IHashable` to let its values be keys. `a.isIdenticalTo(b)` says
whether `a` and `b` are the same key, and `getHashCode()` returns a *hash code*: a number that
a dictionary uses to find a key quickly. `HashCode` is the type of a hash code, and it is an
alias of `uint`.

Being identical is not the equality of numbers. `==`, `equals` of `IComparable` in the core
module and `isEqualTo` of `IEquatable` in `slang.numerics` compare two values as numbers, and
for the floating-point types they follow IEEE 754: `0.0` equals `-0.0`, and a `NaN` equals no
value, not even itself. A dictionary needs a relation in which every value is identical to
itself. `isIdenticalTo` is that relation, and it has a name of its own so that neither relation
is taken for the other. `IHashable` defines no operator: `==` and `!=` mean what they mean
without this proposal.

**[H2] Conditions on a conformance.** Every operation of a dictionary has the precondition
that the conformance of its key type meets the conditions below. `indexOf` and `lastIndexOf`
have the same precondition for the element type of their list.

- `isIdenticalTo` is an equivalence relation: `a.isIdenticalTo(a)` is true; `a.isIdenticalTo(b)`
  and `b.isIdenticalTo(a)` are the same; and if `a.isIdenticalTo(b)` and `b.isIdenticalTo(c)`
  are true, so is `a.isIdenticalTo(c)`;
- if `a.isIdenticalTo(b)` is true, then `a.getHashCode()` equals `b.getHashCode()`;
- the results of both stay the same for a key while it is a key of a dictionary. A struct that
  holds a reference to an object and writes the two methods itself therefore compares and
  hashes the reference ([H6]). It does not read the state of the object, unless that state is
  never modified.

Two keys that are not identical may have the same hash code. A dictionary still tells them
apart, but [C4] holds only when that is rare. The conformances of [H3] and [H6] meet these
conditions, and so do the methods that the compiler provides for a struct ([H5]) when the
conformances of the types of its fields do.

**[H3] Conformances that the module provides.**

- Every builtin integer type and `bool` conform: two values are identical when they are equal.
- Every builtin floating-point type conforms: two values are identical when they have the same
  bits. `0.0` and `-0.0` are not identical. A `NaN` is identical to itself, and two `NaN`
  values with different bits are not identical.
- Every enum type conforms: two values are identical when their underlying integer values are
  equal.
- Every vector type and every matrix type conforms when its element type does, and so does an
  array type `T[N]`: two values are identical when their elements at each index are identical.
- A tuple type conforms when the types of all its elements do: two tuples are identical when
  their elements at each position are identical.
- `Optional<T>` conforms when `T` does: two values are identical when both are `none`, or when
  both hold a value and the two values are identical.
- Every pointer type conforms: two pointers are identical when they are equal. The values that
  they point to have no part in the relation.
- `String` conforms: two strings are identical when they consist of the same sequence of bytes.
- Every class type conforms ([H6]).
- `ArrayList<T>` conforms when `T` does: two lists are identical when they have the same number
  of elements and the elements at each index are identical.
- `Dictionary<K, V>` conforms when `V` does: two dictionaries are identical when they have the
  same number of entries and the entries at each position of their orders ([D8]) have identical
  keys and identical values. Two dictionaries that hold the same entries in different orders
  are not identical.

The capacity of a list and whether two containers share have no part in these relations.

**[H4]** The hash codes that the conformances of this proposal return, and the result of
`combineHash`, are unspecified. They may differ between targets and between versions of the
module, and a program must not store them or depend on their values.

**[H5] Structs.** A struct type conforms when its declaration, or an extension of it, lists
`IHashable`. The compiler provides each of the two methods that the struct does not declare, as
it provides the requirements of `IDifferentiable`: `isIdenticalTo` returns whether every field
of `this` is identical to the same field of `other`, and `getHashCode` combines the hash codes
of the fields in the order of their declarations ([H7]). It is an error when the compiler has
to provide a method and the type of a field does not conform. It is also an error when the
compiler has to provide a method for a struct that inherits from another struct, because the
fields of the base are not among the fields of the struct: such a struct declares the two
methods itself. The compiler provides no method for a builtin type whose value is not made of
fields, such as a texture type.

A struct may declare the methods itself, and what it writes then has to meet the conditions of
[H2]. A struct that declares one method and leaves the other to the compiler has to make sure
that the two agree.

**[H6] Classes.** Every class type conforms to `IHashable`, and the conformance is built in:
two references are identical when they refer to the same object, and the hash code of a
reference does not depend on the state of the object. A program cannot give a class a
conformance of its own: it is an error when the declaration of a class, or an extension of a
class type, lists `IHashable` or an interface that inherits from `IHashable`.

**[H7] `combineHash`.** `combineHash(first, second)` returns a hash code that is computed from
two hash codes and that depends on their order. The `getHashCode` that the compiler provides for
a struct ([H5]) combines the hash codes of the fields with it, and a struct that writes
`getHashCode` itself can do the same.

### `Dictionary<K, V>`

```slang
public struct KeyValuePair<K, V>
{
    public K key;
    public V value;
}

public struct Dictionary<K : IHashable, V> : IEnumerable<KeyValuePair<K, V>>
{
    public __init();

    public property int count { get; }
    public bool containsKey(K key);
    public __subscript(K key) -> Optional<V> { get; set; }

    [mutating] public bool addIfNotExists(K key, V value);
    [mutating] public bool remove(K key);
    [mutating] public void clear();

    // `Cursor` is the cursor type that `IEnumerable<KeyValuePair<K, V>>` requires ([D10]).
    public Cursor makeCursor();
    public Optional<KeyValuePair<K, V>> readAndMoveNext(inout Cursor cursor);
}

extension<K : IHashable, V : IHashable> Dictionary<K, V> : IHashable {}
```

**[D1]** `Dictionary<K, V>()` is an empty dictionary, and so is a variable of the type that is
declared without an initial value.

**[D2]** A dictionary has `count` entries; `count` is a property that a program reads and cannot
assign. It is an invariant of a dictionary that no two entries have keys that are identical:
for any key there is at most one entry whose key is identical to it ([H1]), and that entry is
called *the entry of* the key.

**[D3] Lookup.** `containsKey(key)` returns whether the dictionary has an entry of `key`.

**[D4] Reading with the subscript.** The `get` accessor of `dictionary[key]` returns the value
of the entry of `key`, or `none` when the dictionary has no such entry. It has no precondition
on the key, so `if (let value = dictionary[key])` looks a key up and handles its absence in one
step.

**[D5] Writing with the subscript.** Assigning a value other than `none` to `dictionary[key]`
writes the value of the entry of `key`. When there is no such entry, it adds one with that key
and value, as the last entry ([D8]). When it writes the value of an entry, which of the two
identical keys the entry holds afterwards is unspecified. Assigning `none` removes the entry of
`key`, exactly as `remove` does ([D6]), and leaves the dictionary as it is when there is no
such entry.

The `none` that removes an entry is the `none` of `Optional<V>`. When `V` is itself an optional
type, a value of `V` that is `none` is a value like any other, and it is stored.

`dictionary[key]` has no `ref` accessor, and a compound assignment such as
`dictionary[key] += 1` is not available on an `Optional<V>`. A program reads the value, computes
the new one and writes it. No operation modifies a value inside a dictionary.

**[D6] `remove`.** `dictionary.remove(key)` removes the entry of `key` and returns `true`. When
there is no such entry, it leaves the dictionary as it is and returns `false`.

**[D7] `clear`.** `dictionary.clear()` removes all entries.

**[D8] The order of the entries.** The entries of a dictionary are in the order in which they
were added. An entry that is added is the last one, also when the dictionary had an entry of
the same key before and that entry was removed. Writing the value of an entry does not move the
entry. When an entry is removed, the other entries keep their order. Neither the keys nor their
hash codes have a part in the order. A loop visits the entries in this order ([D10]); the
entries have no numbers, and no operation reaches an entry by its position in the order.

**[D9] `addIfNotExists`.** `dictionary.addIfNotExists(key, value)` adds an entry with that key
and value as the last entry and returns `true`, when the dictionary has no entry of `key`. When
it has one, the operation leaves the dictionary as it is and returns `false`.

**[D10] Iteration.** `Dictionary<K, V>` conforms to `IEnumerable<KeyValuePair<K, V>>` of
SP #047, so `for (entry in dictionary)` visits the entries in their order ([D8]), and generic
code that is written for sequences accepts a dictionary. `KeyValuePair<K, V>` is a struct with
the two fields `key` and `value`: in the loop, `entry.key` is the key of the entry and
`entry.value` is its value. `dictionary.makeCursor()` returns a cursor at the first entry, and
`dictionary.readAndMoveNext(cursor)` returns the entries one after the other and then `none`.
The type `Dictionary<K, V>.Cursor` is unspecified.

What a loop visits is a copy of the entry ([V4]). The key of an entry is never written, and a
program writes the value of an entry with `dictionary[key]` ([D5]).

`readAndMoveNext` has the precondition that its cursor is valid ([I5] of SP #047): the cursor
comes from `makeCursor()` of this dictionary, and no entry was added to the dictionary or
removed from it since. `addIfNotExists`, `remove`, `clear`, writing a value for a key that has
no entry, writing `none` for a key that has one ([D5]) and assigning another dictionary to the
variable add or remove entries. Writing the value of an entry does not.

The body of a loop over a dictionary therefore must not add an entry to that dictionary or
remove one from it ([L9] of SP #047). It can write the value of an entry, and it can collect
the keys of the entries that are to go and remove them after the loop:

```slang
ArrayList<String> minors;
for (entry in ages)
{
    if (entry.value < 18)
        minors.append(entry.key);   // `ages.remove(entry.key)` would be undefined behavior
}
for (name in minors)
    ages.remove(name);
```

A loop may hold a copy of its dictionary until the loop ends ([L9] of SP #047). The copy
shares the entries with the dictionary ([C1]) and is a holder of every reference in them
([E1]), so writing the value of an entry in the body can take the additional time of [C2].

### Errors in the program

**[P1]** A program is in error when it performs an operation whose precondition is false
([A4], [A6], [A7], [A8], [A13], [D10], [H2]), and when it does what [V5] rules out while a
location is in use. This proposal does not guarantee what happens then.

**[P2]** An implementation *should* detect a false precondition of [A4], [A6], [A7] or [A8] in
a program that is compiled for debugging, and *should* then end the program with a message
that names the operation, rather than go on. It *should not* spend time on the
checks in a program that is not compiled for debugging. *Should* and *should not* have the
meaning that [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) gives them: they are
recommendations to an implementation, and not guarantees that a program can rely on. The
recommendation does not include the precondition of `readAndMoveNext` ([A13], [D10]): to
detect a cursor that is not valid, a container would have to keep a record of its
modifications in every program.

**[P3]** A lent list that is not empty when `body` returns ([A12]) is not among the errors of
[P1]: the program ends with an error message, whether or not it is compiled for debugging,
because the list would otherwise lose the elements that it got while it was lent.

### Targets

**[T1]** A container keeps its contents on the heap, like an object of a class. The container
types are available on the targets on which classes are, which are the CPU host targets. It is
an error to use a container type in code that is compiled for another target.

**[T2]** `IHashable`, `HashCode`, `combineHash`, the conformances of the builtin scalar types,
of enum types and of vector, matrix, array, tuple, `Optional` and pointer types, and the
conformances that the compiler provides for structs are available on every target on which the
types themselves are. The conformances of `String`, of class types and of the containers are
available where the containers are.

**[T3]** A container type is not among the types that can cross the boundary to native code: it
cannot be the type of a parameter or of the result of a method of a COM interface, or of a
function that is imported from or exported to native code. A program hands the elements of a
list to native code for the time of a call with `lendElementPointer` ([A12]).

### What this proposal leaves out

Each item below is left out to keep this proposal small, and not because it is unwanted.
Several of them would be useful to have, such as further containers and operations, and
modifying a value inside a dictionary, and later proposals can add them.

- Further containers, such as a set, a queue or a dictionary without an order, and further
  operations, such as sorting a list or appending all the elements of another list.
- Modifying a value inside a dictionary. `dictionary[key]` and a loop give a copy of the
  value, so a program that changes a part of a value reads it, changes the copy and writes it
  back. When the value is a container, the copy shares its contents with the value in the
  dictionary, and the change copies them ([C2]). A later revision can give the value of an
  entry a location, as an element of a list has ([V5]).
- An entry by its position in the order ([D8]), and a loop that visits the entries backwards
  or begins at an entry other than the first.
- A sequence of the keys alone, or of the values alone, of a dictionary. A loop visits the
  entries and reads `entry.key` or `entry.value`.
- Operators. `==` and `!=` are not defined for containers, and `IHashable` defines no operator
  ([H1]).
- A pointer to the elements of a list that a program can keep beyond one call ([A12]), and a
  way to lend the keys or the values of a dictionary to native code.
- A choice of allocator. The containers take their memory from where objects of classes do.
  SP #037 proposes an allocator interface; a container that uses one would be a different type.
- Containers in shader code. A container whose capacity is fixed at compile time could exist
  there, and would be a different type as well.
- Access from more than one thread. No container supports it, and no container type is
  `Sendable`, to use the term of Swift: a program must not hand a container, a copy of one, or
  a value that contains one to another thread. Two copies are not safe to use from two threads
  either, because they may share their contents.

Alternatives Considered
-----------------------

**Containers as reference types.** A `class ArrayList<T>` would behave like the lists of C# and
Java. It would be the only aggregate of the language that an assignment does not copy, and a
function that receives a list could not be trusted to leave it alone. Code that wants one list
with several owners can put a container in a field of a class.

**Copying the elements with every copy of the container.** This is the simplest rule that gives
value semantics, and what C++ does. A Slang program cannot pass a reference to a value or move
it, so every call that takes a list would copy it. Deferring the copy keeps the meaning and
removes the cost where no one modifies the copy.

**Containers that are moved and not copied.** Rust makes the cost of a copy visible by requiring
`clone()`. That needs rules for values that cannot be copied and for lending a value to a
callee, which are a far larger change to the language than a library.

**Putting the containers in the core module.** They would then be visible without an `import`,
also in shader code, where they do not exist. A module of their own keeps them out of the way
of programs that cannot use them.

**The names.** `collections` is the name that Rust and Python use for the module, and C# and
Java for the namespace or framework, that holds these types. `Array` is already the name of the
fixed-size array type of the language, so the list is called `ArrayList`: a list that is stored
as an array, with constant-time access by index. `Dictionary` follows Swift and C#. `count` is
the word of the core module, whose arrays have `getCount()`. Many languages say `length`, which
would differ from the core module, or `size`, which could be taken for a number of bytes. A
list has `append` and not `add`, because `add` suggests arithmetic.

**Guaranteeing that a false precondition ends the program.** Swift checks every index. A
guarantee would put a comparison into every access, also in the inner loops of programs that
have been tested, and would oblige every implementation to end the program in a specified way.
The proposal states the precondition and says that an implementation *should* check it in a
program that is compiled for debugging, where the cost is welcome ([P2]). That is a
recommendation in the sense of RFC 2119, and not a *must*.

**A subscript of a dictionary that returns `V`.** C# and C++ do this. Reading a key that is
absent then has to be an error in the program, or has to add an entry (see below), and a program
that is not sure of the key calls a second operation first. In return, `counts[key] += 1` and
`table[key].append(x)` could be written. The proposal follows Swift: a dictionary has an
optional value for every key, `if (let value = dictionary[key])` reads and tests in one step,
and writing `none` removes the entry.

**A subscript that adds a missing key with a default value.** C++ does this for `operator[]`.
A read would then modify the dictionary, and `V` would need a default value, which a class
reference does not have.

**A dictionary without an order.** A hash table that promises no order is free to keep its
entries wherever their hash codes put them. The order in which a loop visits them then depends
on the hash codes and on what was added and removed before, and a program easily comes to
depend on an order that holds only on one machine or with one version of the module. Keeping
the order of insertion does not change what the operations of a dictionary cost ([C4], [C5]),
so the proposal makes it the order of every dictionary.

**Entries with numbers.** An earlier revision of this proposal numbered the entries of a
dictionary in their order and read them with `keys[index]` and `values[index]`, because the
language had no loop over a sequence. Numbers that stay dense have to change when an entry is
removed: the removal renumbers every entry after it and takes time in proportion to their
number. With the loop of SP #047 a program visits the entries without numbers, and a removal
takes constant time on average.

**An entry as a tuple.** A loop over a dictionary could visit tuples of a key and a value. A
program would read the parts as `entry._0` and `entry._1`, at least until a loop variable can
take a tuple apart. `entry.key` and `entry.value` say what they are.

**Specified hash codes.** A program could then store hash codes. Leaving them unspecified lets
an implementation improve the hash functions, and vary them between runs if collisions ever need
to be made hard to provoke.

**Floating-point keys by the equality of numbers.** With the equality of IEEE 754, a `NaN` key
could be added and never found, and [H2] could not hold; Rust leaves the floating-point types
without the conformance for this reason. Comparing the bits makes every value a key. The price
is that `0.0` and `-0.0` are two keys, and that `isIdenticalTo` differs from `==` for these
types, which is why the two have different names ([H1]).

**`IHashable` as a refinement of an equality interface.** `IHashable` could extend an interface
that has only the equality, such as `IEquatable` of `slang.numerics`, or `IComparable` of the
core module, which has `equals` together with an order. Those interfaces describe the equality
of numbers, which is not the relation that a dictionary needs ([H1]): a floating-point type
would have to conform to one interface with two different relations. `IHashable` therefore has
a method of its own for it. An interface for equality that the core module and `slang.numerics`
share is a change that can be proposed on its own.

**Conformances that a class writes itself.** A class could say when two of its objects are the
same key, as classes do in C#, Java and Python. Such a conformance usually reads the fields of
the object, and they can be modified while a reference to the object is a key of a dictionary;
the entry can then no longer be found. A reference has one identity for as long as the object
exists, and the proposal makes it the only way in which a class is a key ([H6]). A program
that looks objects up by their state uses a struct with that state as the key.
