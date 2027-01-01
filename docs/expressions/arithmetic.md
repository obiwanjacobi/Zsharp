# Arithmetic Expressions

For the arithmetic operators, their function names and overloading, see [Arithmetic Operators](../lexical/operators.md#arithmetic-operators).

Some examples:

```C#
a := 12 * 3   // 36
b := a / -3   // -12
c := 3 ** 3   // 27
d := 16 % 3   // 1

x := ((2 + a) * (b / 3)) + d
```

Division of integer types is rounded towards zero.

```C#
a := 7 / 2          // 3
b := -7 / 2         // -3
```

Remainder `%` has the sign of the left operand. Modulo `%%` is Euclidean: the result is never negative.

```C#
a := -7 % 3         // -1
b := -7 %% 3        // 2
c := 7 %% -3        // 1
```

Divide and remainder `/%` results in a tuple.

```C#
q, r := 17 /% 5     // q = 3, r = 2
```

Root `//` is the inverse of power `**`.

```C#
a := 3 ** 2         // 9
b := 9 // 2         // 3 (square root)
c := 27 // 3        // 3 (cube root)
```

---

## Overflow / Underflow

Overflow is a condition where the result exceeds the storage capacity of the data type used. Underflow is a condition where a subtraction resulted in a numerical value smaller than 0 (on an unsigned type). A modifier after the operator determines what happens, see [Overflow Behavior](../lexical/operators.md#overflow-behavior).

```csharp
a: U8 = 245
b: U8 = 125

c: U8 = a +| b      // saturate (255)
c: U8 = a +~ b      // wrap around (114)
c: U8! = a +! b     // Error (Err<U8>)
c: U8 = a +!! b     // overflow exception (370 > U8)
c: U8? = a +? b     // Nothing (Opt<U8>)
c: U8 = a + b       // compiler profile default
```

---

## Result Type

The target decides the type an arithmetic operation is performed in, the same way a literal gets its type from its use (see [Literals](../lexical/literals.md#types)).

- With a target type, the operation is performed in the target type. This includes the sub-expressions.
- Without a target type, the operation is performed in the type of the operands.
- Operands of different types are widened to the smallest type that can hold both. When there is no such type (`U128` and `I128`), it is a compile error.
- Operands are only widened without loss of data: narrowing is never implicit (see [Conversion](../lang/conversion.md)).
- Integer and floating point operands cannot be mixed: convert explicitly.
- A literal takes the type of the other operand (`a + 1`).
- An [overflow](../lexical/operators.md#overflow-behavior) is determined in the type the operation is performed in.

```csharp
a: U8 = 200
b: U8 = 100
w: U16 = 1000

c := a * b              // U8: overflow (compiler profile default)
d: U16 = a * b          // U16: 20000
e: U16 = (a * b) / 2    // U16: the sub-expression is performed in U16 too
f := a + w              // U16: a is widened
g: U8 = a + w           // error: U16 does not fit in U8
h := a + 1.5            // error: integer and floating point
```

Without a target, the operator function is called with an explicit result type:

```csharp
r := a.ArithmeticAdd<U32>(b)   // r: U32
```

> TBD: A negative literal with an unsigned operand (`a + -1`) widens to a signed type (`I16`). Proposal: a compile error as the expression is not obvious (see [Precedence](../lexical/operators.md#precedence)); write `a - 1`.

Custom data types (`Age: U8 _`) do not use the operators of their underlying type (see [Custom Data Types](../lang/types.md#custom-data-types)): they have their own operator functions and result types.

| .NET emits | .NET imports |
| -- | -- |
| The operation is a C# operation in the result type. C# performs arithmetic on small integers in `int`: a cast back is added (`(byte)(a + b)`), inside `checked` or `unchecked` for the overflow behavior. | n/a |
