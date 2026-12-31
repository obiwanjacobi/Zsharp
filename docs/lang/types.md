# Types

There are built-in types that define the basic data storage widths and semantics.

Several flavors of custom types can be defined:

- [Enumeration](./enums.md). A grouped set of named values.
- (Custom) Data Types. Types that restrict the built-in data types further.
- [Structures](./structures.md). A group of data fields always together.
- Related Types. Types that are based on existing types but differ in a small way. For instance a read-only version of a structure or the common fields from multiple other types.

There is a basic syntax that all types declarations follow:

```csharp
// custom data type
TypeName: BaseType
    #meta = value   // data type constraints (#)

// enum
TypeName: BaseType
    Enum = value    // enum named values

// structure
TypeName: BaseType
    Field: Type     // struct fields
    #meta = value   // field constraints (#)
```

`TypeName`: The name of the type.

`BaseType`: (optional) the name of the type this new type is based on (derives from).

Then each type has its own way of specifying its implementation:

`#meta` refers to a compile-time meta property that can be used in a DataType rule to restrict the value range of the defined type. See 'Custom Data Types' further down.

`Enum` is used to define a named value type. It is optional to specify an explicit value. See also [Enums](enums.md).

`Field` sets the defined type up as a data structure containing one or more fields. See also [Structures](structures.md).

> **_All type names start with a Capital letter_**

A type is one of these kinds; a single type does not combine them. Rules on a structure are [Field Validation](structures.md#field-validation), an enum used as a field type can be a [nested declaration](structures.md#nested-declaration), and options that each carry their own fields are a [Constrained Variant](#constrained-variant).

---

## Built-in Types

The built-in data type form the basic building blocks for creating structures.
There are built-in types for integers, floating point, string and boolean.

Other .NET types are not a native part of Z# and can be used as an external library type.

> .NET has other types in `System.Numerics` that may be of interest to include in the future as native Z# types.

### Integers

The type names have been shortened to an absolute minimum. First:

- U - unsigned integer
- I - signed integer

followed by the width in the number of bits.

- 8
- 16
- 32
- 64
- 128

| .NET emits | .NET imports |
| -- | -- |
| `U8`–`U128` compile to `byte`, `ushort`, `uint`, `ulong`, `UInt128`; `I8`–`I128` to `sbyte`, `short`, `int`, `long`, `Int128`. | The same .NET types are used as the matching `U`/`I` type. |

### Floating Point

- F - Floating point

- 16
- 32
- 64
- 128

| .NET emits | .NET imports |
| -- | -- |
| `F16`, `F32`, `F64`, `F128` compile to `Half`, `float` (`Single`), `double` (`Double`), `decimal` (`Decimal`). | The same .NET types are used as the matching `F` type. |

### Rational Numbers

> TBD

Each stores a value as an integer numerator and denominator -instead of a floating point representation.

Now that dotnet supports number interfaces we could introduce a rational number type that stores decimals not as a floating point representation but as an integer (numerator) with a scaling factor (denominator).

This would fix `0.1 + 0.2 - 0.3` problem: floating point math says it's `5.551115123125783E-17` and that's not zero.

```csharp
R16, R32, R64, R128
```

For an `R32` both the numerator and the denominator would be 32 bits.

<https://github.com/tompazourek/Rationals/tree/master>

### Strings

A 'string' of characters of text (UTF-16).

```C#
Mut<Str>    // mutable string: StringBuilder
Str         // immutable string: String
```

This type maps to the .NET `string` or `StringBuilder` depending on if `Mut<Str>` is used.

| .NET emits | .NET imports |
| -- | -- |
| `Str` compile to `String`, `Mut<Str>` compile to `StringBuilder`. | The same .NET types are used as the matching `Str` type. |

---

> TBD: I am thinking of making each encoding available in a dedicated type which can be converted to one another.

```csharp
StrASCII    // 8-bit
StrUtf7
StrUtf8     // most common
StrUtf16    // explicit .NET string
StrWin1251
StrWin1252
StrIso8859
```

For these specialized string, no character type is available (other than U8/byte), they would basically encapsulate byte buffers and do not derive from `Str`.

> Look into unicode to see what a good character type could be.

The encoding and decoding can be viewed as a conversion between different string types.

```csharp
s := "Hello World"   // Str (UTF16)
s8 := s.StrUtf8()    // convert

loop c in s
    // use c: C16

loop c in s8
    // use c: U8
```

The conversion is done using the .NET Text Encoding types from the BCL.

#### Secure String

```csharp
ss: SecStr = "Secret String"
```

Uses .NET `System.Security.SecureString`.

| .NET emits | .NET imports |
| -- | -- |
| `SecStr` compiles to `SecureString`. | The same .NET type is used as the matching `SecStr` type. |

#### Str-Of-T

> TBD

`StrOf<T>` to allow a described string. `T` describes the structure of the content of the string. `StrOf<EmailAddress>` where `EmailAddress` contains validation (regex?).
Related to custom data types.

> TBD: this is basically a value object. So other types like `I32Of<T>` are also possible - where T contains a type that validates and describes the value object.

---

### Character

A single character used in UTF-16 strings.

```csharp
C16
```

This type maps to the .NET `char`.

---

### Boolean

The boolean data type is defined as:

```C#
Bool
```

It can only have one of two values: `true` or `false`.

This type maps to the .NET `bool`.

---

### Bits

The `Bits` type is parameterized with the number of bits the value contains. The parameter is a compile-time value, not a type: `Bits(n)`.

Here the example declares a `Bits` type that contains 4 bits (nibble):

```C#
b: Bits(4)
```

When `Bits` are stored, the closest fitting data type is used. So a `Bits(6)` would take up a single byte `U8`, while a `Bits(12)` would take up two bytes `U16`. `Bits` are always interpreted as unsigned and stored in the lower bits of the storage type. The upper unused bits are reset to zero.

In a structure, bit fields are packed together, see [Bit Fields](structures.md#bit-fields).

| .NET emits | .NET imports |
| -- | -- |
| The smallest fitting unsigned integer (`byte` ... `UInt128`). | n/a |

---

### Date and Time

DateTimeOffset, DateTime, Date(only) and Time(only).

Used from .net as is.

---

### Function Type

The function type `Fn<(parameter-types) -> return-type>` is used for a variable, field or parameter that holds a function (see [Function Type](functions.md#function-type)).

```csharp
// returns a function that takes one param (U8) and returns a Str
makeFn: (p: U8) -> Fn<(U8) -> Str> = ...
// returns a function that takes two params (Str and U8) and returns a Bool
makeFn: (p: U8) -> Fn<(Str, U8) -> Bool> = ...
// returns a function that takes one param (U8) and has no return
makeFn: (p: U8) -> Fn<(U8)> = ...

f := makeFn(42)
f(101)      // call returned function
```

This type maps to the .NET `Func<...>` and `Action<...>` types depending on the return type. The compile-time version is [`MetaFn<...>`](#compile-time-types).

| .NET emits | .NET imports |
| -- | -- |
| `Fn<(A, B) -> R>` becomes `Func<A, B, R>`, without a return value `Action<A, B>` (details in [Function Type](functions.md#function-type)). | `Func` / `Action` are `Fn<...>`; other delegate types are function interfaces. |

---

### Void

> In light of .NET interop we need to rethink this.

A special type to allow to be explicit when there is no (function return) Type. Acts as the functional `Unit` in that it has only one value: itself and therefor holds no information.

```csharp
VoidFn: () =    // no return type: Void
    ...

v = VoidFn()    // legal: v => Void
// you can't do anything with v, though.

NoParamsFn: (Void) -> U8 =    // Error: Void not allowed here
    ...
```

Introducing the `Void` type removes the necessity to distinguish between functions with or without a return value. See the 'Void' topic in [Functions](functions.md) for more info.

---

## Literal Numerical Values

Literal values are commonly use in programs and by default the compiler will assign the smallest data type to fit the literal numerical value. There are times when you want to override that, however.

See [Literals](../lexical/literals.md) for more info.

```csharp
a := 42          // a: U8
b := U16(42)     // b: U16
c: U32 = 42     // c: U32
```

We are simply calling a dedicated constructor function with the literal value.

> Coercing literals to bigger (compatible) types.

```csharp
// some sort of postfix?
a := 42L // U64?
```

---

## Custom Data Types

(Constrained Types? / Type Constraints)

There is an easy way to create data types to differentiate data at a type level. By using different types the purpose of the data become even more clear.

The idea here that you can define the information your application deals with without any context. These information definitions can be combined to form larger concepts (e.g. Person).

> Only simple data types can used as base type. ?Is this still needed? Why?

```csharp
Age: U8 _           // no rules
PersonName: Str
    # value.Length < 100   // rules
    # value.Length > 0
```

```csharp
Age: U8 _
PersonName: Str _

a: Age = 42
name: PersonName = "John"
```

The use of `_` is optional in most cases. It signifies that nothing follows the declaration.

You do have to use the explicit type on the variable declaration, using defaults will yield standard types (U8 and Str).

Here's an example of the use of data types.

```csharp
MetricLength: U16 _
ImperialLength: U16 _

ml: MetricLength = 200      // 200 meter
il: ImperialLength = 200    // 200 yards

loa := ml + il       // error: cannot add different data types

// overloading the + operator would fix this error
Add: (left: MetricLength, right: ImperialLength) -> MetricLength =
    ...
```

```csharp
// adding a convertor method
MetricLength: (l: ImperialLength) -> MetricLength =
    ...
// allows this code
loa := ml + il.MetricLength()
```

Operators of the underlying type can **NOT** be used. _**Data Types are always more specific and restrictive than the underlying type**_. New operator implementations have to be created using the dedicated function names mapped to each operator. It is a compile error if such a function is not found for the operator in use.

It may look strange that a custom data type 'derives' from a base type but is not polymorphic to that base type!? The reason is that it is not true inheritence but containment.

There are some operators of the underlying type that can safely be used (like compare). The problem mainly exists for operators that modify the value, not for operators that report on the value.

```csharp
Age: U8 _
a: Age = 42
// use conversion to get to underlying types
u := a.U8()      // u: U8
```

The result type (promotion) for arithmetic operators on custom data types will be dictated by the custom operator-function result type.

Based on the rules of a Custom Data Type, the value range of the result can be determined at compile time and an appropriate (smallest) return type can be chosen.

The way data types differ from using aliases is in the use of type-bound functions.

```csharp
Alias = U16
DataType: U16 _

baseFn(self: U16, p: U8)
    ...
aliasFn(self: Alias, p: U8)
    ...
typeFn(self: DataType, p: U8)
    ...

a: U16 = 0x4242
a.baseFn(42)        // U16 = Alias
a.aliasFn(42)       // Alias = U16
a.typeFn(42)        // error! U16 != DataType

d: DataType = 0x4242
d.baseFn(42)        // error! DataType more specific than U16
d.aliasFn(42)       // error! DataType is not Alias (or lower to base??)
d.typeFn(42)        // ok
```

Custom Data types cannot have any fields. A struct can be composed of fields using (only) data types.

```C#
Age: U8
    # value = 0
    # value = (2..101)   // Range syntax
Mode: Str       // this would be a Str-Enum...
    # value = "A"
    # value = "B"
    # value = "C"
Length: I16
    # value > 0
```

A custom data type can contain Named values. The type keeps its single value and its open, rule-narrowed range; some values get a name, as in an enum. However it does not represent a closed set (as it does with `enum`.) A `match` on such a type cannot check that all cases are handled, because the named values do not cover the range.

```csharp
Percent: U8
    # value <= 100
    None = 0
    Full = 100

p: Percent = Percent.Full
```

| .NET emits | .NET imports |
| -- | -- |
| A readonly (tagged) .NET `struct` with one hidden field that holds the base value. Named values as static constants on that `struct`. | The tagged struct is represented as a custom data type. |

---

### Literal Values

Make a literal value have a custom data type.

```csharp
MyType: U16 _

a := MyType(42)  // passes all rules
```

```csharp
SmallType: U8
    # value = (0..4)     // 0,1,2,3

a := SmallType(42)       // Error: does not pass rules
```

```csharp
MidType: U8 _

// does not fit into base type
a := MidType(275)        // Error: does not pass rules
```

Again, we're simply calling dedicated construct functions.

---

### Custom Data Constraints

The rules that can be defined after the type declaration narrow the value range based on its base-type - in a declarative manner.

By default the specified rules are ANDed together in that all the specified rules must pass before a value assignment will succeed.

The rules use the same mechanism as [Field Validation](structures.md#field-validation): a generated validation function is called before the value is assigned, and a failed rule is an `Error`.

> How to create ORed rules?

```csharp
CustomDataType: U8
    # value > 10 or value = 0
```

> Support ranges as constraint values.

```csharp
CustomDataType: U8
    # value = (1..43)    // 1 - 42
```

String-rules may need extra features to match different aspects of the value. The goal is NOT to create a Regular Expression engine, but just cover the basic stuff. For complex validation a custom validation function (override) has to be defined.

```csharp
CustomDataType: Str
    # value += "Abc"     // starts with
    # value =+ "Abc"     // ends with with
    # value +=+ "Abc"    // contains
    # value -= "Abc"     // does not start with
    # value =- "Abc"     // does not end with
    # value -=- "Abc"    // does not contain
    # value <> "Abc"     // not equal to
```

> TBD: do we want a custom error message text to go with the rule?

```csharp
CustomDataType: Str
    # value.Length =< 100, "Too long"
```

| .NET emits | .NET imports |
| -- | -- |
| A static validation method on the emitted type, as with [Field Validation](structures.md#field-validation), public when the type is public. It is called before a value is assigned. | (static) Validation signature detected for tagged struct. |

---

### Custom Data Type Conversion

Any conversion to or from a custom data type must be hand written. The compiler cannot know how/what to convert when/where.

```csharp
// custom types
Hour: U8 _
Minute: U16 _
Second: U16 _

// conversion functions
Minutes: (self: Hour) -> Minute = self * 60
Seconds: (self: Minute) -> Second = self * 60
Seconds: (self: Hour) -> Second = self * 3600

h: Hour = 2
m := h.Minutes()     // m = 120
s := m.Seconds()     // s = 7200
s := h.Seconds()     // s = 7200
```

---

## Built-in Wrapper Types

Several wrapper types are used to add meaning to other types.

| Type | Wrap/Mark | Meaning | Applies to |
| -- | -- | -- | -- |
| `Err<T>` | Wrap | T or Error [See Errors](./errors.md) | Any Type |
| `Opt<T>` | Wrap | T or Nothing [See Optional](./optional.md) | Any Type |
| `Ptr<T>` | Mark | Pointer to T | Any Type |
| `Mut` / `Mut<T>` | Mark | The fields of instances can be changed (see [Mutability](structures.md#mutability)) | structures, reference-structs |
| `Imm<T>` | Mark | T is guaranteed immutable: no mutable alias exists (see [Immutable Types](#immutable-types)) | |
| `Atom<T>` | Wrap | Atomic access | Any Type |
| `Volatile<T>` | Wrap | Volatile access (see [Volatile](assignment.md#volatile)) | |
| `Params<T>` | Wrap | Variable number of parameters (see [Functions](functions.md#variable-number-of-parameters)) | Any Type |
| `Async<T>` | Mark | Asynchronous function (return type) | Any Type |
| `Out<T>` | Mark | Out function parameter | Any Typpe |
| `Ref` | Mark | Reference type: a reference-struct (see [Reference-structs](structures.md#reference-structs)) | root types |
| `Ref<T>` | Mark | Reference-struct that embeds structure `T` | structures |
| `Id<T>` | Mark | Identity object: `=` compares the instance, not the fields (see [Equality](structures.md#equality)) | reference-structs |
| `Open<T>` | Mark | Can be derived from (see [Inheritance](structures.md#inheritance)) | reference-structs |
| `Abstract<T>` | Mark | Can be derived from, cannot be created | reference-structs |

A wrapper type cannot be nested in itself (for now): `Opt<Opt<T>>`, `Mut<Mut<T>>` and `Err<Err<T>>` are compile errors. Different wrapper types can be combined: `U8?^` is `Mut<Opt<U8>>`.

In a type definition, a marker in the base type position represents an attribute of the type being defined (see [Type Manipulation](#type-manipulation)). The relation to the base type follows the normal rules: a structure embeds its base type, a reference-struct derives from it.

Markers can be combined: `Open<Id<Mut<Ref>>>`. The order of markers does not matter.

Note that the compiler may generate different code depending on where these types are applied.

| Type | .NET emits | .NET imports |
| -- | -- | -- |
| `Err<T>` | Actual type | Actual Type |
| `Opt<T>` | `Nullable<T>` for a value type, a nullable reference (`T?`) for a reference type. | .NET nullable references and `Nullable<T>` values are `Opt<T>`. |
| `Ptr<T>` | T* | T* |
| `Mut` / `Mut<T>` | Erased: a `Mut` type has properties with a setter, a `Mut` structure parameter is a `ref` parameter (see [Mutable Types](#mutable-types)). | A .NET type with writable fields or setters is a `Mut` type; a `ref` parameter is a `Mut<T>`. |
| `Imm<T>` | Compiler tracking: nothing is emitted for references. | n/a |
| `Atom<T>` | `Interlocked` calls for supported scalars, otherwise a runtime `Atom<T>` with a `Lock` (see [Atomic Type](assignment.md#atomic-type)). | n/a: .NET has no atomic wrapper type. |
| `Volatile<T>` | A property over a `volatile` backing field; 64-bit types use `Volatile.Read` / `Volatile.Write`. | A .NET `volatile` field is a `Volatile<T>`. |
| `Params<T>` | A `params ReadOnlySpan<T>` parameter. | Any .NET `params` parameter is a `Params<T>`. |
| `Async<T>` | An `async` method that returns `Task<T>` (`Async` returns `Task`). | A `Task<T>` return stays `Task<T>`; inside an async function it is awaited implicitly. |
| `Out<T>` | An `out` parameter. | A .NET `out` parameter is an `Out<T>`. |
| `Ref` | A class (not a `record`). | A .NET class is a reference-struct. |
| `Ref<T>` | A class with the fields of `T` embedded. | n/a |
| `Id<T>` | No generated equality: `=` compares the reference. | n/a |
| `Open<T>` | A class that is not `sealed`. | A .NET class that is not `sealed` is open. |
| `Abstract<T>` | abstract class | abstract .NET classes. |

### Alternate Syntax

> TBD. For some templates the parameter is more important in understanding the code than the templated-type. This is especially true for wrapper templated-types.

```csharp
// this is fine, the template param is the item type.
list : List<I8> = (1, 2, 3, 4)

// Here the type changes (to Atom) because we want some 'service' (atomicity) for our value.
// But the U8 value is still the most important aspect of the code.
val : Atom<U8> = 42

// wrapper-type operators help restore the focus to the type of the value,
// but only Opt (?), Err (!) and Mut (^) have one. Atom<T> is written by name.
val : U8^

// but combining multiple wrapper types makes it cryptic
// (mutable optional U8 or error)
val : U8?^!

// what if we could reverse order for wrapper-types
// and cascade combine multiple of them?
// syntax TBD:
val : U8.<Atom, Opt, Ptr, Mut>
```

---

### Types Operators

Some built-in (decorator) types are use so often, it makes sense to provide a shorter version in the form of an operator.

| Type | Operator |
| -- | -- |
| `Err<T>` | ! |
| `Opt<T>` | ? |
| `Mut<T>` | ^ |

All other wrapper and marker types have to be written as such and have no operator shortcuts/aliases.

These operators are always used directly _after_ the type (post-fix)

```csharp
// optionaL parameter and optional or error return
fn: (p: U8?) -> U8!?
```

The precedence can be set according to the order (left to right) the operators appear in the code. Closest to the type is inner: `U8?^` => `Mut<Opt<U8>>`.

```csharp
o: U8?^     // Mut<Opt<U8>>
p: U8^!     // Err<Mut<U8>>
```

The optional and error types can be thought of as constrained variant types.

```csharp
Opt<T>: T or Nothing _
Err<T>: T or Error _
```

`Nothing` is an no-value indication for the compiler and is never available to the program.

```csharp
o: U8?      // optional U8
e: U8!      // U8 or error
x: U8?!     // optional U8 or Error
m: U8^?     // optional mutable U8
p: Ptr<U8>? // optional pointer to an U8
```

`Err<T>` is typically (only) used on function return values.

---

### Mutable Types

A type is made mutable with the `Mut` marker (see [Mutability](structures.md#mutability)). A mutable variable is declared with `=^` (see [Structure Assignment](assignment.md#structure-assignment)).

Marking single fields `Mut` in an immutable type is a compile error: the whole type is mutable or not.

```csharp
// mutable struct
MyStruct : Mut
    fld1: U8
    fld2: Str

// or inferred from fields
MyStruct
    fld1: U8^
    fld2: Str^
```

| .NET emits | .NET imports |
| -- | -- |
| Erases `Mut<T>` and emit `T`: a `Mut` type has properties with a setter, an immutable type get-only properties with `init`; a `Mut` structure parameter is a `ref` parameter, an immutable one an `in` parameter; nested positions (`List<Mut<T>>`, return types) get a `MutableAttribute` attribute. | A .NET type with writable fields or setters is a `Mut` type; its `readonly` fields and get-only properties stay read-only (see [Assignment](assignment.md)). |

### Immutable Types

Types are immutable by default, but an immutable reference-struct variable can be a read-only view on an instance that is changed through a mutable variable (see [Structure Assignment](assignment.md#structure-assignment)).

`Imm<T>` enforces immutability: an `Imm<T>` value never has a mutable alias. It can only be assigned from a new instance, a `<=` copy or another `Imm<T>`, which can mean an extra copy. The reference fields of an `Imm<T>` have to be `Imm` too (for now), because a `<=` copy does not copy the instances they point to.

> TBD: Solve this with the mapping functionality (a deep copy through `<=`)? Then each type can manage its own deep-copy.

> TBD: Who provides the immutable type for `Imm<T>`? Proposal:
>
> 1. A counterpart registered for `T`, for instance `ImmutableList<T>` for `List<T>`.
> 2. Otherwise a type generated by the compiler (see below): public in the assembly that defines `T`, `internal` for an imported `T`.
>
> TBD: how a counterpart is registered, and what happens with several candidates.

Any type can be made immutable wrapping it in a `Imm<T>` type.

```csharp
// mutable struct
MyStruct
    fld1: U8^
    fld2: Str^

// an immutable version of MyStruct
ImmStruct: Imm<MyStruct>
// ImmStruct (immutable)
//   fld1: U8
//   fld2: Str
```

```csharp
// immutable struct
MyStruct
    fld1: U8
    fld2: Str

// an mutable version of MyStruct
MutStruct: Mut<MyStruct>
// MutStruct (mutable)
//   fld1: U8
//   fld2: Str
```

The compiler will generate a new Type (struct) based on `MyStruct` making all fields immutable. All references to immutable types are tracked as immutable.

| .NET emits | .NET imports |
| -- | -- |
| An immutable type has get-only properties with `init`; an immutable structure is a `readonly struct`. `Imm<T>` becomes a generated type with get-only properties. | A .NET `readonly struct`, or a type with only `readonly` fields and get-only properties, is immutable. |

---

### Immutable References

Variables are of immutable types by default.

```csharp
a: Mut<U8>  // mutable
a = 42      // ok, a = 42

// immutable has to be initialized on declaration
b: U8 = 42     // init with 42
b = 101        // error! type is immutable
```

Immutable reference to mutable object.

```csharp
a := 42  // immutable U8

// explicit conversion to mutable
b: Mut<U8> = a
b = 101             // ok, type is mutable
```

Immutability in these cases it tracked by the references.

Mutations on an immutable type (or reference) results in a new instance using the 'with' operator.

```csharp
s: Struct
    ...         //   init struct

// s2 is copy of s with changed field
s2 := s <| { fld1 = 42 }     // 'with' operator (structural union)
s2 := s.With({ fld1 = 42 })  // explicit function call?
```

See [Structural Operators](../lexical/operators.md#structural-operators).

Validation rules are checked before an instance is created (see [Field Validation](structures.md#field-validation)).

In all these cases the period of time that the new instance is mutable (when a new instance is created and the old and the new values are copied in) is managed by the compiler and shielded from the developer/program.

| .NET emits | .NET imports |
| -- | -- |
| none for an immutable variable: a compile-time check (C# has no `readonly` locals). `<\|` creates a new instance with object initializers: the fields of the left side are copied, the given fields set (like C# `with`). | `<\|` on a .NET type creates the new instance through its constructor and `init` members, as with a [field list](structures.md#field-lists). |

---

### Type Manipulation

Related variations can be created easily from existing types.

```C#
// type is immutable by default
MyStruct
    fld1: U8
    fld2: U16

// make type optional
MyOptionalStruct: Opt<MyStruct>
// fld1: U8?
// fld2: U16?

// make type writable
MyMutableStruct: Mut<MyStruct>
// fld1: U8^
// fld2: U16^
```

Using explicit `Mut<T>` and `Opt<T>` on the base type applies to all fields. The short operator form for type-wrappers is not supported.

> TBD: Maybe use different types that indicate a full type transformation?
`Immutable<T>` and `Optional<T>` (as well as `Required<T>`)? Or use a `#` to indicate the compiler trick? `MyOptType: #Opt<MyType>`

A wrapper type means something different depending on where it is used. In a type definition (`:`) it is a marker on the base type: the relation to the base type follows the normal rules (a structure embeds its base, a reference-struct derives from it, see [Mutability](structures.md#mutability)). In a declaration it modifies how the value is used.

| Wrapper | In a type definition | In a declaration |
| -- | -- | -- |
| `Opt<T>` / `T?` | `MyOpt: Opt<MyStruct>`: every field is optional | `x: MyStruct?`: the struct may be missing |
| `Mut<T>` / `T^` | `MyMut: Mut<MyStruct>`: a mutable type based on `MyStruct` | `p: Mut<MyStruct>`: mutable access to the instance (`MyStruct` must be a mutable type) |
| `Ref<T>` | `MyRef: Ref<MyStruct>`: a reference-struct that embeds `MyStruct` | Use `Mut<T>` for reference parameters. |

A mutable variable is declared with `=^` (see [Structure Assignment](assignment.md#structure-assignment)).

A type alias (`=`) is replaced by its original type wherever it is used.

> TBD: How can this mechanism be extended by 3rd party code?

Perhaps allow manipulation like in TypeScript 'for each key'...?

The inverse of `Opt<T>` is `Required<T>`

```csharp
MyStruct
    fld1: U8?
    fld2: U16?

// ??
NonOptStruct: Required<MyStruct>
```

There is special syntax for manipulating instances of (for instance) optional types and their fields.

```csharp
MyStruct
    fld1: U8
    fld2: Str

MyStructOpt : Opt<MyStruct>

s := MyStruct
    fld1 = 42
    fld2 = "101"

o := MyStructOpt
    fld2 = "42"     // partial init

x := s <| o
// x => MyStruct
// x.fld1 = 42
// x.fld2 = "42"

p := MyStructOpt
    fld1 = 101  // partial init

y := o <| p
// y => MyStructOpt
// y.fld1 = 101
// y.fld2 = "42"
```

---

### Structural Type Construction

A new type can be built from the fields of existing types using the structural operators (see the [Symbol Charter](../lexical/symbols.md#structural-family--prefix)). These are the same operators that work on instances: at type level they operate on the fields of the types.

```csharp
MyStruct: BaseStruct <op> { <field list> }
MyStruct: Struct1 <op> Struct2
```

A field list like `{ fld1: Str, fld2: I32 }` is an anonymous struct type, so both forms are the same operation.

| Operator | Resulting fields | On instances |
| -- | -- | -- |
| `<+` | all fields of both sides | add field(s) |
| `<-` | the left fields, minus the right fields | remove field(s) |
| `<\|` | union of both sides; on a name clash the right side wins | _with_ |
| `<&` | only the fields common to both sides | common fields |
| `<^` | the fields in exactly one side | fields in exactly one side |

```csharp
// add fields
MyStruct: BaseStruct <+ { fld1: Str, fld2: I32 }
MyStruct: Struct1 <+ Struct2

// remove fields
MyStruct: BaseStruct <- { fld1: Str, fld2: I32 }

// union, Struct2 wins on a name clash
MyStruct: Struct1 <| Struct2

// common fields
MyStruct: Struct1 <& Struct2

// fields in exactly one of both
MyStruct: Struct1 <^ Struct2
```

The field list can also be written as an indented block:

```csharp
MyStruct: BaseStruct <-
    fld1: Str
    fld2: I32
```

The result is a new, flat type: the fields are copied. It has no relation to the types it was built from. It cannot be used where one of those types is expected, and the self-bound functions of those types do not apply to it. Map by name to get back to one of the source types:

```csharp
combined: MyStruct = ...
s1: Struct1 <= combined
```

A type can never be empty. A compiler error is generated when the result has no fields (for instance `<&` on two types without common fields).

The operators have no precedence. Use brackets to combine them:

```csharp
MyStruct: (Struct1 <& Struct2) <+ (Struct3 <^ Struct4)
```

The result is a value type. Wrap the expression in `Ref<...>` to make it a reference type (see the wrapper rule in [Type Manipulation](#type-manipulation)):

```csharp
MyValue: Struct1 <& Struct2         // value type
MyRef: Ref<Struct1 <& Struct2>      // reference type
```

The operators work on the fields of any type, structures and reference-structs alike. Basing a structure on another structure is the same operation: `MyDerived: MyStruct` with a block of fields is `MyDerived: MyStruct <+ { ... }` (see [Embedding](structures.md#embedding)). To make a structure with the fields of a reference-struct, use an operator: `MyStruct: MyRefStruct <+ { ... }`. The shorthand `MyDerived: MyRefStruct` derives a reference-struct (see [Reference-structs](structures.md#reference-structs)).

Using `Ref<T>` on a type that already is a reference type is a compile error.

The transformations `Opt<T>` and `Mut<T>` keep the same kind of `T` (a reference type stays a reference type).

> TBD: Does `<-` need the field types (checked against the left side), or are field names enough?

A name clash in the `<+` operator is a compile error, it can only add unique items/fields. Use `<|` as the explicit "right side wins" alternative.

| .NET emits | .NET imports |
| -- | -- |
| A new type with the copied fields, without a base type relation to the source types. A value type becomes a .NET `struct`, a `Ref<...>` type a class. | n/a |

---

## Compile-time Types

Types that exist only in the compiler. They are never emitted and can only be used for `#` (compile-time) parameters and compile-time code. Their names start with `Meta`.

| Type | Value | Substituted as |
| -- | -- | -- |
| `MetaProperty<T, V>` | A field of `T` with value type `V`: `#Order.amount` | The field access: `item.amount` |
| `MetaFn<...>` | A function | A direct call to a runtime function; a compile-time only (`#`) function is copied in as a local function (see [Code Template Parameters](templates.md#code-template-parameters-inlining)). The signature notation follows `Fn<>` (see [Functions](functions.md)). |

- Types are passed in `< >`: there is no compile-time type value.
- A `Meta` type in a runtime position (a runtime parameter, a field, a variable) is a compile error.
- In runtime code a field reference is only used through a library function, which the compiler emits as .NET reflection: `propertyOf(#Order.amount)` becomes `typeof(Order).GetProperty("Amount")`.

| .NET emits | .NET imports |
| -- | -- |
| Nothing: the values are substituted at compile time. | n/a |

---

## Member References

`#X.member` refers to a member (field or function) of a type. The `#` covers the whole path, like `$X.member` (the name). With arguments, `#X.fn(...)` is a compile-time call, not a reference. On a member reference, `.#` gives an intrinsic attribute of the member (`#Order.amount.#type`). The position decides what is used:

| Position | Example | Means |
| -- | -- | -- |
| Type (after `:` in a declaration, in `< >`) | `total: #Order.amount = 0`, `circleArea: #Shape<Circle>.area = ...` | The member's type: the field type, or the function signature (as a function interface: declares a function) |
| Compile-time value (`#` argument) | `sumField(#Order.amount, orders)` | The member reference: `MetaProperty` / `MetaFn` |
| Library function | `propertyOf(#Order.amount)` | The member reference, for runtime reflection |

The name is explicit: `#Order.amount.#name` (a `Str`); the reference is never implicitly converted. `#Order.amount.#type` is the explicit form of the type.

It works on members of any type: structures, reference-structs, interfaces and imported .NET types. An overloaded function member is ambiguous: a compile error.

`#?X.member` is the optional member reference: it has no value when a member on the path does not exist (`#?s.field?` is the `Bool` test). It works on a type or an instance, for fields and functions. On a `Dyn` it is a compile error: members of a dynamic object only exist at run time (test with `d.prop1?`, see [Dynamic Type](#dynamic-type)). TBD: selecting an overload (`#?Type.Func<Type1, Type2>`?).

| .NET emits | .NET imports |
| -- | -- |
| Nothing: resolved at compile time. | .NET fields, properties and methods are members: `#IComparer<U8>.Compare`. |

---

## Type Comparison / Checking

There are several ways to compare types.

```csharp
t1: Struct1
t2: Struct2

// exact match
if t1.#type = Struct2
if t1.#type = t2.#type

// match expression
match t1
    s1: Struct1 -> ...
    s2: Struct2 -> ...

// implements / castable
if t1 is Struct2
if t1 is t2.#type
```

| .NET emits | .NET imports |
| -- | -- |
| An exact match becomes `t1.GetType() == typeof(Struct2)`, `is` a C# `is` type test (or `IsAssignableFrom` for two runtime types), a `match` on types a C# `switch` with type patterns. A compile-time result emits a constant. | .NET types are compared the same way; `is` also matches base classes and implemented interfaces. |

---

## Type Alias

Provides a new name for an existing type. Similar to declaring a new type but without any additions.

```C#
// a real new type (struct)
MyType: OtherType<Complex<U8>, Str> _   // _ to indicate no fields

// another name for the same type (alias)
MyType = OtherType<Complex<U8>, Str>
```

During compilation all references to type aliases are replaced with their original types. Compiler-issues _are_ reported using the original type alias name.

Aliases are declared at module level only, not inside code blocks or function bodies (there `x = y` is an assignment).

| .NET emits | .NET imports |
| -- | -- |
| none: every use is replaced by the original type. | n/a: .NET has no type aliases (a C# `using` alias is source-only). |

---

## Anonymous Types

Only Structure Types can be implemented as a nameless type.

See also [Anonymous Structures](structures.md#Anonymous-Structures).

> `.NET` C# has three different types of anonymous structures: anonymous types (class), value tuples and tuples (class).
https://docs.microsoft.com/en-us/dotnet/standard/base-types/choosing-between-anonymous-and-tuple#key-differences

| .NET emits | .NET imports |
| -- | -- |
| A `ValueTuple` (see [Anonymous Structures](structures.md#anonymous-structures)). | A `ValueTuple` is an anonymous structure. |

---

## Type Constructors

Should this go in 'functions'?

> Any function can be a factory (function). Type constructors are checked specifically by the compiler to make sure they return new instances of a type.

A type constructor is a function with the same name as the type it creates and returns.

> Does the constructor function name has to be the exact same as the original Type definition or do we allow the identifier naming rules to apply? Make the constructor function name the exact same as the return type used in the constructor function.

```csharp
MyType: () -> MyType  // valid constructor function
Mytype: () -> MyType  // not a constructor function
// (function name not exact match with return type)
```

The number and types of parameters a constructor function takes have no restrictions.

```csharp
MyType
    ...

MyType: (p: U8) -> MyType =
    ...

t := MyType(42)
// t is an instance of MyType initialized with 42
```

| .NET emits | .NET imports |
| -- | -- |
| A static factory method `Create` on the type (see [Type Constructor and Conversion Functions](functions.md#type-constructor-and-conversion-functions)). | A .NET constructor is a type constructor function. |

### Templated Type Constructors

```csharp
MyType<T>
    ...

MyType: <T>(p: T) -> MyType<T> =
    ...

t := MyType(42)
// t is an instance of MyType initialized with 42 (T=U8)
```

A name-clash can occur when you introduce a new Type with a name that (falsely) matches an existing function as its constructor function. Unfortunately that would mean you would have to alias the existing function to a different name at the locations where it is used and that also reference the new Type. See [Use](../modules/use.md) for more on aliasing.

When construction of the type is not trivial and Errors may occur the type constructor function has to have a return type of `Err<T>`.

```csharp
MyType
    ...
MyType: (p: U8) -> MyType!

t := try MyType(42)
```

Passing parameters to the base type: there is no separate base constructor call. The parameters of the base constructor (for instance of an imported .NET class) are part of the field list of the derived type, matched by name like its fields. A base constructor parameter with the same name as a field of the derived type is a compile error.

```csharp
MyType: ImportedBase        // C#: ImportedBase(int baseParam)
    MyField: U8

// one field list: base constructor parameters and fields
myType: MyType = { baseParam = 42, MyField = 101 }

// with (<|): creates the instance, then a copy with MyField set
myType := MyType(baseParam = 42) <| { MyField = 101 }

// in a type constructor of the derived type
MyType: (p: Int32) -> MyType =
    return { baseParam = p, MyField = 101 }
```

| .NET emits | .NET imports |
| -- | -- |
| The derived type gets a constructor that passes the base constructor parameters on: `new MyType(42) { MyField = 101 }` (see [Type Constructor and Conversion Functions](functions.md#type-constructor-and-conversion-functions)). | The parameters of a .NET base constructor are slots in the field list of a derived Z# type. |

---

### Type Constructor Overloading

A Type Constructor function can be overloaded, like any [function](functions.md#function-overloads).

At Compile-Time the correct overload will be determined and a compilation error will be generated when no suitable overload was found.

```csharp
MyType
    ...

MyType: (p1: U8) -> MyType =
    ...
MyType: (p1: U8, p2: Str) -> MyType =
    ...
MyType: (p1: U8, p2: Str, p3: U16) -> MyType =
    ...

// uses overload with 3 parameters
t := MyType(42, "42", 0x4242)
```

---

## Constrained Variant

Also known as Unions.

```C#
OneOrTheOther: Struct1 or Struct2
OneOfThese: Struct1 or Struct2 or Struct3 or Struct4

// construct with Struct3
s: OneOfThese = Struct3
    bla = 42

v := match s
    s1: Struct1 -> s1.fld1
    s2: Struct2 -> s2.val2
    s3: Struct3 -> s3.bla
    s4: Struct4 -> s4.myfld
```

A constrained variant instance cannot change type during its lifetime.

```csharp
OneOfThese: Struct1 or Struct2 or Struct3 or Struct4

s: OneOfThese

// a property that matches T
if s.#type = Struct1
    ...

// can also use a match expression
```

| .NET emits | .NET imports |
| -- | -- |
| Emits a .net union. | Union types are represented as constrained variants. |

### Discriminated Unions

> TBD

Discriminated Unions are similar except they name the type of the union/variant.

```csharp

OneOrTheOther :|    // <= special syntax is required
    s1: Struct1
    s2: Struct2

s : OneOrTheOther =
    s1 = Struct1
        ...

v := match s
    .s1 -> s1.fld1
    .s2 -> s2.val1
```

---

## The Any Type

Represents the .NET `System.Object` type for reference cases.
(External) Type definitions still use `System.Object` as base type.

```C#
funcAny: () -> Any =
    ...

a := funcAny()   // a = Any
v := match a
    n: U8 => n  // unboxing!
    _ => Error("Unsupported")

// v = U8
```

---

## Empty Types

> TBD

**In no case can a type ever be empty.**

What about marker interfaces?

---

## Dynamic Type

> TBD

- handle a fixed structure that can be dynamically extended
- call-site based testing if members exist
- side effects on .net imported dynamic objects
- mainly implemented with ExpandoObject
- how to handle C# `dynamic`?

```csharp
d: Dyn              // dynamic type
d.prop1 = 42        // creates a new field (fixed type)

MyFunction: (self: Dyn, p1: U8) -> Bool =
    // does field exist
    if self.prop1?
        return self.prop1 = 42

    // does function exist
    if self.getMagicValue?
        return self.getMagicValue() = 42
    return false

if d.MyFunc(42)
    ...
```

> What functions are available to which `Dyn` instances?

> Note: the compile-time member test `#?d.prop1` (see [Member References](#member-references)) is a compile error on a `Dyn`; the runtime test is `d.prop1?`.

Calling non-existent functions should raise an (runtime) Error.
Accessing non-existing fields returns 0? -or- always requires a check in the same scope (like optional)?

> Can fields be removed?

```csharp
d: Dyn
d.prop1 = 42    // now you see it
d.prop1 = _     // now you don't
```

> Can functions be assigned to instances? When is this actually needed (.net export/public API?).

```csharp
MyFunction: (self: Dyn, p1: U8) -> Bool =
    ...

d: Dyn
// depend on dot-syntax here!
d.MyFunc = MyFunction

if d.MyFunc(42)
    ...

d.MyFunc = _    // function is removed
```

> Parsing free data structures (json) into a dynamic type.

```csharp
data := @Json """{ 'data':'hello world' }"""
d: Dyn <= data
if d.data?
    // use d.data
```

---

> TBD

Use meta programming to create types.

```csharp
// special type assignment
MyType =: #Type("MyType", ...)
```

Meta programming needs more work.

---

> Are there other types that need close integration with the compiler?
