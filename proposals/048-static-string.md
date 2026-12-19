SP #048: `StaticString`, and `String` in device code
=================

This proposal adds the type `StaticString` to the core module. The value of a `StaticString`
is always the text of a string literal of the program: a string literal makes a *static
string*, and nothing else does. `getStringHash` takes a static string, a static string can be
a `static const` variable, a parameter, a default argument, a result, a field and an element
of an array, and it converts to `String` and to `NativeString`. The type is available in every
language version and for every target, and it is the type of a string literal.

Status
------

Status: Design Review

Implementation: [PR 15304](https://github.com/shader-slang/slang/pull/15304), without the
deprecation of [G2]

Author: Yong He

Reviewer: TBD

Background
----------

The type `String` has no clear position in the language today. It is overloaded with two
meanings, and the target that the code is compiled for decides which one applies.

**On a CPU, a `String` is a string that is allocated on the heap when the program runs.** Code
that an application runs on a CPU, which this proposal calls *host code*, reads a string from
a file, receives it from native code or builds it from other strings. The length of such a
string is known only when the program runs, and its bytes are on the heap. SP #046 gives this
string the operations of a text type.

**On a GPU, a `String` is only the id of a static string.** General-purpose heap allocation is
neither generally available on GPU platforms nor cheap enough for the language to offer
library types that rely on it to GPU device code at present. Code that runs on a GPU device,
which this proposal calls *device code*, therefore has no string that it builds when it runs.
It uses a string for one purpose: `getStringHash` turns a string literal into an integer when
the program is compiled, and the program that runs works with the integer. The application
asks the compiler for the texts of the literals that a program hashes, and turns an integer
that the device code wrote back into text. Helpers for debugging and logging are written this
way:

```slang
void print<T : IPrintable>(String message, T value)
{
    writeRecord(getStringHash(message), value);
}

static const String kStage = "lighting";

void shade(float3 radiance)
{
    print("radiance", radiance);
    print(kStage, 1);
}
```

The type of `message` is `String`, but `message` is no string: it has no bytes and no length,
and the function compiles only when the argument of every call leads back to a string literal.
For a string that it cannot trace back, the compiler reports that `getStringHash` can only be
called when its argument is statically resolvable to a string literal.

**The overloading stands in the way of extending the language.** A host target cannot support
`String` cleanly while the same type also has to be the id of a literal in device code:

- A string of the host needs operations, from its length to searching, concatenation and
  formatting (SP #046). Each of them is a member of `String` that does not exist in device
  code, and the type does not say so.
- A string of the host owns bytes that are created when the program runs, so it cannot be a
  `static const` variable ([V3] of SP #046). In device code, `static const String` is the
  ordinary way to name a text. The same declaration has to be valid for one target and an
  error for another.
- That a string in device code has to lead back to a literal is a rule of no type. The
  signature `int tag(String name)` is the same for a function that hashes `name`, which
  cannot take a string that the program built, and for a function that can.
- Host code has static strings of its own: the names of the values of an enumeration, the
  categories of a log, the keys of a table that is written into the program. Such a text
  never changes and exists for as long as the program runs, so a program should be able to
  keep it in a constant, in a table and in a field without allocating a string. No type says
  that today: a `String` owns bytes that the program allocates, and a `NativeString` is any
  pointer that native code hands to the program.

This proposal paves the way for proper support of strings in the language. It gives the static
string a type of its own, which leaves `String` with one meaning: the heap-allocated string of
a CPU. SP #046 and later proposals can then define and extend that type without regard to
what device code can do with it.

Related Work
------------

**Swift** has `StaticString` beside `String`, as the type of a text that is known when the
program is compiled. A string literal has the type `String` unless its context asks for
`StaticString`, and a `StaticString` cannot be made from a `String`. A value of the type
refers to static data of the program, so a program keeps such values in variables and in
collections and selects among them when it runs. The standard library uses the type for the
file name that `#file` denotes, as in the parameter `file: StaticString = #file` of
`fatalError`.

**C++** makes a string literal an array of `const char` that exists for the whole run of the
program, and `std::string` is the value that a program computes. A parameter of the type
`const char*` or `std::string_view` does not say whether its argument is a literal. A program
that needs to know uses a `consteval` function or, since C++20, a template parameter of a
class type that holds the characters.

**Rust** gives a string literal the type `&'static str`, a borrowed text that lives as long as
the program, and `String` is the text that a program owns and builds. A program stores a
`&'static str` and selects among several when it runs.

**HLSL and GLSL** have no strings that a program computes. They accept a string literal as the
format of `printf` and of `debugPrintfEXT`.

This proposal follows Swift, in the name of the type as well: a second type stands for the
text of a literal, a value of the type is data on a target that has the bytes, and no string
that a program computes converts to it. It differs from Swift in the type of a string literal.
In Swift a literal is a `String` unless its context asks for a `StaticString`. In Slang the
type of a literal is `StaticString`, and the literal converts to a `String` where the program
asks for one ([C1], [C2]).

Proposed Approach
-----------------

### The goal

When the transition below is complete, `String` and `StaticString` have one meaning each:

- **`String` is a heap-allocated string on a CPU.** The program builds it when it runs, and
  SP #046 specifies its operations. The type exists in host code only: GPU device code cannot
  use it.
- **`StaticString` is a string whose text is written in the program.** Its value is always
  the text of a string literal, so the text is known when the program is compiled, and the
  program allocates nothing for it. The type can be used for every target.

The type of a string literal is `StaticString`. `NativeString` remains what it is today, the
pointer to bytes that native code expects.

A static string is declared and passed like any other value:

```slang
static const StaticString kStage = "lighting";

void recordFailure(int messageHash);

// The hash of a name.
int tag(StaticString name)
{
    return getStringHash(name);
}

// A default argument is a static string as well.
void check(bool condition, StaticString message = "check failed")
{
    if (!condition)
        recordFailure(getStringHash(message));
}

void shade(float3 radiance)
{
    let stage = tag(kStage);                            // the hash of "lighting"
    check(all(radiance >= 0), "negative radiance");
    check(stage != tag("shadow"));                      // records "check failed"
}
```

The code above compiles for every target. In it, each static string that is hashed leads back
to one literal, which is what a GPU target needs.

The same declarations compile for the host, where a static string also converts to a string:

```slang
import slang.strings;

static const StaticString kTitle = "viewer";    // `static const String` is an error here

String makeTitle(String userName)
{
    String title = kTitle;      // a string with a copy of the bytes of the text
    title += " - ";
    title += userName;
    return title;
}
```

On the host, and on every other target that keeps the bytes of its literals, a static string
is also data. The program below keeps texts in a table and in a field, and selects one when
it runs:

```slang
static const StaticString kLevelNames[3] = { "info", "warning", "error" };

struct Record
{
    StaticString level;         // the text of a literal: nothing owns it, nothing frees it
    int line;
}

Record makeRecord(int level, int line)
{
    Record record;
    record.level = kLevelNames[level];      // selected when the program runs
    record.line = line;
    return record;
}

void show(Record record)
{
    NativeString level = record.level;      // the pointer itself: no copy
    printf("%s at line %d\n", level, record.line);
}

int levelTag(Record record)
{
    return getStringHash(record.level);     // computed when the program runs
}
```

A literal is a static string until the program asks for a string:

```slang
let separator = " - ";          // a static string
String title = "viewer";        // a string: the variable names the type
title += separator;             // the static string converts to a string
```

### The transition

Existing code is not written for the goal. Device code declares the texts of its literals as
`String`, because there has been no other type, and a string literal has had the type
`String`. The language reaches the goal in three steps.

**`StaticString` does not depend on the language version.** A module of every language
version can name the type ([L1]), and in every module the type of a string literal is
`StaticString` ([C1]), which converts to `String` where the program asks for a string ([C2]).
One rule for every language version keeps a literal from having two types in one program. It
changes the type of a literal that an existing module uses without a context, and [C6] lists
the code that this affects. Generic code that was written for `String` is not part of it: a
generic parameter whose constraint `String` meets and `StaticString` does not takes a literal
as a `String` ([C7]).

**Slang 202c deprecates `String` in device code.** A declaration with the type `String` in
device code still declares a static string ([G1]), and the compiler reports that the
declaration is deprecated ([G2]). In a module of an earlier language version, device code
declares static strings with `String` without a warning. Host code uses `String` as a
heap-allocated string today, and it goes on doing so.

Slang 202c also ends a conversion that the earlier language versions keep for existing code.
A type can declare that a `String` converts to it implicitly, and a literal converted to such
a type while a literal was a `String`. In a module of a language version before Slang 202c a
static string still converts to such a type, and the compiler reports that the conversion is
deprecated. From Slang 202c on the conversion does not exist ([C8]).

**Slang 202d removes the `String` of today.** Slang 202d is the name that this proposal uses
for the language version after Slang 202c. From that version on, device code cannot declare a
`String` ([G2]), and `String` is the heap-allocated string of a CPU. What device code used
`String` for, which is to pass on and to hash the text of a string literal, it does with
`StaticString`.

| | Before Slang 202c | Slang 202c | Slang 202d and later |
| --- | --- | --- | --- |
| The type of a string literal | `StaticString` | `StaticString` | `StaticString` |
| `String` in host code | a heap-allocated string | a heap-allocated string | a heap-allocated string |
| A declaration with `String` in device code | a static string | a static string, with a warning | an error |
| A static string, converted to a type that converts from `String` ([C8]) | converts, with a warning | an error | an error |

The transition is why this proposal has more rules than the goal needs. While device code can
declare a `String`, the meaning of the name depends on the target that the code is compiled
for, and the compiler checks a module before it knows the target. `String` and `StaticString`
are therefore two types that convert to each other ([C2], [C4]), and each conversion does
nothing for one kind of target and makes a string, or is an error, for the other. Modules of
different language versions have to work together ([G3]), and generic code sees two types
where device code means one ([G4]). The rules [C4], [C8] and [G1] to [G4] exist for the
transition only.

What a programmer needs to know:

- **A static string is the text of a string literal.** A literal makes one, and nothing else
  does: no operation builds a static string when the program runs.
- **There are three string types.** `StaticString` is the text of a string literal, on every
  target. `String` is a heap-allocated string that the program builds when it runs, on host
  targets. `NativeString` is the pointer to bytes that native code expects.
- **The type of a string literal is `StaticString`**, in every language version. The literal
  converts to `String` and to `NativeString` where the program asks for one, which includes
  a generic parameter whose constraint `String` meets and `StaticString` does not.
- **A static string converts to `String` and to `NativeString`.** The conversion to `String`
  copies the bytes, and the conversion to `NativeString` costs nothing. A string that the
  program computes does not convert to a static string.
- **On a CPU target a static string is a value like any other.** The program selects one
  when it runs, keeps it in a field or in an array, and passes it to and returns it from any
  function. `getStringHash` of such a value is the integer that the literal has.
- **On a GPU target each use has to lead back to one literal**, through constants,
  variables that are written once, parameters and results.
- **Host code names the type `String` where it wants a string.** `String name = "sky";`
  declares a string that the program can modify. `var name = "sky";` declares a static
  string.
- **A constant text is a `static const StaticString`**, in host code and in device code.
- **Device code uses `StaticString`.** Device code that declares the texts of its literals as
  `String` keeps working in the language versions before Slang 202c, gets a warning in
  Slang 202c, and is an error in Slang 202d.
- **A type that takes literals converts from `StaticString`.** A literal converts to a type
  that declares an implicit conversion from `String` only in the language versions before
  Slang 202c, and with a warning. The type declares a conversion from `StaticString`, or the
  program names the type, as in `HashedString("sky")`.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- A **static string** is a value of the type `StaticString`. It has a **text**, which is a
  sequence of bytes. The text of a string literal is the UTF-8 encoding of the characters that
  the literal denotes ([V2] of SP #046).
- Code is **compiled for a target** when it is part of a program that the compiler generates
  for that target: the entry points of the program and the declarations that they use,
  directly or through other declarations.
- A **host target** is one of the targets of [T1] of SP #046, on which a string is a value
  that the program computes. **Host code** is code that is compiled for a host target, and
  **device code** is code that is compiled for any other target. The device is usually a GPU,
  but code that is compiled for a CPU target that is not a host target is device code as
  well. A declaration of a module can be host code in one program and device code in another.
- A target **has string data** when the bytes of the string literals of a program exist in
  the program that runs, so that a `NativeString` is a pointer to bytes on that target. The
  host targets have string data, and so do the other targets whose programs run on a CPU. The
  targets that generate HLSL, GLSL, SPIR-V, Metal Shading Language and WGSL have none. For
  every other target, this proposal does not specify which of the two holds.
- The **language version** of a declaration is the language version of the module that
  contains it (SP #012). **Slang 202d** is the name that this proposal uses for the language
  version that follows Slang 202c.
- `string` is an alias of `String` in the core module. Every rule for `String` holds for it.

### The type

**[L1]** `StaticString` is a type of the core module. A module of every language version can
name it, and it can be used in code that is compiled for every target.

**[L2]** The operations on a static string are `getStringHash` ([H1]) and the conversions to
`String` and to `NativeString` ([C2], [C3]). This proposal gives the type no other members.
SP #046 adds the operations that read a text to it, in host code that imports the module
`strings`.

**[L3] The default value.** The default value of a `StaticString` is the static string that
the empty string literal `""` makes. It is the value of the expression `StaticString()`, of a
variable of the type that is declared without an initial value, and of a field of the type
that has no initial value of its own in a struct that is initialized with `{}`. Consider:

```slang
struct Label
{
    StaticString name;
    int id;
}

bool isEmpty()
{
    StaticString text;                      // the text of ""
    StaticString made = StaticString();     // the text of ""
    return getStringHash(text) == getStringHash("")
        && getStringHash(made) == getStringHash("");            // true, for every target
}

// Compiled for a target that has string data.
bool isUnnamed()
{
    Label label = {};                       // `label.name` is the text of ""
    return getStringHash(label.name) == getStringHash("");     // true
}
```

The type has a default value so that [O1] holds for a static string that the program has not
assigned. Such a value is the text of a literal like every other: `getStringHash` returns the
integer of `""` for it, and its conversion to `String` gives an empty string in host code.
Without a default value, `text` above would be a static string that has no text, which a
program for a target that has string data cannot read. In Swift, `StaticString()` is an empty
static string as well. `isUnnamed` reads the text of a field, so it is not valid for a target
without string data ([R2]).

The rule does not change which declarations the language initializes. Where a declaration
without an initial value leaves a value of another type uninitialized, it leaves a static
string uninitialized as well: this holds for the elements of the array
`StaticString texts[2];` and for the fields of the variable `Label label;`.

### A static string is the text of a literal

**[O1] Origin.** The value of a `StaticString` is always the text of a string literal of the
program. A string literal makes a static string ([C1]), and no other operation does: the type
has no initializer that takes an argument, a `NativeString` does not convert to it, and a
`String` that the program computes does not convert to it ([C4]). The default value of the
type is no exception: it is the text of the literal `""` ([L3]).

**[O2] Copies.** A static string is a value. Initializing or assigning a variable with one,
passing it as an argument, returning it, and storing it in a field or in an element gives a
static string with the same text. The text does not change, and it exists for as long as the
program runs, so a static string is valid for as long as the program keeps it. Nothing owns
the text, and nothing releases it.

**[O3] The boundary of the program.** Nothing outside the program can promise that a value is
the text of one of its literals. A parameter or a result in the signature of a native function
cannot have the type `StaticString`, and a program that passes a text to native code converts
it to a `NativeString` ([C3]). The language gives a static string no size and no layout that
code outside the program could rely on.

A parameter of an entry point and a global variable that is a parameter of the program get
their values from outside the program as well. This proposal does not specify what such a
parameter means when its type is `StaticString` or has `StaticString` as a part: an
implementation may reject the declaration, and a program must not rely on the value that it
receives there.

### Static strings when the program runs

**[R1] A target that has string data.** In code that is compiled for a target that has string
data, a static string is a value that the program has when it runs, and every expression of
the type `StaticString` can be used wherever a value can be: as the value of a variable that
is assigned more than once, of a field, of an element of an array and of a global variable, as
an operand of a conditional expression, as an argument and as the result of every function,
including a function that calls itself and a method that is selected when the program runs,
and as a type argument. `getStringHash` and the conversions of [C2] and [C3] accept every
static string there.

**[R2] A target without string data.** A program for a target without string data has no
bytes of a text when it runs. In code that is compiled for such a target, `getStringHash` and
the conversion to `NativeString` ([C3]) *read* the text of their operand, and the compiler has
to know the text at every read: the operand has to be an expression that leads back to one
string literal. A program with a read at which the compiler does not know the text is in
error for that target, and the compiler reports the error.

The compiler knows the text of an expression of the type `StaticString` when the expression
is one of the following:

1. A string literal, or `StaticString()`, whose text is the text of `""` ([L3]).
2. The name of a `static const` variable whose initial value is an expression of this list.
3. The name of a local variable that is declared with an initial value that is an expression
   of this list, and that is not assigned afterwards. A variable that is declared without an
   initial value counts as one that is declared with `StaticString()` ([L3]).
4. The name of a parameter that is not an `out`, `inout` or `ref` parameter, for a call of the
   function whose argument is an expression of this list. The argument is the default argument
   of the parameter when the call passes none. Each call is considered by itself, so two calls
   can pass different texts:

   ```slang
   int tag(StaticString name) { return getStringHash(name); }

   let a = tag("albedo");      // reads "albedo"
   let b = tag("normal");      // reads "normal"
   ```

   The call has to name the function or the method that is called, which includes a generic
   function and a method of an interface to which a generic parameter conforms. A call that
   selects a method when the program runs, through a value of an interface type, is not such a
   call. The function must not call itself, directly or through other functions. `this` in a
   method that is not `[mutating]` is such a parameter, and its argument is the value that
   the method is called on.
5. A call of a function that has a single `return` statement, when the expression of that
   statement is an expression of this list for that call.

The compiler may know the text of other expressions, such as a conditional expression whose
condition is a constant. Whether it does is not specified, and a program that is meant to
compile for such a target with every implementation uses the expressions of the list.
Examples of expressions that are not in the list are a field of a struct, an element of an
array, a variable that is assigned in a branch, and a conditional expression whose condition
is computed when the program runs.

**[R3] The rule depends on the target, and not on the declaration.** [R2] applies to code
when it is compiled for a target without string data. A declaration of a module can therefore
be valid in a program for one target and in error in a program for another. Consider:

```slang
StaticString describe(bool lit)
{
    StaticString on = "on";
    StaticString off = "off";
    return lit ? on : off;
}

int tagOfState(bool lit)
{
    return getStringHash(describe(lit));
}
```

In a program for a host target, or for another target that has string data, `describe`
returns one of two pointers, and `tagOfState` hashes the bytes that the pointer leads to
([H1]). In a program for SPIR-V, `tagOfState` is in error: the operand of `getStringHash` is
a call whose `return` statement returns a conditional expression, and its condition is
computed when the program runs. The expression leads back to two literals and not to one, and
the program that runs has no bytes from which it could compute the hash. The types are the
same in both programs. What differs is whether the target can hold the value.

### `getStringHash`

**[H1]**

```slang
int getStringHash(StaticString text);
```

The function returns an integer that depends on the bytes of `text` and on nothing else: two
calls with the same text return the same integer, in every module, in every program and for
every target, whether the compiler computes the integer for a literal or the program computes
it when it runs. Two different texts can have the same integer. This proposal does not change
the integer that `getStringHash` returns for a string literal today.

**[H2] A text that contains a zero byte.** The integer that `getStringHash` returns, and the
bytes of the `String` that the conversion of [C2] makes, are not specified for a static string
whose text contains a zero byte. Consider:

```slang
// Compiled for a target that has string data.
static const StaticString kPacked = "ab\0cd";       // five bytes, the third one is zero
static const StaticString kPlain = "plain";

int tagOf(bool packed)
{
    StaticString chosen = packed ? kPacked : kPlain;
    return getStringHash(chosen);
}

bool sameTag()
{
    return getStringHash(kPacked) == tagOf(true);   // not specified
}
```

A target that has string data passes a static string on as a pointer to the bytes of its
text, and the zero byte that follows the text is what says where the text ends ([C3]). The
operand of the first `getStringHash` leads back to the literal, whose five bytes the compiler
sees. The operand of the second one is a pointer that the program selected, and the text that
this pointer leads to ends at its first zero byte, after `ab`. An implementation may hash all
five bytes in both calls, or the two bytes in the second one.

### Conversions

**[C1] String literals.** The type of a string literal is `StaticString`, in a module of every
language version. Where a `String` or a `NativeString` is expected, as the type of the
variable that the literal initializes, of the parameter whose argument it is, or of the result
that it is returned as, the literal converts to that type ([C2], [C3]).

The rule is the same in host code and in device code. A variable that is declared without a
type and with a literal as its initial value holds a static string, and a conditional
expression whose two operands are literals is a static string. A generic function that is
called with a literal is specialized for `StaticString`, unless the generic parameter has a
constraint that `StaticString` does not meet and `String` meets ([C7]). When a call infers
one type argument from a literal and from a value of the type `String`, as `name == "sky"`
does for an operator that compares two values of one type, the type argument is `String` and
the literal converts to it ([C2]). Host code that wants a string names the type:

```slang
// Compiled for the host.
var name = "sky";               // a static string
name = readName();              // error: a `String` is not a static string ([C4])

String title = "sky";           // a string
title = readName();             // replaces the string
var label = String("sky");      // a string as well

StaticString describe(bool lit)
{
    return lit ? "on" : "off";  // a static string, selected when the program runs
}
```

**[C2] `StaticString` to `String`.** A static string converts implicitly to `String`. In host
code the result is a new string whose bytes are a copy of the text, and [C5] of SP #046 says
what making it may cost. In device code the conversion does nothing ([G1]).

**[C3] `StaticString` to `NativeString`.** A static string converts implicitly to
`NativeString`, wherever a `NativeString` can be used. The result is the `NativeString` that
a string literal with the same text gives today. On a target that has string data, it points
to the bytes of the text, followed by a zero byte, and the conversion costs nothing when the
program runs. The pointer is valid for as long as the program runs, and the program must not
write through it.

**[C4] `String` to `StaticString`.** In device code a value of the type `String` is a static
string ([G1]), and it converts implicitly to `StaticString`. The conversion does nothing.

In host code a `String` is a string that the program computes, which is not the text of a
literal ([O1]), so the conversion is an error. It is valid only where the `String` is a string
literal that has been converted to `String` ([C2]). This holds for the literal itself, and for
the name of a local variable that is declared with such a literal as its initial value and
that is not assigned afterwards. The result is the static string that the literal makes. This
exception keeps host code valid that declares the text of a literal as a `String` and hashes
it. The conversion of every other `String` is an error in host code, which includes a
parameter, the result of a function and a conditional expression:

```slang
// Compiled for the host.
String name = "sky";                // a string that is made from a literal ([C2])
let tag = getStringHash(name);      // converts `name`, which is the literal

int tagOf(String text)
{
    return getStringHash(text);     // error: `text` is a string of the program
}

StaticString describe(bool lit)
{
    String on = "on";
    String off = "off";
    return lit ? on : off;          // error: a string that the program selects
}
```

In `describe`, what is converted to the result type is the conditional expression, which is
neither a literal nor a variable that holds one: it is a `String` that the program computes.
The function is valid when the two variables are declared as `StaticString`, as in [R3], and
when the operands are the literals themselves ([C1]).

There is no conversion from `NativeString` to `StaticString`.

**[C5] Overloads.** When the overloads of a function differ in the string type of a
parameter, a string literal as the argument selects the overload whose parameter has the type
`StaticString`, which is the type of the literal ([C1]). A generic parameter takes the literal
with the same type: `f("sky")` selects `f<T>(T)` over `f(String)`, and `T` is `StaticString`.
An overload that takes the literal only by the rule of [C7] or by the conversion of [C8] is a
worse match than one whose parameter has the type `StaticString` or `String`.

**[C6] Existing code.** Before this proposal a string literal had the type `String`. A module
that uses a literal without a context as a `String` can be in error or change its meaning, in
every language version. Consider:

```slang
interface IPrintable { int getTag(); }

extension String : IPrintable
{
    int getTag() { return 1; }
}

int tagOf<T : IPrintable>(T value) { return value.getTag(); }
int tagOfValue(IPrintable value) { return value.getTag(); }

int pick(String text) { return 1; }
int pick<T>(T value) { return 2; }

String readName();

void use()
{
    let a = tagOf("sky");       // 1, as before: `T` is `String` ([C7])
    let b = tagOfValue("sky");  // error: a `StaticString` is no `IPrintable`
    let c = pick("sky");        // 2, where it was 1: the generic overload takes the literal

    // In host code:
    var name = "sky";           // a static string, where it was a string
    name = readName();          // error: a `String` is not a static string ([C4])
}
```

The module keeps its meaning when it names the type `String`, as in `String name = "sky";`,
`tagOfValue(String("sky"))` and `pick(String("sky"))`.

Two rules limit what an existing module has to change. A literal that is the argument for a
generic parameter whose constraint `String` meets, as in `tagOf("sky")`, is passed as a
`String` ([C7]), so generic code that was written for `String` and the calls of it need no
change. A literal that is converted to a type which declares an implicit conversion from
`String` still converts in a module of a language version before Slang 202c, where the
compiler reports the conversion as deprecated, and it is an error from Slang 202c on ([C8]).

**[C7] A generic parameter with a constraint.** A static string that is the argument for a
parameter whose type is a generic parameter `T` makes `T` the type `StaticString` ([C1]).
When `T` has a constraint to an interface that `StaticString` does not conform to and that
`String` conforms to, `T` is `String` instead, and the static string converts to it ([C2]).
Consider:

```slang
interface INamed { int id(); }
interface ITagged { int tag(); }
interface ICounted { int count(); }

extension String : INamed { int id() { return 1; } }

extension String : ITagged { int tag() { return 1; } }
extension StaticString : ITagged { int tag() { return 2; } }

extension int : ICounted { int count() { return this; } }

int idOf<T : INamed>(T value) { return value.id(); }
int tagOf<T : ITagged>(T value) { return value.tag(); }
int countOf<T : ICounted>(T value) { return value.count(); }
T same<T>(T value) { return value; }

int choose<T : INamed>(T value) { return 1; }
int choose(String value) { return 2; }

void use()
{
    let a = idOf("north");      // `T` is `String`: `StaticString` is no `INamed`, `String` is
    let b = tagOf("north");     // 2: `StaticString` is an `ITagged`, so `T` is `StaticString`
    let c = countOf("north");   // error: `StaticString` does not conform to `ICounted`
    let d = same("north");      // a static string: `T` has no constraint

    StaticString text = "south";
    let e = idOf(text);         // `T` is `String`: the rule is not about literals only

    let f = choose("north");    // 2: the overload that takes a `String` is the better match
}
```

The rule asks first whether `StaticString` meets the constraint, so a static string is passed
as it is wherever it can be, and it is passed as a `String` only where the call would
otherwise be an error. When neither type meets the constraint, the call is an error, which
the compiler reports for `StaticString`, the type of the argument. A generic parameter
without such a constraint is not affected: `same("north")` is a static string, and
`makeTuple(1, "one")` is a `Tuple<int, StaticString>`.

The language does the same for the builtin types. In `sqrt(2)` the argument is an `int`,
which does not meet the constraint of the generic parameter of `sqrt`, and the generic
parameter is `float`, a type that an `int` converts to implicitly and that meets the
constraint. The conversion counts when overloads are compared, which is why
`choose("north")` selects the overload whose parameter is a `String` ([C5]).

The rule holds in every language version, in host code and in device code. It keeps generic
code valid that was written when a literal was a `String` ([C6]). In host code the conversion
makes a string ([C2]). A generic function takes a static string as it is, without a string
being made, when `StaticString` conforms to the interface as well ([G4]).

**[C8] A type that converts from `String`.** A type can declare that a `String` converts to
it implicitly. Existing code declares such a conversion with the modifier
`__implicit_conversion` on an initializer, as the core module does for its own types. The
modifier is not a specified part of the language, and this proposal does not make it one: the
rule says what such a declaration means for a static string. Before this proposal a string
literal converted to such a type, because the literal was a `String`. A static string is not
a `String`, so the conversion that the type declares does not apply to it.

In a module of a language version before Slang 202c, a static string converts implicitly to
a type that declares an implicit conversion from `String` and none from `StaticString`: the
static string converts to a `String` ([C2]), and the type converts that `String`. The
conversion is deprecated, and the compiler reports a warning wherever a program uses it. In a
module of Slang 202c or of a later language version there is no such conversion, and the
same code is an error. The language version that counts is the one of the module that
contains the expression that is converted, and not the one of the module that declares the
type. Consider:

```slang
// Device code, as existing libraries have it: the type keeps the hash of a text.
struct HashedString
{
    int hash;

    __implicit_conversion(1)                // the argument is the cost of the conversion
    __init(String text) { hash = getStringHash(text); }
}

int hashOf(HashedString value) { return value.hash; }

int pick(String text) { return 1; }
int pick(HashedString value) { return 2; }

HashedString north()
{
    return "north";                         // deprecated, and an error in Slang 202c
}

void use()
{
    HashedString a = "north";               // deprecated, and an error in Slang 202c
    let b = hashOf("south");                // deprecated, and an error in Slang 202c

    StaticString text = "north";
    HashedString c = text;                  // the same: the rule is not about literals only

    HashedString d = HashedString("north"); // valid: the program names the type
    let e = pick("north");                  // 1, without a warning ([C5])
}
```

The rule is a compatibility rule. It converts through `String`, a type that neither the
expression nor the expected type names, and it exists only so that the modules of the
earlier language versions keep compiling until they are updated. The warning says where.
Because the language version of the expression counts, a module of Slang 202c can still
declare such a type, and the modules of earlier versions that use it keep the conversion.

Two ways to write the conversion are valid in every language version, without a warning. The
program names the type, as in `HashedString("north")`: the literal is then the argument of an
initializer, and it converts to the `String` that the parameter asks for ([C2]). Or the type
declares an implicit conversion from `StaticString`:

```slang
struct HashedString
{
    int hash;

    __implicit_conversion(1)
    __init(StaticString text) { hash = getStringHash(text); }
}
```

A static string converts to this type as it is. A type that declares only this conversion no
longer converts a value of the type `String` implicitly, so a type that existing code
converts such values to declares both conversions, and a static string then converts by the
one from `StaticString`. In device code, the initializer whose parameter is a `String` is
itself one of the declarations that [G2] deprecates in Slang 202c.

### Constants and default arguments

**[S1]** A `static const` variable can have the type `StaticString`, in host code and in
device code. Its initial value is a string literal or the name of another such variable. This
is how host code names a constant text, for which [V3] of SP #046 rules out
`static const String`. On a target that has string data, a `static const` variable can also
have a type that has `StaticString` as a part, such as an array of static strings or a struct
with a field of the type.

**[S2]** A parameter of the type `StaticString` can have a default argument, which is a string
literal or the name of a `static const` variable of the type.

### `String` in device code

**[G1] `String` stands for `StaticString`.** In device code, a value of the type `String` is a
static string. Wherever the type `String` appears in device code, as the type of a variable, a
parameter, a result, a field or an expression, as a part of another type or as a type
argument, it stands for `StaticString`, and [O1] to [O3] and [R1] to [R3] hold for the value.
This is the meaning that such code has today, and the rule holds in every language version. It
is the reason why the conversion of [C2] does nothing in device code and why the conversion of
[C4] exists there.

**[G2] Declarations with `String`.** The rule is about device code that declares a variable,
a parameter, a result of a function or a field whose type is `String`, or a type that has
`String` as a part, such as `String[2]` and `Optional<String>`. The language version of the
declaration decides whether the declaration is accepted:

| Language version | The declaration in device code |
| --- | --- |
| before Slang 202c | declares a static string ([G1]) |
| Slang 202c | declares a static string ([G1]), and is deprecated: the compiler reports a warning |
| Slang 202d and later | is an error |

A declaration whose type is inferred counts when the inferred type is `String`.
`let name = "sky";` declares a static string ([C1]), so the rule does not apply to it. It
applies to `let name = legacyName();` when the result of `legacyName` has the type `String`. A
struct is not a type that has `String` as a part because of its fields: the rule applies to
the declaration of the field. The rule applies only when the declaration is compiled for a
target that is not a host target, so a module can declare functions for the host that use
`String`, beside functions for a device that do not.

The code below is device code. It compiles in a module of a language version before
Slang 202c, the compiler warns about the two declarations in a module of Slang 202c, and they
are errors in a module of Slang 202d. Writing `StaticString` for `String` makes the code
valid in every language version:

```slang
static const String kStage = "lighting";    // a static string

int tag(String name)                        // `name` is a static string
{
    return getStringHash(name);             // converts by [C4]
}
```

**[G3] Modules of different language versions.** [G2] applies to a declaration by the
language version of the module that contains it, and not by the version of a module that uses
it. A module of Slang 202d can therefore use device code of a module of an earlier version
that declares static strings with `String`. An argument for a parameter that such a module
declares is a string literal or a static string, which converts by [C2]. A result or a
constant that such a module declares converts to `StaticString` by [C4].

**[G4] Other uses of `String`.** This proposal deprecates the declarations of [G2] and
nothing else. An expression of the type `String`, a type argument `String` and an extension
of `String` in device code have the meaning that [G1] gives them, in every language version.

[G1] says what a value of the type `String` is in device code. It does not make the two names
interchangeable: the compiler checks a module without knowing the targets that the module is
compiled for later, so `String` and `StaticString` are two types for overload resolution,
for the inference of type arguments and for conformances. An extension that makes `String`
conform to an interface does not make `StaticString` conform to it. Generic code that
requires the interface then takes a static string as a `String` ([C7]), and it takes a static
string as it is when a module extends `StaticString` as well:

```slang
interface IPrintable { int getTag(); }

extension String : IPrintable           // for callers that pass a `String`
{
    int getTag() { return getStringHash(this); }
}

extension StaticString : IPrintable     // for callers that pass a static string
{
    int getTag() { return getStringHash(this); }
}

int tagOf<T : IPrintable>(T value) { return value.getTag(); }

let a = tagOf("depth");                 // `T` is `StaticString` ([C1])
let b = tagOf<String>("depth");         // `T` is `String`: the literal converts ([C2])
```

Without the second extension, `T` is `String` in both calls ([C7]).

**[G5] What device code cannot do with a string.** The operations of a string that the
program computes are not available in device code, as today: the length of a string, which
SP #046 replaces by `bytes.count`, the conversion from `NativeString` to `String`, and the
declarations of SP #046 ([T1] of that proposal).

**[G6] What this proposal does not change.** `NativeString` can be used in device code as
today, as the type of the format of `printf`. An attribute is not code that is compiled for a
target: an attribute whose parameter has the type `String` takes a string literal as its
argument, as today.

**[G7] SP #046.** [T2] of SP #046 says that the proposal does not change how the type `String`
and string literals can be used in code that is compiled for a target other than a host
target. [G1] and [G2] of this proposal are that change.

### What this proposal leaves out

Each item below is left out to keep this proposal small, and not because it is unwanted. Later
proposals can add them.

- Operations whose result is a static string, such as the concatenation of two literals, a
  part of a text, and a text that is formatted from constants, and operations on a static
  string in device code, such as the length of a text and a comparison of two texts. In host
  code, SP #046 gives a static string the operations that read a text.
- A static string as a value parameter of a generic declaration.
- A static string as data on a target without string data: an array of static strings that is
  indexed when the program runs, a field that is read, and a choice between two static strings
  that is made when the program runs. They need a representation of a static string in a
  program for such a target ([R2]).
- A static string in the signature of a native function, and the meaning of a static string
  as a parameter of an entry point or of the program ([O3]).
- A hash of a string that the program computes. On the host, a `String` is a key of a
  dictionary through `IHashable` (SP #045).
- A specified way for a type of a user to declare that a string literal converts to it. [C8]
  says what the declarations of existing code mean, and specifies no syntax for them.
- How an application gets the texts of the static strings that a program hashes. The
  interface that the compiler has for it today is not changed.

Alternatives Considered
-----------------------

**One type for both.** `String` could go on meaning the text of a literal in device code and
a value in host code. The Background section lists what does not fit. The cost grows with
SP #046: every operation that the module `strings` adds is one more member of `String` that
does not exist in device code, and a library that is written for both kinds of code cannot
say in a signature which kind of string a function takes.

**A type that is defined by what the compiler knows.** An earlier version of this proposal
called the type `StringLiteral` and defined its value as a text that is known when the
program is compiled, on every target: every read of the text had to lead back to one literal,
by the list that is now in [R2], in host code as well. The language has no notion of a value
that is known when the program is compiled that a type could be built on. Whether the
compiler knows a text was a property of an expression and of the calls that reach it, which
is checked after functions are specialized and their calls are followed, and not a property of
the type: two expressions of the same type differed in whether they could be hashed, a field
and an element of an array of the type could be declared and not read, and a function with a
parameter of the type could not call itself. This proposal defines the type by where its
values come from instead. That a value is the text of a literal follows from the operations
that the type has ([O1]), holds for every expression of the type, and needs no analysis. The
list survives as what it always described: the uses that a target without a representation of
the value can compile.

**No new type: `NativeString` for the text of a literal.** On a target that has string data,
a static string and a `NativeString` are the same pointer, so the type could be left out and
a literal could be a `NativeString`. A `NativeString` is any pointer that the program has,
including one that native code returned and that is valid only until the next call, or one
that is null. A function that takes a `NativeString` cannot keep it without copying the bytes,
and it cannot assume that it leads to a text. A `StaticString` promises both, which is what
lets a program keep one in a `static const` variable or in a table for as long as it runs,
and what lets `getStringHash` return for every value the integer of a literal. On a target
without string data a `NativeString` is the format of `printf` and nothing else; the rule that
a text has to lead back to a literal would again belong to no type, as it does for `String`
today.

**A modifier instead of a type.** The language has the modifier `constexpr` for a parameter
whose argument has to be known when the program is compiled, and `constexpr String` could
mark the text of a literal. A modifier of a parameter does not carry over to a result, to a
variable, to a field or to a type argument, and `String` would keep its two meanings wherever
the modifier cannot be written.

**`String` as the type of a string literal.** A literal could keep the type `String` in every
language version, and be a static string only where the program asks for one, which is what
Swift does. After `var name = "sky";` in host code the variable would then be a string, which
is what a program that goes on to modify `name` wants. The price is paid in device code and
in code that is written for both kinds of target. In device code of Slang 202d,
`let name = "sky";` would be an error ([G2]) although nothing in it names `String`, and
every generic function that is called with a literal would be specialized for `String`, the
type that device code is meant to leave behind. With [C1], a literal by itself never brings
the type `String` into a program: a text that is written in the program stays a static
string, which costs nothing when the program runs, until the program names the type
`String`, in a declaration or as the only type that conforms to the interface which a
generic parameter requires ([C7]), and that is where a string is made ([C2]). The cost is
that host code writes `String name = "sky";` where it wrote `var name = "sky";`. The
compiler reports where a program has to change: an operation of a string on a static string
and an assignment of a string to one are errors.

**The type of a string literal by language version.** A literal could have the type `String`
in a module of a language version before Slang 202c and `StaticString` from Slang 202c on, so
that no existing module changes ([C6]). An earlier version of this proposal did that. Every
rule about literals then has two forms, and code that uses nothing but literals is in error in
a module of an earlier language version where the same code is valid in a newer one. Consider,
in host code:

```slang
StaticString describe(bool lit)
{
    return lit ? "on" : "off";
}
```

With a literal that is a `String`, the conditional expression is a `String` that the program
selects, and its conversion to `StaticString` is an error ([C4]), although both operands are
literals. This proposal gives a literal one type, so the function is valid in every module,
and the modules that [C6] describes change once.

**A static string for every generic parameter.** An earlier version of this proposal
specialized a generic function for `StaticString` whenever its argument is a literal, and the
call was an error when `StaticString` does not meet the constraint of the generic parameter.
A library whose interface `String` conforms to, such as one that prints the values that it is
given, would then reject every literal that a caller passes, in every language version, until
the library adds a conformance of `StaticString`. [C7] treats a static string as the language
treats the `int` in `sqrt(2)`, so such a call compiles as it did, and a library adds the
conformance when it wants to take a text without a string being made ([G4]).

**The conversion of [C8] in every language version, or in none.** Without the rule, a module
that converts literals to a type which declares an implicit conversion from `String` is in
error as soon as a compiler implements this proposal, whatever its language version. With the
rule in every language version, a static string would convert to such a type through `String`
for good, and a type that takes the texts of literals would never have to say so. The rule
therefore holds in the language versions that existing modules are written in, the compiler
reports each use of it there, and Slang 202c is without it.

**No default value.** An earlier version of this proposal gave the type no default value.
`StaticString()` is then an error, and so is `{}` as the initial value of a struct that has a
field of the type. A variable of the type that is declared without an initial value can
nevertheless be read, with the warning that the compiler has for such a variable of every
type, and what is read is a static string that is the text of no literal ([O1]). With [L3],
every static string that the language initializes has a text, and a struct with a field of
the type is initialized with `{}` like every other struct.

**`getStringHash` of a literal only, on every target.** `getStringHash` could require an
operand that leads back to one literal also on a target that has string data, as it does
today. A function such as `int tag(StaticString name)` would then be valid or not by its
callers on every target, and a program could keep static strings in a table and not hash what
it takes out of the table, although the bytes are at hand. With [H1], the integer of a text is
the same whoever computes it, so a program for a target that has string data does not need to
know which of the two happened.

**An error without a deprecation.** `String` in device code could become an error in
Slang 202c at once. Device code that hashes strings declares them as `String` today, because
there is no other type. A language version in which the old spelling still compiles and the
compiler points at each declaration lets a program move a module to the new version first and
replace the types afterwards.

**No removal.** [G2] could stop at the warning, or not exist, and `String` would remain a
second spelling of `StaticString` in device code. A reader of a signature could then still
not tell which kind of string a function takes, and a module that is written for both kinds
of code could declare a function that compiles for one of them only, without a diagnostic
until it is used.

**An overload of `getStringHash` instead of [C4].** `getStringHash(String)` could stay beside
`getStringHash(StaticString)`, without a conversion from `String`. Device code of an earlier
language version could then not pass the texts of its literals to a function of a newer
module that takes a `StaticString`, although the two types mean the same in that code. [C4]
makes the two types convert in both directions exactly where [G1] makes them the same.

**A representation on every target.** A static string could be an integer in a program for a
target without string data, so that such a program could store static strings in arrays and
choose between them as a program for a CPU target does. An integer that stands for a text
needs a table that the compiler and the application share, and the conversion to
`NativeString` would still need the text. [R2] does not rule such a representation out: a
later proposal can make more expressions valid for those targets.
