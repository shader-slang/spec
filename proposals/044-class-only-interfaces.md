SP #044: Class-only interfaces
=================

This proposal adds *class-only interfaces*: interfaces that only classes can implement. A value
of a class-only interface type is a reference to an object, in the same way as a value of a class
type is, and a call through it runs the method of the class that the object was created from.
With a class-only interface a program can keep objects of different classes in one variable,
field or array, and choose among them when it runs.

An interface is made class-only by inheriting from a new built-in interface, `IClass`, which
every class implements and which no other type can implement.

Status
------

Status: Design Review

Implementation: [PR 15100](https://github.com/shader-slang/slang/pull/15100)

Author: Yong He

Reviewer: TBD

Background
----------

A `class` in Slang declares a reference type. An object of a class is created with `new`, a value
of the class type is a reference to an object, and copying the value copies the reference.
Classes are available on CPU host targets only.

An `interface` can be used in two ways. As a constraint on a generic type parameter, it lets the
compiler specialize the generic for each type argument. As a type, it lets a variable hold a
value of any type that implements the interface, and the implementation to call is chosen when
the program runs.

A value of an interface type holds a *copy* of a value of the implementing type, in storage of a
fixed size. The implementing types therefore have to be plain data of a bounded size, and the
interface value behaves like the value it wraps: assigning it makes a copy, and a method that
modifies it needs a mutable variable. This model fits structs, and it is what code for a GPU
needs. It does not fit classes:

- **An object cannot be copied into an interface value.** What the interface value has to hold
  is a reference to the object. A class can implement an interface today and can be the argument
  of a generic that the interface constrains, but the compiler rejects a program in which a
  variable of an interface type can hold objects of more than one class.
- **The type does not say whether a value is shared.** Given `IShape s`, a reader cannot tell
  whether `s` is a copy with value semantics or a reference to an object that other code can
  see and change. The author of the interface cannot say which one is meant either.
- **Interfaces marked `[COM]` are the only interfaces whose values are references.** They exist
  for interoperation with C++: such an interface needs a GUID, cannot declare associated types,
  and follows the calling and reference-counting conventions of COM.

Related Work
------------

**Swift** has `AnyObject`, "the protocol to which all classes implicitly conform". A protocol
that inherits from it, `protocol Shape: AnyObject`, can only be adopted by classes. A value of
such a protocol type is a reference, and because it is known to be one, a property of the
protocol can be assigned through a `let` constant, which is not allowed for a protocol that a
struct may adopt. A generic parameter can be constrained with `T: AnyObject` to accept classes
only.

**C#, Java and Kotlin** make every interface type a reference type. In C#, where a struct can
implement an interface, converting the struct to the interface type *boxes* it: a copy is placed
in a new object and the interface value refers to that object.

**Rust** separates the two concerns. `dyn Trait` is the type of a value whose concrete type is
chosen at run time, and it is always used behind a pointer type, such as `Box<dyn Trait>` or
`Rc<dyn Trait>`, which decides whether the value is owned or shared.

**C++** expresses the same with an abstract base class and a pointer or `std::shared_ptr` to it.

This proposal follows Swift.

Proposed Approach
-----------------

The core module declares an interface `IClass`. An interface that inherits from it is a
class-only interface:

```slang
interface IShape : IClass
{
    float area();
    void scale(float factor);
}

class Circle : IShape
{
    float radius;
    __init(float r) { radius = r; }
    float area() { return 3.14159f * radius * radius; }
    void scale(float factor) { radius *= factor; }
}

class Rect : IShape
{
    float width;
    float height;
    __init(float w, float h) { width = w; height = h; }
    float area() { return width * height; }
    void scale(float factor) { width *= factor; height *= factor; }
}
```

A variable of type `IShape` refers to an object of some class that implements `IShape`:

```slang
float totalArea(IShape shapes[2])
{
    return shapes[0].area() + shapes[1].area();     // calls `Circle.area` and `Rect.area`
}

void test()
{
    let circle = new Circle(1.0f);
    IShape shapes[2] = { circle, new Rect(2.0f, 3.0f) };

    let first = shapes[0];      // `first`, `shapes[0]` and `circle` refer to one object
    first.scale(2.0f);          // so `circle.radius` is 2 now

    let total = totalArea(shapes);
}
```

What a programmer needs to know:

- **`IClass`.** Every class implements `IClass` without saying so. A struct or an enum cannot
  implement it.
- **Class-only interfaces.** An interface that inherits from `IClass`, directly or through
  another interface, is class-only: only a class can implement it.
- **A value is a reference.** A value of a class-only interface type refers to an object. Copying
  the value copies the reference, not the object. Like a value of a class type, it always refers
  to an object; a reference that may be absent is written `Optional<IShape>`.
- **A call runs the code of the object's class.** Any number of classes can implement the
  interface, and their fields can have any type, including class and interface types.
- **No `[mutating]`.** The methods and property setters of a class-only interface can change the
  object and can be called through a `let` variable, as those of a class can.
- **Conversions.** A reference of a class type converts implicitly to every class-only interface
  that the class implements, and `as` and `is` convert it back.
- **Lifetimes.** A value of a class-only interface type keeps its object alive like any other
  reference.
- **Generics.** A type parameter constrained with `T : IClass`, or with any class-only
  interface, accepts classes only. A class-only interface type is not a type argument itself:
  `Box<Circle>` is allowed and `Box<IShape>` is an error.
- **Other interfaces do not change.** An interface that does not inherit from `IClass` keeps the
  meaning that it has today.

Detailed Explanation
--------------------

The rules below are numbered so that they can be referred to. The terms *object*, *reference*,
*holder* and *release* are used as [SP #042](042-class-deinitializers.md) defines them.

### Terms

- A **class-only interface** is the interface `IClass`, or an interface that inherits from a
  class-only interface.
- A **COM interface** is an interface that is declared with the `[COM]` attribute.
- An **ordinary interface** is an interface that is neither a class-only interface nor a COM
  interface.

### The interface `IClass`

**[C1]** The core module declares the interface `IClass`. It has no requirements.

**[C2]** Every class conforms to `IClass`. The conformance is implicit: a class does not list
`IClass` among its bases. A class that lists it anyway is accepted, and the entry has no effect.

**[C3]** No type other than a class conforms to `IClass`. It is an error to list `IClass` among
the bases of a `struct` or an `enum`, and it is an error for an `extension` to add a conformance
to `IClass` to a type that is not a class.

### Class-only interfaces

**[I1]** An interface that lists a class-only interface among its bases is class-only. Listing
`IClass` itself is the simplest way; inheriting from another class-only interface has the same
effect:

```slang
interface IShape : IClass { ... }       // class-only
interface IPolygon : IShape { ... }     // class-only, because `IShape` is
```

**[I2]** Whether an interface is class-only is decided by the declaration of the interface
alone. Nothing outside the declaration can change it: an interface type cannot be extended, and
which types implement the interface plays no role.

**[I3]** Only a class can conform to a class-only interface. It is an error to list a class-only
interface among the bases of a `struct` or an `enum`, and it is an error for an `extension` to
add a conformance to a class-only interface to a type that is not a class. An `extension` of a
class may add such a conformance.

**[I4]** A class-only interface may declare the members that an ordinary interface may declare,
with the receivers that [I5] gives them, and may be used wherever an ordinary interface may be
used: as a constraint, and as a type.

**[I5] Receivers.** In a member of a class-only interface, `this` is a reference to the object,
as it is in a member of a class. A method, a property accessor or a subscript accessor of a
class-only interface may therefore change the object, and it can be called on a reference that
is held by an immutable variable or by an `in` parameter:

```slang
interface ICounter : IClass
{
    void increment();
    property int count { get; set; }
}

void reset(ICounter counter)
{
    let c = counter;
    c.count = 0;            // allowed: assigns a property of the object, not the variable `c`
    c.increment();
}
```

A receiver-mode specifier, such as `[mutating]`, is an error on a member of a class-only
interface, as it is on a member of a class.

**[I6] Ordinary bases.** A class-only interface may also inherit from ordinary interfaces. The
members that it inherits from an ordinary interface keep the receivers that the ordinary
interface declares for them.

**[I7] COM interfaces.** A COM interface is not a class-only interface: an object behind a COM
interface need not be an object of a Slang class. A COM interface cannot inherit from a
class-only interface, and a class-only interface cannot inherit from a COM interface. A class
may conform to interfaces of both kinds.

**[I8] `[anyValueSize]`.** The `[anyValueSize]` attribute bounds the size of the types that
implement an ordinary interface. It has no meaning for a class-only interface ([V7]), and it is
an error to write it on one.

**[I9] `dyn`.** [SP #024](024-any-dyn-types.md) adds the `dyn` qualifier for an interface whose
values choose their implementation when the program runs. `IClass` is a `dyn` interface, so a
class-only interface may be declared `dyn`, and a variable of type `dyn IClass` can refer to any
object. The rules of SP #024 for the declaration of a `dyn` interface apply to a `dyn`
class-only interface. The rules of SP #024 for a type that conforms to a `dyn` interface do not
apply to a class that conforms to a class-only interface: they exist because a value of an
ordinary interface type holds a copy of a value of the conforming type, and a value of a
class-only interface type holds a reference ([V1]).

```slang
dyn interface IShape : IClass
{
    float area();
}

class TexturedShape : IShape    // allowed, although the class has a field of an opaque type
{
    Texture2D texture;
    float area() { return 2.0f; }
}
```

### Values of a class-only interface type

In the rules of this section, `I` is a class-only interface.

**[V1] References.** A value of type `I` is a reference to an object of a class that conforms to
`I`. It is a reference in the sense of SP #042. Everything that SP #042 says about references
applies to it: the variable, parameter, field or temporary that holds the value is a holder, the
object stays alive as long as a holder refers to it, and releasing the last reference destroys
the object according to the class that the object was created from.

**[V2] Copies.** Initializing or assigning a variable of type `I` from another value of type `I`
copies the reference. Both then refer to the same object, and a change that is made through one
of them is visible through the other. No operation on a value of type `I` copies an object.

**[V3] No null.** A value of type `I` always refers to an object. The type has no default value,
and a variable of type `I`, or of a type that contains a value of type `I`, must be initialized
before it is read, under the rules that apply to a variable of a class type. A reference that
may be absent has the type `Optional<I>`, whose value `none` refers to nothing.

**[V4] Conversions to `I`.** These conversions are implicit:

- from a class type that conforms to `I`;
- from a class-only interface type that inherits from `I`, directly or indirectly;
- from a generic type parameter that is constrained to conform to `I`.

The result refers to the object that the operand refers to. A conversion never creates an
object.

Every class conforms to `IClass` ([C2]) and every class-only interface inherits from it, so a
variable of type `IClass` can hold a reference to any object.

**[V5] Dynamic dispatch.** A call to a method of `I`, or an access to a property or a subscript
of `I`, through a value of type `I` runs the implementation that the class of the object
provides. The class is determined when the program runs.

**[V6] `is` and `as`.** For a value `v` of type `I` and a class `C` that conforms to `I`,
`v is C` is `true` exactly when `v` refers to an object that was created as a `C`. `v as C` has
the type `Optional<C>`: it holds a reference to the same object when `v is C`, and is `none`
otherwise.

**[V7] Implementing classes are not restricted.** A class that conforms to `I` may have fields
of any type that a field of a class can have, including class types, interface types and `I`
itself, and it may have any size. A value of type `I` has the size of a value of a class type,
whichever classes conform to `I`:

```slang
interface INode : IClass
{
    int sum();
}

class Leaf : INode
{
    int value;
    __init(int v) { value = v; }
    int sum() { return value; }
}

class Pair : INode
{
    INode left;
    INode right;
    __init(INode l, INode r) { left = l; right = r; }
    int sum() { return left.sum() + right.sum(); }
}
```

**[V8] Where a value can be stored.** A value of type `I` can be stored wherever a value of a
class type can: in a local or global variable, in a parameter, in the result of a function, in a
field of a struct or a class, in an element of an array or a tuple, and in an `Optional`.

**[V9] No `reinterpret`.** It is an error for a value of type `I` to be the operand or the result
of `reinterpret`. A `reinterpret` gives the bytes of a value another type, and a reference
cannot be given a type that its object does not have. The same holds for a value of a class
type, except that a `reinterpret` from a class type to the same class type is allowed and
changes nothing.

### Generics

**[G1]** A generic type parameter with a constraint `T : I`, where `I` is a class-only
interface, accepts a type argument only if the argument conforms to `I`. From [I3] it follows
that the argument is a class, or a type parameter that is constrained in the same way. The
constraint `T : IClass` accepts every class and nothing else.

**[G2]** A member of `I` that is accessed through a value of type `T` has the receiver that
[I5] describes.

**[G3] Type arguments.** It is an error for a class-only interface type to be a type argument
of a generic that a program declares, whether the argument is written or inferred. A generic is
specialized for its type arguments when the program is compiled, and the class of the object
that a value of a class-only interface type refers to is known only when the program runs.

```slang
struct Box<T> { T value; }
T first<T>(T values[2]) { return values[0]; }

void test(IShape shapes[2], Circle circles[2])
{
    Box<IShape> a;              // error
    let b = first(shapes);      // error: `T` is inferred as `IShape`
    Box<Circle> c;              // allowed
    let d = first(circles);     // allowed
}
```

The types of [V8] are not generics that a program declares: `Optional<IShape>`, an array of
`IShape` and a tuple with an element of type `IShape` are allowed. A type that holds a value of
a class-only interface type, such as `Optional<IShape>` or a struct with a field of type
`IShape`, can be a type argument.

This proposal does not change what happens when a value of an interface type is passed to a
parameter whose type is a type parameter, as in `T pass<T>(T value)` called with a value of type
`IShape`. The rules that apply to a value of an ordinary interface type apply there.

### Modules and targets

**[M1] Modules.** A class may conform to a class-only interface that another module declares.
Dynamic dispatch ([V5]) reaches the implementation of every class of the program, whichever
module declares the class.

**[T1] Targets.** A class-only interface type can be used on the targets on which class types
can be used.

### What this proposal leaves out

The first two items are planned as later proposals.

- **Classes behind ordinary interfaces.** A class may conform to an ordinary interface, and
  generic code that the interface constrains accepts the class, as before. This proposal does
  not change what a value of an ordinary interface type can hold. A later proposal is expected
  to let such a value hold either a value of a struct type or a reference to an object, chosen
  when the program runs. Until then, a conversion from a class-only interface type to an
  ordinary interface that it inherits from ([I6]) is subject to the same limits as a conversion
  from a class type.
- **Boxing.** A value of a struct type cannot be converted to a class-only interface type,
  because a struct cannot conform to one ([I3]). A language can allow it by placing a copy of the
  value in a new object, as C# does. The same technique would let a value of an ordinary
  interface type hold a struct that is larger than the size that the interface allows for, or
  a struct that holds references. This proposal does not add boxing in either form.
- **Conversions between interface types other than to a base.** `as` and `is` with an interface
  type as the right operand are not covered.
- **Comparing references.** This proposal adds no operation that tells whether two references
  refer to the same object.
- **Generic extensions.** An extension of a type parameter, such as
  `extension<T : IShape> T : IDrawable`, cannot add a conformance to a class-only interface
  ([I3]), even where the constraint makes `T` a class.
- **Class inheritance.** Classes cannot inherit from other classes today. A proposal that adds
  class inheritance has to say how a derived class takes part in the conformances of its base.

Alternatives Considered
-----------------------

**An attribute or a modifier on the interface.** `[ClassOnly] interface IShape` or
`class interface IShape` would mark the interface without a built-in base. A base interface does
more with fewer rules: the same name serves as a generic constraint (`T : IClass`) and as the
type of a reference to any object, and an interface that inherits from a class-only interface is
class-only by the ordinary meaning of inheritance, where an attribute would need a rule that
says whether it is inherited or has to be repeated.

**Deciding by the implementing types.** The compiler could treat an interface as class-only
when only classes implement it. The meaning of `IShape s` would then depend on every module that
is linked into the program: a struct that implements `IShape` in another module would turn the
references into copies. With `IClass`, the declaration of the interface decides.

**Letting every interface hold classes.** Without a distinction, every value of an interface
type would have to be able to hold either a copy of a struct or a reference to an object. Code
for a GPU, where classes do not exist, would get no benefit, a reader could still not tell
whether a value is shared, and the rules for receivers ([I5]) could not be stated, because the
receiver of a struct method is a value. Holding classes in ordinary interfaces is useful where
one interface has to serve both structs and classes, and is left to a later proposal; an
interface that is meant for classes should be able to say so.

**Using COM interfaces.** A `[COM]` interface is already implemented by classes only. Its
purpose is a stable binary interface to code in other languages, which is why it requires a GUID
and restricts its members. A class-only interface is for Slang code that talks to Slang code,
and has none of these restrictions.

**Allowing `[mutating]` on the members.** The receiver of a `[mutating]` method is a variable
that the method may assign. For a reference that would mean replacing the object that the
variable refers to, which a class member cannot do either. Accepting the specifier and giving it
no meaning would invite the reading that an unmarked method cannot change the object.

**A null reference instead of `Optional`.** A value of a class-only interface type could be
allowed to be null, as an interface reference is in C# and Java. Class types have no null in
Slang, and `Optional` already expresses an absent reference in a way that the compiler can
check.

**Boxing structs so that they can implement class-only interfaces.** See the list of what the
proposal leaves out. Boxing changes the meaning of a conversion from "refer to the same thing"
to "make a copy", which is the distinction that a class-only interface exists to make visible.

**Other names.** `AnyObject` is the name in Swift, but core module interfaces in Slang start
with `I`. `IObject` is close to the names of COM (`IUnknown`) and of host application types.
`IClass` says what the constraint means: the type is a class.
