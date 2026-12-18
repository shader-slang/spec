SP #048: `StringLiteral`, and `String` in shader code
=================

This proposal adds the type `StringLiteral` to the core module. A value of the type is a
*string constant*: a text that is known when the program is compiled. `getStringHash` takes a
string constant, a string constant can be a `static const` variable, a parameter and a default
argument, and it converts to `String` and to `NativeString`. The type is available in every
language version and for every target. From Slang 202c on, a string literal whose context
asks for no other type is a string constant.

With it, `String` becomes a type of code that runs on the host, where a string is a value that
the program computes (SP #046). Code that is compiled for another target has only ever used
`String` for string constants. Such code keeps its meaning: `String` stands for `StringLiteral`
there. Declaring a variable, a parameter, a result or a field with the type `String` in such
code is deprecated in Slang 202c, and it is an error in the language version after it, which
this proposal calls Slang 202d.

Status
------

Status: Design Review

Implementation: none yet

Author: Yong He

Reviewer: TBD

Background
----------

`String` has two meanings today, and the target that the code is compiled for decides which
one applies.

In code that runs on the host, a string is a value that the program computes. It comes from a
file, from native code or from other strings, and its length is known only when the program
runs. SP #046 gives such a string the operations of a text type and keeps its bytes on the
heap.

In shader code there is nothing that a string could be when the program runs. A shader uses a
string for one purpose: `getStringHash` turns a string literal into an integer when the program
is compiled, and the program that runs works with the integer. The application asks the
compiler for the texts of the literals that a program hashes, and turns an integer that the
shader wrote back into text. Helpers for debugging and logging are written this way:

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

The type of `message` is `String`, but the function compiles only when the argument of every
call leads back to a string literal. For a string that it cannot trace back, the compiler
reports that `getStringHash` can only be called when its argument is statically resolvable to
a string literal. The `String` of a shader is a constant, and the `String` of the host is a
value.

The two meanings do not fit into one type:

- A `static const` variable of the type `String` is ordinary in shader code and an error in
  host code ([V3] of SP #046), because the bytes of a string of the host are created when the
  program runs.
- The operations of a string, from its length to everything in the module `strings`, exist in
  host code and not in shader code, and the type does not say so.
- That a string of a shader has to lead back to a literal is a rule of no type. The signature
  `int tag(String name)` is the same for a function that hashes `name`, which cannot take a
  string that the program computed, and for a function that can.

Related Work
------------

**Swift** has `StaticString` beside `String`, as the type of a text that is known when the
program is compiled. A string literal has the type `String` unless its context asks for
`StaticString`, and a `StaticString` cannot be made from a `String`. The standard library uses
the type for the file name that `#file` denotes, as in the parameter
`file: StaticString = #file` of `fatalError`.

**C++** makes a string literal an array of `const char` that exists for the whole run of the
program, and `std::string` is the value that a program computes. A parameter of the type
`const char*` or `std::string_view` does not say whether its argument is known when the
program is compiled. A program that needs to know uses a `consteval` function or, since C++20,
a template parameter of a class type that holds the characters.

**Rust** gives a string literal the type `&'static str`, a borrowed text that lives as long as
the program, and `String` is the text that a program owns and builds. A `const` item is known
when the program is compiled.

**HLSL and GLSL** have no strings that a program computes. They accept a string literal as the
format of `printf` and of `debugPrintfEXT`.

This proposal follows Swift: a second type stands for the text that is known when the program
is compiled, a string literal is of that type where its context asks for it, and no string that
a program computes converts to it. It differs from Swift for a literal whose context asks for
no type: such a literal is a `String` in Swift, and a `StringLiteral` in Slang 202c ([C1]).

Proposed Approach
-----------------

A string constant is declared and passed like any other value:

```slang
static const StringLiteral kStage = "lighting";

void recordFailure(int messageHash);

// The hash of a name. The argument of each call is a text that the compiler knows.
int tag(StringLiteral name)
{
    return getStringHash(name);
}

// A default argument is a string constant as well.
void check(bool condition, StringLiteral message = "check failed")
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

The same declarations compile for the host, where a string constant also converts to a string:

```slang
import slang.strings;

static const StringLiteral kTitle = "viewer";   // `static const String` is an error here

String makeTitle(String userName)
{
    String title = kTitle;      // a string with the bytes of the constant
    title += " - ";
    title += userName;
    return title;
}
```

In a module of Slang 202c, a literal is a string constant until the program asks for a string:

```slang
let separator = " - ";          // a string constant
String title = "viewer";        // a string: the variable names the type
title += separator;             // the constant converts to a string
```

What a programmer needs to know:

- **A string constant is a text that the compiler knows.** It comes from a string literal,
  directly or through a constant, a variable that is written once, a parameter or a result.
  Nothing computes a string constant when the program runs.
- **There are three string types.** `StringLiteral` is a text that is known when the program
  is compiled, on every target. `String` is a text that the program computes, on host targets.
  `NativeString` is the pointer to bytes that native code expects.
- **A string literal is of the type that its context asks for.** Where the context asks for
  none, as in `let name = "sky";`, it is a `StringLiteral` from Slang 202c on, and a `String`
  in earlier language versions.
- **A string constant converts to `String` and to `NativeString`.** A string that the program
  computes does not convert to a string constant.
- **Host code names the type `String` where it wants a string.** `String name = "sky";`
  declares a string that the program can modify. `var name = "sky";` declares a string
  constant in a module of Slang 202c.
- **A constant text is a `static const StringLiteral`**, in host code and in shader code.
- **Shader code uses `StringLiteral`.** Shader code that declares its string constants as
  `String` keeps working in the language versions before Slang 202c, gets a warning in
  Slang 202c, and is an error in Slang 202d.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to.

### Terms

- A **string constant** is a value of the type `StringLiteral`. It has a **text**, which is a
  sequence of bytes. The text of a string literal is the UTF-8 encoding of the characters that
  the literal denotes ([V2] of SP #046).
- Code is **compiled for a target** when it is part of a program that the compiler generates
  for that target: the entry points of the program and the declarations that they use,
  directly or through other declarations.
- A **host target** is one of the targets of [T1] of SP #046, on which a string is a value
  that the program computes. **Host code** is code that is compiled for a host target, and
  **shader code** is code that is compiled for any other target. The name is for brevity: code
  that is compiled for a CPU target that is not a host target is shader code as well. A
  declaration of a module can be host code in one program and shader code in another.
- The **language version** of a declaration is the language version of the module that
  contains it (SP #012). **Slang 202d** is the name that this proposal uses for the language
  version that follows Slang 202c.
- `string` is an alias of `String` in the core module. Every rule for `String` holds for it.

### The type

**[L1]** `StringLiteral` is a type of the core module. A module of every language version can
name it, and it can be used in code that is compiled for every target.

**[L2]** The operations on a string constant are `getStringHash` ([H1]) and the conversions to
`String` and to `NativeString` ([C2], [C3]). The type has no other members.

### A string constant is known when the program is compiled

**[K1]** The text of a string constant is fixed when the program is compiled. No operation
makes a string constant from a value that the program has only when it runs.

**[K2] Reading the text.** `getStringHash`, the conversion to `String` in host code ([C2]),
the conversion to `NativeString` ([C3]) and the conversion from `String` in host code ([C4])
*read* the text of their operand. The compiler has to know the text at every read. A program
with a read at which the compiler does not know the text is in error, and the compiler
reports the error.

**[K3] What the compiler knows.** The compiler knows the text of an expression of the type
`StringLiteral` when the expression is one of the following:

1. A string literal.
2. The name of a `static const` variable whose initial value is an expression of this list.
3. The name of a local variable that is declared with an initial value that is an expression
   of this list, and that is not assigned afterwards.
4. The name of a parameter that is not an `out`, `inout` or `ref` parameter, for a call of the
   function whose argument is an expression of this list. The argument is the default argument
   of the parameter when the call passes none. Each call is considered by itself, so two calls
   can pass different texts:

   ```slang
   int tag(StringLiteral name) { return getStringHash(name); }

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
compile with every implementation uses the expressions of the list. Examples of expressions
that are not in the list are a field of a struct, an element of an array, a variable that is
assigned in a branch, and a conditional expression whose condition is computed when the
program runs.

**[K4] A string constant is not data.** The language gives a string constant no size and no
layout. A program cannot read a string constant from memory, and it cannot receive one from
outside: the compiler does not know the text of a parameter of an entry point, of a shader
parameter, or of a parameter or a result in the signature of a native function. A program
that passes a constant text to native code converts it to a `NativeString` ([C3]).

### `getStringHash`

**[H1]**

```slang
int getStringHash(StringLiteral text);
```

The function returns an integer that depends on the bytes of `text` and on nothing else: two
calls with the same text return the same integer, in every module, in every program and for
every target. Two different texts can have the same integer. This proposal does not change the
integer that `getStringHash` returns for a string literal today.

### Conversions

**[C1] String literals.** A string literal is a constant of whichever of the types
`StringLiteral`, `String` and `NativeString` its context asks for: the type of the variable
that it initializes, of the parameter whose argument it is, or of the result that it is
returned as. This is the rule that the language has today for `String` and `NativeString`.

Where the context asks for none of the three, as in `let name = "sky";` or for an argument of
a parameter whose type is a generic parameter, the language version of the module that
contains the literal decides:

| Language version | The type of the literal |
| --- | --- |
| before Slang 202c | `String`, as today |
| Slang 202c and later | `StringLiteral` |

The rule is the same in host code and in shader code. In a module of Slang 202c, a variable
that is declared without a type and with a literal as its initial value is a string constant.
A generic function that is called with a literal is specialized for `StringLiteral`, which
then has to meet the constraints of the generic parameter ([G4]). When a call infers one type
argument from a literal and from a value of the type `String`, as `name == "sky"` does for an
operator that compares two values of one type, the type argument is `String` and the literal
converts to it ([C2]). Host code that wants a string names the type:

```slang
// A module of Slang 202c, compiled for the host.
var name = "sky";               // a string constant
name = readName();              // error: a `String` is not a string constant ([C4])

String title = "sky";           // a string
title = readName();             // replaces the string
var label = String("sky");      // a string as well
```

**[C2] `StringLiteral` to `String`.** A string constant converts implicitly to `String`. In
host code the result is a string whose bytes are the text of the constant, and [C5] of
SP #046 says what making it may cost. In shader code the conversion does nothing ([G1]).

**[C3] `StringLiteral` to `NativeString`.** A string constant converts implicitly to
`NativeString`, wherever a `NativeString` can be used. The result is the `NativeString` that
a string literal with the same text is. On a target on which a `NativeString` is a pointer, it
points to the bytes of the text, followed by a zero byte. The pointer is valid for as long as
the program runs, and the program must not write through it.

**[C4] `String` to `StringLiteral`.** In shader code a value of the type `String` is a string
constant ([G1]), and it converts implicitly to `StringLiteral`. The conversion does nothing.

In host code the conversion reads the text of its operand ([K2]), and a string of the host is
a string that the program computes. The compiler knows the text of an expression of the type
`String` only where [C1] has made a string literal a `String`: for the literal itself, and for
the name of a local variable that is declared with such a literal as its initial value and
that is not assigned afterwards. This keeps the code below valid in a module of a language
version before Slang 202c. The conversion of every other `String` is an error in host code,
which includes a parameter and the result of a function:

```slang
// A module of a language version before Slang 202c, compiled for the host.
let name = "sky";                   // a `String` ([C1])
let tag = getStringHash(name);      // converts `name`, whose text is known

int tagOf(String text)
{
    return getStringHash(text);     // error: `text` is a string of the program
}
```

There is no conversion from `NativeString` to `StringLiteral`.

**[C5] Overloads.** When the overloads of a function differ in the string type of a
parameter, a string literal as the argument selects the overload whose parameter has the type
that [C1] gives a literal without a context: `StringLiteral` in a module of Slang 202c, and
`String` in a module of an earlier language version. Adding an overload that takes a
`StringLiteral` to a function that takes a `String` therefore does not change the overload
that the calls in existing modules select. A generic parameter takes the literal with the
same type: in a module of Slang 202c, `f("sky")` selects `f<T>(T)` over `f(String)`, and `T`
is `StringLiteral`.

### Constants and default arguments

**[S1]** A `static const` variable can have the type `StringLiteral`, in host code and in
shader code. Its initial value is an expression of [K3]. This is how host code names a
constant text, for which [V3] of SP #046 rules out `static const String`.

**[S2]** A parameter of the type `StringLiteral` can have a default argument, which is an
expression of [K3].

### `String` in shader code

**[G1] `String` stands for `StringLiteral`.** In shader code, a value of the type `String` is
a string constant. Wherever the type `String` appears in shader code, as the type of a
variable, a parameter, a result, a field or an expression, as a part of another type or as a
type argument, it stands for `StringLiteral`, and [K1] to [K4] hold for the value. This is the
meaning that such code has today, and the rule holds in every language version. It is the
reason why the conversion of [C2] does nothing in shader code and why the conversion of [C4]
exists there.

**[G2] Declarations with `String`.** The rule is about shader code that declares a variable,
a parameter, a result of a function or a field whose type is `String`, or a type that has
`String` as a part, such as `String[2]` and `Optional<String>`. The language version of the
declaration decides whether the declaration is accepted:

| Language version | The declaration in shader code |
| --- | --- |
| before Slang 202c | declares a string constant ([G1]) |
| Slang 202c | declares a string constant ([G1]), and is deprecated: the compiler reports a warning |
| Slang 202d and later | is an error |

A declaration whose type is inferred counts when the inferred type is `String`. That is the
case for `let name = "sky";` in a module of a language version before Slang 202c, where the
declaration is accepted. In a module of Slang 202c and later, the same declaration declares a
string constant ([C1]), and the rule does not apply to it. It applies to
`let name = legacyName();` when the result of `legacyName` has the type `String`. A
struct is not a type that has `String` as a part because of its fields: the rule applies to
the declaration of the field. The rule applies only when the declaration is compiled for a
target that is not a host target, so a module can declare functions for the host that use
`String`, beside functions for shaders that do not.

The code below is shader code. It compiles in a module of a language version before
Slang 202c, the compiler warns about the two declarations in a module of Slang 202c, and they
are errors in a module of Slang 202d. Writing `StringLiteral` for `String` makes the code
valid in every language version:

```slang
static const String kStage = "lighting";    // a string constant

int tag(String name)                        // `name` is a string constant
{
    return getStringHash(name);             // converts by [C4]
}
```

**[G3] Modules of different language versions.** [G2] applies to a declaration by the
language version of the module that contains it, and not by the version of a module that uses
it. A module of Slang 202d can therefore use shader code of a module of an earlier version
that declares string constants with `String`. An argument for a parameter that such a module
declares is a string literal or a string constant, which converts by [C2]. A result or a
constant that such a module declares converts to `StringLiteral` by [C4].

**[G4] Other uses of `String`.** This proposal deprecates the declarations of [G2] and
nothing else. An expression of the type `String`, a type argument `String` and an extension
of `String` in shader code have the meaning that [G1] gives them, in every language version.

[G1] says what a value of the type `String` is in shader code. It does not make the two names
interchangeable: the compiler checks a module without knowing the targets that the module is
compiled for later, so `String` and `StringLiteral` are two types for overload resolution,
for the inference of type arguments and for conformances. An extension that makes `String`
conform to an interface does not make `StringLiteral` conform to it. A module that passes
string constants to generic code extends `StringLiteral`:

```slang
interface IPrintable { int getTag(); }

extension String : IPrintable           // for callers that pass a `String`
{
    int getTag() { return getStringHash(this); }
}

extension StringLiteral : IPrintable    // for callers that pass a string constant
{
    int getTag() { return getStringHash(this); }
}

int tagOf<T : IPrintable>(T value) { return value.getTag(); }

// In a module of Slang 202c:
let a = tagOf("depth");                 // `T` is `StringLiteral` ([C1])
let b = tagOf<String>("depth");         // `T` is `String`: the literal has a context
```

**[G5] What a string constant cannot do.** The operations that need the bytes of a string
when the program runs are not available in shader code, as today: the length of a string,
which SP #046 replaces by `bytes.count`, the conversion from `NativeString` to `String`, and
the declarations of SP #046 ([T1] of that proposal).

**[G6] What this proposal does not change.** `NativeString` can be used in shader code as
today, as the type of the format of `printf`. An attribute is not code that is compiled for a
target: an attribute whose parameter has the type `String` takes a string literal as its
argument, as today.

**[G7] SP #046.** [T2] of SP #046 says that the proposal does not change how the type `String`
and string literals can be used in code that is compiled for a target other than a host
target. [G1] and [G2] of this proposal are that change.

### What this proposal leaves out

Each item below is left out to keep this proposal small, and not because it is unwanted. Later
proposals can add them.

- Operations on string constants that the compiler evaluates: the length of a text, a
  comparison of two texts, concatenation, a part of a text, and formatting a text from
  constants.
- A string constant as a value parameter of a generic declaration.
- A string constant as data: an array of string constants that is indexed when the program
  runs, a field that holds one, and a choice between two constants that is made when the
  program runs. They need a representation of a string constant in the program that runs.
- A hash of a string that the program computes. On the host, a `String` is a key of a
  dictionary through `IHashable` (SP #045).
- A type of a user that a string literal converts to.
- How an application gets the texts of the string constants that a program hashes. The
  interface that the compiler has for it today is not changed.

Alternatives Considered
-----------------------

**One type for both.** `String` could go on meaning a constant in shader code and a value in
host code. The Background section lists what does not fit. The cost grows with SP #046: every
operation that the module `strings` adds is one more member of `String` that does not exist
in shader code, and a library that is written for both kinds of code cannot say in a
signature which kind of string a function takes.

**A modifier instead of a type.** The language has the modifier `constexpr` for a parameter
whose argument has to be known when the program is compiled, and `constexpr String` could
mark a string constant. A modifier of a parameter does not carry over to a result, to a
variable, to a field or to a type argument, and `String` would keep its two meanings wherever
the modifier cannot be written.

**`String` as the type of a literal without a context.** A literal could keep the type
`String` where its context asks for no type, in every language version, which is what Swift
does. After `var name = "sky";` in host code the variable would then be a string, which is
what a program that goes on to modify `name` wants. The price is paid in shader code and in
code that is written for both kinds of target. In shader code of Slang 202d,
`let name = "sky";` would be an error ([G2]) although nothing in it names `String`, and a
generic function that is called with a literal would be specialized for `String`, the type
that shader code is meant to leave behind. With [C1], a literal by itself never brings the
type `String` into a program: a text that is written in the program stays a constant, which
costs nothing when the program runs, until the program names the type `String`, and that is
where a string is made ([C2]). The cost is that host code of Slang 202c writes
`String name = "sky";` where it wrote `var name = "sky";`, and that generic code which takes
literals needs a conformance of `StringLiteral` ([G4]). The compiler reports where a program
has to change: an operation of a string on a string constant, an assignment of a string to
one, and a constraint that `StringLiteral` does not meet are errors.

**`NativeString` as the string type of shader code.** The format of `printf` has this type
already. A `NativeString` is a pointer to bytes, which host code receives from native code
when the program runs, so the type does not say that a text is known when the program is
compiled, and `getStringHash` of a `NativeString` would need the same rule outside the type
that `String` needs today.

**An error without a deprecation.** `String` in shader code could become an error in
Slang 202c at once. Shader code that hashes strings declares them as `String` today, because
there is no other type. A language version in which the old spelling still compiles and the
compiler points at each declaration lets a program move a module to the new version first and
replace the types afterwards.

**No removal.** [G2] could stop at the warning, or not exist, and `String` would remain a
second spelling of `StringLiteral` in shader code. A reader of a signature could then still
not tell which kind of string a function takes, and a module that is written for both kinds
of code could declare a function that compiles for one of them only, without a diagnostic
until it is used.

**An overload of `getStringHash` instead of [C4].** `getStringHash(String)` could stay beside
`getStringHash(StringLiteral)`, without a conversion from `String`. Shader code of an earlier
language version could then not pass its string constants to a function of a newer module
that takes a `StringLiteral`, although the two types mean the same in that code. [C4] makes
the two types convert in both directions exactly where [G1] makes them the same.

**A representation when the program runs.** A string constant could be an integer or a
pointer in the program that runs, so that a program could store string constants in arrays
and choose between them. Shader targets have no pointer to bytes, and an integer that stands
for a text needs a table that the compiler and the application share. The rules of [K3] do
not rule a representation out: a later proposal can make more expressions valid.
