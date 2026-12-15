SP #045: The `collections` module
=================

This proposal adds a standard module, `collections`, with two containers for code that runs on
the host: `ArrayList<T>`, a list that grows as elements are added, and `Dictionary<K, V>`, a
table that finds a value by its key. A container is a *value*, like a struct or an array: a copy
of a container has its own elements, and a function cannot change a container of its caller
unless the caller passes it as `inout`. Copying a container takes constant time, because the
elements are copied only when one of the copies is changed afterwards.

The proposal also adds the interface `IHashable`, which a type implements so that its values can
be the keys of a dictionary.

Status
------

Status: Design Review

Implementation: [PR 15193](https://github.com/shader-slang/slang/pull/15193),
[PR 15194](https://github.com/shader-slang/slang/pull/15194),
[PR 15195](https://github.com/shader-slang/slang/pull/15195),
[PR 15200](https://github.com/shader-slang/slang/pull/15200)

Author: Yong He

Reviewer: TBD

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
all copied by an assignment, and a function changes a variable of its caller only through an
`inout` or `out` parameter. Classes are the one exception, and they say so in their declaration.
A list that behaved like a reference would be the only aggregate for which this code changes
`a`:

```slang
var b = a;
b.add(1);
```

**Values are copied all the time.** Passing an argument, returning a result and storing a field
all copy. The language has no way to move a value or to lend it for the duration of a call. If
every copy of a list copied all of its elements, passing a list to a function that only reads it
would take time proportional to its length.

Related Work
------------

**Swift** has `Array` and `Dictionary` as structs with value semantics. They are implemented
with copy on write: a copy shares the storage of the original, and the first mutation of either
copies the storage if it is still shared. The standard library exposes the test that this needs
as `isKnownUniquelyReferenced`. A key type conforms to `Hashable`, which refines `Equatable`. An
index that is out of range ends the program. The order of the entries of a `Dictionary` is
unspecified.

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
`equals`, or `__hash__` and `__eq__`. A Python `dict` keeps its entries in the order of their
insertion; the hash tables of C# and Java promise no order.

This proposal follows Swift: containers are values, and the copy of the elements is deferred.
Slang has neither moves nor borrows, so the approaches of C++ and Rust would make every argument
of a container type expensive.

Proposed Approach
-----------------

A program imports the module and uses the containers like any other type:

```slang
import slang.collections;

float average(ArrayList<float> samples)
{
    float sum = 0;
    for (int i = 0; i < samples.getCount(); i++)
        sum += samples[i];
    return sum / samples.getCount();
}

void example()
{
    ArrayList<float> samples;
    samples.add(1.0);
    samples.add(3.0);
    samples[0] = 2.0;
    let mean = average(samples);        // passes a copy, in constant time

    Dictionary<String, int> ages;
    ages["Ada"] = 36;
    ages["Alan"] = 41;
    ages["Ada"] += 1;
    if (let age = ages.tryGetValue("Grace"))
    {
        // not reached: there is no entry for "Grace"
    }
    ages.remove("Alan");
}
```

A container is a value:

```slang
ArrayList<int> a;
a.add(1);
a.add(2);

ArrayList<int> b = a;   // `b` is a copy of `a`
b[0] = 5;               // changes `b` only: `a` is still [1, 2]
a.add(3);               // changes `a` only: `b` is still [5, 2]
```

What a programmer needs to know:

- **A copy has its own contents.** Assigning a container, passing it to a function, returning it
  and storing it in a field all copy it. A change to a container is never visible through
  another variable.
- **A copy is cheap.** It takes constant time. The elements are copied when a container is
  changed while a copy of it still exists, once, and a container that has no copies is changed
  in place.
- **A container holds its elements.** An element that is a reference to an object of a class
  keeps the object alive, and the container releases the reference when the element is removed
  or replaced, or when the container itself goes away.
- **An index has to be valid.** An index of a list has to be in range, and the subscript of a
  dictionary reads only a key that is present. A program that breaks such a rule is in error,
  and the language does not say what happens then. An implementation is encouraged to detect
  the error in a program that is compiled for debugging.
- **A key type implements `IHashable`.** The builtin integer types and `String` do. A struct of
  the program becomes a key type by saying when two keys are equal and what the hash code of a
  key is.
- **The entries of a dictionary are numbered.** A program visits them with `getKey(i)` and
  `getValue(i)` for `i` from zero to `getCount() - 1`. The order is unspecified.
- **Containers exist where classes do**: on host targets, and not in shader code.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- A **container** is a value of a type `ArrayList<T>` or `Dictionary<K, V>`.
- The **contents** of a list are its **elements**, in order. The contents of a dictionary are
  its **entries**. An entry is a **key** together with a **value**.
- An operation **changes** a container when it is one of the operations that this proposal
  declares `[mutating]`, or the `set` accessor of a subscript.
- Two containers **share** their contents from the time one is made as a copy of the other
  until one of them is changed. Sharing has no effect on the result of any operation. It only
  decides how long some operations take ([C2]).
- An operation **requires** a condition when a program that performs the operation without the
  condition being true is in error ([P1]).

### The module

**[M1]** The module is named `collections`. It is one of the standard modules that come with the
compiler, and a program imports it with `import slang.collections;`.

**[M2]** Every declaration of this proposal is a `public` declaration of that module. The
proposal adds nothing to the core module, and a program that does not import the module is not
affected by it.

### Containers are values

**[V1] Copies.** `ArrayList<T>` and `Dictionary<K, V>` are struct types, and a container is
copied wherever a value of a struct type is: when a variable is initialized or assigned, when an
argument is passed to a parameter that is not `inout` or `out`, when a result is returned, and
when a value is stored in a field, in an element of an array, or in another container. Right
after the copy, the two containers have the same contents. From then on, each of them changes
only through operations on itself.

**[V2] Consequences.** The following all follow from [V1]:

- A function that takes a container as an ordinary parameter cannot change a container of its
  caller. It changes one through an `inout` parameter.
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

**[V4] Reading an element gives a copy.** The value that a subscript, `getValue`, `getKey`,
`removeLast` or `removeAt` returns is a value of its own. Changing it does not change the
container:

```slang
var first = rows[0];    // `rows` is an ArrayList<ArrayList<int>>
first.add(7);           // `rows[0]` is unchanged
rows[0] = first;        // now it is changed
```

**[V5] Changing an element in place.** An assignment to a part of an element, such as
`points[i].x = 1`, and a call of a `[mutating]` method on an element, such as `rows[i].add(7)`
or `table[key].add(7)`, change that element of the container. The effect is the same as reading
the element into a variable, changing the variable, and storing it back with the `set` accessor
of the subscript. The requirements of the `get` and the `set` accessor both apply.

### What operations cost

**[C1]** Copying a container takes constant time, whatever the number of its elements or
entries.

**[C2]** An operation that changes a container that shares its contents with another container
takes additional time proportional to the number of elements or entries, once: afterwards the
container shares with no other. An operation that changes a container that shares with no other
does not copy the contents.

**[C3]** How long a variable or a temporary that the program no longer uses keeps sharing is
unspecified: any time between its last use and the end of its lifetime. In the following
function the `add` may or may not copy the elements, and the result is the same either way:

```slang
void append(inout ArrayList<int> list)
{
    let snapshot = list;
    list.add(1);        // `snapshot` is not used after this point
}
```

**[C4]** `getCount`, reading an element of a list, `removeLast`, `getKey` and `getValue` take
constant time. `add` takes constant time on average over a sequence of calls. `insert` and
`removeAt` take time proportional to the number of elements that follow `index`. `containsKey`,
`tryGetValue`, the subscript of a dictionary and `remove` take constant time on average,
provided that few keys of the dictionary have the same hash code.

### Elements and their lifetime

These rules use the terms of SP #042.

**[E1]** A container is a holder of every reference in its elements or entries, as an array is
of the references in its elements. Containers that share their contents each hold the
references.

**[E2]** An operation that removes an element or an entry from a container, or replaces a value,
ends the hold of that container on the old value as part of the operation. `removeLast` and
`removeAt` return the removed element, and the caller holds it from then on. When this releases
the last reference to an object, the object is destroyed before the operation completes ([X1]
of SP #042).

**[E3]** A container that is released, for example because the variable that holds it goes out
of scope, releases its elements or entries. The order among them is unspecified ([L11] of
SP #042).

### `ArrayList<T>`

```slang
public struct ArrayList<T> : IRWArray<T>
{
    public __init();

    public int getCount();
    public __subscript(int index) -> T { get; set; }

    [mutating] public void add(T value);
    [mutating] public void insert(int index, T value);
    [mutating] public T removeLast();
    [mutating] public T removeAt(int index);
    [mutating] public void clear();

    public int getCapacity();
    [mutating] public void reserve(int capacity);
}
```

**[A1]** `ArrayList<T>()` is an empty list, and so is a variable of the type that is declared
without an initial value.

**[A2]** A list has `getCount()` elements, numbered from zero in the order of the list. An
*index* is the number of an element: it is at least zero and less than `getCount()`.

**[A3]** `ArrayList<T>` conforms to `IRWArray<T>`, so generic code that is written for arrays
accepts a list.

**[A4] Subscript.** `list[index]` requires `index` to be an index of the list. The `get`
accessor returns the element. The `set` accessor replaces it and changes nothing else.

**[A5] `add`.** `list.add(value)` appends `value` as the new last element.

**[A6] `insert`.** `list.insert(index, value)` requires `index` to be at least zero and at most
`getCount()`. Afterwards `value` is the element at `index`, and the elements that were at
`index` and after it follow in their old order. With `index` equal to `getCount()` it appends.

**[A7] `removeLast`.** `list.removeLast()` requires the list not to be empty. It removes the
last element and returns it.

**[A8] `removeAt`.** `list.removeAt(index)` requires `index` to be an index of the list. It
removes that element and returns it. The elements after it keep their order, and the index of
each is one less than before.

**[A9] `clear`.** `list.clear()` removes all elements.

**[A10] Capacity.** A list may have room for more elements than it holds. `getCapacity()`
returns the number of elements the list can hold before `add` or `insert` has to obtain more
room; it is at least `getCount()`. `list.reserve(capacity)` asks for room for at least `capacity`
elements. Neither changes the contents of the list, and a program can observe the capacity only
through `getCapacity()` and through the time that operations take. After `reserve(n)`, adding
elements until the list holds `n` does not obtain more room, as long as the list is not copied
in between. The capacity is otherwise unspecified: in particular, a copy need not have the
capacity of the original, and an operation that copies the contents ([C2]) may change it.

### `IHashable`

```slang
public interface IHashable
{
    bool equals(This other);
    uint getHashCode();
}
```

**[H1]** A type conforms to `IHashable` to let its values be keys. `a.equals(b)` says whether
`a` and `b` are the same key, and `getHashCode()` returns a number that a dictionary uses to
find a key quickly.

**[H2] Requirements on a conformance.** A dictionary requires of its key type that:

- `equals` is an equivalence relation: `a.equals(a)` is true; `a.equals(b)` and `b.equals(a)`
  are the same; and if `a.equals(b)` and `b.equals(c)` are true, so is `a.equals(c)`;
- if `a.equals(b)` is true, then `a.getHashCode()` equals `b.getHashCode()`;
- the results of both do not change for a key while it is a key of a dictionary. A key type that
  is a class, or that holds a reference to an object, has to take care that the state that
  `equals` and `getHashCode` read does not change.

Two keys that are not equal may have the same hash code. A dictionary still tells them apart,
but [C4] holds only when that is rare.

**[H3] Conformances that the module provides.** Every builtin integer type conforms: two
integers are the same key when they are equal. `String` conforms: two strings are the same key
when they consist of the same sequence of bytes.

**[H4]** The hash codes that these conformances return are unspecified. They may differ between
targets and between versions of the module, and a program must not store them or depend on
their values.

**[H5]** The floating-point types do not conform, because `NaN` is not equal to itself and
[H2] could not hold. `bool` and enum types do not conform either. A program that needs one of
them as a key declares the conformance in an `extension`, or wraps the value in a struct that
conforms.

### `Dictionary<K, V>`

```slang
public struct Dictionary<K : IHashable, V>
{
    public __init();

    public int getCount();
    public bool containsKey(K key);
    public Optional<V> tryGetValue(K key);
    public __subscript(K key) -> V { get; set; }

    [mutating] public bool remove(K key);
    [mutating] public void clear();

    public K getKey(int index);
    public V getValue(int index);
}
```

**[D1]** `Dictionary<K, V>()` is an empty dictionary, and so is a variable of the type that is
declared without an initial value.

**[D2]** A dictionary has `getCount()` entries. No two entries have keys that are equal: for
any key there is at most one entry whose key `equals` it, and that entry is called *the entry
of* the key.

**[D3] Lookup.** `containsKey(key)` returns whether the dictionary has an entry of `key`.
`tryGetValue(key)` returns the value of that entry, or `none` when there is no such entry.

**[D4] Reading with the subscript.** The `get` accessor of `dictionary[key]` requires the
dictionary to have an entry of `key`, and returns its value. A program that does not know
whether the key is present uses `tryGetValue`.

**[D5] Writing with the subscript.** The `set` accessor of `dictionary[key]` replaces the value
of the entry of `key`. When there is no such entry, it adds one with that key and value. When it
replaces a value, which of the two equal keys the entry holds afterwards is unspecified.

A compound assignment such as `dictionary[key] += 1` reads and then writes, so it requires the
entry to exist.

**[D6] `remove`.** `dictionary.remove(key)` removes the entry of `key` and returns `true`. When
there is no such entry, it changes nothing and returns `false`.

**[D7] `clear`.** `dictionary.clear()` removes all entries.

**[D8] Enumerating the entries.** The entries of a dictionary are numbered from zero to
`getCount() - 1`, and every entry has exactly one number. `getKey(index)` and `getValue(index)`
require `index` to be one of these numbers and return the key and the value of that entry.

The numbers stay the same as long as no entry is added or removed; replacing a value does not
change them. Which entry has which number is otherwise unspecified, and it does not follow the
order in which the entries were added. Adding or removing an entry may change the numbers of
other entries, so a loop that adds or removes entries while it enumerates them cannot rely on
visiting each entry once.

### Errors in the program

**[P1]** Where a rule says that an operation *requires* a condition ([A4], [A6], [A7], [A8],
[D4], [D8]), and where [H2] states requirements on a key type, the condition is a requirement on
the program. This proposal does not guarantee what happens when a program violates one.

**[P2]** An implementation is encouraged to detect a violated requirement of an operation in a
program that is compiled for debugging, and then to end the program with a message that names
the operation, rather than to go on. It is encouraged not to spend time on the checks in a
program that is not compiled for debugging. Both are recommendations, not guarantees that a
program can rely on.

### Targets

**[T1]** A container keeps its contents on the heap, like an object of a class. The container
types are available on the targets on which classes are, which are the CPU host targets. It is
an error to use a container type in code that is compiled for another target.

**[T2]** `IHashable` and the conformances of the integer types are available on every target.
The conformance of `String` is available where the containers are.

**[T3]** A container type is not among the types that can cross the boundary to native code: it
cannot be the type of a parameter or of the result of a method of a COM interface, or of a
function that is imported from or exported to native code.

### What this proposal leaves out

- A `for` loop over the elements of a container. A program counts from zero to `getCount()`.
- Access to an element in place. A subscript reads and writes whole elements ([V5]).
- Further containers, such as a set or a queue, and further operations, such as sorting and
  searching a list.
- Comparing two containers with `==`, and containers as keys.
- A way to lend the elements of a list to native code. A later proposal can add an explicit
  operation for it; this one only excludes containers from native signatures ([T3]).
- A choice of allocator. The containers take their memory from where objects of classes do.
  SP #037 proposes an allocator interface; a container that uses one would be a different type.
- Containers in shader code. A container whose capacity is fixed at compile time could exist
  there, and would be a different type as well.
- Slang code cannot start threads, and this proposal makes no rule about them.

Alternatives Considered
-----------------------

**Containers as reference types.** A `class ArrayList<T>` would behave like the lists of C# and
Java. It would be the only aggregate of the language that an assignment does not copy, and a
function that receives a list could not be trusted to leave it alone. Code that wants one list
with several owners can put a container in a field of a class.

**Copying the elements with every copy of the container.** This is the simplest rule that gives
value semantics, and what C++ does. Without references and moves, which Slang does not have,
every call that takes a list would copy it. Deferring the copy keeps the meaning and removes the
cost where no one changes the copy.

**Containers that are moved and not copied.** Rust makes the cost of a copy visible by requiring
`clone()`. That needs rules for values that cannot be copied and for lending a value to a
callee, which are a far larger change to the language than a library.

**Putting the containers in the core module.** They would then be visible without an `import`,
also in shader code, where they do not exist. A module of their own keeps them out of the way
of programs that cannot use them.

**The names.** `collections` is the name that Rust and Python use for the module, and C# and
Java for the namespace or framework, that holds these types. `Array` is already the name of the
fixed-size array type of the language, so the list is called `ArrayList`: a list that is stored
as an array, with constant-time access by index. `Dictionary` follows Swift and C#.

**Guaranteeing that a violated requirement ends the program.** Swift checks every index. A
guarantee would put a comparison into every access, also in the inner loops of programs that
have been tested, and would oblige every implementation to end the program in a specified way.
The proposal states the requirement on the program and recommends the check for programs that
are compiled for debugging, where the cost is welcome.

**A subscript that returns `Optional<V>`.** Swift's dictionary subscript returns an optional, so
every read handles the missing key. `tryGetValue` does that here. The subscript returns `V`, so
that `counts[key] += 1` and `table[key].add(x)` can be written, and so that reading a key that
is known to be present needs no unwrapping.

**A subscript that adds a missing key with a default value.** C++ does this for `operator[]`.
A read would then change the dictionary, and `V` would need a default value, which a class
reference does not have.

**Entries in the order of their insertion.** Python guarantees it. Keeping the order across
removals needs either time proportional to the size of the dictionary for each removal or
entries that stay behind as removed. The proposal promises only that the numbers do not move
while the dictionary is not changed in size, which is what a loop over the entries needs.

**Specified hash codes.** A program could then store hash codes or depend on the order that
they produce. Leaving them unspecified lets an implementation improve the hash functions, and
vary them between runs if collisions ever need to be made hard to provoke.

**Floating-point keys.** With the equality of the language, a `NaN` key could be added and
never found. An equality that treats all `NaN` values as one key and `0.0` and `-0.0` as equal
or not is a choice that the program should make, by writing the conformance.

**One interface for equality and another for hashing.** `IHashable` could extend an interface
that has only `equals`. The core module has `IComparable`, which has `equals` together with an
order, and a key does not need an order. Splitting equality out of `IComparable` is a change to
the core module that this proposal does not need.
