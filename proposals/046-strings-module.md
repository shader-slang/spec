SP #046: The `strings` module
=================

This proposal adds a standard module, `strings`, with what code that runs on the host needs to
work with text. The module gives `String` the operations of a text type: two strings can be
compared and concatenated, and a string can be searched, taken apart and modified. A program
reads the contents of a string through two views, `bytes` and `codePoints`, so that it says in
which unit it counts. The module adds `StringBuilder` for text that is put together piece by
piece, the interface `IFormattable` with `toString()` and the function `format` to turn values
into text, and the interface `IParsable` with `parse` to turn text into values. The proposal
also says how a string is passed to native code and received from it.

A string is a *value*, like a container of SP #045: a copy of a string has its own bytes, and a
function cannot modify a string of its caller unless the caller passes it as `inout` or `out`.
Copying a string takes constant time, because the bytes are copied only when one of the copies
is modified afterwards.

Status
------

Status: Design Review

Implementation: none yet

Author: Yong He

Reviewer: TBD

Background
----------

`String` is a type of the core module. A string literal has this type, a string has a `length`,
and a string converts to and from `NativeString`, which is the pointer to bytes that end with a
zero byte that C code expects. On host targets a string can also be made from a number. The
language has nothing else for text: a program cannot compare two strings, concatenate them,
find one in another, or read a number from one.

Code that runs on the host works with text all the time. It builds the paths of the files that
it loads, looks resources up by name, reads settings, and writes messages for a log or for the
user. A Slang program does this today by handing every string to native code.

Three observations shape the design.

**A string is a value, as the other types of Slang are.** SP #045 explains why a container is a
value whose copy is deferred: an assignment copies every other aggregate of the language, and
values are copied all the time, because a program can neither move a value nor lend it. Both
hold for a string. After `var b = a; b.append("!");` the string `a` has to be what it was, and
passing a string to a function that only reads it must not copy its bytes.

**Native code takes bytes.** The interfaces that host code calls, such as file systems, graphics
APIs and C libraries, take a pointer to bytes that end with a zero byte. A string that can be
handed to them as it is serves this code better than one that has to be converted for every
call.

**The language can express the library.** Extensions of builtin types, interfaces with static
methods and with default implementations, variadic generics, `Optional` and lambdas are enough
to declare `count.toString()`, `int.parse(text)` and `format("{} of {}", i, n)` in a module. The
compiler has to know the string type and nothing about these operations.

Related Work
------------

**Swift** has `String` as a struct with value semantics, whose storage is copied on write as
that of `Array` is. Its elements are `Character`s, which are grapheme clusters of Unicode. The
position of a character is therefore a `String.Index` and not an integer. The bytes are
reached through the `utf8` view and the code points through the `unicodeScalars` view, and
neither view can be indexed by an integer. A type gives its values a text by conforming to
`CustomStringConvertible`, whose `description` returns a `String`. `Int("42")` is an
initializer that returns an optional. `withCString` lends a pointer to the bytes of a string,
with a terminating zero, for the time of a closure.

**C++** has `std::string` as a value whose copy constructor copies the bytes right away. Its
elements are bytes without an encoding. `c_str()` returns a pointer to the bytes with a
terminating zero, which is valid until the string is modified or destroyed. `std::to_string`,
`std::from_chars` and, since C++20, `std::format` with patterns such as `"{} of {:.2f}"`
convert between values and text.

**Rust** has `String` as a value that owns bytes which are guaranteed to be valid UTF-8. A
string is moved by an assignment, a copy is an explicit `clone()`, and `&str` lends a part of
one. `bytes()` and `chars()` are iterators over the bytes and over the code points. A type
gives its values a text by implementing `Display`, whose `fmt` writes into a
formatter, and `to_string()` is defined for every such type. `format!("{} of {:.2}", i, x)`
checks its pattern against its arguments when the program is compiled. `"42".parse::<i32>()`
uses the trait `FromStr` and returns a `Result`. A Rust string has no terminating zero, so a
program converts it to a `CString` before it passes it to C code.

**C# and Java** make a string an immutable object of UTF-16 code units, and a variable holds a
reference to one. Both have a `StringBuilder` for text that grows. In C#, `ToString()` is a
method of every object and `IFormattable` adds a format string to it,
`string.Format("{0} of {1:F2}", i, x)` builds text from a pattern, `int.Parse` throws where
`int.TryParse` reports a failure through its result, and `IParsable<T>` makes parsing available
to generic code through static interface methods. Passing a string to native code marshals it,
which copies and converts it.

**Go** has `string` as an immutable sequence of bytes that is UTF-8 by convention and is not
checked: `len` counts bytes, and indexing yields a byte. A `for` loop with `range` over a string
yields code points, and U+FFFD for bytes that are not valid UTF-8. `strings.Builder` builds a
string, and the packages `strings`, `strconv` and `fmt` hold the operations.

This proposal follows Swift in making a string a value whose copy is deferred, and in giving a
string views of its bytes and of its code points and no subscript or length of its own. It
follows Go in making a string a sequence of bytes that is UTF-8 by convention, and in reading
bytes that are not valid UTF-8 as U+FFFD. The names `StringBuilder`, `IFormattable`
and `IParsable` are those of C#. The patterns of `format` are those of Rust and C++20, and
`appendTo` writes into a builder as `fmt` of `Display` writes into a formatter.

Proposed Approach
-----------------

A program imports the module and works with strings:

```slang
import slang.strings;

String describe(String name, int width, int height, float scale)
{
    return format("{}: {}x{} at {:.2}", name, width, height, scale);
}

void example()
{
    String path = "textures/stone.albedo.png";

    // Take a path apart.
    String name = path;
    if (let slash = path.lastIndexOf("/"))
        name = path.substring(slash + 1);       // "stone.albedo.png"
    let parts = name.split(".");                // a list: "stone", "albedo", "png"
    let isImage = name.endsWith(".png") || name.endsWith(".jpg");

    // Compare and modify.
    if (parts[1] == "albedo")
        name.insert(0, "srgb:");                // modifies `name` only: `path` is as it was

    // Read the contents, as bytes or as code points.
    let size = path.bytes.count;                // 25
    let first = path.bytes[0];                  // the byte of 't'
    int dots = 0;
    for (b in path.bytes)
    {
        if (b == '.')
            dots++;                             // 2 at the end
    }
    String word = "naïve";                      // six bytes: `ï` takes two
    int letters = 0;
    for (c in word.codePoints)
        letters++;                              // 5 at the end

    // Numbers to text and back.
    let width = 1024;
    String size = width.toString() + "px";      // "1024px"
    if (let value = int.parse("2048"))
        size = format("{}px", value);
    if (let value = float.parse("fast"))
    {
        // not reached: "fast" is not a number, and `parse` returned `none`
    }

    // Put a longer text together.
    StringBuilder report;
    for (int i = 0; i < parts.count; i++)
        report.appendFormat("{}: {}\n", i, parts[i]);
    let text = report.toString();
}
```

A string is a value:

```slang
String a = "left";
String b = a;           // `b` is a copy of `a`
b.append("over");       // modifies `b` only: `a` is still "left"
b.appendByte('!');      // `b` is "leftover!"
```

A type gives its values a text by writing one method:

```slang
struct Extent : IFormattable
{
    int width;
    int height;

    void appendTo(inout StringBuilder builder, String specifier)
    {
        builder.appendFormat("{}x{}", width, height);
    }
}

let extent = Extent(1920, 1080);
let label = format("output {}", extent);    // "output 1920x1080"
let text = extent.toString();               // "1920x1080"
```

A string is passed to native code as a pointer to its bytes, and bytes that native code wrote
become a string:

```slang
[DllImport("platform")]
void setWindowTitle(Ptr<void> window, NativeString title);

[DllImport("platform")]
int getClipboardText(Ptr<uint8_t> buffer, int capacity);

void example(Ptr<void> window, String project, int frame)
{
    // The pointer that `setWindowTitle` receives is valid until the call returns.
    setWindowTitle(window, format("{} - frame {}", project, frame));

    // `getClipboardText` writes into the buffer and returns the number of bytes it wrote.
    let pasted = String.create(4096, (Ptr<uint8_t> buffer, int capacity) =>
        getClipboardText(buffer, capacity));
}
```

What a programmer needs to know:

- **A string is a sequence of bytes.** The bytes of a string literal are the UTF-8 encoding of
  its characters. The operations that know about letters and spaces, such as `toUpper` and
  `trim`, know those of ASCII.
- **A program reads the contents through a view, which names the unit.** `text.bytes` is the
  bytes: `text.bytes.count` is their number, `text.bytes[i]` is one of them, and
  `for (b in text.bytes)` reads them in order. `text.codePoints` is the code points that the
  bytes encode in UTF-8, and `for (c in text.codePoints)` reads them in order. A string has no
  `length` and no subscript of its own, and it is not itself a sequence that a loop reads.
- **An index counts bytes.** The operations that take or return a position in a string, such
  as `substring` and `indexOf`, count bytes, as `text.bytes[i]` does.
- **A copy has its own bytes, and it is cheap.** Assigning a string, passing it to a function,
  returning it and storing it in a field all copy it, in constant time. A modification of a
  string is never visible through another variable.
- **A string can be modified.** `text.append(x)`, `text += "!"`, `text.insert(0, x)` and
  `text.removeRange(0, 2)` modify the string in a variable.
- **A `StringBuilder` puts a long text together.** A string does not have to keep room to
  grow, so appending to a string many times can copy its bytes each time. A builder appends in
  constant time on average, and `toString()` gives the string at the end.
- **A value has a text when its type conforms to `IFormattable`.** `value.toString()`,
  `String(value)`, `format`, and `append` of a string and of a builder take any such value.
  The builtin integer types, `float`, `double`, `bool` and `String` conform, and so do vectors
  and matrices. A struct conforms by writing `appendTo`.
- **`parse` returns an `Optional`.** `int.parse(text)` is `none` when `text` is not a number
  that an `int` can hold, so `if (let value = int.parse(text))` reads a number and handles a
  text that is not one in one step.
- **An index has to be valid.** The operations that take an index or a range of a string have
  the precondition that it is in range. A program that performs one of them with an index that
  is out of range is in error, and an implementation *should* detect the error in a program
  that is compiled for debugging ([P2]). The operations that search return an `Optional`.
- **Native code receives a pointer to the bytes.** A string converts to a `NativeString`
  without a copy. The pointer is valid until the full expression that contains the conversion
  has been evaluated, which includes the call that it is an argument of. `lendNativeString`
  gives a pointer for longer. A string that is made from a `NativeString` has a copy of the
  bytes.
- **The module exists where containers do**: on host targets, and not in shader code.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- A **string** is a value of the type `String`. It has **bytes**: a sequence of values of the
  type `uint8_t`. The **byte count** of a string is the number of its bytes, and the **empty
  string** has none.
- A **builder** is a value of the type `StringBuilder`. It has bytes as a string has.
- An **index** of a string is the number of a byte, counted from zero: it is at least zero and
  less than the byte count. A **range** of a string is given by two numbers, `start` and
  `count`. It is *valid* when `start` and `count` are at least zero and `start + count` is at
  most the byte count, and it consists of the `count` bytes from the index `start` on.
- A string `t` **occurs** in a string `s` at `i` when the range that starts at `i` and has as
  many bytes as `t` is a valid range of `s`, and its bytes are the bytes of `t`. The empty
  string occurs in `s` at every number from zero to the byte count of `s`.
- A **code point** is what the Unicode Standard calls a Unicode scalar value: an integer from
  0 to 0x10FFFF that is not in the range from 0xD800 to 0xDFFF. The **UTF-8 encoding** of a
  code point is the sequence of one to four bytes that the Unicode Standard defines for it.
  **U+FFFD** is the code point 0xFFFD, which stands for text that could not be read.
- A **view** of a string is a value of the type `String.Bytes` or `String.CodePoints` ([S2],
  [S3]).
- The **ASCII whitespace** bytes are 32 (space) and 9 to 13 (tab, line feed, vertical tab, form
  feed, carriage return). The **ASCII letters** are the bytes 65 to 90 (`A` to `Z`) and 97 to
  122 (`a` to `z`).
- A program **writes** a variable or a byte when it stores a value there without reading the
  one that was there. It **modifies** one when it reads the value and writes a part of it, or a
  value that is computed from it. These are the terms of SP #045.
- An operation **modifies a string** when it writes or modifies a part of its bytes and keeps
  the rest. These are the operations that this proposal declares `[mutating]`, and `+=`. A
  builder is modified by its `[mutating]` operations. An
  assignment to a variable of the type `String` writes the variable and modifies no string.
- **Precondition**, **postcondition** and **share** have the meaning that SP #045 gives them.
- The **text of a value** whose type conforms to `IFormattable` is the sequence of bytes that
  its `appendTo` appends for the empty specifier ([F1]).

### The module

**[M1]** The module is named `strings`. It is one of the standard modules that come with the
compiler, and a program imports it with `import slang.strings;`.

**[M2]** Every declaration of this proposal is a `public` declaration of that module, except
for what [M3] says about the core module. `split` and `join` use `ArrayList` of the module
`collections` (SP #045). A program that names that type imports `slang.collections` as well.
The views of a string conform to `IEnumerable` of SP #047.

**[M3] The core module.** `String`, string literals and the two conversions between `String`
and `NativeString` stay in the core module, and [N1] to [N3] say what the conversions do. The
proposal changes the core module in three places:

- `String` gets an initializer without parameters, and a variable of the type that is declared
  without an initial value is the empty string ([S1]). Reading such a variable is a use of an
  uninitialized variable today.
- The initializers of `String` that take a number, `String(int)`, `String(uint)`,
  `String(int64_t)`, `String(uint64_t)`, `String(float)` and `String(double)`, are removed. The
  initializer `String(value)` of this module replaces them ([F7]), so a program that uses one
  of them imports the module.
- The members `length` and `getLength()` of `String` are removed. `text.bytes.count` of this
  module is the number of bytes of a string ([S2]), so a program that reads the number
  imports the module. `NativeString` keeps its `length`.

A program that does not import the module is not affected in any other way.

### Strings are values

**[V1] Copies.** A string is copied wherever a value of a struct type is: when a variable is
initialized or assigned, when an argument is passed to an ordinary (`in`) parameter, when a
result is returned, and when a value is stored in a field, in an element of an array, or in a
container. Right after the copy, the two strings have the same bytes. From then on, an
operation on one of them has no effect on the bytes of the other. The same holds for a
builder. What [V2] of SP #045 lists for a container follows for a string and for a builder in
the same way: a function modifies a string of its caller only through an `inout` parameter,
and a string in a field of an object of a class is not copied when a reference to the object
is.

**[V2] Bytes.** Every value of `uint8_t` can be a byte of a string, including zero. The bytes
of a string literal are the UTF-8 encoding of the characters that the literal denotes. No
operation of this proposal requires that the bytes of a string are valid UTF-8, and none
changes a byte in order to make them so. `codePoints` reads the bytes as UTF-8, and [S3] says
what it yields for bytes that are not.

**[V3] A string is not a constant.** In a program that is compiled for one of the targets of
[T1], it is an error to declare a `static const` variable whose type is `String` or
`StringBuilder`, or contains one of them, as a struct with a field of the type `String` does.
The rule is the one that [V6] of SP #045 states for a container, and it holds for the same
reason: on these targets the bytes of a string are created when the program runs, also when the
string is made from a string literal. A string literal can be written wherever a string is
needed, a `static` variable that is not `const` can hold a string, and a constant text has
the type `StringLiteral` of SP #048, which converts to a string where one is needed:

```slang
static const String title = "viewer";           // error
static const StringLiteral name = "viewer";     // a constant text (SP #048)
static String lastMessage = "";                 // a string that the program replaces
```

### What operations cost

**[C1]** Copying a string or a builder takes constant time, whatever its byte count.

**[C2]** Reading `isEmpty`, `bytes` and `codePoints` of a string, reading `count` and a byte
of `bytes`, and converting a string to a `NativeString` ([N3]) take constant time. Neither a
view nor the conversion copies the bytes. Each step of a loop over `bytes` or over
`codePoints` takes constant time, so such a loop takes time proportional to the byte count.

**[C3]** An operation that modifies a string may take time proportional to the byte count of
the string, whether or not the string shares its bytes with another: a string does not have to
keep room for more bytes than it has. A loop that appends to a string `n` times can therefore
take time proportional to the square of `n`, and a program that puts a long text together uses
a builder.

**[C4]** `append`, `appendByte`, `appendCodePoint` and `appendFormat` of a builder take
constant time for each byte that they append, on average over a sequence of calls, as
`append` of a list does. A builder shares its bytes as a list shares its elements, and [C2]
and [C3] of SP #045 hold for it.

**[C5]** The proposal does not say what the other operations cost, nor what it costs to
evaluate a string literal: an implementation may copy the bytes of a literal each time the
literal is evaluated.

### `String`

`String` is declared in the core module. The module adds these members and operators:

```slang
extension String : IComparable
{
    public property bool isEmpty { get; }

    public property Bytes bytes { get; }                                // [S2]
    public struct Bytes : IEnumerable<uint8_t>
    {
        public property int count { get; }
        public __subscript(int index) -> uint8_t { get; }
    }

    public property CodePoints codePoints { get; }                      // [S3]
    public struct CodePoints : IEnumerable<uint>
    {
    }

    public String substring(int start, int count);
    public String substring(int start);

    public bool contains(String text);
    public bool startsWith(String prefix);
    public bool endsWith(String suffix);
    public Optional<int> indexOf(String text, int start = 0);
    public Optional<int> lastIndexOf(String text);

    [mutating] public void append<T : IFormattable>(T value);
    [mutating] public void appendByte(uint8_t value);
    [mutating] public void appendCodePoint(uint value);
    [mutating] public void insert(int index, String text);
    [mutating] public void removeRange(int start, int count);
    [mutating] public void clear();

    public String replace(String oldText, String newText);
    public String trim();
    public String trimStart();
    public String trimEnd();
    public String toUpper();
    public String toLower();

    public ArrayList<String> split(String separator);
    public static String join(String separator, ArrayList<String> parts);

    public __init<T : IFormattable>(T value);                           // [F7]

    public TResult lendNativeString<TResult, TFunc : IFunc<TResult, NativeString>>(
        TFunc body);                                                    // [N4]
    public static String fromBytes(Ptr<uint8_t> bytes, int count);      // [N5]
    public static String create<TFunc : IFunc<int, Ptr<uint8_t>, int>>(
        int capacity, TFunc body);                                      // [N6]
}

public String operator+(String left, String right);
public void operator+=(inout String left, String right);
```

**[S1] The empty string.** `String()` and `""` are the empty string, and so is a variable of
the type that is declared without an initial value. `isEmpty` returns whether the string has
no bytes.

**[S2] `bytes`.** `text.bytes` is a view of the bytes of the string, of the type
`String.Bytes`. A view is a value: it has the bytes that the string had when the program read
the property, and a modification of the string afterwards has no effect on it ([V1]).

- `count` is the byte count, as an `int`.
- `bytes[index]` has the precondition that `index` is at least zero and at most `count`. It
  returns the byte at `index` when `index` is less than `count`. It returns zero when `index`
  is `count`: the bytes of a string are followed by a zero byte, which is what native code
  expects after them ([N3]), and the view shows that byte. `count` does not count it.
- The view conforms to `IEnumerable<uint8_t>` (SP #047), so `for (b in text.bytes)` runs once
  for each byte of the string, in order. The loop does not run for the zero byte after them.

A program cannot write a byte through the view. The type of a character literal such as `'/'`
is an integer type, and the literal converts to `uint8_t`, so `text.bytes[i] == '/'` and
`text.appendByte('/')` are written as they are in C.

**[S3] `codePoints`.** `text.codePoints` is a view of the code points that the bytes of the
string encode in UTF-8, of the type `String.CodePoints`. It is a value as `bytes` is. The view
conforms to `IEnumerable<uint>` (SP #047) and has no other members: a program reads the code
points with a loop, from the first to the last.

The loop reads the bytes of the string from the beginning. Where the bytes that come next are
the UTF-8 encoding of a code point, the loop yields that code point and goes on with the byte
after them. Bytes that are not part of such an encoding yield U+FFFD: one U+FFFD stands for
one or more of these bytes that follow one another, and for how many is unspecified. For a
string whose bytes are valid UTF-8 the loop therefore yields the code points of the text, and
for any other string the number of code points that it yields is unspecified.

```slang
String word = "naïve";              // six bytes: `ï` is the bytes 0xC3 and 0xAF
for (b in word.bytes) { }           // runs six times
for (c in word.codePoints) { }      // runs five times: the third `c` is 0xEF
```

**[S4] `substring`.** `text.substring(start, count)` has the precondition that `start`,
`count` is a valid range of the string. It returns a string that has the bytes of that range.
`text.substring(start)` returns the bytes from `start` to the end: it is
`text.substring(start, text.bytes.count - start)`, with the precondition that `start` is at
least zero and at most the byte count. A range counts bytes, so it can end between the bytes
of one code point. The result is then a string like any other ([V2]).

**[S5] Searching.** The following operations look for occurrences of one string in another.

- `text.contains(other)` returns whether `other` occurs in `text`.
- `text.startsWith(prefix)` returns whether `prefix` occurs in `text` at zero.
- `text.endsWith(suffix)` returns whether `suffix` occurs in `text` at the byte count of
  `text` minus the byte count of `suffix`. It returns `false` when `suffix` has more bytes
  than `text`.
- `text.indexOf(other, start)` has the precondition that `start` is at least zero and at most
  the byte count of `text`. It returns the lowest number that is at least `start` and at which
  `other` occurs in `text`, or `none` when there is no such number. `start` is zero when the
  call does not give it.
- `text.lastIndexOf(other)` returns the highest number at which `other` occurs in `text`, or
  `none` when `other` does not occur.

The empty string occurs everywhere: `contains`, `startsWith` and `endsWith` return `true` for
it, `indexOf` returns `start`, and `lastIndexOf` returns the byte count of `text`.

**[S6] `append`, `appendByte` and `appendCodePoint`.** `text.append(value)` adds the text of
`value` ([F1]) after the last byte of the string. When `value` is a string, it adds the bytes
of `value`. `text.appendByte(value)` adds one byte. `text.appendCodePoint(value)` has the
precondition that `value` is a code point, and adds the bytes of its UTF-8 encoding. A loop
that appends every code point of `text.codePoints` to an empty string makes a string with the
bytes of `text` when those are valid UTF-8.

**[S7] `insert`.** `text.insert(index, other)` has the precondition that `index` is at least
zero and at most the byte count. Afterwards `other` occurs in the string at `index`, and the
bytes that were at `index` and after it follow in their old order. With `index` equal to the
byte count it appends.

**[S8] `removeRange` and `clear`.** `text.removeRange(start, count)` has the precondition that
`start`, `count` is a valid range of the string. It removes the bytes of that range, and the
bytes after them keep their order. `text.clear()` removes all bytes.

**[S9] `replace`.** `text.replace(oldText, newText)` has the precondition that `oldText` is
not empty. It returns a string in which every occurrence of `oldText` is replaced by
`newText`, and leaves `text` as it is. The occurrences are found from the beginning of `text`:
after an occurrence, the search goes on after the last byte of that occurrence, so the
occurrences that are replaced do not overlap, and the bytes of `newText` are not searched.

**[S10] Trimming.** `text.trim()` returns the string without the ASCII whitespace bytes at its
beginning and at its end. `trimStart()` removes those at the beginning only, and `trimEnd()`
those at the end only. Each returns the empty string when every byte is ASCII whitespace.

**[S11] Case.** `text.toUpper()` returns the string in which each of the bytes 97 to 122 (`a`
to `z`) is replaced by the byte that is 32 less (`A` to `Z`). `text.toLower()` replaces each of
the bytes 65 to 90 by the byte that is 32 more. Every other byte stays as it is, including the
bytes of a character that is not in ASCII.

**[S12] `split`.** `text.split(separator)` has the precondition that `separator` is not empty.
It finds the occurrences of `separator` in `text` as `replace` finds those of `oldText` ([S9]),
and returns the *parts* of `text` in order: the bytes before the first occurrence, the bytes
between each two occurrences that follow one another, and the bytes after the last occurrence.
For `n` occurrences the list has `n + 1` parts, and a part can be empty. When `separator` does
not occur, the list has one element, which is `text`.

**[S13] `join`.** `String.join(separator, parts)` returns the elements of `parts` in order,
with `separator` between each two that follow one another. It returns the empty string for an
empty list. `String.join(separator, text.split(separator))` is `text`.

**[S14] Comparison.** `String` conforms to `IComparable` of the core module, so the operators
`==`, `!=`, `<`, `<=`, `>` and `>=` of the core module compare two strings. Two strings are
equal when they have the same byte count and the same byte at every index. The order is that
of a dictionary over the bytes as unsigned numbers: at the first index at which two strings
differ, the string with the smaller byte is less, and a string that occurs at zero in a
longer string is less than the longer one. Two strings are equal exactly when they are
identical in the sense of `IHashable` ([H3] of SP #045).

**[S15] Concatenation.** `left + right` returns the string that has the bytes of `left`
followed by the bytes of `right`. `left += right` modifies `left`: it does what
`left.append(right)` does. Both operands are strings. A value of another type is not converted
for them: a program writes `"n = " + n.toString()` or `format("n = {}", n)`.

### `IFormattable`

```slang
public interface IFormattable
{
    void appendTo(inout StringBuilder builder, String specifier);

    String toString()
    {
        StringBuilder builder;
        appendTo(builder, "");
        return builder.toString();
    }
}
```

**[F1]** A type conforms to `IFormattable` to give its values a text.
`value.appendTo(builder, specifier)` adds bytes after the last byte of `builder`. A type may
offer more than one form of text, and `specifier` chooses among them. Every conformance accepts
the empty specifier, which chooses the form that is called *the text of* the value.

**[F2] `toString`.** `value.toString()` returns the text of `value` as a string. The interface
provides the method (SP #030), so a conformance writes `appendTo` only.

**[F3] Conditions on a conformance.** Every operation of this proposal that takes a value of a
type that conforms to `IFormattable` has the precondition that the conformance meets these
conditions:

- `appendTo` only adds bytes after the last byte of the builder: the bytes that the builder
  had before are its first bytes afterwards;
- when the conformance writes `toString` itself, the method returns the text of the value.

A conformance may give `appendTo` a precondition on `specifier`, as the conformances of [F5]
do.

**[F4] Conformances that the module provides.**

- Every builtin integer type conforms. The text of an integer is its decimal digits without a
  leading zero, with `-` before them when the integer is negative. The text of zero is `0`.
- `float` and `double` conform. The text of a number that is not finite is `inf`, `-inf` or
  `nan`. The text of a finite number denotes a decimal number, with `-` before it when the
  sign of the number is negative. It is the decimal number with the fewest digits for which
  `parse` of the same type returns the number ([I4]), not counting zeros at its beginning and
  at its end: the text of the `float` that is nearest to 0.1 denotes 0.1, and not
  0.100000001. How the decimal number is written is unspecified: the text may have an
  exponent, which is written with `e`, and the text of `1.0` may be `1` or `1.0`.
- `bool` conforms. The text is `true` or `false`.
- `String` conforms. The text of a string is its bytes.
- `StringLiteral` of SP #048 conforms. The text of a string constant is its text. A string
  literal that is an argument of `format` or of `append` is a string constant in a module of
  Slang 202c ([C1] of SP #048), and it is formatted as a string with the same bytes is.
- A vector type conforms when its element type does. The text is `(`, the texts of the
  elements in order with a comma and a space between each two, and `)`: `(1, 2, 3)`.
- A matrix type conforms when its element type does. The text is that of a vector whose
  elements are the rows: `((1, 0), (0, 1))`.

**[F5] Specifiers of these conformances.** The conformances of `bool`, `String` and
`StringLiteral` have the precondition that the specifier is empty. A vector and a matrix
format each element with the specifier that they are given. A specifier of an integer type,
of `float` or of `double` has up to three parts, in this order, each of which may be left
out:

```
[[0]width] [.precision] [x | X]
```

- `width` is a decimal number that does not begin with `0`. When the text has fewer bytes than
  `width`, spaces are added before it until it has that many.
- A `0` before `width` adds the digit `0` instead of the spaces, after the sign if the text
  has one. It has no effect on `inf`, `-inf` and `nan`.
- `.precision` is allowed for `float` and `double` only, and `precision` is a decimal number.
  The text of a finite number is then the decimal number with exactly `precision` digits after
  the decimal point that is nearest to it, without an exponent. When two such numbers are
  equally near, which of them is chosen is unspecified. With a precision of zero the text has
  no decimal point.
- `x` and `X` are allowed for integer types only. The text is then written with the digits of
  base 16, `x` with `a` to `f` and `X` with `A` to `F`, and without a prefix. The text of a
  negative integer has the digits of its two's complement representation in the size of its
  type and no sign: the text of the `int` -1 is `ffffffff`.

The conformances have the precondition that the specifier has this form.

| Expression                        | Result       |
| --------------------------------- | ------------ |
| `format("{}", 255)`               | `255`        |
| `format("{:x}", 255)`             | `ff`         |
| `format("{:08X}", 255)`           | `000000FF`   |
| `format("{:6}", -42)`             | `   -42`     |
| `format("{:06}", -42)`            | `-00042`     |
| `format("{:.2}", 3.14159)`        | `3.14`       |
| `format("{:8.3}", 2.5)`           | `   2.500`   |
| `format("{}", true)`              | `true`       |
| `format("{:.1}", float2(1, 2.5))` | `(1.0, 2.5)` |

**[F6] Where a text is used.** `append` of a string ([S6]) and of a builder ([B3]), the
initializer `String(value)` ([F7]) and the arguments of `format` and `appendFormat` ([R1])
accept a value of any type that conforms to `IFormattable`.

**[F7] `String(value)`.** `String(value)` is `value.toString()`.

### `StringBuilder`

```slang
public struct StringBuilder
{
    public __init();

    [mutating] public void append<T : IFormattable>(T value);
    [mutating] public void appendByte(uint8_t value);
    [mutating] public void appendCodePoint(uint value);
    [mutating] public void appendFormat<each T : IFormattable>(
        String pattern, expand each T arguments);
    [mutating] public void clear();

    public String toString();
}
```

**[B1]** `StringBuilder()` is a builder without bytes, and so is a variable of the type that
is declared without an initial value.

**[B2]** A builder is a value ([V1]). A program reads the bytes of a builder through the
string that `toString()` returns ([B6]).

**[B3] `append`, `appendByte` and `appendCodePoint`.** `builder.append(value)` does what
`value.appendTo(builder, "")` does: it adds the text of `value` after the last byte of the
builder. `builder.appendByte(value)` adds one byte. `builder.appendCodePoint(value)` has the
precondition that `value` is a code point, and adds the bytes of its UTF-8 encoding.

**[B4] `appendFormat`.** `builder.appendFormat(pattern, arguments)` adds the bytes of the
string that `format(pattern, arguments)` returns ([R1]), and has the preconditions of
`format`.

**[B5] `clear`.** `builder.clear()` removes all bytes.

**[B6] `toString`.** `builder.toString()` returns a string that has the bytes of the builder,
and leaves the builder as it is. The string is a value of its own: an operation on the builder
afterwards has no effect on it.

### `format`

```slang
public String format<each T : IFormattable>(String pattern, expand each T arguments);
```

**[R1]** `format(pattern, arguments)` returns the bytes of `pattern`, in which each
*replacement field* is replaced by a text of one of the arguments. A call has any number of
arguments, and the type of each conforms to `IFormattable`. The arguments are numbered from
zero in the order of the call.

**[R2] Patterns.** A pattern is read from its beginning:

- `{{` stands for the byte `{`, and `}}` stands for the byte `}`.
- A replacement field begins with `{` and ends with the next `}`. Between them it has, in this
  order and each of them optional, the number of an argument in decimal digits, and `:`
  followed by a specifier. The specifier is the bytes between `:` and `}`, and it contains
  neither `{` nor `}`.
- Every other byte stands for itself.

**[R3] Which argument a field refers to.** A field that has a number refers to the argument
with that number. A field without a number refers to the argument that follows the one to
which the previous field without a number referred, and the first such field refers to
argument zero. A field with a number has no effect on the fields without one:
`format("{} {0} {}", a, b)` is the text of `a`, the text of `a` and the text of `b`, with a
space between them.

**[R4]** A replacement field is replaced by the bytes that
`argument.appendTo(builder, specifier)` adds for the argument that the field refers to, with
the specifier of the field, or with the empty specifier when the field has none.

**[R5] Preconditions.** `format` has the preconditions that `pattern` has the form of [R2],
so that every `{` and every `}` in it is part of `{{`, of `}}` or of a replacement field; that
every field refers to an argument of the call; and that the specifier of every field meets the
precondition of the `appendTo` that receives it. An argument to which no field refers is not
an error: it is ignored.

### `IParsable`

```slang
public interface IParsable
{
    static Optional<This> parse(String text);
}
```

**[I1]** A type conforms to `IParsable` when a text can denote one of its values.
`T.parse(text)` returns the value that `text` denotes, or `none` when `text` denotes no value
of `T`. It has no precondition: a text that is not a value is an expected result, and not an
error in the program. The method is static, so a program writes `int.parse(text)`, and a
generic function with a parameter `T : IParsable` writes `T.parse(text)`.

**[I2] The whole text.** `parse` returns a value only when all the bytes of `text` denote it.
The conformances of this proposal skip nothing: a text with a space before or after the
number, or with any other byte that is not part of it, gives `none`. A program that reads a
number from a longer text takes the part with `substring` or `trim` first.

**[I3] Conformances that the module provides.**

- Every builtin integer type conforms. The text is an optional `+` or `-` followed by one or
  more decimal digits. The result is the integer that the text denotes when the type can hold
  it, and `none` when it cannot. A text in another base, or with a prefix such as `0x`, gives
  `none`.
- `float` and `double` conform. The text is an optional `+` or `-` followed by a decimal
  number, by `inf`, or by `nan`. A decimal number has one or more digits, among which there
  may be one decimal point, and may be followed by an exponent: `e` or `E`, an optional `+` or
  `-`, and one or more digits. The result for a decimal number is the value of the type that
  is nearest to it, and an infinity when the number is too large for the type. When two values
  are equally near, which of them is the result is unspecified. The result for `inf` is an
  infinity with the sign of the text, and the result for `nan` is a `NaN`.
- `bool` conforms. The texts are `true` and `false`.
- `String` conforms. Every text denotes a string, which is the text itself, so that generic
  code can read a string as it reads a number.

**[I4] A text that is written can be read.** For every value `v` of a builtin integer type,
of `float`, of `double`, of `bool` and of `String`, `parse` of the type of `v` returns `v` for
`v.toString()`. For a `NaN` it returns a `NaN`, which need not have the same bits.

### Native code

**[N1] `NativeString`.** `NativeString` is a type of the core module. A value of it is a
pointer to bytes that end with a byte of zero, in memory that the language does not manage. It
is the type that C code calls `const char*`. The core module has an implicit conversion from
`String` to `NativeString` and one from `NativeString` to `String`, and this proposal says
what they do.

**[N2] From a `NativeString` to a string.** `String(pointer)`, and the implicit conversion,
have the precondition that `pointer` is null or points to bytes that end with a byte of zero.
The result is a string that has copies of the bytes before the first byte of zero, and the
empty string when `pointer` is null. The string does not refer to the memory of `pointer`
afterwards: native code can change or free that memory without an effect on the string.

**[N3] From a string to a `NativeString`.** `NativeString(text)`, and the implicit
conversion, give a pointer to memory that holds the bytes of the string, followed by a byte of
zero. The conversion does not copy the bytes ([C2]).

The pointer is valid until the full expression that contains the conversion has been evaluated
([L7] of SP #042). When the conversion is an argument of a call, the pointer is therefore
valid until the call returns. For that time the bytes that it points to do not change,
whatever the program does with the variable that the string was read from. A program must not
use the pointer afterwards, and it must not write through it at any time. In the following
function the first use is valid and the second is not:

```slang
[DllImport("platform")]
void writeLog(NativeString message);

void show(String text)
{
    writeLog(text);             // the pointer is valid during the call

    NativeString kept = text;   // the pointer is valid until this statement completes
    writeLog(kept);             // not valid
}
```

A string may contain a byte of zero ([V2]). Native code that reads the pointer as a text that
ends with a byte of zero then sees the bytes before the first one.

**[N4] `lendNativeString`.** `text.lendNativeString(body)` calls `body` with a pointer as
[N3] describes it, and returns what `body` returns. The pointer is valid until `body` returns.
For that time the bytes that it points to do not change, whatever `body` does with the
variable that holds the string. A program must not use the pointer after `body` has returned.

```slang
let handle = name.lendNativeString((NativeString label) =>
{
    var description = LabelDescription();
    description.label = label;              // the native struct has a `const char*` field
    return createLabel(description);
});
```

**[N5] `fromBytes`.** `String.fromBytes(bytes, count)` has the preconditions that `count` is
at least zero and that `bytes` points to `count` bytes that the program can read. It returns a
string that has copies of those bytes. A byte of zero among them is copied like any other.

**[N6] `create`.** `String.create(capacity, body)` has the precondition that `capacity` is at
least zero. It calls `body` with a pointer to `capacity` bytes, which are all zero, and with
`capacity`. `body` can write those bytes through the pointer, and can pass the pointer to
native code that does. The number that `body` returns has to be at least zero and at most
`capacity`: this is a precondition of `create`. The result is a string that has the first
bytes of the buffer, as many as `body` returned. The pointer is valid until `body` returns.

**[N7] Signatures.** `String` can be the type of an ordinary (`in`) parameter of a function
that is imported from native code (`[DllImport]`), of a function that is exported to native
code (`[DllExport]`), and of a method of a COM interface. Native code sees such a parameter as
a `const char*`:

- when Slang code calls native code, the argument is converted as [N3] says, and the pointer
  is valid until the call returns;
- when native code calls Slang code, the parameter is a string that is made from the pointer
  as [N2] says, before the body of the function runs.

It is an error when `String` is the type of the result or of an `out` or `inout` parameter of
such a function or method, or a part of the type of a parameter or of the result, as a field
of a struct is. Such a signature uses `NativeString`, and the program converts: who frees the
memory of a text that native code returns, and when, differs from one native interface to
another, and the program is the one that knows. These are the rules that the language has
today, and this proposal keeps them.

### Errors in the program

**[P1]** A program is in error when it performs an operation whose precondition is false
([S2], [S4], [S5], [S6], [S7], [S8], [S9], [S12], [B3], [F3], [F5], [R5], [N2], [N5], [N6]),
and when it
uses a pointer after the time for which [N3], [N4] or [N6] says that it is valid, or writes
through a pointer of [N3] or [N4]. This proposal does not guarantee what happens then.

**[P2]** An implementation *should* detect a false precondition of [S2], [S4], [S5], [S6],
[S7], [S8], [S9], [S12], [B3], [F5] or [R5], and a result of `body` that is out of range
([N6]), in a
program that is compiled for debugging, and *should* then end the program with a message that
names the operation, rather than go on. It *should not* spend time on the checks in a program
that is not compiled for debugging. *Should* and *should not* have the meaning that
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119.html) gives them: they are recommendations
to an implementation, and not guarantees that a program can rely on.

### Targets

**[T1]** A string that a program computes keeps its bytes on the heap, as a container keeps
its contents. The declarations of this proposal are available on the targets on which the
containers of SP #045 are, which are the CPU host targets. It is an error to use one of them
in code that is compiled for another target.

**[T2]** The proposal does not change how the type `String` and string literals can be used
in code that is compiled for another target. SP #048 says what `String` means in such code:
it stands for the type `StringLiteral` of that proposal, a text that is known when the program
is compiled.

### What this proposal leaves out

Each item below is left out to keep this proposal small, and not because it is unwanted. Later
proposals can add them.

- Unicode beyond code points. The module has no operation on the characters that a reader
  sees, does not check that a string is valid UTF-8, and changes the case of ASCII letters
  only. It has no conversion to and from UTF-16, which some native interfaces take.
- Random access to the code points of a string, their number, and the index of the byte at
  which a code point begins.
- Writing a byte of a string at an index, and reading the bytes of a builder without making a
  string.
- A part of a string that shares the bytes of the string. `substring` and `split` return
  strings that have bytes of their own.
- Syntax for a string literal with values inside it, and a check of the pattern of `format`
  against its arguments when the program is compiled.
- Further forms of text: a width and an alignment for a string, an exponent or a sign on
  request, digits in groups, and integers in a base other than 10 and 16. `parse` of an
  integer in base 16.
- Conformances to `IFormattable` and `IParsable` of `half`, of enum types, and of pointer,
  array, tuple and `Optional` types and the containers. A conformance to `IFormattable` that
  the compiler writes for a struct from its fields, as it writes one to `IHashable`.
- Regular expressions, and comparisons and conversions that depend on a language or a region.
- Writing text to the console or to a file.
- A `static const` variable of the type `String` whose initial value is a string literal
  ([V3]). SP #048 has the type `StringLiteral` for a constant text.
- `String` as the result or as an `out` parameter of a native function ([N7]).
- A choice of allocator, as for the containers.
- Strings in shader code ([T2]), which are the subject of SP #048.
- Access from more than one thread. What SP #045 says about a container holds for a string
  and for a builder: a program must not hand one, or a copy of one, to another thread.

Alternatives Considered
-----------------------

**Strings that cannot be modified.** C#, Java and Go have no operation that changes a string:
a program computes a new string and assigns it. Every other value of Slang can be modified
through the variable that holds it, and SP #045 gives containers the same property. A string
that could not be modified would be the exception, and `text.removeRange(0, 2)` would have to
be written as an assignment of a new string to the variable. The operations that
modify a string add nothing to what a string means: each is equivalent to an assignment of a
new string to the variable. They let an implementation reuse the memory of a string that
shares its bytes with no other.

**A subscript and a length of the string itself.** The core module has `text.length` today,
which counts bytes, and `text[i]` could be a byte beside it, as in Go and C++. Other
languages give the same two expressions another unit: UTF-16 code units in C# and Java, code
points in Python, and characters in Swift. A reader cannot tell from `text.length` what is
counted, and code that assumes the wrong unit works for ASCII text and goes wrong for other
text without a diagnostic. With the views, the unit is written where the contents are read:
`text.bytes.count` counts bytes, and a loop over `text.codePoints` reads code points. For the
same reason a string is not itself a sequence: `for (x in text)` would not say what `x` is.

**Random access to code points.** `text.codePoints[i]` and `text.codePoints.count` would let
a program treat a string as an array of code points. A code point takes one to four bytes in
UTF-8, so the `i`-th code point is found only by reading the bytes before it. The subscript
would take time proportional to `i`, and a loop that counts from zero to `count` and reads
`codePoints[i]` would take time proportional to the square of the byte count, while it looks
like a loop over an array. An implementation can make the subscript fast only by storing
more. It can store four bytes for every code point, and then a string can no longer be handed
to native code without a copy ([N3]). Or it can keep a table of positions beside the bytes,
which has to be built for every string that is indexed and again after the string is
modified. Swift, Rust and Go do not have the subscript for these reasons. A loop over the
view takes constant time for each code point ([C2]), and a program that needs random access
copies the code points into a list once.

**Characters as the unit.** Swift's elements are the characters that a reader sees, which can
consist of several code points. Finding them needs tables of Unicode in the module, and the
result changes from one version of Unicode to the next. The text that host code works with is
mostly names, paths and the formats of files and tools, for which the bytes of ASCII carry
the structure, and UTF-8 keeps every byte of an ASCII character distinct from the bytes of
other characters. Searching, splitting and comparing by bytes is therefore correct for UTF-8
text, and the operations that take a position count bytes, the only unit in which every
position is reached in constant time. What is not correct is taking a range that cuts a code
point in two, and changing the case of letters outside ASCII, which the module does not
attempt.

**An error for bytes that are not valid UTF-8.** A loop over `codePoints` could have the
precondition that the bytes are valid UTF-8, or yield an `Optional`. A program that reads a
text from a file or from native code would then have to check every string before it looks at
its code points. U+FFFD is what the Unicode Standard recommends to a reader that goes on, and
what a loop of Go yields. The proposal does not say how many U+FFFD a run of such bytes gives
([S3]), because the practices differ and a program has no use for the number.

**Requiring valid UTF-8.** Rust guarantees that a string is valid UTF-8. Every string that
comes from native code or from a file would then have to be checked, and the conversion could
fail. Names of files, for one, are not always valid UTF-8, and a program has to be able to
pass them on unchanged.

**UTF-16.** C#, Java and some native interfaces use UTF-16. A string of UTF-16 code units
would have to be converted for every call of an interface that takes bytes, which most of the
interfaces that Slang host code calls do.

**Putting the operations into the core module, or into `collections`.** The operations would
be visible in shader code, where they do not exist, if they were in the core module. The
module `collections` holds containers, and formatting and parsing are a different subject.
`strings` uses `ArrayList` for `split` and `join`, so it is a module that imports
`collections`, and not the other way round.

**`parse` that throws.** SP #026 gives the language errors that a function throws, and
`int.parse` could throw one. A text that is not a number is the ordinary case for code that
reads settings or the input of a user, and `if (let value = int.parse(text))` handles it
without a `do` and `catch` around the call. A function that throws an error with a message for
the user can be written on top of `parse`.

**An interface with `toString()` only.** `description` of Swift and `ToString()` of C# and
Java return a string. A value whose text contains the texts of other values then makes a
string for each of them and copies it into its own. `appendTo` writes into the builder of the
caller, so a text is written once however deeply the values are nested, and `toString()` comes
with the interface.

**Patterns in the style of `printf`.** A pattern such as `"%d of %s"` repeats the type of
each argument, and a pattern that names the wrong type is an error that the language cannot
see. In `format` the type of the argument chooses the conformance, and the pattern says only
where the text goes and in which form.

**`+` for a string and a value of another type.** `"n = " + n` is convenient, and Java and C#
allow it. It needs an implicit conversion from every formattable type to `String`, or
overloads of `+` that compete with those of the numeric types. `format` and `toString()` say
the same with a few more characters.

**A string with room to grow.** A string could keep unused room after its bytes, as a list
does, so that `append` takes constant time on average, and a builder would not be needed. The
proposal does not require it ([C3]) and does not rule it out: how a string stores its bytes is
not part of this proposal. A program that depends on the cost of appending uses a builder,
whose cost the proposal states ([C4]).

**A pointer that is valid for as long as a variable holds the string.** `c_str()` of C++ is
valid until the string is modified or destroyed, and [N3] could say the same of the variable
that the string was read from. The rule would depend on which variable, field or temporary a
string was read from, which is easy to get wrong in a language that copies values freely, and
it would forbid an implementation to release a variable after its last use. [N3] gives the
time that every use as an argument needs, and [N4] gives a longer time to a program that asks
for it.

**Strings as results and `out` parameters of native functions.** A native function that
returns a text returns a pointer, and each interface has its own rule for who frees the
memory: the caller with a particular function, the callee at some later call, or nobody. A
conversion that the compiler inserts could not know the rule. The program receives a
`NativeString`, converts it ([N2]) and frees the memory as the interface requires.

**Keeping `length` in the core module.** Removing `length` and `getLength()` from `String`
breaks host code that reads them ([M3]). Keeping them would leave the question of the unit
open in the one expression that programs write most often, and a program would have two
spellings for the number of bytes. The replacement is mechanical: `text.length` becomes
`text.bytes.count`. Shader code does not read the length of a string (SP #048).

**The names.** `bytes` and `codePoints` name what the views contain, and `count` is the name
that a list has for the number of its elements. `StringBuilder`, `IFormattable` and
`IParsable` are the names of C#, and `format` is the name of Python, Rust and C++. `append` is
the name that a list has for the same operation. `lendNativeString` follows
`lendElementPointer` of SP #045.
