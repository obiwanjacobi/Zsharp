# Enums

Enums are groups of values that belong together.
An enum is basically a value type that has its possible values predefined.

> These values all have to be available at compile time, they cannot be calculated at runtime.

As with all type names, the name of the enum type has to start with a capital letter. The enum declaration looks very much like the declaration of a structure, but the use of the equals sign (and the absence of data types) make it an enum.

Here is an intuitive declaration of an enum type.

```csharp
MyEnum
    opt1, opt2, opt3
```

| .NET emits | .NET imports |
| -- | -- |
| A .NET `enum` with the same option names and values. The base type is the inferred integer type (`U8` → `byte`). | A .NET `enum` is a Z# enum with the same options and values. |

Because the values were not specifically listed, they are assigned by the compiler and start at 0 (zero) in order of declaration.
So `opt1` would be 0, `opt2` would be 1 and `opt3` would be 2. You can assign these values specifically.

```csharp
MyEnum
    opt1 = 0
    opt2 = 10
    opt3 = 20
```

The literal values can be specified using any valid format. See [Literals](../lexical/literals.md)

Enums can be exported from a module. In that case it is part of the API interface and all values must be assigned explicitly. You're less likely to break a public API when adding new enum options if its values are explicitly listed.

```csharp
#pub MyEnum
    opt0 = 0
    opt1 = 1
    opt2        // error!
```

| .NET emits | .NET imports |
| -- | -- |
| A `public enum`; an enum that is not exported is `private` (see [Z# to .NET](../interop/dotnet.md)). | A public .NET `enum` is used like an exported Z# enum. |

The type of the enum in the previous example is defaulted to `U8`. But you can be explicit about it and / or choose a different type. If not explicitly specified, the base-type is inferred from the option's value-range (smallest fit).

Here is how that would look:

```csharp
MyEnum: I8
    opt1 = -1      // can have negative values
    opt2 = 0
    opt3 = 1
```

| .NET emits | .NET imports |
| -- | -- |
| The base type becomes the matching .NET integer type: `enum MyEnum : sbyte` for `I8`. | The .NET base type maps to the Z# integer type (`short` → `I16`). A .NET enum without an explicit base type is `I32`. |

Here is an example how to do flags:

```csharp
MyBigEnum: U16
    flag = 0x8000
    mask = 0x00F0
```

Only flags enums (`Bits`, see [Bits / Flags](#bits--flags)) allow the [bitwise operators](../lexical/operators.md#bitwise-operators): on other enums they are a compile error.

## String Enum

You can even specify a string:

```csharp
StrEnum: Str
    Low = "Low_Option"
    Mid = "Mid_Option"
    High = "High_Option"
```

Each option has a string value. Also note that the option names may also begin with a capital letter.

Leave out the string literal values:

```csharp
StrEnum: Str
    Low
    Mid
    High
```

And now `StrEnum.Low` is the value `"Low"`, the same as the name of the enum option.

| .NET emits | .NET imports |
| -- | -- |
| A static class with constant fields (and helper functions). | n/a: .NET has no string enums. |

---

> TBD: Allow `Str` enums to be used as indexers into a `Map`.

```csharp
Names: Str
    Field1
    Field2


map := ([Field1] = "Field1", [Field2] = "Field2")

v := map[Names.Field1]   // 'Field1'

// alternate map syntax?
v := map.Field1          // 'Field1'
```

## Bits / Flags

Flags are represented by `Bits`.

Autonumbering for a flags enum targets the bit-position of the flag value, starting at zero. This results in a power-of-two flag value.

```csharp
MyEnum : Bits(4)
    flag0, flag1, flag2, flag3
    // flag0 = 1 << 0 = 1
    // flag1 = 1 << 1 = 2
    // flag2 = 1 << 2 = 4
    // flag3 = 1 << 3 = 8
```

| .NET emits | .NET imports |
| -- | -- |
| a .NET `enum` with `[Flags]`, based on the smallest integer type that holds n bits (`Bits(4)` → `byte`) | a .NET `enum` with `[Flags]` is a `Bits(n)` enum, with n the bit size that fits the value-range of its options |

Explicitly specifying the values allows customizations (merging of bit-flags).

Also note that the compiler checks if the specified values will fit in the `Bits` base type.

```csharp
MyEnum: Bits(6)
    opt1 = 0x1
    opt2 = 0x2
    opt3 = 0x10
    opt4 = 0x12
    optx = 0x80    // error: too large!
```

This form (explicit flag values) is required for public enum types.

## Floating Point

Floating point types can also be used. The auto-numbering interval for floating points is `1.0`, starting at 0.0.

```csharp
MyEnum: F16
    opt1, op2, opt3
```

`opt1` would be 0.0, `opt2` would be 1.0 and `opt3` would be 2.0.

Or if you set a value on one option:

```csharp
MyEnum: F16
    opt1 = 3.14
    opt2
    opt3
```

`opt1` would be 3.14, `opt2` would be 4.14 and `opt3` would be 5.14.

| .NET emits | .NET imports |
| -- | -- |
| a static class with constant values (and helper functions) | n/a: .NET has no floating point enums. |

## Illegal Base Types

There is one type that cannot be used:

```csharp
MyEnum: Bool        // error!
    ...
```

---

## Usage

When using an enum, the type name has to be specified too:

```csharp
MyEnum
    opt1, opt2, opt3

e := MyEnum.opt1
```

The data type of an enum option is the enum type itself. So `e` in the example above is of type `MyEnum` with a value of `0` (zero).

When the enum type can be inferred from context it does not need repeating (optional).

```csharp
MyFunc: (p1: MyEnum) =
    ...

// the parameter type dictates what enum to use
MyFunc(.opt2)   // MyEnum.opt2 (I like this best)
```

If `.opt2` is ambiguous the type needs to be specified to resolve it.

| .NET emits | .NET imports |
| -- | -- |
| An enum member access (`MyEnum.opt2`); `.opt2` is resolved at compile time. | The members of a .NET `enum` are used the same way, including `.member` when the type is known from context. |

---

> Have validation functions on Enums to verify if values are in range. In .NET any (casted) integer is valid for an Enum.

> For .NET interop on enum base types that are not supported by .NET, a (record) class is generated with the options as static fields (and a private constructor).

---

### Field / Value Iteration

How to iterate through the fields and values of an enumeration:

```csharp
MyEnum
    opt1, opt2, opt3

// compiler attributes?
loop v in MyEnum.#values
    ...
loop o in MyEnum.#options
    ...

// first and last option value?
first := MyEnum.#first
last := MyEnum.#last
```

| .NET emits | .NET imports |
| -- | -- |
| generated at compile time (arrays of the values and names), or calls to `Enum.GetValues<T>()` and `Enum.GetNames<T>()`? | the same for a .NET `enum` |

---
