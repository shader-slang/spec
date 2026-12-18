# Expression Type Conversions

A type conversion changes the type of a value. For example, an `int` may be converted to a `float`, and vice
versa.

Slang supports the following kinds of type conversions:

- _Explicit type conversion_ occurs with a _cast expression_ or an _initializer expression_ (see
  below). Explicit type conversion is used to convert a value to a specific type.
- _Implicit type conversion_ occurs when a value of a certain type is used in a context that requires another
  type. Implicit type conversion is sometimes referred to as _type coercion_.
- A _bit cast_ reinterprets the underlying bit pattern of a value of one type as a value of another type.


## Cast Expression

**Grammar:**

Cast expression:
> **`'('`** *`type-expr`* **`')'`** *`base-expr`*

Initializer expression:
> *`type-expr`* **`'('`** *`base-expr`* **`')'`**

A _cast expression_ converts a value (*`base-expr`*) to the desired type (*`type-expr`*). For example,
`(uint32_t)5`.

An _initializer expression_ creates a new value of the desired type (*`type-expr`*) from (*`base-expr`*). For
example, `float(5)`. See [initializer expressions](expressions-initializer.md) for details.

For fundamental types, cast expressions and single-argument initializer expressions have the same
semantics. For user-defined types, a cast expression invokes the single-argument initializer of the target
type.

The table below presents the conversion rules between the fundamental types. In the description column, `src`
is the source value, `S` is its type, and `T` is the target type.

| Source type         | Target type         | Description                                                           |
|---------------------|---------------------|-----------------------------------------------------------------------|
| bool                | integer type        | Same as `(src ? T(1) : T(0))`                                         |
| bool                | floating-point type | Same as `(src ? T(1.0) : T(0.0))`                                     |
| integer type        | bool                | Same as `(src != S(0))`                                               |
| integer type        | integer type        | See below.                                                            |
| integer type        | floating-point type | Rounded to a representable value. Rounding is implementation-defined. |
| floating-point type | bool                | Same as `(src != S(0.0))`                                             |
| floating-point type | integer type        | Rounded to a representable value (round towards zero).                |
| floating-point type | floating-point type | Rounded to a representable value. Rounding is implementation-defined. |


**The procedure for integer-integer conversions:**

1. Match the width of the value with the target type.
   - If the source value type is narrower than the target type, zero-extend (unsigned source type) or
     sign-extend (signed source type) the source value such that the widths match.
   - If the source value type width equals the target type width, do nothing.
   - If the source value type is wider than the target type, discard the high bits of the source
     value such that the widths match.
2. Change the signedness of the value if necessary to match the signedness of the target type.
   - This step does not change the bit representation of the value.

Note that when the source value is representable in the target type, the value does not change in conversion.

If the result of an integer-to-float, float-to-integer, or float-to-float conversion is not representable in
the target type after rounding, the behavior is [undefined](basics-behavior.md).

> 📝 **Remark:** As a compatibility feature for legacy code, Slang 2026 and earlier has special semantics for a
> cast from literal 0 to a user-defined [structure](types-struct.md) type. This is equivalent to initializing
> the structure with a default initializer.
>
> The special semantics are removed in Slang 202c. In Slang 202c, a cast from literal 0 is a regular
> conversion, and it invokes the single-argument initializer of the target type.
>
> ```hlsl
> MyStruct s = (MyStruct)0;
>
> // In Slang 2026 and earlier, the above is the same as
> MyStruct sLegacy = MyStruct();
>
> // From Slang 202c onward, the cast from literal 0 is equivalent to
> MyStruct sNext = MyStruct(0);
> ```
>
> See also GitHub issue [#12045](https://github.com/shader-slang/slang/issues/12045).

### Examples

```hlsl
StructuredBuffer<double> doubleInputs;
RWStructuredBuffer<uint> output;

[numthreads(1,1,1)]
void main(uint3 tid : SV_DispatchThreadID)
{
    int16_t vali16 = 0x8000;
    uint16_t valu16 = 0x8000U;
    output[0] = (uint)vali16; // writes 0xFFFF8000 (sign extension)
    output[1] = (uint)valu16; // writes 0x00008000 (zero extension)

    uint64_t valu64 = 0x123456789ABCDEFLLU;
    output[2] = (uint)valu64; // writes 0x89ABCDEF (discard high bits)

    if ((bool)vali16)
    {
        // branch executed if vali16 != 0 (which it is)
        output[3] = 123U;
    }

    // double -> uint conversion (truncates decimal fraction)
    output[4] = (uint)doubleInputs[0];

    // double -> uint conversion using the initializer syntax
    output[5] = uint(doubleInputs[1]);
}
```

## Cast to Void

A cast to [`void`](types-fundamental.md) is a no-op cast producing a `void` value. The primary use of
a `void` cast is to mark the value as consumed, suppressing the related diagnostics. See also the
[\[NoDiscard\]](https://docs.shader-slang.org/en/latest/external/core-module-reference/attributes/nodiscard-02.html) attribute, which makes discarding
a function result an error unless the result is explicitly cast to `void`.

### Examples

```hlsl
RWStructuredBuffer<uint> output;

enum StatusCode
{
    Success = 0,
    Overflow = 1,
}

[NoDiscard] StatusCode incrementValue(inout uint val)
{
    uint prevVal = val;

    ++val;

    // overflow detection
    return prevVal < val ? StatusCode.Success : StatusCode.Overflow;
}

[numthreads(1,1,1)]
void main(uint3 tid : SV_DispatchThreadID)
{
    // ignore overflow status code
    (void)incrementValue(output[0]);
}
```

<a id="scalar-vector-matrix"></a>
## Conversions Between Scalar, Vector, and Matrix Types

A scalar can be cast to a vector or matrix type. In this conversion, the scalar value is used to
populate every element of the vector or matrix.

A vector can be constructed from elements and smaller vectors. The elements are concatenated to form the new
vector. If the target vector type has more components than were supplied (and at least two were supplied), the
newly constructed vector will be tail-padded by 0. However, see the warning below.

A matrix can be constructed from vectors in the following ways:

- `R` row vectors `vector<T,C>` to a matrix `matrix<V,R,C>` using the constructor syntax. `V` must be
  convertible from `T`.
- Matrix extension with a row vector using the constructor syntax: `matrix<T,R-1,C>` and `vector<U,C>` &rarr;
  `matrix<V,R,C>`. `V` must be convertible from `T` and `U`.
- Conversions between `matrix<T,2,2>` and `vector<T,4>` types with the cast or constructor syntax. The vector
  elements are mapped to matrix elements as follows:
  - vector elements 0, 1 &harr; matrix row 0
  - vector elements 2, 3 &harr; matrix row 1

For details, see [vector initialization functions](https://docs.shader-slang.org/en/latest/external/core-module-reference/types/vector/init.html) and
[matrix initialization functions](https://docs.shader-slang.org/en/latest/external/core-module-reference/types/matrix/init.html).

> ⚠️ **Warning:** In Slang 2025 and earlier, a 4-dimensional vector could be constructed from a 2-dimensional
> vector (`vector<T,2>`) and a single element (`T`). However, the single element would be implicitly
> converted to a 2-dimensional vector with element broadcast instead of tail-padding by 0. As a result,
> `float4(float2(7, 8), 9)` would yield `{ 7, 8, 9, 9 }`. To avoid confusion, these constructors have been
> removed in Slang 2026. See GitHub issue [#12093](https://github.com/shader-slang/slang/issues/12093) for
> details.

> ⚠️ **Warning:** Constructing a vector using an initializer list with a single element is equivalent to
> initializing with a scalar. That is, the element is broadcast to every component:
>
> ```hlsl
> int4 v0 = 1;        // { 1, 1, 1, 1 } - broadcast
> int4 v1 = { 1 };    // { 1, 1, 1, 1 } - broadcast
> int4 v2 = { 1, 1 }; // { 1, 1, 0, 0 } - tail-pad with 0
> ```

### Examples

```hlsl
RWStructuredBuffer<float> output;

[numthreads(1,1,1)]
void main(uint3 tid : SV_DispatchThreadID)
{
    vector<float,2> v0;

    // explicit conversion from a scalar 2.0 to vector
    v0 = (vector<float,2>)2.0;

    // then assign 1.0 to the first element of v0
    v0.x = 1.0;

    vector<float,2> v1 = { 3, 4 };
    vector<float,2> v2 = { 5, 6 };
    vector<float,2> v3 = { 7, 8 };

    // construct a matrix from 3 row vectors
    matrix<float,3,2> m_3x2 = { v0, v1, v2 };

    // construct a matrix from a smaller matrix
    // and an additional row vector
    matrix<float,4,2> m_4x2 = { m_3x2, v3 };

    // write out m_4x2
    output[0] = m_4x2[0][0]; // 1.0
    output[1] = m_4x2[0][1]; // 2.0
    output[2] = m_4x2[1][0]; // 3.0
    output[3] = m_4x2[1][1]; // 4.0
    output[4] = m_4x2[2][0]; // 5.0
    output[5] = m_4x2[2][1]; // 6.0
    output[6] = m_4x2[3][0]; // 7.0
    output[7] = m_4x2[3][1]; // 8.0

    matrix<float,2,2> m_2x2 = { 9, 10, 11, 12 };
    vector<float,4> v4 = (vector<float,4>)m_2x2;
    output[8] = v4.x;  // 9.0
    output[9] = v4.y;  // 10.0
    output[10] = v4.z; // 11.0
    output[11] = v4.w; // 12.0

    // construct a 4-dim vector from a 2-dim vector
    // and two elements
    vector<float,2> v5 = { 14, 15 };
    vector<float,4> v6 = { 13, v5, 16 };
    output[12] = v6.x; // 13.0
    output[13] = v6.y; // 14.0
    output[14] = v6.z; // 15.0
    output[15] = v6.w; // 16.0
}
```

## Implicit Type Conversion

Implicit type conversion occurs when the type of a value does not match the required type, a conversion to the
required type exists, and that conversion is allowed to be applied implicitly.

The following table lists implicit conversions in Slang. The first matching row determines the outcome. The
columns give the outcome in each language version, where _ok_ means that the conversion is allowed without a
diagnostic.

| Implicit conversion                                                  | 2018–2026                                     | 202c                                          | 202d (proposed)                               |
|----------------------------------------------------------------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------------------|
| conversions to `intptr_t` and `uintptr_t`                            | warning (6)                                   | warning (6)                                   | error (6)                                     |
| conversions from `intptr_t` and `uintptr_t`                          | warning                                       | warning                                       | error                                         |
| `bool` to an integer type                                            | ok                                            | warning                                       | error                                         |
| `bool` to a floating-point type                                      | warning                                       | warning                                       | error                                         |
| integer type to `bool`                                               | warning                                       | warning                                       | error                                         |
| integer type to a narrower integer type                              | warning (1)                                   | warning (2)                                   | error (2)                                     |
| integer type to a same-width integer type with different signedness  | ok (3)                                        | warning (2)                                   | error (2)                                     |
| signed integer type to a wider unsigned integer type                 | warning (1)                                   | warning (2)                                   | error (2)                                     |
| unsigned integer type to a wider signed integer type                 | ok                                            | ok                                            | ok                                            |
| integer type to a wider integer type, same signedness                | ok                                            | ok                                            | ok                                            |
| `int`/`uint` to `float`                                              | ok (5)                                        | warning (2)                                   | error (2)                                     |
| integer type other than `int`/`uint` to `float`                      | warning (2)                                   | warning (2)                                   | error (2)                                     |
| integer type to a floating-point type other than `float`             | warning (2)                                   | warning (2)                                   | error (2)                                     |
| floating-point type to `bool` or an integer type                     | warning                                       | warning                                       | error                                         |
| narrowing floating-point type conversion                             | warning                                       | warning                                       | error                                         |
| floating-point type to `double` in an operand or invocation argument | warning (4)                                   | warning                                       | warning                                       |
| non-narrowing floating-point type conversion                         | ok                                            | ok                                            | ok                                            |
| vector to vector, matrix to matrix (same shape)                      | same as the element type conversion           | same as the element type conversion           | same as the element type conversion           |
| scalar to vector, scalar to matrix                                   | same as the scalar to element type conversion | same as the scalar to element type conversion | same as the scalar to element type conversion |
| `enum` type to its tag type                                          | ok                                            | ok                                            | ok                                            |
| `nullptr` to any pointer type                                        | ok                                            | ok                                            | ok                                            |
| `none` or a value of `T` to `Optional<T>`                            | ok                                            | ok                                            | ok                                            |
| sized array to unsized array of the same element type                | ok                                            | ok                                            | ok                                            |
| a type to an interface it conforms to                                | ok                                            | ok                                            | ok                                            |

Notes:

1. The conversion is not diagnosed when the source is a
   [compile-time constant](expressions-evaluation-classes.md#evaluation-classes) and its value _v_ is
   representable in the destination type's width as either a signed or an unsigned integer, that is,
   −2^(N−1) ≤ _v_ ≤ 2^N − 1 for an N-bit destination. For example: `int8_t ok1 = 254; uint16_t ok2 = -29873;`
   are allowed, while `uint8_t diagnosed1 = -129; int16_t diagnosed2 = 65537;` are diagnosed.
2. The conversion is not diagnosed when either of the following applies:
   1. The source is a [compile-time constant](expressions-evaluation-classes.md#evaluation-classes) whose
      value is unchanged by the conversion. For example: `uint8_t sum = 1 + 2;` is allowed. Note that `1 + 2`
      has type `int`.
   2. The source is a binary, octal, or hexadecimal integer literal without a `U` or `Z` suffix, and the
      conversion does not change its bit representation. For example, in Slang 202c and later,
      `int ok = 0x81818181;` is not diagnosed, while `int diagnosed = 2172748161;` is, even though the value
      is the same in both declarations. Note that `0x81818181` has type `uint`, and `2172748161` has type
      `int64_t`.
3. Diagnosed by an opt-in warning once GitHub issue
   [#12928](https://github.com/shader-slang/slang/issues/12928) is implemented.
4. Literals of type `float` are exempt. For example: `double d = 123.0fl; d += 5.0;` is allowed, while
   `d += 5.0h;` is diagnosed. Note that `5.0` has type `float`, and `5.0h` has type `half`.
5. The conversion is diagnosed when the source is a
   [compile-time constant](expressions-evaluation-classes.md#evaluation-classes) whose value changes in the
   conversion. For example: `float f = 16777217;` is diagnosed, since 16777217 cannot be represented exactly
   as a `float`.
6. The conversion is not diagnosed when the source is an unsuffixed integer literal with the value 0. For
   example: `uintptr_t rawPtrValue = 0;` is allowed.

In addition, an untyped initializer list can be converted to a type that accepts the initializer list as its
initializer.

Finally, one implicit conversion exists **only as a source-compatibility feature for the HLSL-flavored
dialect** and is intentionally kept out of the table above. It is more restricted than the conversions in the
table: it is unavailable in Slang-dialect code entirely, and is provided only so that existing HLSL shaders
that rely on an enum decaying to an arithmetic value continue to compile.

- An **unscoped** `enum` (one made unscoped by `-unscoped-enum` or an explicit `[UnscopedEnum]`), in a `.hlsl`
  translation unit, implicitly converts to any builtin scalar type other than `bool` that its tag type can
  convert to, performed as `enum` &rarr; tag type &rarr; destination. This does not apply to scoped enums, to
  `enum class`, or to any enum in a Slang-dialect translation unit.

> 📝 **Remark 1:** Some common contexts for implicit type conversions:
>
> - Assigning a value of one type to a variable of another type
> - [Function call](expressions-operators.md#call-expression) where the argument type does not match the
>   parameter type
> - [Operator](expressions-operators.md#built-in-operators) call where the argument type does not match the
>   parameter type
> - [Generic argument application](generics.md) where the argument type does not match the generic parameter
>   type

> 📝 **Remark 2:** Some rationale for the implicit conversion rules:
>
> - Implicit conversions should be safe. Explicit conversions should be used when the conversion may be
>   surprising.
> - Range-narrowing conversions should be diagnosed in general, since these conversions may change the value.
> - Range-widening conversions should be allowed by default. The exceptions are (1) floating-point to `double`
>   conversions in operands and call arguments, which can have an unexpected performance impact;
>   (2) integer-to-floating-point conversions, since these are often bugs in the code; and (3) conversions
>   from `bool` to other types, since these are often bugs in the code, too. Besides, the only
>   integer-to-floating-point conversions that are always exact are 8-bit integers to `half`, integers of at
>   most 16 bits to `float`, and integers of at most 32 bits to `double`.
> - Conversions of integer values known at compile time to any integer or floating-point type should be
>   allowed as long as the value does not change in the conversion.
> - Binary/octal/hexadecimal literals should be convertible to integer types with different signedness when
>   the bit representation does not change.
> - Slang 2018–2026 is more relaxed than desirable: some conversions that should be diagnosed are allowed,
>   because new warnings would be too noisy for existing applications.
> - Slang 202c makes all problematic conversions warnings, and Slang 202d (proposed) makes them errors. Slang
>   202c provides a transition period for migration. The floating-point to `double` warning stays a
>   suppressible warning in Slang 202d, because the value does not change in the conversion.

> ⚠️ **Warning:** The `T` &rarr; `vector<T,2>` implicit conversion is why, in Slang 2025 and earlier,
> `vector<T,4>` accepted the three-component initializers `(vector<T,2>, T)` and `(T, vector<T,2>)` with
> scalar element broadcast instead of tail-padding by 0. Those initializers have been removed in Slang 2026.
> See the warning under [Conversions Between Scalar, Vector, and Matrix Types](#scalar-vector-matrix).

### Examples

**Scalar to vector, scalar to matrix**

```hlsl
RWStructuredBuffer<float> output;

[numthreads(1,1,1)]
void main(uint3 tid : SV_DispatchThreadID)
{
    vector<float, 4> v0;

    // implicit conversion from scalar to vector
    v0 = 1.0; // { 1.0, 1.0, 1.0, 1.0 }

    matrix<float, 3, 2> m0;

    // implicit conversion from scalar to matrix
    m0 = 2.0; // { 2.0, 2.0,  2.0, 2.0,  2.0, 2.0 }

    output[0] = v0.x; // 1.0
    output[1] = v0.y; // 1.0
    output[2] = v0.z; // 1.0
    output[3] = v0.w; // 1.0
    output[4] = m0[0][0]; // 2.0
    output[5] = m0[0][1]; // 2.0
    output[6] = m0[1][0]; // 2.0
    output[7] = m0[1][1]; // 2.0
    output[8] = m0[2][0]; // 2.0
    output[9] = m0[2][1]; // 2.0
}
```

**Value and `none` to Optional**

```hlsl
StructuredBuffer<int64_t> input;
RWStructuredBuffer<int> output;

static int index = 0;

void maybeWriteToOutput(Optional<int> optVal)
{
    // the special 'if' syntax for checking whether
    // optVal has a value and assigning the value
    if (let val = optVal)
    {
        // ok, we have a value. Let's write it
        output[index++] = val;
    }
}

// Return an optional with a value if val64 is in bounds
// for 'int', otherwise return an optional without a value
Optional<int> boundsCheckForInt32(int64_t val64)
{
    int val32 = (int)val64;

    // check whether the value survived the cast
    if (val32 == val64)
    {
        // survived, the value is implicitly converted to
        // an Optional<int> holding the value
        return val32;
    }
    else
    {
        // didn't survive, 'none' is implicitly converted to
        // an Optional<int> holding nothing
        return none;
    }
}

[numthreads(1,1,1)]
void main()
{
    // write 256 entries from input to output, skipping
    // input values that are out of bounds
    for (uint i = 0; i < 256; ++i)
        maybeWriteToOutput(boundsCheckForInt32(input[i]));
}
```

**Enum to tag type**

```hlsl
RWStructuredBuffer<uint> output;

enum TestEnum : uint
{
    Zero = 0,
    One = 1,
    Two = 2,
    Three = 3,
}

[numthreads(1,1,1)]
void main()
{
    // explicit cast is not needed here, since the enum
    // tag type matches the type of the assigned variable
    output[0] = TestEnum.Zero;  // 0
    output[1] = TestEnum.One;   // 1
    output[2] = TestEnum.Two;   // 2
    output[3] = TestEnum.Three; // 3

    // however, a cast would be needed here, since this
    // is not an exact match
    // uint64_t v = TestEnum.Zero;
}
```

**Implicit initializer list conversions**

```hlsl
RWStructuredBuffer<int> output;

int2 someFunc(int3 v)
{
    // int2 has an (int, int) initializer, so we can create
    // the return value using an { int, int } initializer list.
    //
    // The list is converted to int2 by invoking int2.__init(int, int).
    return { v.x + v.y + v.z, 1001 };
}

[numthreads(1,1,1)]
void main()
{
    int2 a = { 1, 2 };
    int b = 3;

    // Assign new values to 'a', overwriting the previous value.
    // Initializer list { int, int } is converted to int2 when
    // invoking the assignment operator function.
    a = { 9, 5 };

    // Since int3 has an (int2, int) initializer, { a, b } is converted
    // to int3 when calling someFunc
    a = someFunc({ a, b });

    output[0] = a.x; // 9 + 5 + 3 = 17
    output[1] = a.y; // 1001
}
```

## Bit Cast and Reinterpret Cast

A bit cast reinterprets an existing bit pattern as another type of the same size. A bit cast is invoked using
the [bit\_cast](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/bit_cast.html) function. How values are encoded as
underlying bit patterns is generally [implementation-defined](basics-behavior.md). However, an application can
reasonably expect the following:

- Signed integers are two's complement.
- The [floating-point types](types-fundamental.md#floating) `half`, `float`, and `double` use the IEEE 754
  encoding.

The core module also offers the following concrete HLSL-compatibility conversion and bit-cast functions:

- [asdouble](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asdouble.html)
- [asfloat](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asfloat.html)
- [asfloat16](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asfloat16.html)
- [asint](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asint.html)
- [asint16](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asint16.html)
- [asuint](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asuint.html)
- [asuint16](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/asuint16.html)
- [f16tof32](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/f16tof32.html)
- [f32tof16](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/f32tof16.html)

A reinterpret cast is more general, and it allows reinterpreting a bit pattern of a different size than the
target type. A reinterpret cast is invoked using the
[reinterpret](https://docs.shader-slang.org/en/latest/external/core-module-reference/global-decls/reinterpret.html) function, and it uses the same
union type emulation as [interface-conforming variants](types-interface.md).

> 📝 **Remark:** A reinterpret cast is currently implemented by packing the source value into an `AnyValue`
> struct, which is then unpacked as the target type.

### Examples

```hlsl
RWStructuredBuffer<uint> output;

[numthreads(1,1,1)]
void main(uint3 tid : SV_DispatchThreadID)
{
    float f = 1.0#INF; // positive infinity

    // writes the bit pattern for 32-bit floating-point positive infinity
    output[0] = bit_cast<uint>(f); // 0x7F800000U
}
```
