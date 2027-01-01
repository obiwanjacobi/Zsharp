# Bitwise Expressions

Bitwise operators manipulate a value at the bit level.

For the bitwise operators, their function names and overloading, see [Bitwise Operators](../lexical/operators.md#bitwise-operators).

```C#
a := 0b10101010 & 0b10010011    // 0b10000010
b := ~0b11110000                // 0b00001111
c := 0b11100011 >> 1            // 0b01110001
d := 0b00110011 >| 1            // 0b10011001
```

Note that the invert `~` operator is a prefix operator and takes only one operand - the value it acts upon.

## Shift

`>>` uses an arithmetic shift for signed data types and a logical shift for unsigned data types. `>>>` always uses a logical shift, also for signed data types.

An arithmetic shift sign-extends the result, which means that positive numbers remain positive and negative numbers remain negative. A logical shift fills the freed bits with zero.

```C#
a: I8 = -16             // 0b11110000
b := a >> 2             // -4   (0b11111100)
c := a >>> 2            // 60   (0b00111100)
```

Shifting by the bit width or more results in 0 (all sign bits for `>>` on a negative value). A constant count that is too big is a compile error.

```C#
a: U8 = 0xFF
n := 8
b := a << n             // 0
c := a << 8             // error: the count is too big for U8
```

## Rotate

A rotate shift takes the bit that is shifted out and puts that into the bit position now freed up by the shift operation. The count is taken modulo the bit width.

```C#
a: U8 = 0b10000001
b := a |< 1             // 0b00000011
c := a >| 1             // 0b11000000
```

## Result Type

`&`, `|`, `^` and `~` follow the [result type](arithmetic.md#result-type) rules of arithmetic operators. Shifts and rotates are performed in the type of the left operand: a rotate depends on the bit width.

```C#
a: U8 = 0b10000001
r: U16 = a |< 1         // 0b00000011: rotated in U8, then widened
```
