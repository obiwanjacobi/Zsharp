# Range

A Range encapsulates a range of indices and optionally a step value or a sequence of numbers.

Given an array of integers:

| Array | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| Reverse | -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

## Syntax

There are two kinds of ranges. Brackets `[]` select, parentheses `()` make data:

- An **index range** `[a..b]` selects positions in an array, list or string.
- A **number sequence** `(a..b)` is a series of values.

> Note: Range's stop or end term is exclusive! Use `..=` for an inclusive end: `(3..=9)` is 3 to 9.

Start, end and step are operands: an expression needs `( )`, for instance `(0..(n - 1))`. For the range operators see [Ranges](../lexical/operators.md#ranges).

### Index Range

```csharp
[1..4]      // closed range (skip first)
[..4]       // from start
[4..]       // till end
[..]        // all
[0]         // first
[-1]        // last
[..-1]      // till one before end
```

Negative values count backward from the end. Selecting from an array or list with an index range results in a span (see [Slices](#slices)).

```csharp
arr := (1, 2, 3, 4, 5, 6)
s := arr[1..3]      // span: (2, 3)
r := [2..]          // an index range as a value
t := arr[r]         // span: (3, 4, 5, 6)
```

A step is not supported on index ranges (for now).

```csharp
rng := Range(1, 6)     // allow??
```

### Number Sequence

```csharp
(0..10)         // 0 to 9
(-5..5)         // -5 to 4: negative values are literal
(0..10 / 2)     // 0, 2, 4, 6, 8 (step)
-(0..5)         // reversed: 4, 3, 2, 1, 0
```

A number sequence is lazy: it does not allocate when it is used in a loop, with `in` or in a type constraint. It is materialized when the target type is an array or list.

```csharp
seq := (1..6)                   // lazy sequence (IEnumerable<U8>)
arr: Array<U8> = (1..6)         // materialized: (1, 2, 3, 4, 5)

loop n in (0..10)
    ...
```

### Step

A third optional parameter for a number sequence is the step the value takes on each iteration.

```csharp
(0..5)
(0..5 / 1)      // same
(5..0 / 1)      // does not iterate.
```

If no step is specified it is always 1. A step is always positive: a step of zero or less is an error (at compile time for a literal, at runtime for a variable). This means that non-normalized ranges with start > end, will not iterate.

To iterate backward, reverse the sequence with `-`. It reverses the range itself, not its items (a number sequence is not an array or list):

```csharp
-(0..5)         // 4, 3, 2, 1, 0
-(0..10 / 2)    // 8, 6, 4, 2, 0
```

> `.NET`: how does C# behave concerning non-normalized ranges and iteration? => Throws an `ArgumentOutOfRangeException` on `Range` ctor.

> TBD: Character ranges: `('a'..='z')` (see [Ranges](../lexical/operators.md#ranges)).

| .NET emits | .NET imports |
| -- | -- |
| An index range is a `System.Range` (negative values become `^` from-end indices). A number sequence is an `IEnumerable<T>`; materialized it is an array or list. | A `System.Range` is an index range. An `IEnumerable<T>` can be used as a number sequence in loops. |

### Dimensions

> TBD

Multi-dimensional ranges.

```csharp
// 2D range
[..5, 3..5]
// 3D range
[..5, 3..5, -1]

```

### Static

```C#
[1..10]
```

### Dynamic

```C#
i := 42
[0..i]
```

## Range Type

Keeps track of the indices that define a range.

```csharp
Range
    begin: U32?
    end: U32?
```

A range selects a span when paired with an array or list.

```csharp
a: Array<U8> = (1, 2, 3, 4, 5)
r := [0..]              // Range object
s := a.Slice(r)         // ReadOnlySpan<U8>, same as a[r]
```

> Use ranges for value range checking (range-condition).

```csharp
x := 42
// 'in' is interpreted differently than in a loop!
if x in (0..100)
    // true
```

That would also mean this: `Range<T>` to allow for floats etc.
Step would only be optional for integers but mandatory for floating point numbers.

```csharp
flt := (0.0..1.0 / 0.2)  // 0.0, 0.2, 0.4, 0.6, 0.8
```

## Enumerators

- Array
- List
- Range
- Span (in a loop only: a span is not an `IEnumerable<T>`)

Uses the standard .NET `IEnumerable<T>` and related types.

## Slices

`Slice` is a compiler intrinsic, not a type: `arr[0..3]` is short for `arr.Slice(0..3)` and returns a .NET `Span<T>` (mutable source) or `ReadOnlySpan<T>` (immutable source). The span limitations are compile errors (see [Array](array.md)).

> Slicing a list is only allowed on an `Imm<List<T>>` (for now a .NET `ImmutableList<T>`).

---

Examples

```csharp
arr := (1, 2, 3, 4, 5)

loop v in arr[1..-2]    // 2, 3
    ...
```

## Range Creation Operator

`~` creates a range around a value. Both ends are inclusive.

```csharp
r := 10 ~ 2
// r = (8..=12)
```

## Comparison

A value can be compared to a range: `x = r` and `x in r` test if `x` is in the range, `x > r` if it is above the range. See [Range Comparison](../expressions/comparison.md#range-comparison). Two ranges compare by value: `r1 = r2` when start, end, step and inclusive end are equal.

---

> TBD

Have syntax for standard 'sub-array' behavior of `.NET` `Range` usage?

I think .NET copies over the array elements when indexing with a range.

```csharp
arr := (0, 1, 2, 3, 4, 5, 6, 7, 8)
sub := arr.[0..5]        // dot operator
sub := arr.copy([0..5])  // explicit function
```
