# Assignment

> Assignment is a statement, not an expression.

For the assignment operators, their function names and overloading, see [Assignment Operators](../lexical/operators.md#assignment-operators).

> The left operand of an assignment expression can not be a literal value.

Variable declaration and assignment.

```csharp
a: U8       // declare typed var (default init)
a: U8 = 1   // declare typed and init
a:= 1       // declare inferred-type and init
a = 1       // assign - 'a' must already be declared and be mutable
```

| .NET emits | .NET imports |
| -- | -- |
| A local variable; `a: U8` without a value is initialized with `default(T)`. | n/a |

The receiving (left) operand can also be a path to a field.

```C#
MyStruct: Mut
    field1: U8

s: MyStruct =^ _
s.field1 = 42
```

| .NET emits | .NET imports |
| -- | -- |
| A property setter call. TBD: a store into a field of a contained structure (`s.inner.fld = 42`) changes the copy that the property returns: the compiler writes the copy back? Or: `internal` backing fields that compiled Z# code uses directly (a real `ref` within the assembly; copies only across assemblies)? | A .NET type with writable fields or setters is a `Mut` type; its `readonly` fields and get-only properties stay read-only. Assigning a property calls its setter. An `init` setter can only be used when the instance is created. Assigning through a property that returns a struct is a compile error (it would change a copy). |

```C#
z := MyStruct
    field1 = 42     // inline assignment
```

> Because both the `Equals` and the `Assignment` operators use the '`=`' symbol, it is not possible to assign values inside a comparison expression.

```C#
if a := myFunc()      // error! cannot assign inside a condition
if a = myFunc()      // error! variable a is not declared
    ...
```

---

## Boolean Assignment

> Assignment clashes with comparison is-equal operator!

Use parenthesis around comparison.

`[var] = (<bool expression>)`

`[var] = (<bool expression>)?`

```csharp
x := 42
a: Bool = x = 42    // unclear syntax

// use () for comparison expression
a := (x = 42)
// a: Bool = true

// ?-operator on an U8
a := x?
// a: Bool = true
```

| .NET emits | .NET imports |
| -- | -- |
| None, syntax only. | n/a |

---

## Compound Assignment

A compound assignment reads the left operand, performs the operation with the right operand and writes the result back: `a += b` is `a = a + b`.

```csharp
a :=^ 42
a += 8          // 50
a *= 2          // 100
a +|= 200       // 255: with an overflow modifier (saturate, U8)
a++             // increment (postfix only: an assignment is a statement)
a--             // decrement

lst: Mut<List<U8>> = (1, 2, 3)
lst <+= 4       // structural: (1, 2, 3, 4)
```

A list of right-hand values applies each value (an overload of the compound operator). With a collection on the left, the right side is a value and the operation is element-wise.

```csharp
a :=^ 10
a += (12, 23, 34)       // a = a + 12 + 23 + 34 = 79

arr :=^ (10, 20, 30)
arr += (1, 2, 3)        // element-wise: (11, 22, 33)
```

---

## Wrap Assignment

A modifier after `=` wraps the value in a wrapper type (see [Composition](../lexical/symbols.md#composition)).

```csharp
a: U8 = 42
err :=! a       // err: Err<U8>
opt :=? a       // opt: Opt<U8>

mut: Mut<U8>    // declare mutable
mut =^ a
```

A plain value passes to an `Err<T>` or `Opt<T>` parameter without a marker: `fnErr(a)`, `fnOpt(a)`. These conversions are not implicit on assignment.

---

## Assignment Chaining

> The assignment can **not** be chained across multiple variables (left operand) that all get assigned the same value (right operand).

None of this works:

```csharp
a := b := c := 42   // invalid syntax

b: Mut<U16>
c: Mut<U32>
b = c = 42      // syntax error
```

| .NET emits | .NET imports |
| -- | -- |
| None, syntax only. | n/a |

---

### Structure Assignment

Mutability has two parts. Both work the same for structures and reference-structs:

- The **type** decides whether the fields of an instance can be changed. A type is immutable by default; the `Mut` marker makes it mutable (see [Mutability](structures.md#mutability)).
- The **variable** decides whether it can be reassigned and whether the instance can be changed through it. A variable is immutable by default; `=^` makes it mutable. A mutable variable without an initial value uses `=^ _`.

> TBD: In a local declaration, `x: Mut<Struct> = s` and `x: Struct =^ s` mean nearly the same (the first also requires a mutable type). Use `Mut<T>` in declarations only for parameters (and fields)?

A field can only be changed through a mutable variable (or a `Mut` parameter) holding an instance of a mutable type. The compiler tracks this. The protection of an immutable variable (or parameter) is deep: everything reached through it is read-only, also the instances its reference fields point to. For scalar values, including custom data types, there are no fields: `Mut<U8>` and a mutable variable are the same.

```csharp
Node: Mut<Ref>
    value: U8
    child: Node?

n := Node           // immutable variable
    ...
n.value = 1         // error! n is immutable
n.child.value = 1   // error! reached through n
```

> Through mutable access (a mutable variable or a `Mut` parameter), the fields reached through it can be changed when their type is a mutable type.

> The protection is checked by the compiler only. .NET code that holds the same instance can still change it.

> TBD: Issue a compiler warning when an instance protected this way is passed to .NET code that can change it?

```csharp
Struct: Mut         // mutable structure type
    fld1: U8

s := Struct         // immutable variable
    fld1 = 42
s.fld1 = 101        // error! s is an immutable variable

x :<=^ s            // mutable variable with a copy of s
x.fld1 = 101        // ok
x = Struct          // ok: reassign with a new instance
    fld1 = 1

y: Struct =^ _      // mutable variable with the default value
w: Struct <=^ s     // typed mutable variable with a copy of s

ImmStruct           // immutable structure type
    ...
v :=^ ImmStruct     // mutable variable: can be reassigned
    ...
v.fld1 = 101        // error! ImmStruct is an immutable type
```

Assigning (`=`) a structure copies its value. Assigning a reference-struct copies the reference: both variables refer to the same instance. As long as the type is immutable, this difference cannot be observed, so `=` works the same for both.

```csharp
b := (s.fld1 = 42)
// b = true
```

A copy is always explicit in code: use `<=`. Assigning a mutable structure with `=` to a mutable variable would copy it silently, so that is a compile error. A mutable reference-struct can be assigned with `=`: both variables refer to the same instance.

```csharp
// '<=' copies the instance
// '^' makes the variable mutable
// ':' infers the type for the var
x :<=^ s            // mutable variable with a copy of s
z :=^ x             // error! x is a mutable structure: use z :<=^ x
```

A copy into another type maps the fields by name (see [Structure Transformation](./structures.md#transformation-mapping)). A mutable version of an immutable type is a new type that has to be defined:

```csharp
MutStruct: Mut<ImmStruct>
m: MutStruct <= v   // mutable copy of an immutable instance
```

An immutable variable that holds an instance of a mutable reference-struct type is a read-only view: the instance cannot be changed through that variable, but changes made through a mutable variable are visible. Use `<=` for a copy, or `Imm<T>` to enforce immutability (see [Immutable Types](types.md#immutable-types)).

```csharp
RefStruct: Mut<Ref>             // mutable reference-struct type
    fld1: U8
r :=^ RefStruct                 // mutable variable
    fld1 = 42
w: RefStruct = r                // view: sees changes made through r
c: RefStruct <= r               // copy
k: Imm<RefStruct> = r           // error! r is mutable: use k: Imm<RefStruct> <= r
```

Passing an instance to a function does not copy it either. An immutable parameter gets read-only access to the instance. A `Mut` parameter gets the instance itself: the function can change it and the caller sees the change. The argument for a `Mut` parameter must be a mutable variable.

```csharp
fnMut: (p: Mut<Struct>) =
    ...
fnMut(x^)           // ok: fnMut can change x (^ marks it at the call site)
fnMut(s^)           // error! s is an immutable variable

fnImm: (p: Struct) =
    ...
fnImm(s)            // ok: read-only access, no copy

fnErr: (p: Mut<ImmStruct>)  // error! ImmStruct is an immutable type
```

| .NET emits | .NET imports |
| -- | -- |
| A structure assignment is a .NET `struct` copy, a reference-struct assignment a reference copy. `<=` on a structure is a plain .NET `struct` copy; on a reference-struct it creates a new instance with the fields copied. An immutable structure parameter is an `in` parameter, a `Mut` structure parameter a `ref` parameter. TBD: a property cannot be passed by `ref`: the compiler copies the value in and writes it back when the function returns? Or: `internal` backing fields that compiled Z# code uses directly (a real `ref` within the assembly; copies only across assemblies)? (passing `s.inner` to a `Mut` parameter) | A .NET `struct` is copied and a .NET class is assigned by reference, as with Z# structures and reference-structs. An imported .NET `struct` with fields that are not `readonly` is a mutable type. An immutable version of it is a new Z# type. |

---

## Conditional Assignment

Instead of an `if` statement, use the `?=` operator for use with optional values.

The `?=` operator only assigns the value to the left operand if it does not already have a value.

```csharp
a: Mut<U8>?
a ?= 42
// a = 42

b: Mut<U8>?
b = 42
b ?= 101
// b = 42
```

Only works with `Opt<T>` values.

| .NET emits | .NET imports |
| -- | -- |
| A has-value check followed by the assignment, like C# `??=` (see [Optional Values](optional.md) for how `Opt<T>` is emitted). | .NET nullables are `Opt<T>` (see [Optional Values](optional.md)), so `?=` works on them. |

---

## Atomic Assignment

Protect from interrupts / thread context switches.

A way to ensure an assignment operation is uninterrupted.

- unconditional (lock)
- conditional (exchange-if)

---

### Atomic Type

A wrapper type that indicates the instance is accessed atomically.

> `Atom<T>` is implicitly mutable `Mut<T>`.

```csharp
// assignment is easy because Atom
a: Atom<U8> = 42
a = 101

b: Mut<U8>   // does not need to be Atom, but Mut is required
// supply function on Atom
a.Exchange(b)
a.ExchangeIf(b, a = 42)

// swap operator overload (no if)
a <=> b

// fenced/locked operator (no if)
a |+=| b       // a.AssignmentInterlockedAdd(b)
a |-=| b       // a.AssignmentInterlockedSubtract(b)
```

Atomic locking requires guaranteed unlocking.

```csharp
a: Atom<U8> = 42

scope a.Lock(500)     // mandatory timeout, unlocks at the end of the scope

// atomic assignment
a = 101

// end of scope unlocks
```

`Lock()` returns a scope (`IDisposable`). Disposing it unlocks the atom: `use a.Lock(500)` does that at the end of the scope (see [Scope](scope.md)).

`Lock()` returns an error when the timeout expires. Unhandled, the error propagates to the caller; handle it with a `match` (see [Errors](errors.md)):

```csharp
locked := match a.Lock(500)
    s: LockScope -> s
    err: Error -> return false
scope locked
```

Using `Atom<T>` also allows to manage access to structs that are larger than a single primitive data type.

Use the structural _with_ operator `<|=` to set several fields under one lock. Only the given fields are set.

```csharp
Struct
    fld1: U8
    fld2: Str

s: Atom<Struct>
s <|= { fld1 = 42, fld2 = "42" }    // both fields under one lock
s <|= { fld2 = "101" }              // only fld2
```

A capture block on an `Atom<T>` holds the lock for the duration of the block. The block works on the instance itself, not on a copy.

```csharp
|s|
    s.fld1 = s.fld1 + 1
    s.fld2 = "101"
// the lock is released at the end of the block
```

When the block exits early (an error or a `return`), the changes made so far remain. To change several fields all-or-nothing, build the new values first and set them with a single `<|=`.

| .NET emits | .NET imports |
| -- | -- |
| For scalars supported by `Interlocked`, `Atom<T>` is erased: assignment, `Exchange`, `ExchangeIf` and `\|+=\|` become `Interlocked` calls. Other types become a runtime `Atom<T>` holding the value and a `System.Threading.Lock`; `Lock()` returns its scope and a capture block becomes a `lock`. TBD: `Interlocked` needs a `ref` to the backing field of an `Atom<T>` property. | .NET has no atomic wrapper type. `Interlocked`, `Monitor` and `Lock` are used as normal library calls. |

---

### Volatile

Volatile is used when the contents of a variable (memory location) can be changed from outside the program (memory mapped IO/hardware registers) or outside the compiler's field of view (interrupt service routines).

```csharp
// 'Volatile<T>' too long?
a: Volatile<U8> = 42    // write
x := a                  // read (U8)
```

Reads have acquire and writes release semantics, as in .NET. A full memory fence is a library call: `Interlocked.MemoryBarrier()`. `T` must be a scalar or a reference; use `Atom<T>` for structures.

| .NET emits | .NET imports |
| -- | -- |
| A `Volatile<T>` field becomes a property over a .NET `volatile` backing field. For 64-bit types, which C# does not allow as `volatile`, reads and writes become `Volatile.Read` and `Volatile.Write`. | A .NET `volatile` field is a `Volatile<T>`. |

---

## Deconstruction

Deconstruction is *copying* the value into a variable or parameter.

### Deconstructing an Array

```C#
arr := (1, 2, 3, 4, 5)

// exact fit: one name per item
a, b, c, d, e := ...arr
a, b := ...arr          // error! 5 items, 2 names

// rest bucket: the last name gets the remaining items
a, b, ...rest := arr
// a: U8 = 1
// b: U8 = 2
// rest: Array<U8> = (3, 4, 5)

a, b, ...rest := ...arr // the same: with a rest bucket the `...` on the right is optional

a, b, c, d, e, ...rest := arr
// rest: Array<U8> = () (empty)
```

The number of items must be known at compile time (a literal, or an array of known size). Otherwise (a `List<T>`, an array of runtime size) deconstruction is a compile error, as in C#: use a `match` with a list pattern `(a, b, ...rest) ->` (see [Match](../expressions/match.md)).

> TBD: Allow deconstructing a `List<T>` (or an array of runtime size). When it has too few items, the failure propagates as an `Err`, like a failing down cast `T(x)` (see [Errors](errors.md#automatic-propagation)).

| .NET emits | .NET imports |
| -- | -- |
| Element reads by index. `...rest` becomes a new array with the remaining elements (a copy, like C# `arr[2..]` on an array). | A .NET array (`T[]`) is an `Array<T>` and deconstructs the same way. |

### Deconstructing Function Parameters

```C#
arr := (1, 2, 3, 4, 5)

func5: (p1: U8, p2: U8, p3: U8, p4: U8, p5: U8) =
    ...
func5(...arr)   // with 5 params

// matched by parameter order - must be the same type as parameter
// must at least be the number of parameters without default values.
// more items than parameters is a compile error (unless the last parameter is a Params<T>)

// should also work with an anonymous type
params := { p1=1, p2=2, p3=3, p4=4, p5=5 }
func5(...params)
```

| .NET emits | .NET imports |
| -- | -- |
| None, the arguments are expanded at compile time. The number of elements must be known at compile time, except when spreading into a `Params<T>` parameter (see [Functions](functions.md#variable-number-of-parameters)). | `...` on a structure or anonymous type passes its fields as named arguments, matched by name (ignoring case) to the .NET parameter names. For .NET `params` parameters see `Params<T>` in [Functions](functions.md#variable-number-of-parameters). |

### Deconstructing a Structure

```C#
MyStruct
    Field1: U8
    Field2: U8
    Field3: U8

s := MyStruct
    ...

// partial by name (ignore case)
field1, field3 = ...s
// field1: U8 = <value of s.Field1>
// field3: U8 = <value of s.Field3>
// <value of s.Field2> is not used

a, b := ...s      // error! field names must match (case insensitive)
// or when in-order - all fields must be specified (or ignored)

a, _, _ := ...s
// a: U8 = <value of s.Field1>
// <value of s.Field2 and s.Field3> are ignored

_, _, a := ...s
// a: U8 = <value of s.Field3>
// <value of s.Field1 and s.Field2> are ignored

// rest bucket by name: all fields except the named ones
field1, ...rest := s
// field1: U8 = <value of s.Field1>
// rest: { Field2: U8, Field3: U8 } (anonymous type, the same as s <- { Field1: _ })

// rest bucket in order
a, ...rest := s
// a: U8 = <value of s.Field1>
// rest: { Field2: U8, Field3: U8 }

field1, field2, field3, ...rest := s
// rest: { } (empty)
```

The spread operator `...` on the right side marks the value as being deconstructed. With a rest bucket (`...rest`) on the left it is optional.

> Is there a need to override how deconstruction is done on a (custom) type? => Yes

```csharp
//  override the function name for deconstruct (overloads)
deconstruct: (self: MyStruct, fld1: Out<U8>, fld2: Out<Str>)
```

A custom `deconstruct` replaces the in-order deconstruction only. Deconstruction by field name is generated by the compiler on the spot.

> Follow C# record deconstruct declaration.

| .NET emits | .NET imports |
| -- | -- |
| A custom `deconstruct` becomes a `Deconstruct` method with `out` parameters (see [Type Bound (Self)](functions.md#type-bound-self)). Deconstruction by field name is generated on the spot and has no .NET form. A rest bucket is emitted like any anonymous type. | In-order deconstruction uses the type's `Deconstruct` method (records, tuples). Deconstruction by name matches public fields and properties by name (ignoring case). |

---

### Swap Scalar Variables

```C#
x :=^ 42
y :=^ 101

// left = deconstruct
// right = anonymous struct '{}'
x, y = ...{ y, x }
// x = 101
// y = 42

// swap operator
x <=> y
```

| .NET emits | .NET imports |
| -- | -- |
| A swap through temporaries, like C# `(x, y) = (y, x)`. The anonymous struct exists only at compile time; nothing is allocated. `<=>` emits the same. | n/a |

---
