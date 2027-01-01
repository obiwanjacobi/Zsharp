# Array

The array is a continuous sequence of elements. The structure of these elements are expressed in types. It is possible to make multi-dimensional arrays.

An array is a .NET array (`T[]`). Its size is set when it is created and cannot be changed: the array cannot be made larger or smaller. The elements are stored on the heap; the array variable is a reference.

An immutable array is initialized once and its contents cannot be changed after that:

```C#
// immutable
arr := (1, 2, 3, 4, 5)                   // 5 x U8
arr: Array<U16> = (1, 2, 3, 4, 5)       // 5 x U16

arr[0] = 42                             // error!
```

A mutable array has its size specified up front, but the contents of its elements can be changed dynamically in code.

```C#
// mutable
arr :=^ (1, 2, 3, 4, 5)                  // 5 x U8
arr: Mut<Array<U16>> = (1, 2, 3, 4, 5)  // 5 x U16
// using a creator function (mutable arrays)
arr :=^ Array<U8>((1, 2, 3, 4))   // 4 x U8
arr :=^ Array<U8>(10)             // 10 x U8 (all 0)

arr[0] = 42                     // first element now has value 42
```

| Construct | .NET emits | .NET imports |
| -- | -- | -- |
| `Array<T>` (immutable) | A .NET `ImmutableArray`. | A .NET `ImmutableArray<T>` as `Array<T>` |
| `Mut<Array<T>>` | A .NET `T[]`: `Mut` is erased (see [Mutable Types](../lang/types.md#mutable-types)). `Array<U8>(10)` is `new byte[10]`. | A .NET `T[]` is writable, so it is a `Mut<Array<T>>` |

To specify a fixed array in a structure:

```csharp
MyStruct
    arr: Array<U8>(10)
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: An `[InlineArray(N)]` struct (see the fixed-size array TBD in [Non-Type Template Parameters](../lang/templates.md#non-type-template-parameters)). | TBD: An `[InlineArray(N)]` struct or a `fixed` buffer in a .NET struct. |

There are two ways to select array elements:

- By Index
- By Range

Using an index (zero-based) pinpoints a single element. The type of this operation is the element type of the array. It can be used to read or write a single value (T). Positive Index values select from the beginning of the array. Negative Index values select from the end of the array.

Multiple array elements are selected when using [Ranges](range.md). These too can be used to read a value from the array as well as write a value to the array - if it is mutable.

Selecting a range calls the compiler intrinsic `Slice`: `arr[0..3]` is short for `arr.Slice(0..3)`. The result is a view on the original array, not a copy: a .NET `Span<T>` for a mutable array, a `ReadOnlySpan<T>` for an immutable one. There is no separate Z# slice type.

A span has the .NET `ref struct` limitations, and they are compile errors in Z#: a span cannot be stored in a reference-struct field, captured in a lambda, held across `await`, boxed or used as an `IEnumerable<T>`. A loop over a span works.

> TBD: A span as a field of a structure (only possible when the structure is emitted as a `ref struct`).

Here's an example writing values to a mutable array:

```C#
arr :=^ Array<U8>(10)       // 10 x U8 (mutable)
arr[3] = 42                 // set 4th element
arr[0..3] = 42              // slice: 1st, 2nd and 3rd
arr[..] = 0                 // slice: all set to zero
```

Reading values from an array is similar:

```C#
arr := (1, 2, 3, 4, 5)      // 5 x U8
x := arr[3]                 // x = 4
l := arr[-1]                // l = 5
s := arr[0..3]              // s = (1, 2, 3)
arr2 := arr[..]             // arr2 = all elements (slice, not a copy!)
```

An index out of range throws the .NET exception. The safe index `[?i]` results in an `Opt<T>` instead: Nothing when the index is out of range.

```C#
arr := (1, 2, 3, 4, 5)
x := arr[10]                // exception: out of range
y := arr[?10]               // y: U8? = Nothing
z := arr[?2]                // z: U8? = 3
```

| Construct | .NET emits | .NET imports |
| -- | -- | -- |
| Index `arr[i]` | The .NET array indexer. A negative index counts from the end: `arr[^1]`. | A .NET indexer is used with `[ ]`. |
| Slice `arr[0..3]` | `arr.AsSpan(0..3)`: a `Span<T>`, or a `ReadOnlySpan<T>` for an immutable array. Not a copy (a C# array range copies). Writing a value to a slice is `Fill`. | A .NET `Span<T>` / `ReadOnlySpan<T>` is used as is. |

A range assignment of unequal length is a compile error when both lengths are known at compile time and the source length is bigger than the target lengrh. Otherwise the .NET behavior applies: a longer source throws at runtime, a shorter source fills the first part of the target.

```csharp
arr1[0..4] = arr2[0..2]     // fills arr1[0..2]
arr1[0..2] = arr2[0..4]     // error: source is longer
```

| .NET emits | .NET imports |
| -- | -- |
| `CopyTo` from the source span to the target span. | n/a |

---

## Array Initializers

```csharp
// immutable
arr := (1, 2, 3, 4, 5)       // list initializer
arr := (1..6)                // range initializer
arr : Array<U8> = (1, 2, 3, 4, 5)  // 5 x U8

// mutable
arr :=^ Array<U8>(10)                   // 10 x U8 (all 0)
arr :=^ Array<U8>((1, 2, 3, 4, 5))      // 5 x U8
```

An array cannot grow or shrink: the in-place structural operators `<+=` and `<-=` are a compile error on an array. `<+` and `<-` create a new array (see [Structural Operators](#structural-operators)). Use a [List](list.md) for a collection that changes size. `+=` on an array adds to each element.

| .NET emits | .NET imports |
| -- | -- |
| A list initializer becomes a .NET array creation with the values. A range initializer is materialized into an array (see [Range](range.md)). | n/a |

---

## Structural Operators

The [structural operators](../lexical/operators.md#structural-operators) work on the items of an array or list. The plain form creates a new array or list; the left operand is unchanged.

```csharp
arr := (1, 2, 3, 4, 5)

a := arr <+ 6           // (1, 2, 3, 4, 5, 6)
b := arr <- (1, 3)      // (2, 4, 5): the first occurrence of each item is removed
c := arr <| (5, 6)      // (1, 2, 3, 4, 5, 6): union
d := arr <& (3, 4, 9)   // (3, 4): intersection
e := arr <^ (4, 5, 6)   // (1, 2, 3, 6): symmetric difference
f := arr </ 2           // ((1, 2), (3, 4), (5)): chunks of 2
```

An array cannot grow: the in-place forms only work on a `List<T>`.

```csharp
arr <+= 42              // error! an array cannot grow

lst: Mut<List<U8>> = (1, 2, 3)
lst <+= 42              // lst = (1, 2, 3, 42)
lst.InsertAt(0, 101)    // lst = (101, 1, 2, 3, 42) - insert at the front is a library function
```

---

## Multi Dimensional Arrays

Literal initialization:

```csharp
// 2x3
arr2D := ((1, 2, 3), (4, 5, 6))
// 2x 3x3
arr3D := (((1, 2, 3), (4, 5, 6), (7, 8, 9)),
        ((11, 12, 13), (14, 15, 16), (17, 18, 19)))
// 2x 2x 2x2
arr4D := ((((1, 2), (3, 4)), ((5, 6), (7, 8))),
        (((11, 12), (13, 14)), ((15, 16), (17, 18))))
```

```csharp
arr2D := Mut<Array<U8>>(4, 3)
arr2D[0, 0] = 42
arr2D.At(3, 2) = 42     // last position

arr3D := Array<U8>(4, 3, 2)
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: Arrays of arrays become jagged arrays (`T[][]`). `Array<U8>(4, 3)` a .NET multi-dimensional array (`T[,]`) or a flat array with computed indices? | TBD: A .NET `T[][]` is an array of arrays. How does a `T[,]` show up? |

> TBD: Tensor - arbitrary number of dimensions.

---

## Array Arithmetic

Array programming: Math with numerical arrays.

```csharp
arr1 := (1, 2, 3, 4, 5)
arr2 := (6, 7, 8, 9, 0)

arr3 := arr1 + arr2  // (7, 9, 11, 13, 5)

// requires type of fixed size
Vector: Array<I32>(3)
v1 : Vector = (1, 2, 3)
v2 : Vector = (4, 5, 6)

v3 := v1 + v2    // (5, 7, 9)
v4 := v1 * v2    // (4, 10, 18)
```

Arithmetic and bitwise operators are applied to the items (element-wise), see [Collection Operators](../lexical/operators.md#collection-operators). The overflow modifiers and result type rules apply per item.

An operation with a single value applies it to every item:

```csharp
arr := (1, 2, 3)
a := arr * 2            // (2, 4, 6)
b := arr & 0b10         // (0, 2, 2)
c := arr +| 254         // (255, 255, 255): saturate per item (U8)
```

Comparison and logical operators are not element-wise: `=` and `<>` compare the arrays as a whole.

```csharp
b := (1, 2, 3) = (1, 2, 3)      // true (one Bool)
```

If arrays are not of equal length:

```csharp
arr1 := (1, 2, 3, 4, 5)
arr2 := (6, 7, 8)

arr3 := arr1 + arr2
// arr3 = (7, 9, 11)

arr4 := arr2 - arr1
// arr4 = (5, 5, 5)
```

> TBD: For array arithmetic (arithmetic that is applied to each item in the array) we could generate simd/vector code that does multiple items in one instruction.

| .NET emits | .NET imports |
| -- | -- |
| TBD: A loop over the items, or `System.Numerics.Vector<T>` / `TensorPrimitives` for SIMD. | none |

---

## Contains

`in` tests if an item is in the array (or list, set, map key). The left operand is always one item.

```csharp
arr := (1, 2, 3, 4, 5)
b := 4 in arr               // true
c := 6 not in arr           // true

pairs := ((1, 2), (2, 4))
d := (2, 4) in pairs        // true: (2, 4) is one item

e := 'l' in "Hello"         // true: the items of a Str are characters
```

---

## Select

`.>` applies the rest of the path to every item. The result is the same kind of collection.

```csharp
Person
    Name: Str
    Age: U8
    Address: Address

arr: Array<Person> = (...)

names := arr.>Name              // Array<Str>
cities := arr.>Address.City     // Array<Str>: the path is applied to every item
count := (arr.>Name).Count      // ( ) to continue on the collection
```

It works the same with functions, including functions with more parameters:

```csharp
fn: (self: Person, magic: U8) -> Str =
    return "{self.Name} called with {magic}."

texts := arr.>fn(42)            // calls fn with magic = 42 for every person
```

> TBD: A second `.>` in the path, on a member that is a collection itself (`arr.>Orders.>Amount`): nested collections or flattened?
>
> TBD: Collecting several members at once (an array of anonymous objects).

---
---

> TBD Array specific index (types)

Based on value?

```csharp
arr :=^ (1, 2, 3, 4, 5)
// var of array index type
i: arr.#Index = 0    // also default
n := arr[i]          // 1

i := 5               // Error! out of range
```

Based on type?

```csharp
arr8 := (1, 2, 3, 4, 5)
arr16 := (501, 502, 503, 504, 505)

i8: arr8.#Index
i16: arr16.#Index

// even if index value itself is valid
arr8[i16]   // Error! wrong index type
```

---
