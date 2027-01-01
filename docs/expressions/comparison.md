# Comparison Expressions

These operators are used to compare two values in different ways. The result is a boolean (`Bool`) value that can be used in a [Logical Expression](logical.md).

For the comparison operators, their function names and overloading, see [Comparison Operators](../lexical/operators.md#comparison-operators).

Here is an example of using several comparison expressions combined into a logical expression to build the condition of an `if` statement.

```C#
a := 42
if a > 10 and a =< 100 and a <> 42
    never_get_here
```

Comparisons cannot be chained: `if a = b = c` is an error.

> Because both the `Equals` and the `Assignment` operators use the '`=`' symbol, it is not possible to assign values inside a comparison expression.

```C#
myFunc: () -> U8 =
    ...

if a = myFunc()      // error! a is undeclared
    ...

a := 42
if a = myFunc()      // ok, compare return value with 42 (a=42)
    ...
```

---

## Approximate Comparison

The `~` variants of the comparison operators compare approximately. On `Str` they compare case-insensitive: ordinal by default, or in the current culture (a [compiler profile](../compiler/options.md) setting).

```C#
s := "Hello"
a := s =~ "HELLO"       // true
b := "abc" <~ "ABD"     // true
```

---

## Range Comparison

A value can be compared to a range: `=` and `<>` test if the value is in the range (the same as `in` and `not in`), the other operators test if the value is below or above the range.

```C#
x := 42
a := x = (0..100)       // true: in the range
b := x > (0..10)        // true: above the range
c := x =< (0..10)       // false: not below or in the range
```

A range around a value (`~`, see [Range](../types/range.md#range-creation-operator)) makes a comparison with a margin. This is typically useful for floating point numbers.

```C#
f := 3.14
pi := 3.1415

if f = (pi ~ 0.01)      // equal within the margin
    ...
if f in (pi ~ 0.01)     // the same
    ...
if f > (pi ~ 0.01)      // certainly greater: above the margin
    ...
```

It also works for other types, such as dates:

```C#
now := DateTime.Now
d := DateTime.Now.AddDays(1)

if d = (now ~ TimeSpan.FromMinutes(1))
    // equal within a minute
```

---

## Pattern Test

`is` tests a value against a pattern, the same patterns as in a `match` arm (see [Patterns](match.md#patterns)):

```C#
x := 42
if x is 42 or 101
    ...
c := 'x'
if c is >= 'a' and =< 'z'
    ...
```
