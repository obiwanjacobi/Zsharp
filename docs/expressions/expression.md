# Expressions

Almost all operators are binary and use an infix notation: the operator symbols is in between its (left and right) operands.

A unary expression is one that takes only one operand. Negating a numeric value (`-5`) is an example.

The supported expressions are divided in these categories:

- [Arithmetic](arithmetic.md)
- [Logical](logical.md)
- [Comparison](comparison.md)
- [Bitwise](bitwise.md)
- [Match](match.md)

> Note: Assignment is **not** an expression.

```csharp
v := 42
// compare c to 101 => x: Bool
x := v = 101
```

---

## Operator Precedence

When using more than one operator in a single expression, some operators are processed before others: precedence.

The use of `()` indicates that everything inside the parentheses is processed before interacting with other parts of the expression.

See also [operators](../lexical/operators.md#precedence)

---

## Operator Overloads

Operators can be specialized (overloaded) for a specific type with an operator function. See [Operator Functions](../lang/functions.md#operator-functions).

---

> TBD

- Value block expressions that eliminate the need for `return` for instance.

> TBD: more support for expressions? Like returning an expression from a scope (no return statement needed)?
> A loop that results in a value (`break 42`)??
