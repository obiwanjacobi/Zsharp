# Logical Expressions

Logical expressions evaluate boolean values. They are implemented lazily and only access the right operand when the left operand not already determines the result. This is pretty typical optimization for the `or` operator.

For the logical operators, their function names and overloading, see [Logical Operators](../lexical/operators.md#logical-operators).

```C#
true and true       // true
false or true       // true
true xor true       // false
not true and true   // false: (not true) and true
```

Mixing `and` and `or` requires `( )` (see [Precedence](../lexical/operators.md#precedence)):

```C#
if (a and b) or c
    ...
if a and b or c     // error: use ( )
    ...
```

The next example demonstrates the lazy evaluation of a logical expression. `funTwo` will never be called because `funOne` returned `true` which satisfied the `or` operator.

```C#
funOne: () -> Bool =
    return true
funTwo: () -> Bool =
    return false

if funOne() or funTwo()
    code_is_executed
```

---

## As Bool

The postfix `?` turns a value into a `Bool`. Each type decides what `true` means: an `Opt<T>` has a value, a number is not zero. Logical operators and conditions only take a `Bool`, so other types use `?`.

```C#
v: U8? = valueMaybe()
if v?
    use(v)

x := 42
b := x?             // true: not zero
```

---

## Conditional

The ternary operator selects one of two values: `c ? a ; b` results in `a` when `c` is `true`, otherwise in `b`.

```C#
a := 42
x := a > 10 ? 101 ; 0
```

There is no need for a ternary that results in a `Bool`: the condition already is one.

```C#
b := a <> 42 ? true ; false     // :-(
b := a <> 42                    // :-)
```

Ternary operators can contain other ternary operators. Nested ternaries each have their own indent level.

```C#
x := a > b
    ? a
    ; b > c
        ? b
        ; c
```

No other formatting is supported for nested ternaries.

A ternary results in a value: it cannot be the target of an assignment.

> Note: The [if expression](../lang/flow.md#if-expressions) (`if c -> a else b`, TBD) does the same as the ternary.
