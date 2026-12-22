# Standard Library

A library that comes with the compiler.

No special magic - compiler functions are public anyway.

---

## Integers of Any Width

> TBD: An idea, not decided.

Integers with a width that the code chooses at compile time, as in Zig (`u27`): any number of bits, not only 8, 16, 32, 64 or 128. The width is fixed once chosen: a `UInt(27)` holds 0 to 2^27 - 1, and a result outside that range is an overflow at 27 bits. This models the exact range a value needs (see the research note [Signed and Unsigned Integers](../../parked.md#signed-and-unsigned-integers)). It is not an integer that grows with its value at runtime (like .NET `BigInteger`).

A template type with a [compile-time value parameter](../../lang/templates.md#non-type-template-parameters) for the width. The value is stored in a built-in integer and the [operator functions](../../lang/functions.md#operator-functions) check every result against the width.

```csharp
UInt(#bits: U8)
    value: U32          // storage: see open points
    # value < (1 << bits)

// operator functions on UInt(#bits) check the result against `bits`

x: UInt(27) = 5
```

This covers storage, the range check and overflow at the given width without a new language feature.

Open points:

- Choosing the storage type from `#bits` at compile time: `U8` for `UInt(5)`, `U64` for `UInt(40)`. This needs a type selected from a value (see [Compile-time Types](../../lang/types.md#compile-time-types)). The fallback is always `U64` or `U128`, which wastes space.
- The short name: `U27` reads as a built-in type, `UInt(27)` is what a library gives. A library cannot declare an alias for every width, so `U` + any number as `UInt(n)` needs the language.
- Implicit widening (`UInt(27)` to `U32` or `I32`): [Custom Data Type Conversion](../../lang/types.md#custom-data-type-conversion) only has hand-written conversion functions, so this needs language support.
- Packing into [bit fields](../../lang/structures.md#bit-fields) at exactly the given width needs the compiler.
- Assigning literals (`x: UInt(27) = 5`), probably as with custom data types.
- A signed counterpart (`IntN(#bits)`?).
- Widths over 128 bits: there is no .NET integer to store them in (a fixed array of words?).

| .NET emits | .NET imports |
| -- | -- |
| One concrete struct per width (for example `UInt_27`) that wraps the storage integer, as for all [templates](../../lang/templates.md). | n/a |
