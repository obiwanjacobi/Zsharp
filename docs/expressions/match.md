# Match

The `match` expression tries to select the first pattern that matches the specified operand.

> The compile-time form `#match` is a statement: it produces the code of the first arm that matches, written as an indented block after the `->` (see [`#match`](../compiler/generation.md#match)).

Here are some examples of patterns that can be used:

```C#
v := 42
x := 24

a := match v
    0 ->        // by literal numerical value
    "" ->       // by literal string value
    x ->        // by variable value
    n: U8 ->    // by type (with var name)
    Str ->      // by type (without var name)
    s: MyStruct if s.fld1 = 20 ->  // by type with filter
    o: OtherStruct { fld1: 42, fld2: "42" } -> // by (property) prototype
    _ ->        // default (ignore) case
```

The syntax continues after the `->` which contains the result of the expression when that specific pattern matched.

`->` is also the return type of a function signature (`(p: U8) -> U8`): there it follows a parameter list, here a pattern.

Patterns for values and patterns for types can be used at the same time. Type matching is done on the runtime type of the value (not on `.#type`, the declared type, see [Type Comparison](../lang/types.md#type-comparison--checking)).

```csharp
s := "42"
a := match s
    "" -> "Empty"
    s: Str -> s
    _ -> ""
```

> Can the chosen variable names inside the match expression shadow those in the outer code? For instance if variable `x` is used in the outer code, can it be used inside the match as `x: U8`? No. In the example above `s` would be shadowed.

This example results in `"The Answer"` based on the string `"42"`:

```C#
s := "42"

a := match s
    "" -> "Empty"
    "0" -> "Zero"
    "42" -> "The Answer"    // this pattern will be chosen
    _ -> ""

// a = "The Answer" (Str)
```

When more comprehensive logic is required to compute the result, a function can be called to yield that result.

> The result is always of one type only (unless perhaps when we support union (||) types or compound (or) types) where only optional `?` or Error '!' can be added by other branches.

When one or more arms result in `_` (Nothing) and the others in `T`, the type of the `match` is `Opt<T>`. Arms that result in `T?` and `_` also result in `T?`: a wrapper type is not nested.

```csharp
x := match v
    0 -> _          // Nothing
    n: U8 -> n * 2
// x: U8?
```

Here an example on matching a type pattern with multiple patterns for the same type - but different filters.

```C#
s = MyStruct
    field1 = 12

a := match s
    n: U8 -> make42(n)
    x: MyStruct if x.field1 = 12 -> 42
    x: MyStruct -> 0

// a = 42 (U8)
```

The two patterns for `MyStruct` differ in filter. That is why this works.

## Match Optional

How to detect an optional value:

```csharp
o: Opt<U8>  // nothing

a := match o
    U8 -> o.Str()   // no name binding is required: use 'o' directly.
    _ -> "Nothing"
```

## Match Array / List

Match expressions on lists? Match on the content of the list, for instance the number of items in the list:

```csharp
r := match list
    () -> 0     // match empty list
    (x) -> x    // match list with one item.
    (x, ...lst) -> recurse(lst) + x    // recursive sum function
```

## Match Anonymous Type

Match on an anonymous type:

```csharp
t := (42, "101")
r := match t
    (42, _) -> 0    // ignore one tuple property
    (I32, Str)      // match on types
    (,)             // any tuple with two properties
```

## Patterns

A pattern is used in a `match` arm and after `is` (see [Comparison Operators](../lexical/operators.md#comparison-operators)). With `is` the pattern results in a `Bool`.

| Pattern | Example | Matches when |
| -- | -- | -- |
| Value | `42`, `"42"`, `x` | the operand equals the value (`=`) |
| Type | `Str`, `n: U8` | the operand is of the type (optionally bound to a name) |
| Operator | `< 10`, `>= 'a'` | the comparison with no left operand is `true` |
| Combined | `42 or 101`, `>= 'a' and =< 'z'` | `and`, `or` and `not` combine patterns |

In a pattern, `and`, `or` and `not` combine patterns: they are not the logical operators. Mixing `and` and `or` requires `( )`, the same as for the logical operators.

```csharp
c := 'x'
b := c is (>= 'a' and =< 'z') or (>= 'A' and =< 'Z')
d := c is not ('x' or 'y')

x := 42
if x is 42 or 101
    ...
if (x is > 10) and b    // ( ) to continue the condition after the pattern
    ...
```

> TBD: Name binding in an `is` pattern: `if x is n: U8` (as C# `is int n`).

In a `match` arm:

```csharp
a := 42
s := match a
    < 10 -> "Smaller than 10"                   // `<` operator
    >= 10 and =< 100 -> "between 10 and 100"    // logical and
    > 100 -> "bigger than 100"                  // `>` operator
    // don't need an _ case, we've covered all numbers
```

> The compiler checks if later patterns are still reachable.
> TBD: How will the compiler be able to assess if a pattern will be reachable?

---

> TBD: I think we should think about a `switch` statement - not misuse `match`.

The match expression always yields a result. It would be nice to be able to use pattern matching without having to return a result. Basically allow a void-match (statement).

```csharp
log: (txt: Str) =
    ...

a := 42
match a
    = 42 -> log("This is the answer!")
    > 100 -> log("bigger than 100")
    I32 -> log("This int is smaller than 100 and its not 42.")
```

---

> TBD

Match on regex?

```csharp
s := "person@domain.com"
x := match s
    `@` -> ...
    `[a-z]` -> ...
    _ -> error
```

---

> TBD

Match on Exception Types as a way to handle Exceptions?

```csharp
x := match someOperation()
    // how to differentiate from normal result type checking?
    ExceptionType -> ...
    _ -> happy_flow
```
