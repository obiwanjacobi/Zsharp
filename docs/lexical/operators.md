# Operators

An overview of every operator in Z#, grouped by operator category. The details and examples live in the linked docs.

- The [Symbol Charter](symbols.md) looks at symbols: the core concept of each symbol and the syntactic contexts (positions, zones) it is used in.
- This page looks at operators: what operation they perform, on which operands, and which function implements them.

Symbols that are not operators (brackets, separators, quoting, `_`, `#` directives, ...) are covered in the [Symbol Charter](symbols.md) only. So are the compile-time operators (member references `#Order.amount`, member exists `#?`, `$name`, intrinsic attributes `.#size`): see [Meta](../compiler/meta.md).

Most operators are syntactic sugar for calling a well-known function. The parser determines the operator from its position; the operand types decide which implementation of the function is called (overloading).

---

## Operator Categories

| Category | Operates on | Spec |
| -- | -- | -- |
| [Arithmetic](#arithmetic-operators) | numbers | [Arithmetic](../expressions/arithmetic.md) |
| [Comparison](#comparison-operators) | ordered and equatable values | [Comparison](../expressions/comparison.md) |
| [Logical](#logical-operators) | `Bool` | [Logical](../expressions/logical.md) |
| [Bitwise](#bitwise-operators) | the bits of integers | [Bitwise](../expressions/bitwise.md) |
| [Structural](#structural-operators) | the structure of a value: items or fields | [Structures](../lang/structures.md), [Array](../types/array.md), [Set](../types/set.md) |
| [Collection](#collection-operators) | arrays, lists and ranges | [Array](../types/array.md), [Range](../types/range.md) |
| [Optional and Error](#optional-and-error-operators) | `Opt<T>` and `Err<T>` | [Optional](../lang/optional.md), [Errors](../lang/errors.md) |
| [Type](#type-operators) | types | [Types](../lang/types.md), [Conversion](../lang/conversion.md) |
| [Assignment](#assignment-operators) | variables | [Assignment](../lang/assignment.md) |
| [Parallel](#parallel-operators) | (async) functions | [Flow](../lang/flow.md), [Functions](../lang/functions.md) |

Each category has a table with these columns:

| Column | Content |
| -- | -- |
| Operator | The operator symbol or keyword. |
| Position | Where the operator stands, see [Positions](symbols.md#positions): Prefix, Binary, Postfix, Type, Statement, Pattern. |
| Function | The recommended name of the [operator function](#operator-functions). Only an operator with a function can be overloaded. Empty: the operator is built in, or composed from other operators (see [Composition](symbols.md#composition)), and cannot be overloaded. |
| Meaning | A short description. |

---

## Precedence

Operators are grouped in tiers. Between tiers precedence applies: the higher tier is applied first. Within a tier, different operators cannot be mixed without `( )`. A chain of the same operator is applied left to right.

In order of precedence (top is highest):

| Tier | Operators | Within the tier |
| -- | -- | -- |
| Postfix | `.` `[ ]` `( )` `v?` `?.` `.>` | applied left to right |
| Prefix | `-a` `~a` `?x` `#x` `$x` `...x` | applies to the result of its operand's postfix chain: `-x.Length` is `-(x.Length)` |
| Value | arithmetic, bitwise and structural operators, with or without overflow modifier | requires `( )` |
| Cast | `as` | - |
| Test | `=` `<>` `<` `>` `>=` `=<` `in` `not in` `is` | no chaining: `a = b = c` is an error |
| Not | `not` | - |
| Logical | `and` `or` `xor` | requires `( )`: `a and b or c` is an error |
| Ternary | `c ? a ; b` | nested only by indentation |

`not` is a keyword followed by a space, not an attached prefix: `not a = b` is `not (a = b)`.

Operators without a tier always require `( )` when mixed with another binary operator. A chain of the same operator is allowed.

| Operator | Example |
| -- | -- |
| `??` `!!` | `(x ?? 0) > 5` |
| `~` (range / margin) | `f in (pi ~ 0.01)` |
| custom operators (see [Operator Functions](#operator-functions)) | `(a + b) >>\| c` |

```csharp
x := a < b + c              // a < (b + c)
y := a > 10 and a =< 100    // (a > 10) and (a =< 100)
z := (a + b) * c            // different value operators: ( ) required
w := a + b + c              // same operator: left to right
```

When an expression is not obvious, the compiler generates an error and `( )` is required:

| Expression | Why |
| -- | -- |
| `2 ** 3 ** 2` | mathematics reads `**` right to left |
| `-2 ** 2` | mathematics reads `-(2 ** 2)` |
| `a /% b /% c` | `/%` results in a tuple |
| `x as T as U` | the second `as` casts the `Opt<T>` |
| `a +\| b +\| c` | with an overflow modifier (except wrap `~`) the order of the operands changes the result |

A [compiler profile](../compiler/options.md) option turns the tiers off: every mix of binary operators then requires `( )`.

| .NET emits | .NET imports |
| -- | -- |
| none: resolved by the parser. | n/a |

---

## Overflow Behavior

An overflow occurs when the result of an operation does not fit in its type: above the maximum (overflow) or below the minimum (underflow, for instance below 0 on an unsigned type). A modifier directly after the operator determines what happens.

| Modifier | Example | Behavior | Result type |
| -- | -- | -- | -- |
| `\|` | `a +\| b` | saturate: the result stays at the maximum or minimum | `T` |
| `~` | `a +~ b` | wrap around (cyclic) | `T` |
| `!` | `a +! b` | error | `Err<T>` |
| `!!` | `a +!! b` | exception | `T` |
| `?` | `a +? b` | Nothing | `Opt<T>` |
| _(none)_ | `a + b` | the [compiler profile](../compiler/options.md) default: saturate, wrap or exception | `T` |

- A modifier symbol is never an arithmetic operator symbol: an operator with a modifier always reads as one operator.
- The modifier applies in the type the operation is performed in. Narrowing a result to a smaller type is a conversion, not an operation (see [Conversion](../lang/conversion.md)).
- In a compound assignment the modifier comes before the `=`: `a +|= b` (see [Composition](symbols.md#composition)).
- Overflow behavior applies to integer types only. Floating point types follow IEEE 754 (overflow results in infinity): a modifier on a floating point operation is a compile error.
- Each operator determines what an overflow is. Operators with overflow behavior: the binary [arithmetic operators](#arithmetic-operators) (except root `//`), element-wise arithmetic on arrays and lists, and their compound assignments. Bitwise operators (a shift discards bits by design), comparison and logical operators have no overflow.
- Prefix `-`, `++` and `--` take no modifier: they use the compiler profile default. An explicit behavior is available by calling the operator function (see [Operator Functions](#operator-functions)).
- Division by zero is not an overflow: it throws the .NET exception, whatever the modifier.

> TBD: `/!` and `/?` also catch division by zero, resulting in an error or Nothing.

See [Arithmetic](../expressions/arithmetic.md#overflow--underflow) for examples.

| .NET emits | .NET imports |
| -- | -- |
| Wrap is C# `unchecked` arithmetic, exception is C# `checked` arithmetic (`OverflowException`). Saturate, error and Nothing become generated code or library calls. | n/a: .NET code keeps its own checked or unchecked context. |

---

## Operator Functions

An operator calls its operator function. A function is bound to an operator with the `[[Operator("+")]]` decorator. The number of parameters decides the position: one parameter is a prefix operator, two is a binary operator. See [Operator Functions](../lang/functions.md#operator-functions).

The name of an operator function is free. Each operator has a recommended name: the category followed by the operation (`ArithmeticAdd`). The standard library uses the recommended names.

An [overflow](#overflow-behavior) variant is a separate function, bound with the full symbol (`[[Operator("+|")]]`). Its recommended name adds the behavior:

| Modifier | Suffix | Example |
| -- | -- | -- |
| `\|` | `Saturate` | `ArithmeticAddSaturate` |
| `~` | `Wrap` | `ArithmeticAddWrap` |
| `!` | `Err` | `ArithmeticAddErr` |
| `!!` | `Throw` | `ArithmeticAddThrow` |
| `?` | `Opt` | `ArithmeticAddOpt` |

An operator without a modifier on an integer type calls the variant the compiler profile selects. Prefix `-` has the same variants (`ArithmeticNegateSaturate`, ...), available by calling the function.

| .NET emits | .NET imports |
| -- | -- |
| An operator function becomes a C# `operator` on its self type (a C# 14 extension operator when the type is not emitted by Z#). The exception variant becomes a C# `checked operator`. The other variants are normal static methods with their own name. | A C# `operator` is used as its Z# operator. TBD: a C# `checked operator` (overflow behavior applies to integers only, so `+!!` on a .NET type is not available). |

---

## Arithmetic Operators

Operators on numbers. See [Arithmetic](../expressions/arithmetic.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `+` | Binary | `ArithmeticAdd` | addition |
| `-` | Binary | `ArithmeticSubtract` | subtraction |
| `-` | Prefix | `ArithmeticNegate` | negation |
| `*` | Binary | `ArithmeticMultiply` | multiplication |
| `/` | Binary | `ArithmeticDivide` | division; an integer result is rounded towards zero |
| `%` | Binary | `ArithmeticRemainder` | remainder: has the sign of the left operand |
| `%%` | Binary | `ArithmeticModulo` | modulo (Euclidean): never negative |
| `/%` | Binary | `ArithmeticDivideRemainder` | divide and remainder: the tuple `(a / b, a % b)` |
| `**` | Binary | `ArithmeticPower` | power |
| `//` | Binary | `ArithmeticRoot` | root |

- All binary arithmetic operators take an [overflow modifier](#overflow-behavior), except `//`: a root cannot overflow.
- The target decides the result type; operands of different types are widened to the smallest common type (see [Result Type](../expressions/arithmetic.md#result-type)).
- There is no prefix `+`.

| .NET emits | .NET imports |
| -- | -- |
| `+ - * / %` and prefix `-` become C# operators. `**` and `//` become `Math.Pow`, `Math.Sqrt` or `Math.Cbrt` calls, or generated code for integers. `%%` becomes generated code. `/%` becomes `Math.DivRem`. | A C# arithmetic operator is used as its Z# operator. C# `%` is `%` (remainder). |

---

## Comparison Operators

Operators that compare two values. The result is a `Bool`. See [Comparison](../expressions/comparison.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `=` | Binary | `ComparisonEqual` | equal (by value; by instance for `Id` types, see [Equality](../lang/structures.md#equality)) |
| `<>` | Binary | `ComparisonNotEqual` | not equal |
| `<` | Binary | `ComparisonLess` | less than |
| `>` | Binary | `ComparisonGreater` | greater than |
| `=<` | Binary | `ComparisonLessOrEqual` | less than or equal |
| `>=` | Binary | `ComparisonGreaterOrEqual` | greater than or equal |
| `=~` | Binary | `ComparisonEqualApprox` | approximately equal |
| `<>~` | Binary | `ComparisonNotEqualApprox` | approximately not equal |
| `<~` | Binary | `ComparisonLessApprox` | approximately less than |
| `>~` | Binary | `ComparisonGreaterApprox` | approximately greater than |
| `=<~` | Binary | `ComparisonLessOrEqualApprox` | approximately less than or equal |
| `>=~` | Binary | `ComparisonGreaterOrEqualApprox` | approximately greater than or equal |
| `is` | Binary (keyword) | | pattern test: `x is 42 or 101`, `x is T` (see [Patterns](../expressions/match.md#patterns)) |

- Comparisons cannot be chained: `a = b = c` is an error (see [Precedence](#precedence)).
- The right side of `is` is a pattern, the same as a `match` arm. It runs to the end of the condition or to a closing bracket: `(c is 42 or 101) and d > 5`. A type pattern is the type test: an immutable `x` is narrowed to `T` after `x is T`. Value and operator patterns call the comparison functions.
- On `Str`, the `~` variants compare case-insensitive, ordinal by default. A [compiler profile](../compiler/options.md) setting selects the current culture instead.
- A value can be compared to a range. This is also the comparison with a margin (3 operands): `a = (b ~ m)`.

| Comparison | Meaning |
| -- | -- |
| `x = r`, `x in r` | `x` is in the range |
| `x <> r`, `x not in r` | `x` is not in the range |
| `x < r` | `x` is below the range |
| `x > r` | `x` is above the range |
| `x =< r` | `x` is below or in the range |
| `x >= r` | `x` is above or in the range |

| .NET emits | .NET imports |
| -- | -- |
| The operators become C# `==`, `!=`, `<`, `>`, `<=`, `>=` (`=` calls `Equals` for value objects, see [Equality](../lang/structures.md#equality)). On `Str` the `~` variants become `string.Equals` / `string.Compare` with `StringComparison.OrdinalIgnoreCase` (or `CurrentCultureIgnoreCase`). A comparison to a range becomes comparisons with its bounds. `is` becomes a C# `is` pattern (`c is 42 or 101`, `c is >= 'a' and <= 'z'`). | C# `==` is `=`, `!=` is `<>`, `<=` is `=<`, `>=` is `>=`. TBD: `IComparable<T>` without operators. |

---

## Logical Operators

Operators on `Bool` values. See [Logical](../expressions/logical.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `and` | Binary | | and (lazy) |
| `or` | Binary | | or (lazy) |
| `xor` | Binary | | exclusive or |
| `not` | Prefix (keyword) | | negation |
| `v?` | Postfix | `LogicalAsBool` | as `Bool`: each type decides what `true` means |
| `c ? a ; b` | Ternary | | conditional: `a` when `c` is `true`, otherwise `b` |

- `and`, `or`, `xor` and `not` only work on `Bool`. Other types take part through `?`. This keeps the evaluation of `and` and `or` lazy.
- A condition (`if`, ternary) must be a `Bool`: use `?` for other types (`if v?`).
- Built-in `?`: `Bool` (itself), scalar types (not zero), `Opt<T>` (has a value) and `Err<T>` (no error). The standard library adds `?` to other types as needed.
- There are no `nand`, `nor` and `nxor` operators: use `not (a and b)`. On `Bool`, `xor` is the same as `<>`.

| .NET emits | .NET imports |
| -- | -- |
| `and` and `or` become C# `&&` and `\|\|`, `xor` becomes `^` on `bool`, `not` becomes `!`. The ternary becomes `c ? a : b`. `v?` becomes `HasValue` or `!= null` on an `Opt<T>`; a `LogicalAsBool` overload becomes a C# `operator true` / `operator false`. | A C# `operator true` is used as `?`. |

---

## Bitwise Operators

Operators on the bits of integers. See [Bitwise](../expressions/bitwise.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `&` | Binary | `BitwiseAnd` | and |
| `\|` | Binary | `BitwiseOr` | or |
| `^` | Binary | `BitwiseXor` | exclusive or |
| `~` | Prefix | `BitwiseInvert` | invert (complement) |
| `<<` | Binary | `BitwiseShiftLeft` | shift left |
| `>>` | Binary | `BitwiseShiftRight` | shift right: arithmetic on signed types, logical on unsigned types |
| `>>>` | Binary | `BitwiseShiftRightLogical` | logical shift right, also on signed types |
| `\|<` | Binary | `BitwiseRotateLeft` | rotate left |
| `>\|` | Binary | `BitwiseRotateRight` | rotate right |

- Bitwise operators work on integers and `Bits(n)` (including flags enums, see [Enums](../lang/enums.md#bits--flags)). On `Bool` they are a compile error: use `and`, `or` and `xor`. On other enums they are a compile error.
- `&`, `|`, `^` and `~` follow the [result type](../expressions/arithmetic.md#result-type) rules of arithmetic operators.
- Shifts and rotates are performed in the type of the left operand; the target type applies to the result. The count can be of any integer type.
- A shift by the bit width or more results in 0 (all sign bits for `>>` on a negative value). A constant count that is too big is a compile error. A rotate count is taken modulo the bit width.
- Bitwise operators have no [overflow](#overflow-behavior).

| .NET emits | .NET imports |
| -- | -- |
| `& \| ^ ~ << >> >>>` become the C# operators. Rotates become `BitOperations.RotateLeft` / `RotateRight` (or generated code for 8 and 16 bits). A shift count of the bit width or more gets an extra check (C# masks the count). | The C# bitwise and shift operators are used as their Z# operators. |

---

## Structural Operators

Operators starting with `<` work on the _structure_ of the left operand instead of its value: the items of an array, list, set or `Str` (its characters), or the fields (by name) of an object, including anonymous objects. See [Structural Operators](../lang/structures.md#structural-operators) for objects, [Array](../types/array.md#structural-operators) and [Set](../types/set.md) for items, and [Structural Type Construction](../lang/types.md#structural-type-construction) for types.

| Operator | Position | Function | Items | Fields |
| -- | -- | -- | -- | -- |
| `<+` | Binary | | append (concatenate) | add field(s); a name clash is an error |
| `<-` | Binary | | remove item(s): the first occurrence of each | remove field(s) |
| `<\|` | Binary | | union: add the items that are not present | _with_: union of the fields, the right side wins |
| `<&` | Binary | | intersection: keep the items present in both | keep the fields present in both |
| `<^` | Binary | | symmetric difference: keep the items present in only one | keep the fields present in only one |
| `</` | Binary | | split into chunks of n | - |
| `<=` | Statement | | copy / map into the left, see [Assignment Operators](#assignment-operators) | map fields by name into the shape of the left |

- The plain form produces a new instance; the left operand is unchanged. The mutating form (`<+=`, `<-=`, ...) writes the result back into the (mutable) left operand (see [Assignment Operators](#assignment-operators)).
- On a named type, the right side of `<|` must be a subset of its fields: the result keeps the type. On an anonymous object `<|` can add fields.
- An empty optional field (Nothing) on the right side is ignored by `<|` and `<=`.
- Fields without values are named with a field list: `p <- { Age: _ }`. `_` is any type; an actual type is checked against the left side (`{ Age: U8 }`).
- At type level the same operators build a new type from the fields of types (compile time).

> TBD: Can the structural operators be overloaded (for instance for a custom collection type)? If so, they get function names. [Set](../types/set.md) uses set names (`Union`, `Intersection`, ...).

| .NET emits | .NET imports |
| -- | -- |
| On arrays and lists: generated code (like `Concat`, `Union`, `Intersect`, `Chunk`). On sets: `HashSet<T>` operations (`UnionWith`, `IntersectWith`, `ExceptWith`, `SymmetricExceptWith`) on a copy. On `Str`: `string.Concat`. On objects: a new instance with the fields copied (an anonymous type becomes a `ValueTuple`). At type level: none (compile time). | n/a: C# has no structural operators. TBD: which .NET collection types get the item form. |

---

## Collection Operators

Operators on the items of arrays, lists, sets, maps and ranges.

### Items

See [Array](../types/array.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| arithmetic, bitwise | Binary | the arithmetic and bitwise functions | element-wise: applied to the items |
| `in` | Binary (keyword) | `CollectionContains` | the item is in the collection |
| `not in` | Binary (keyword) | `CollectionNotContains` | the item is not in the collection |
| `.>` | Postfix | | the rest of the path is applied to every item |

- Arithmetic and bitwise operators work element-wise on arrays and lists: between the items of two collections (the shortest length wins), or between each item and a single value (`arr * 2`). The [overflow modifiers](#overflow-behavior) and [result type](../expressions/arithmetic.md#result-type) rules apply per item. On sets they are a compile error.
- Comparison and logical operators are not element-wise: `=` and `<>` compare two arrays as a whole (one `Bool`).
- The left operand of `in` is always one item: `(2, 4) in arr` tests for the item `(2, 4)`. On a `Str` the item is a character; on a map `in` tests a key. In a loop head `in` takes the next item (see [Multi Loops](../lang/flow.md#multi-loops)).
- `.>` applies the rest of the path to every item and results in the same kind of collection: `arr.>Address.City` results in the cities. Use `( )` to continue on the collection: `(arr.>Name).Count`.

| .NET emits | .NET imports |
| -- | -- |
| Element-wise: a loop over the items, or `TensorPrimitives` / `Vector<T>` for SIMD. `in` becomes `Contains` (`MemoryExtensions.Contains` for arrays, `ICollection<T>.Contains` for lists and sets, `ContainsKey` for maps). `.>` becomes `Select` (materialized with `ToArray` / `ToList` for arrays and lists). | A .NET collection with `Contains` can be used with `in`. |

### Indexing

Indexing selects items by index (or key). See [Array](../types/array.md) and [Range](../types/range.md#slices).

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `[i]` | Postfix | `CollectionIndex` | the item at index (or key) `i`; a negative index counts from the end |
| `[i] = v` | Statement | `CollectionIndexSet` | set the item (mutable collection) |
| `[a..b]` | Postfix | | slice: a span on the items (compiler intrinsic `Slice`) |
| `[?i]` | Postfix | | safe index: `Opt<T>`, Nothing when `i` is out of range or the key is missing |

- An index out of range (or a missing key) throws the .NET exception. Use `[?i]` for an `Opt<T>` instead.
- `[?i]` is not the same as `opt?[i]`: safe navigation on an optional collection. Both can be combined: `opt?[?i]`.

| .NET emits | .NET imports |
| -- | -- |
| `[i]` becomes the .NET indexer (`arr[^1]` for a negative index); `CollectionIndex` / `CollectionIndexSet` become a C# indexer `this[...]`. `[a..b]` becomes `AsSpan(a..b)`. `[?i]` becomes a bounds check (`TryGetValue` on a map). | A .NET indexer is used with `[ ]`. |

### Enumerators

Enumerators iterate over the items. See [For Loop](../lang/flow.md#for-loop) and [Parallel Loop Execution](../lang/flow.md#parallel-loop-execution).

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `[*]` | Postfix | | the enumerator; in an async context the async enumerator |
| `[**]` | Postfix | | the parallel enumerator |
| `[**\|n]` | Postfix | | the parallel enumerator for at most `n` threads |
| `[**/n]` | Postfix | | the parallel enumerator with `n` items for each thread |

- `[**|n]`: `|` caps the number of threads (as saturate: it hits the wall). `[**/n]`: `/` divides the items into chunks (as `</`).

> TBD: Is `[*]` required in a loop head? The docs use both `loop n in arr[*]` and `loop n in arr`. A loop head `in` always takes the next item (see [Multi Loops](../lang/flow.md#multi-loops)).

| .NET emits | .NET imports |
| -- | -- |
| `[*]` becomes a `foreach` (`await foreach` in an async context). `[**]` becomes `Parallel.ForEach`, with `ParallelOptions.MaxDegreeOfParallelism` for `\|n` and a range `Partitioner` for `/n`. | An `IEnumerable<T>` or `IAsyncEnumerable<T>` can be enumerated. |

### Ranges

A range is an index range `[a..b]` (selects positions) or a number sequence `(a..b)` (a series of values). See [Range](../types/range.md).

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `..` | Binary (attached) | | range, the end is exclusive: `(0..10)` is 0 to 9 |
| `..=` | Binary (attached) | | range, the end is inclusive: `(0..=10)` is 0 to 10 |
| `/` | Binary (in a range) | | step of a number sequence: `(0..10 / 2)` |
| `-` | Prefix | | reverse a number sequence: `-(0..5)` is 4 to 0 |
| `~` | Binary | | range around a value, both ends inclusive: `x ~ m` is `((x - m)..=(x + m))` |

- Start, end and step are operands: an expression needs `( )`: `(0..(n - 1))`.
- Prefix `-` reverses the range itself, not its items: a number sequence is not an array or list.
- Two ranges compare by value (`r1 = r2`); an item compared to a range tests if it is in the range (see [Range Comparison](../expressions/comparison.md#range-comparison)). The type decides.
- The start and end of a range are the types C# supports: integers.

> TBD: Other types for start and end: characters (`('a'..='z')`), floating point (a step is required to iterate), and ordered types used in a comparison only (`f = (pi ~ 0.01)`, `DateTime`).

| .NET emits | .NET imports |
| -- | -- |
| An index range becomes a `System.Range` (a negative value becomes `^`). An inclusive end becomes an exclusive end + 1 (.NET has no inclusive range). A number sequence becomes an `IEnumerable<T>`, or a `for` loop in a loop head. A range in a comparison becomes comparisons with its bounds. | A `System.Range` is an index range. |

---

## Optional and Error Operators

Operators on `Opt<T>` and `Err<T>` values. See [Optional Values](../lang/optional.md) and [Errors](../lang/errors.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `??` | Binary | | fallback: the value of an `Opt<T>`, or the right side when it is Nothing |
| `!!` | Binary | | error fallback: the value of an `Err<T>`, or the right side on an error (not on exceptions) |
| `?.` | Postfix | | safe navigation: Nothing when the left side is Nothing; the result is `Opt<T>` |
| `?x` | Prefix | | skip the whole expression when any optional value in it is missing: `?root.a.b`, `?fn(v)`, `?(a + b)` |
| `fn(?v)` | Prefix (argument) | | call only when `v` has a value; the result is `R?` |

- The right side of `??` and `!!` is lazy: it is only evaluated when it is needed. When the right side is optional too, the result stays optional: `a ?? b ?? 42`.
- An optional value cannot be used directly as an operand: `a + o` with `o: U8?` is a compile error. Use `a + (o ?? 0)`, or `?(a + o)` for a result that is Nothing when `o` is missing.
- A default value after safe navigation is a fallback: `x?.Count ?? 0`.
- Related: `v?` (as `Bool`, see [Logical Operators](#logical-operators)), `[?i]` (see [Indexing](#indexing)), `?=` and `=?` (see [Assignment Operators](#assignment-operators)), `+?` and `+!` (see [Overflow Behavior](#overflow-behavior)).

| .NET emits | .NET imports |
| -- | -- |
| `??` becomes C# `??`. `!!` becomes an error check on the `Err<T>` with the fallback. `?.` becomes C# `?.` (or `HasValue` checks for a `Nullable<T>`). A prefix `?` becomes has-value checks around the expression. | C# nullables are `Opt<T>`: `??` and `?.` work on them. |

---

## Type Operators

Operators on types. See [Types](../lang/types.md#types-operators) and [Conversion](../lang/conversion.md#casting) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `T?` | Type | | `Opt<T>`: a value or Nothing |
| `T!` | Type | | `Err<T>`: a value or an error |
| `T!!` | Type | | may throw an exception (return type only; one token, never `Err<Err<T>>`) |
| `T^` | Type | | `Mut<T>`: mutable |
| `as` | Binary (keyword) | | optional cast: `x as T` results in `Opt<T>`, Nothing when `x` is not a `T` |
| `x.#type` | Postfix | | the declared type of an instance: a `MetaType`, compile time |

- A type gets a postfix symbol only when the symbol's family _is_ that concept (`?` maybe, `!` error, `^` mutable). All other wrapper types are written by name: `Ref<T>`, `Atom<T>`, `Ptr<T>`, `Async<T>`, ...
- Combined type operators: the one closest to the type is the inner one: `U8?^` is `Mut<Opt<U8>>`. A wrapper type cannot be nested in itself.
- `as` only casts (base types, derived types, interfaces): it never converts. `x as U8` with `x: U16` is a compile error: use `x.U8()`. On an optional, `o as T` results in `T?` (not `Opt<Opt<T>>`).
- A down cast uses the conversion syntax `T(x)`: a failure propagates. An up cast is implicit. The type test is `is` (see [Comparison Operators](#comparison-operators)). The declared type is compared with `x.#type = #T` (compile time); the runtime type is tested with `is` (see [Type Comparison](../lang/types.md#type-comparison--checking)).
- Building a type from the fields of other types uses the [structural operators](#structural-operators).

| .NET emits | .NET imports |
| -- | -- |
| `T?` becomes a `Nullable<T>` or a nullable reference; `T^` is erased (see [Types](../lang/types.md#types-operators)). `as` becomes C# `as` for reference types, otherwise `x is T t ? t : null`. `x.#type` is resolved at compile time: a comparison emits a constant. | C# nullable types are `Opt<T>`. |

---

## Assignment Operators

Assignment is a statement, never an expression. See [Assignment](../lang/assignment.md) for details and examples.

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `=` | Statement | | assign |
| `:=` | Statement | | declare with an inferred type |
| `op=` | Statement | `<function>Assign` | read, operate, write: `+=`, `-=`, `*=`, `&=`, `<<=`, `<+=`, `<\|=`, ... |
| `++` `--` | Postfix | | increment, decrement |
| `?=` | Statement | | assign only if the left operand is empty (`Opt<T>`) |
| `=?` `=!` `=^` | Statement | | wrap the value as `Opt<T>`, `Err<T>`, `Mut<T>` (`:=?`, `:=!`, `:=^`) |
| `<=` | Statement | | structural assignment: copy or map by name into the shape of the left (`:<=^`, `<=^`, ...) |
| `<=>` | Statement | `AssignmentSwap` | swap |
| `\|+=\|` `\|-=\|` | Statement | `AssignmentInterlockedAdd`, `AssignmentInterlockedSubtract` | interlocked add, subtract (`Atom<T>`) |
| `=>>` | Statement | | run async functions in parallel and assign the results (see [Parallel Operators](#parallel-operators)) |

- Compound operators are built from parts in a fixed order, see [Composition](symbols.md#composition): a modifier before `=` changes the operation (`+|=`, `?=`), a modifier after `=` changes the value (`=?`).
- `a op= b` is `a = a op b`: no function is needed. An operator function for `op=` (the recommended name adds `Assign`: `ArithmeticAddAssign`) takes precedence, for instance for an efficient in-place operation or a list of right-hand values: `a += (12, 23, 34)` is `a + 12 + 23 + 34`. With a collection on the left, the right side is a value and the operation is element-wise.
- `++` and `--` are postfix only: an assignment has no value, so prefix and postfix cannot differ. They use the compiler profile [overflow](#overflow-behavior) default.
- `<=` maps by name and keeps the shape of the left; a widening without loss of data is implicit (see [Transformation (Mapping)](../lang/structures.md#transformation-mapping)).
- Other interlocked operations are functions of `Atom<T>`: `a.Exchange(b)`, `a.And(b)`, `a.Or(b)`.
- Assignment cannot be chained: `a = b = 42` is an error.

| .NET emits | .NET imports |
| -- | -- |
| `op=` becomes C# `op=` (in `checked` / `unchecked` for the overflow behavior). `a++` becomes `a++`. An `...Assign` operator function becomes a C# 14 compound assignment operator (`operator +=`). `=?` / `=!` / `=^` wrap or erase the value. `<=>` becomes a swap through a temporary, or `Interlocked.Exchange` on an `Atom<T>`. `\|+=\|` becomes `Interlocked.Add`. | C# compound assignment operators are used as their Z# forms. |

---

## Parallel Operators

Operators that run work in parallel. See [Asynchronous Functions](../lang/functions.md#asynchronous-functions) and [Parallel Loop Execution](../lang/flow.md#parallel-loop-execution).

| Operator | Position | Function | Meaning |
| -- | -- | -- | -- |
| `=>>` | Statement | | run async functions in parallel and assign the results (`:=>>` declares) |
| `->>` | Binary | | parallel short loop: `loop c ->> fn` calls `fn` for every item in parallel |

- `=>>` takes a list of async calls: a call that is not async is a compile error. With a deconstruction on the left each result is assigned (`r1, _, r3 :=>> (...)`); a single target gets the results as a tuple. A task that fails throws after all tasks have completed.
- `->>` is the parallel form of the short loop `loop c -> fn`: the same as `loop n in c[**]` with `fn(n)` as body. It is composed from `->` (continue with) and `>>` (in parallel).
- `>>` (after `=` or `->`) and `**` (in the [parallel enumerators](#enumerators)) both mean parallel: `>>` runs work in parallel, `[**]` enumerates all items at once.

> TBD: `->>` stands or falls with the short loop syntax `loop c -> fn` (see [For Loop](../lang/flow.md#for-loop)).

| .NET emits | .NET imports |
| -- | -- |
| `=>>` becomes `await Task.WhenAll(...)` followed by the deconstruction of the results. `->>` becomes `Parallel.ForEach` (as `[**]`). | n/a: `Task.WhenAll` and `Parallel` are used as library calls. |

---

## TBD

Open points that do not belong to a category yet.

All non-characters and numbers are reserved at this point.

| Operator | Meaning |
| -- | -- |
| `\` | reserved |
| `::` | traits? (type of type) |
| `[< >]` | .NET code attribute: the decorator is a type (`[<Serializable>]`) |
| `[( )]` | function decorator: the decorator is a function, code injection (`[(Trace)]`) |
| `[#decorator]` | compiler-provided decorator |
| `()` | function object operator |

> More mathematical concepts as operators? PI (and other constants), rad, deg, vectors, matrix, infinity, sin, cos, tan (inv), rounding (floor, ceiling), median, mean, average, factorial / permutation / combination, sum...
