# Types

There are built-in types that define the basic data storage widths and semantics.

Several flavors of custom types can be defined:

- [Enumeration](./emums.md). A grouped set of named values.
- (Custom) Data Types. Types that restrict the built-in data types further.
- [Structures](./structures.md). A group of data fields always together.
- Related Types. Types that are based on existing types but differ in a small way. For instance a read-only version of a structure or the common fields from multiple other types.

There is a basic syntax that all types declarations follow:

```csharp
TypeName: BaseType
    #meta = value   // data type constraints (#)
    Enum = value    // enum named values
    Field: Type     // struct fields
```

`TypeName`: The name of the type.

`BaseType`: (optional) the name of the type this new type is based on (derives from).

Then each type has its own way of specifying its implementation:

`#meta` refers to a compile-time meta property that can be used in a DataType rule to restrict the value range of the defined type. See 'Custom Data Types' further down.

`Enum` is used to define a named value type. It is optional to specify an explicit value. See also [Enums](enums.md).

`Field` sets the defined type up as a data structure containing one or more fields. See also [Structures](structures.md).

> **_All type names start with a Capital letter_**

> TBD: instead of making a distinction between structs and enums and custom types, have one type that can be a combination of any of these aspects - except custom data types are always a singular value, but can be combined with enum-values -or- can `#rules` also be applied to structs and enums?

```csharp
MyType
    Option1, Option2: U8
    fld1: U8
    fld2: Str
    #fld1 > 42  // -or-
    #fld1.value > 42
```

How to declare different Enum types?

```csharp
MyType
    Option1: U8, Option2: U8    // No, same syntax as field!
    Option10, Option11: Str     // diff syntax as field
    fld1: U8
    fld2: Str
    #fld1 > 42
```

How to apply an enum as data type for a field in the same type?

```csharp
MyType
    Option1, Option2
    fld1: ??

// use an alias?
MyType
    MyEnum = Option1, Option2
    fld1: MyEnum

// define enum inline?
MyType
    fld1: Option1, Option2
    fld2: ?? // will not work if references multiple times
```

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

> TBD: Or should we use 'S' for signed integers?

followed by the width in the number of bits.

- 8
- 16
- 32
- 64
- 128

```C#
U8 U16 U32 U64 U128
I8 I16 I32 I64 I128
```

These map to respective .NET types:

- Unsigned: `byte`, `ushort`, `uint`, `ulong` and `UInt128`.
- Signed: `sbyte`, `short`, `int`, `long` and `Int128`.

> TBD: Do we want an autoscaling `Int`eger type? (.NET `System.Numerics.BigInteger`)

> TODO: Research where signed and unsigned integers should be used.

Are sizes unsigned? Why is an index signed? Are there problems for signed integers?

What is we introduced unsigned integers that are guarenteed to convert to their signed counterpart?
For instance a U31 that can be (implicitly) converted to a I32.
Pro: be explicit about what parameters (variables) accept negative values and which don't.

### Floating Point

The floating point data types are:

```C#
F16, F32, F64, F96
```

These map to respective .NET types: `Half`, `Single`, `Double` and `Decimal`.

> TBD: Rational and Fixed-point Numbers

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

---

I am thinking of making each encoding available in a dedicated type which can be converted to one another.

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

> It is strange that a custom data type 'derives' from a base type but is not polymorphic to that base type!? If we make this polymorphic as one would expect, all operators/functions of the underlying base type can be used. If a custom data type needs to be more restrictive it can overload the operator based on its own type.

> I think in the majority (if not all) of cases these functions can be generated by the compiler when rules are defined. But overriding with custom functions must always be possible.

> There may be some operators of the underlying type that can safely be used (compare?). The problem mainly exists for operators that modify the value, not for operators that report on the value. There are also other functions that take the underlying type as a (self) parameter that can be reused (will compile). Here we cross into cross cutting concerns: Printable, Orderable etc...

```csharp
Age: U8 _
a: Age = 42
// use conversion to get to underlying types
u := a.U8()      // u: U8
```

> What result type promotion will there be for arithmetic operators on custom data types? Will simply the return type of the operator-function determine the result type?

Based on the rules of a Custom Data Type, the value range of the result can be determined at compile time and an appropriate (smallest) return type can be chosen.

Note that numerical literals could also be thought of restricted custom data types (in a way). A constant value of 2 only has a small impact on the number of extra bytes needed for the result after an arithmetic operation.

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

> overload/override value setter (assignment operator?) to do custom validation? Can this code be generated at compile-time by the compiler?

> Physical units problem. Can we use Custom Data Types to define a physical units library? Example: `acceleration = speed * time-squared` (composition?). Also `1000m = 1km` (prefixes on dimensions)
Units (m) with value(quantity)-scope (minutes), scaled units (km). Perhaps we call these Semantic Types and will have a value, a scale and a unit...?

```csharp
// these mappings could also be enums?
ScaleKilo:
    #1000 => kilo
    #100 => hecto
    #10 => deca
    #0 => _
    #0.1 => deci
    #0.001 => milli
    #0.000001 => micro
UnitMeter:
    #m => meter
MeterValue: SemanticType<ScaleKilo, UnitMeter>

scale: (val: MeterValue, scale: ScaleKilo) -> MeterValue =
    ...

// ??
```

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

| Type | Meaning |
| -- | -- |
| `Err<T>` | T or Error |
| `Opt<T>` | T or Nothing |
| `Ptr<T>` | Pointer to T |
| `Mut<T>` | T is Mutable |
| `Imm<T>` | T is guaranteed immutable: no mutable alias exists (see [Immutable Types](#immutable-types)) |
| `Atom<T>` | Atomic access |
| `Volatile<T>` | Volatile access (see [Volatile](assignment.md#volatile)) |
| `Params<T>` | Variable number of parameters (see [Functions](functions.md#variable-number-of-parameters)) |
| `Async<T>` | Asynchronous function (return type) |
| `Mem<T>` | Heap allocated (TBD) |
| `In<T>` | In parameter (TBD) |
| `Out<T>` | Out parameter |
| `Ref<T>` | Reference (in/out) parameter (TBD) |

Note that the compiler may generate different code depending on where these types are applied.

A wrapper type cannot be nested in itself (for now): `Opt<Opt<T>>`, `Mut<Mut<T>>` and `Err<Err<T>>` are compile errors. Different wrapper types can be combined: `U8?^` is `Mut<Opt<U8>>`.

`Opt` is discussed in more detail [here](optional.md).

`Err` is discussed in more detail [here](errors.md).

`Ptr` is discussed in more detail [here](pointers.md).

`Ref` is discussed in more detail [here](reference.md).

### Type Markers

In a type definition, a wrapper in the base type position is a marker on the type being defined (see [Type Manipulation](#type-manipulation)). The relation to the base type follows the normal rules: a structure embeds its base type, a reference-struct derives from it.

| Marker | Meaning | Applies to |
| -- | -- | -- |
| `Ref` | Reference type: a reference-struct (see [Reference-structs](structures.md#reference-structs)) | root types |
| `Ref<T>` | Reference-struct that embeds structure `T` | structures |
| `Mut` / `Mut<T>` | The fields of instances can be changed (see [Mutability](structures.md#mutability)) | structures, reference-structs |
| `Id<T>` | Identity object: `=` compares the instance, not the fields (see [Equality](structures.md#equality)) | reference-structs |
| `Open<T>` | Can be derived from (see [Inheritance](structures.md#inheritance)) | reference-structs |
| `Abstract<T>` | TBD: can be derived from, cannot be created | reference-structs |

Markers can be combined: `Open<Id<Mut<Ref>>>`. The order of markers does not matter.

> These markers and the way they stack may change.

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
// syntax to be determined:
val : U8.<Atom, Opt, Ptr, Mut>
```

### Compile-time Types

Types that exist only in the compiler. They are never emitted and can only be used for `#` (compile-time) parameters and compile-time code. Their names start with `Meta`.

| Type | Value | Substituted as |
| -- | -- | -- |
| `MetaProperty<T, V>` | A field of `T` with value type `V`: `Order#amount` | The field access: `item.amount` |
| `MetaFn<...>` | A function | A direct call to a runtime function; a compile-time only (`#`) function is copied in as a local function (see [Code Template Parameters](templates.md#code-template-parameters-inlining)). The signature notation follows `Fn<>` (see [Functions](functions.md)). |

- Types are passed in `< >`: there is no compile-time type value.
- A `Meta` type in a runtime position (a runtime parameter, a field, a variable) is a compile error.
- In runtime code a field reference is only used through a library function, which the compiler emits as .NET reflection: `propertyOf(Order#amount)` becomes `typeof(Order).GetProperty("Amount")`.

| .NET emits | .NET imports |
| -- | -- |
| Nothing: the values are substituted at compile time. | n/a |

---

### Member References

`X#member` refers to a member (field or function) of a type. The position decides what is used:

| Position | Example | Means |
| -- | -- | -- |
| Type (after `:` in a declaration, in `< >`) | `total: Order#amount = 0`, `circleArea: Shape<Circle>#area = ...` | The member's type: the field type, or the function signature (as a function interface: declares a function) |
| Compile-time value (`#` argument) | `sumField(Order#amount, orders)` | The member reference: `MetaProperty` / `MetaFn` |
| Library function | `propertyOf(Order#amount)` | The member reference, for runtime reflection |

The name is explicit: `Order#amount#name` (a `Str`); the reference is never implicitly converted. `Order#amount#type` is the explicit form of the type.

It works on members of any type: structures, reference-structs, interfaces and imported .NET types. An overloaded function member is ambiguous: a compile error.

| .NET emits | .NET imports |
| -- | -- |
| Nothing: resolved at compile time. | .NET fields, properties and methods are members: `IComparer<U8>#Compare`. |

---

### Types Operators

Some built-in (decorator) types are use so often, it makes sense to provide a shorter version in the form of an operator.

| Type | Operator |
| -- | -- |
| `Err<T>` | ! |
| `Opt<T>` | ? |
| `Mut<T>` | ^ |

Only types whose operator symbol's family _is_ that concept get an operator (see [Symbol Charter](../lexical/symbols.md)). Other wrapper types are written by name (`Ref<T>`, `Atom<T>`, `Ptr<T>`, ...).

These operators are always used directly _after_ the type (post-fix)

```csharp
// optionaL parameter and optional or error return
fn: (p: U8?) -> U8!?
```

The precedence can be set according to the order (left to right) the operators appear in the code. Closest to the type is inner: `U8?^` => `Mut<Opt<U8>>`.

```csharp
o: U8?^     // Mut<Opt<U8>>
p: U8!^     // Mut<Err<U8>>
```

The optional and error types can be thought of as constrained variant types.

```csharp
Opt<T>: T or Nothing _
Err<T>: T or Error _
```

`Nothing` is an no-value indication for the compiler and is never available to the program.

> Can we supply a hash code on Immutable types automatically?

```csharp
o: U8?      // optional U8
e: U8!      // U8 or error
x: U8!?     // optional U8 or Error
m: U8^?     // optional mutable U8
p: Ptr<U8>? // optional pointer to an U8
```

`Err<T>` is typically (only) used on function return values.

> TBD: A type operator for defer: `Def<T>`.

```csharp
// plain
ptr := Allocate(42)
defer Free(ptr)

// Caller determines use of Def<T>.
// Def<T> ctor takes value and function to call on cleanup.
defScope := Def<u8*>(Allocate(42), Free)
_ := Def<u8*>(Allocate(42), Free)   // when retval not actively needed
// ...  out of scope calls IDisposable.Dispose on the Def<T> type

raw := defScope.Detach() // unhook from defer auto run (Dispose)
// when defScope goes out of scope, nothing happens.
```

Not all 'deferrable' values will be released inside the scope they were acquired. In that case, don't catch the return value as a `Def<T>` type.

---

### Mutable Types

A type is made mutable with the `Mut` marker (see [Mutability](structures.md#mutability)). A mutable variable is declared with `=^` (see [Structure Assignment](assignment.md#structure-assignment)).

Marking single fields `Mut` in an immutable type is a compile error: the whole type is mutable or not.

```csharp
// mutable struct
MyStruct: Mut
    fld1: U8
    fld2: Str
```

| .NET emits | .NET imports |
| -- | -- |
| Erases `Mut<T>` and emit `T`: a `Mut` type has properties with a setter, an immutable type get-only properties with `init`; a `Mut` structure parameter is a `ref` parameter, an immutable one an `in` parameter; nested positions (`List<Mut<T>>`, return types) get a `MutableAttribute` attribute. | A .NET type with writable fields or setters is a `Mut` type; its `readonly` fields and get-only properties stay read-only (see [Assignment](assignment.md)). |

### Immutable Types

Types are immutable by default, but an immutable reference-struct variable can be a read-only view on an instance that is changed through a mutable variable (see [Structure Assignment](assignment.md#structure-assignment)). `Imm<T>` enforces immutability: an `Imm<T>` value never has a mutable alias. It can only be assigned from a new instance, a `<=` copy or another `Imm<T>`, which can mean an extra copy. The reference fields of an `Imm<T>` have to be `Imm` too (for now), because a `<=` copy does not copy the instances they point to.

> TBD: Solve this with the mapping functionality (a deep copy through `<=`)?

> TBD: Who provides the immutable type for `Imm<T>`? Proposal:
>
> 1. A counterpart registered for `T`, for instance `ImmutableList<T>` for `List<T>`.
> 2. Otherwise a type generated by the compiler (see below): public in the assembly that defines `T`, `internal` for an imported `T`.
>
> Open: how a counterpart is registered, and what happens with several candidates.

Any type can be made immutable wrapping it in a `Imm<T>` type.

```csharp
// mutable struct
MyStruct: Mut
    fld1: U8
    fld2: Str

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

> TBD: 'with' in some other languages. Mutations on an immutable type results in a new instance.

```csharp
s: Struct
    ...         //   init struct

// s2 is copy of s with changed field
s2 := s <| { fld1 = 42 }     // 'with' operator (structural union)
s2 := s.With({ fld1 = 42 })  // explicit function call
```

See [Structural Operators](../lexical/operators.md#structural-operators).

Validation rules are checked before an instance is created (see [Field Validation](structures.md#field-validation)).

In all these cases the period of time that the new instance is mutable (when a new instance is created and the old and the new values are copied in) is managed by the compiler and shielded from the developer/program.

A Custom Constructor Function for these immutable types has to take a partial type parameter. By default this constructor is generated by the compiler.

What about using tuples? What if we don't want an explicit optional type variance to exist?

```csharp
MyStruct
    fld1: U8
    fld2: Str

// normal constructor function
MyStruct: (p1: U8, p2: Str) -> MyStruct =
    ...

// all fields optional
MyStructOpt : Opt<MyStruct>

MyStruct: (MyStruct self, MyStructOpt change) -> MyStruct =
    ...
```

If no custom constructor is defined for these immutable object manipulations, the compiler will generate one that performs the merging of `self` and the `change`s into a new instance.

> TBD: is an explicit constructor function actually needed?

---

## Type Comparison / Checking

There are several ways to compare types.

```csharp
t1: Struct1
t2: Struct2

// exact match
if t1#type = Struct2
if t1.#type = t2.#type

// match expression
match t1
    s1: Struct1 -> ...
    s2: Struct2 -> ...

// implements / castable
if t1.#type is Struct2
if t1.#type is t2.#type
```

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

---

## Anonymous Types

Only Structure Types can be implemented as a nameless type.

See also [Anonymous Structures](structures.md#Anonymous-Structures).

> `.NET` C# has three different types of anonymous structures: anonymous types (class), value tuples and tuples (class).
https://docs.microsoft.com/en-us/dotnet/standard/base-types/choosing-between-anonymous-and-tuple#key-differences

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

Using templates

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

Also known as Discriminated Unions (sort of).

```C#
OneOrTheOther: Struct1 or Struct2
OneOfThese: Struct1 or Struct2 or Struct3 or Struct4

s: OneOfThese = 
    // construct with Struct3
    Struct3
        bla = 42

v := match s
    s1: Struct1 -> s1.fld1
    s2: Struct2 -> s2.val2
    s3: Struct3 -> s3.bla
    s4: Struct4 -> s4.myfld
```

> The different types may have different construction requirements.

> The type-id is stored with the instance. Access with `#varId` or something?

> A Ptr should still point to the payload of the variant so perhaps store the var-type in front of the main payload.

A constrained variant instance cannot change type during its lifetime.

> TBD: have other means of determining the type of the contents?

```csharp
OneOfThese: Struct1 or Struct2 or Struct3 or Struct4

s: OneOfThese

// a property that matches T
if s.type = Struct1
if s.#type = Struct1
    ...

// can also use a match expression
```

This would be basically how the type would be stored...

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

## Type Manipulation

Related variations can be created easily from existing types.

```C#
// type is immutable by default
MyStruct
    fld1: U8
    fld2: U16

// make type optional
MyOptionalStruct: Opt<MyStruct>
MyOptionalStruct: MyStruct?     // language supported
// fld1: U8?
// fld2: U16?

// make type writable
MyMutableStruct: Mut<MyStruct>
MyMutableStruct: MyStruct^
// fld1: U8^
// fld2: U16^
```

Using `Mut<T>` and `Opt<T>` on the base type applies to all fields.

A wrapper type means something different depending on where it is used. In a type definition (`:`) it is a marker on the base type: the relation to the base type follows the normal rules (a structure embeds its base, a reference-struct derives from it, see [Mutability](structures.md#mutability)). In a declaration it modifies how the value is used.

| Wrapper | In a type definition | In a declaration |
| -- | -- | -- |
| `Opt<T>` / `T?` | `MyOpt: MyStruct?`: every field is optional | `x: MyStruct?`: the struct may be missing |
| `Mut<T>` / `T^` | `MyMut: Mut<MyStruct>`: a mutable type based on `MyStruct` | `p: Mut<MyStruct>`: mutable access to the instance (`MyStruct` must be a mutable type) |
| `Ref<T>` | `MyRef: Ref<MyStruct>`: a reference-struct that embeds `MyStruct` | `p: Ref<MyStruct>`: the value is passed or held by reference |

A mutable variable is declared with `=^` (see [Structure Assignment](assignment.md#structure-assignment)).

A type alias (`=`) is replaced by its original type wherever it is used, so it keeps the declaration meaning: with `MyRef = Ref<MyStruct>`, `p: MyRef` is a reference to a `MyStruct`.

=> Maybe use different types that indicate a full type transformation?
`Immutable<T>` and `Optional<T>` (as well as `Required<T>`)?
Or use a `#` to indicate the compiler trick? `MyOptType: #Opt<MyType>`

How can this mechanism be extended by 3rd party code?

Perhaps allow manipulation like in TypeScript 'for each key'...?

> TBD Inverse of `Opt<T>` (required)? Inverse of `Mut<T>` (Immutable `Imm<T>`)?

```csharp
MyStruct
    fld1: U8?
    fld2: U16?

// ??
NonOptStruct: Required<MyStruct>
```

Make an instance read-only:

```csharp
s: MyStruct = ...
// using a conversion to make immutable
r := s.Imm()
r.fld1 = 101        // error! field is read-only

//-or-  cast will convert
r: MyReadOnlyStruct = s
```

Make an instance optional:

```csharp
s: MyStruct
// using a conversion to make optional
o := s.Opt()
o.fld1 = _        // field is 'nulled'

//-or-  cast will convert
o: MyOptionalStruct = s
```

There can be special syntax for manipulating instances of (for instance) optional types and their fields?

```csharp
MyStruct
    fld1: U8
    fld2: Str

MyStructOpt : Opt<MyStruct>

s : MyStruct =
    fld1 = 42
    fld2 = "101"

o : MyStructOpt =
    fld2 = "42"     // partial init

x := s + o       // what if these objects have a + operator defined?
x := { s + o }   // to differentiate from (overloaded) plus operator.
// x => MyStruct
// x.fld1 = 42
// x.fld2 = "42"

p : MyStructOpt =
    fld1 = 101  // partial init

y := o + p
y := { o + p }   // object logic
// y => MyStructOpt
// y.fld1 = 101
// y.fld2 = "42"
```

Or is the an object mapping and should we use the `<` operator to merge object instances?

---

## Structural Type Construction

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

> TBD: `Ref<T>` on a type that already is a reference type: a compile error?

> TBD: Do the transformations `T?` and `Mut<T>` keep the kind of `T` (a reference type stays a reference type)?

> TBD: Does `<-` need the field types (checked against the left side), or are field names enough?

> TBD: Is a name clash in `<+` a compile error, leaving `<|` as the explicit "right side wins"?

| .NET emits | .NET imports |
| -- | -- |
| A new type with the copied fields, without a base type relation to the source types. A value type becomes a .NET `struct`, a `Ref<...>` type a class. | n/a |

---

## TBD

Ideas...

> In no case can a type ever be empty.

What about marker interfaces?

---

### Unions

> How are shared fields (locations) initialized when two structs have different default values? Or simply init to zero-always.

> What happens if -part of- a field is accessed through another -incompatible- type? For instance: `Str|U8` write `Str="42"` and read through `U8`. (also a problem in C).
COM-interop (.NET) disallows this. Ultimately we must comply with .NET.

> Implement this as discriminated union? Difference with constrained variant?

```C#
MyUnion1: Struct1 | Struct2
MyUnion2: Struct1 | Struct2 | Struct3

MyUnion             // all fields share the same memory
    fld1: U8 |
    fld2: U16 |
    fld3: Str |     // trailing | ok

// this syntax might be easier with parsing:
MyUnion
    | fld1: U8
    | fld2: U16
    | fld3: Str
```

> Because there is no `union` keyword, anonymous or inline unions are not possible.

A union can be used with any type or struct.

```csharp
Union1
    fld1: U8 |
    fld2: U16
Union2
    prop1: Str |
    prop2: Bool

// one big union
Union3
    un1: Union1 |
    un2: Union2

// struct with 2 unions
Struct1
    un1: Union1
    un2: Union2
```

---

## Dynamic Type

> Should dynamic types be taken into account? How would the syntax look and what semantics are attached?

```csharp
d: Dyn              // dynamic type
d.prop1 = 42        // creates a new field (fixed type)

MyFunction: (self: Dyn, p1: U8) -> Bool =
    // does field exist
    if self?#prop1
        return self.prop1 = 42

    // does function exist
    if self?#getMagicValue
        return self.getMagicValue() = 42
    return false

if d.MyFunc(42)
    ...
```

> use of `#` in prop exists test is NOT at compile time - we should not use it.

> What functions are available to which `Dyn` instances?

Calling non-existent functions should raise an (runtime) Error.
Accessing non-existing fields returns 0? -or- always requires a check in the same scope (like optional)?

> Can fields be removed?

```csharp
d: Dyn
d.prop1 = 42    // now you see it
d.prop1 = _     // now you don't
```

> Can functions be assigned to instances?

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
d: Dyn <= "{ 'data':'hello world' }"
if d?#data
    // use d.data
```

---

## The Any Type

Represents the .NET `System.Object` type for reference cases.
(External) Type definitions still use `System.Object` as base type.

```C#
funcAny: () -> Any =
    ...

a := funcAny()   // a => Any
v := match a
    n: U8 => n  // unboxing!
    _ => Error("Unsupported")

// v => U8!
```

> TODO: check C++ std::any

---

> TBD

Use meta programming to create types.

```csharp
// special type assignment
MyType =: #Type("MyType", ...)
```

Meta programming needs more work.

---

> Other types that need close integration with the compiler?

- Buffer / RingBuffer
- Stream
