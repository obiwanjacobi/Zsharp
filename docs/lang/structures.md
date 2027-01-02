# Structures

Structures are data records of fields.

A name and a set of fields is required in order to define a structure. A structure must have at least one field, its own or embedded.

```C#
MyStruct
    field1: U8
    field2: Str
```

Note that the name of the structure has to start with a capital letter, because it is a new type. Also note the absence of any specific keywords like 'struct'.

Here is how to create an instance of a structure and assign its fields with values.

```C#
MyStruct
    field1: U8
    field2: Str

s : MyStruct =
    field1 = 42
    field2 = "42"

// alternative
s : MyStruct = { field1 = 42, field2 = "42" }
```

A structure can have default values. If no value is explicitly specified each type is initialized with its `#default` value:

```C#
MyStruct
    field1: U8 = 42
    field2: U8 = 42

s : MyStruct =
    field2 = 101        // overwrites any value

// s.field1 = 42
// s.field2 = 101
```

```csharp
MyStruct
    field1: U8
    field2: Str

fn: (p: MyStruct) -> U8 =
    ...

fn({field1 = 42, field2 = "42"})   // see Field Lists
```

| .NET emits | .NET imports |
| -- | -- |
| A structure becomes a .NET `struct` (see [Composition](#composition)). All fields become .NET properties. Creating an instance sets them at construction (`init`). Default values become property initializers. `default` and new arrays zero the fields and skip the default values - the compiler will add initialization code. | A .NET `struct` is a structure: create it with a [field list](#field-lists). A constructor parameter that is not a member is passed to the type constructor function: `Dictionary<Str, U8>(42)`. |

---

## Field Lists

A field list fills an ordered set of named slots: the fields of a structure, the parameters of a function (see [Named Parameter](functions.md#named-parameter)) or the variables of a deconstruction.

- In order: values fill the slots by position.
- By name: `name = value`, in any order.
- Mixed: named values are matched first, values without a name fill the remaining slots in order.
- A missing slot takes its default value. A slot without a default value is a compile error.
- More values than slots is a compile error (unless the last parameter is a `Params<T>`).
- `...x` spreads `x` into the list: by name when `x` has field names, in order otherwise. A spread by name ignores the fields of `x` that have no slot; in order, more values than slots stays a compile error. A field given by a spread and explicitly is a compile error: use `<|` for 'right side wins' (see [Structural Type Construction](types.md#structural-type-construction)).
- `[key] = value` sets through an indexer (see [Dictionary Initializers](#dictionary-initializers)). A name is always a field. Names and indexer entries can be mixed when the target type has both.
- Inline, values are separated by `,`. An indented block is a field list with one value per line.
- Array and list literals `(1, 2, 3)` are in order only.

```csharp
MyStruct
    field1: U8
    field2: Str = "42"

s : MyStruct = { 42, "42" }                     // in order
s : MyStruct = { field2 = "42", field1 = 42 }   // by name
s : MyStruct = { "101", field1 = 42 }           // mixed: "101" fills field2
s : MyStruct = { 42 }                           // field2 takes its default value
s : MyStruct = { ...a, field2 = "101" }         // error when a also has field2
```

`{ }` takes the expected type when there is one: the type of the declared variable, the parameter or the array element. Without an expected type it is an anonymous structure (see [Anonymous Structures](#anonymous-structures)).

```csharp
fn: (p: MyStruct)
fn({ field1 = 42, field2 = "42" })      // a MyStruct

arr: Array<MyStruct> = ({ 42, "42" }, { field1 = 101, field2 = "101" })

a := { field1 = 42, field2 = "42" }     // anonymous structure
```

The indented block form is only used in a declaration. Inside a call, use `{ }`.

| .NET emits | .NET imports |
| -- | -- |
| Named arguments become C# named arguments. Values in order and mixed values are matched to the slots at compile time. Z# types are created with object initializers (`init` members): no constructor is generated. | A .NET type is created from values by name: they are matched to constructor parameters (ignoring case), the rest are set through setters or `init`, and `required` members must be given. A constructor parameter wins over a member with the same name. Values are evaluated in source order. When no constructor matches, or two match equally, it is a compile error. A list without names needs an array or `params` target. TBD: matching by order. |

### Dictionary Initializers

A dictionary is initialized with a field list of indexer entries: `[key] = value`.

```csharp
d: Dictionary<Str, U8> = { ["key1"] = 1, ["key2"] = 2, ["key3"] = 42 }
d := { ["key1"] = 1, ["key2"] = 2 }     // inferred: Dictionary<Str, U8>
d: Dictionary<Str, U8> =
    ["key1"] = 1
    ["key2"] = 2
```

Without an expected type, the dictionary type is inferred from the entries. When it cannot be inferred, it is a compile error. A bare name is always a field, never a key: `{ key1 = 1 }` is not a dictionary.

Construction parameters are passed to the type constructor function: `d := Dictionary<Str, U8>(42)` (capacity).

> TBD: Combining construction parameters and a field list.

| .NET emits | .NET imports |
| -- | -- |
| Indexer sets after construction, like a C# index initializer. | Any .NET type with an indexer can be initialized with `[key] = value` entries. |

---

## Composition

A structure is a value type. New structure types are made from other structure types by containment. Reference-structs also support inheritance, see [Reference-structs](#reference-structs).

Here is an example of containment:

```C#
MyStruct
    field1: U8

MyContainer
    cnt: MyStruct
    field2: Str
```

The `MyContainer` structure still has the `field1` from `MyStruct` but it has to be reached by the `cnt` field. Here is how the structure would be initialized:

```C#
s : MyContainer =
    cnt.field1 = 42
    field2 = "OK"
```

### Embedding

A field named `_` copies the field definitions of a structure into the defining structure. The embedded structure is only a template: after the definition, there is no part of that type in the new structure.

```C#
MyStruct
    field1: U8

MyContainer
    _: MyStruct
    field2: Str

s : MyContainer =
    field1 = 42
    field2 = "OK"
```

`MyContainer` has two fields: `field1` and `field2`.

Basing a structure on another structure is short for embedding it as the first field:

```C#
MyDerived: MyStruct
    field2: Str

// is the same as
MyDerived
    _: MyStruct
    field2: Str
```

Only one structure can be used as a base type. Several structures can be embedded with `_` fields.

> TBD: `MyDerived: MyStruct` followed by fields looks like inheritance, which structures do not have. Disallow adding fields under a structure base: `MyStruct: Struct _` (no fields) stays a new distinct type with the same fields (like `Age: U8 _`), and fields are added with `_: Struct` or `Struct <+ { ... }`. Affects the base example above, the note in [Structural Type Construction](types.md#structural-type-construction) and `MyStruct<#T>: T` in [Templates](templates.md#structure-templates).

A name clash between embedded fields, or between an embedded field and a field of the defining structure, is a compile error.

A structure that contains or embeds another structure is not that structure: `MyDerived` cannot be used where a `MyStruct` is expected.

To refer to a contained structure as a whole, name the field (containment): with `s: MyStruct`, `instance.s` is the `MyStruct`.

The self-bound functions of an embedded structure do not apply to the defining structure, so it does not satisfy an interface through them. A reference-struct does get the functions of the reference-struct it derives from.

Basing a type on a reference-struct makes it a derived reference-struct (see [Reference-structs](#reference-structs)). For a structure with the fields of a reference-struct, use a structural operator: `MyStruct: MyRefStruct <+ { ... }` (see [Structural Type Construction](types.md#structural-type-construction)).

| .NET emits | .NET imports |
| -- | -- |
| A structure becomes a .NET `struct`. A contained structure becomes a property of that `struct`. Embedded fields are properties of the `struct` itself. TBD: a property cannot be passed by `ref`: the compiler copies the value in and writes it back when the function returns? Or: `internal` backing fields that compiled Z# code uses directly (a real `ref` within the assembly; copies only across assemblies)? (passing a contained structure to a `Mut` parameter) Equality is generated (`Equals`, `GetHashCode`, `IEquatable<T>`): the .NET default uses reflection. | A .NET `struct` is used as a structure. |

### Reference-structs

A reference-struct is a reference type. It is based on `Ref`:

```C#
MyRefStruct: Ref
    field1: U8
```

`Ref<T>` makes a reference-struct that embeds a structure (see [Embedding](#embedding)). It is not that structure: it cannot be used where the structure is expected. Fields can be added:

```C#
MyRefStruct: Ref<MyStruct>
    field2: Str
```

Reference-structs support inheritance:

```C#
MyDerivedRefStruct: MyRefStruct
    field2: Str
```

`MyDerivedRefStruct` has two fields: `field1` and `field2`. An instance of `MyDerivedRefStruct` can be treated as an instance of `MyRefStruct`.

A reference-struct can also derive from a .NET class.

> Multiple inheritance will not be supported.

#### Inheritance

A reference-struct is closed by default: it cannot be derived from. The `Open` marker opens it up for inheritance:

```csharp
MyRefStruct: Ref                // closed
MyOpenRef: Open<Ref>            // open
Derived: MyOpenRef              // closed, derives from MyOpenRef
OpenDerived: Open<MyOpenRef>    // open, derives from MyOpenRef
Derived2: MyRefStruct           // error: MyRefStruct is closed
```

`Open` on a structure is a compile error: structures have no inheritance.

> TBD: Open for everyone vs open within the assembly only.

> TBD: `Abstract<T>`: can be derived from, cannot be created (for abstract .NET classes, and for Z# types?).

#### Equality

A type compares by value by default: `=` compares the fields. The `Id` marker makes a reference-struct an identity object: `=` compares the instance.

```csharp
Money: Ref                  // value object
    amount: F64
    currency: Str

Customer: Id<Mut<Ref>>      // identity object
    name: Str
```

A structure cannot be an identity object: a .NET value type has no identity.

A derived reference-struct has the equality of its base type: `Id` on the base type also goes for the derived type.

The compiler gives a warning when an instance of a mutable type that compares by value is used as a key (its hash code changes when it is changed).

| .NET emits | .NET imports |
| -- | -- |
| A reference-struct becomes a .NET class: not a `record`. A value object gets generated `Equals`, `GetHashCode`, `IEquatable<T>` and `==` / `!=`; an identity object gets none. Inheritance becomes .NET inheritance. A closed reference-struct is `sealed`. | A .NET class is a reference-struct; `=` calls its `Equals`. A `sealed` .NET class is closed, other .NET classes are open. A .NET `record` can only be derived from by a record: a reference-struct that derives from a .NET record becomes a `record` class. TBD: abstract .NET classes (`Abstract<T>`). |

### Mutability

A type is immutable by default. The `Mut` marker makes it mutable: the fields of its instances can be changed (through a mutable variable, see [Structure Assignment](assignment.md#structure-assignment)).

```C#
MyStruct: Mut               // mutable structure
    field1: U8

MyRefStruct: Mut<Ref>       // mutable reference-struct
    field1: U8
```

A wrapper in the base type position is a marker on the base type. The relation to the base type follows the normal rules: a structure embeds its base type, a reference-struct derives from its base type.

```C#
MutStruct: Mut<ImmStruct>       // mutable structure that embeds ImmStruct
MutRefStruct: Ref<ImmStruct>    // reference-struct that embeds ImmStruct
MyDerived: MyRefStruct          // derived: has the mutability of MyRefStruct
```

Embedded fields take the mutability of the embedding type. A derived reference-struct has the mutability of its base type: marking it `Mut` is not needed. Mixing mutable and immutable in one inheritance chain is not allowed (for now).

| .NET emits | .NET imports |
| -- | -- |
| An immutable type gets get-only properties with `init`: an immutable structure becomes a `readonly struct`. A `Mut` type gets properties with a setter. | A .NET type with writable fields or setters is a `Mut` type; its `readonly` fields and get-only properties stay read-only. |

---

## Bit Fields

A structure can contain bit fields using the `Bits(n)` type (see [Bits](types.md#bits)), `Bool` (1 bit) and enums based on `Bits(n)` (see [Enums](enums.md)). Bit fields are always unsigned.

The compiler packs all bit fields of a structure together into the smallest fitting storage (`U8` ... `U128`), in the order of declaration: the first field takes the lowest bits.

```C#
MyStruct
    field1: Bits(2)     // bit 0-1
    field2: Bits(3)     // bit 2-4
    field3: Bits(3)     // bit 5-7
```

The example takes up 1 byte. Bit fields can be combined with other types:

```C#
MyStruct
    field1: Bits(2)
    field2: Bits(4)
    field3: Bits(4)
    other: U8
    field4: Bits(4)
    field5: Bits(4)
```

The 18 bits of the bit fields are packed together (`U32`), the `other` field is stored separately.

Above 128 bits, a new storage field starts: a bit field never crosses the boundary between two storage fields.

The compiler supplies the bit layout of a bit field: `#bitOffset` is the position of its lowest bit in the bit storage, `#mask` the mask for retrieving its value.

```C#
#MyStruct.field2.#bitOffset   // 2
#MyStruct.field2.#mask        // 0b11100
```

> TBD: The syntax for the meta values of a field (`#MyStruct.field2.#bitOffset`).

A bit field has no address of its own: a `Ptr` to a bit field is a compile error.

> TBD: Passing a bit field to a `Mut` parameter: the compiler copies the value in and writes it back when the function returns (as for all properties, see [Structure Assignment](assignment.md#structure-assignment))? Or: `internal` backing fields that compiled Z# code uses directly (a real `ref` within the assembly; copies only across assemblies)?

Writing a bit field reads and writes the whole bit storage: two threads writing different bit fields of the same instance need `Atom<T>`.

| .NET emits | .NET imports |
| -- | -- |
| A private storage field (`byte` ... `UInt128`) with a property per bit field that masks and shifts the bits. An immutable structure gets get-only properties with `init`. TBD: use `BitArray`, `BitVector32` or `BitOperations` in the implementation? | n/a: .NET has no bit fields. `BitArray` and `BitVector32` are ordinary .NET types. |

---

## Nested Declaration

A type can be declared inside another type. A nested type is an ordinary type: it has the visibility of its containing type and the mutability of its containing type.

```csharp
Struct
    nested: NestedStruct
        fld1: U8
        fld2: Str
    name: Str

x: Struct.NestedStruct = { fld1 = 42, fld2 = "42" }
```

A nested type is referenced as `Outer.Nested`.

For an anonymous nested type, use an anonymous structure type: `nested: { fld1: U8, fld2: Str }` (see [Anonymous Structures](#anonymous-structures)).

A type can also be declared inside a function. Only that function can use it.

```csharp
someFn: (p: U8) =
    LocalStruct
        fld1: U8
        fld2: Str
    
    s : LocalStruct =
        fld1 = 42
        fld2 = "42"

    ...
```

| .NET emits | .NET imports |
| -- | -- |
| A nested type becomes a .NET nested type with the accessibility of its containing type. A type declared in a function becomes a private nested type of the module class, with the function name in its name (`someFn_LocalStruct`). | A public nested .NET type is referenced as `Outer.Nested`. |

---

## Field Indexing

Ways in which to access fields for reading or writing.

```csharp
MyStruct: Mut
    fld1: U8
    fld2: Str

s :=^ MyStruct           // mutable
    fld1 = 42
    fld2 = "42"

f1 := s.fld1             // dot notation
f2 := s[#MyStruct.fld2]   // indexed by name(of) at compile time (metadata)
```

Accessing a field by a name that is only known at runtime is done with a library function (reflection): `propertyOf("MyProperty")`.

A nested type is referenced as `Outer.Nested` (see [Nested Declaration](#nested-declaration)). The type of a field is referenced with a [member reference](types.md#member-references): it also works for anonymous nested types.

```csharp
Struct
    nested: NestedStruct
        fld1: U8
        fld2: Str
    name: Str

sub: Struct.NestedStruct    // the nested type
sub: #Struct.nested          // the type of field 'nested' (also works with anonymous nested types)
```

The compile-time form `s[#MyStruct.fld2]` is for a field as a template parameter: `#MyStruct.fld2` is a [`MetaProperty`](../compiler/meta.md#meta-types) (see [Templates](templates.md#code-template-parameters-inlining)).

| .NET emits | .NET imports |
| -- | -- |
| Dot notation and `s[#MyStruct.fld2]` become a property access. | The same for .NET fields and properties: a property access calls its getter or setter. |

---

## Structure Layout

The fields of a structure are layed out in the most optimal order. Every field's datatype has a specific byte alignment and intrinsic size. Ordering fields randomly may lead to excessive filler bytes in order to meet alignment requirements. The Z# compiler will generate a `StructLayoutAttribute(LayoutKind.Auto)` attribute for each struct. A `StructLayoutAttribute` can be used in the code to disable / override this reordering.

> The `.NET` compiler does the actual layout in memory.

| .NET emits | .NET imports |
| -- | -- |
| `[StructLayout(LayoutKind.Auto)]` on every structure, unless the code specifies a `StructLayoutAttribute`. | The layout of a .NET struct is kept as declared. |

---

## Tables

Tables of data are arrays of structures, initialized with [field lists](#field-lists).

```csharp
MyStruct
    fld1: U8
    fld2: Str

arr: Array<MyStruct> = (
    { fld1 = 42, fld2 = "42" },     // by name
    { 101, "101" },                 // in field order
)
```

Nested structures are initialized the same way, in any combination:

```csharp
MyStruct1
    fld1: U8
    fld2: Str
MyStruct2
    first: MyStruct1
    second: MyStruct1

// in order
v := MyStruct2
    { 42, "42" }
    { 101, "101" }

// by name
v := MyStruct2
    first = { fld1 = 42, fld2 = "42" }
    second = { fld1 = 101, fld2 = "101" }

// structured by name
v := MyStruct2
    first =
        fld1 = 42
        fld2 = "42"
    second =
        fld1 = 101
        fld2 = "101"

```

| .NET emits | .NET imports |
| -- | -- |
| An array of structures becomes an array creation with each element constructed. | n/a |

---

## Anonymous Structures

Also known as Tuples.

```csharp
// types inferred
a := { Fld1 = 42, Fld2 = "42" }
// explicitly typed
a := { Fld1: U8 = 42, Fld2: Str = "42" }

// a is a tuple with two fields
x := a.Fld1  // U8
y := a.Fld2  // Str

// deconstruct - creates new vars
fld1, fld2 := ...a

// build new tuple from vars: field names are taken from the variables
b := { fld1, fld2 }

same := (a = b)
// true: compared on value semantics
```

Preferred is to use field names for tuples, but even those can be omitted but then deconstruction has to be used to unpack.

```csharp
// no structure type name, no field names
x := { 42, "42" }
x.Item1 // Error: Item1 does not exist

// to use, must deconstruct in order
n, s := ...x
// n = 42 (U8)
// s = "42" (Str)
```

> See also [Deconstructing Assigment](assignment.md#deconstruction).

This is how you reference anonymous types in code.

```csharp
// have to repeat the structure of the type
anoStructFn: (s: {number: U8, name: Str})
// if the anonymous type also has no field names
anoStructFn: (s: {U8, Str})
```

> Anonymous structures follow the [field list](#field-lists) rule.

Anonymous structures are positional: the order of the fields defines the type, so `{ a: U8, b: Str }` and `{ b: Str, a: U8 }` are different types. Assigning between anonymous structures with the same field types in the same order is allowed; the field names are not matched (as in C#).

Anonymous structures are always immutable. A mutable anonymous structure is a compile error: use a named `Mut` structure.

| .NET emits | .NET imports |
| -- | -- |
| A `ValueTuple`, as C# does. The field names exist at compile time only and are recorded in signatures by `TupleElementNamesAttribute`. | A .NET `ValueTuple` is an anonymous structure; its field names come from `TupleElementNamesAttribute`. C# anonymous types are not visible outside their assembly. |

---

## Structural Operators

The [structural operators](../lexical/operators.md#structural-operators) work on the fields of an object, matched by name. The plain form produces a new instance; the left operand is unchanged.

```csharp
p := { Name = "John", Age = 42 }

p2 := p <| { Age = 43 }             // { Name = "John", Age = 43 }
p3 := p <+ { City = "Amsterdam" }   // { Name = "John", Age = 42, City = "Amsterdam" }
p4 := p <- { Age: _ }               // { Name = "John" }
p5 := p <& { Name = "" }             // { Name = "John" }

s: Struct
    ...
s2 := s <| { fld1 = 42 }            // copy of s with fld1 changed (s2: Struct)
```

`<|` and `<=` both copy values from right to left. The difference is the type of the result:

- `<|` results in the union of both shapes. On an anonymous object this can add fields. On a named type the right side must be a subset of its fields (no new fields can be added), so the result keeps the same type.
- `<=` always keeps the shape (and type) of the left. See [Transformation (Mapping)](#transformation-mapping).

---

## Transformation (Mapping)

`<=` maps the fields of one structure into another by name. It is a language feature for the easy cases.

```csharp
s1: Struct1
s2: Struct2 <= s1       // new instance, fields mapped by name
s2 <= s1                // existing mutable instance: matching fields are updated
```

- The left side's shape decides: fields of the source that the target does not have are ignored.
- A target field missing in the source gets its default value, otherwise it is a compile error (see [Field Lists](#field-lists)). Mapping into an existing instance keeps the fields that are missing in the source.
- A widening without loss of data is implicit (see [Conversion](conversion.md)); a narrowing or any other type mismatch is a compile error.
- Nested structure fields are mapped by name with the same rule.
- Names are matched by the [Identifier](../lexical/identifiers.md) rules.
- `<=` works the same wherever it is used (copy, mapping, reference fields).

Anything custom (renames, splitting, joining, conditions, helpers) is written as a [conversion function](conversion.md). It is called by name: `<=` never calls a conversion function.

```csharp
Struct2: (self: Struct1) -> Struct2 =
    return { fld1 = self.x, fld2 = self.y, fld3 = self.z.Str() }

s2 := s1.Struct2()
```

A reverse mapping is a second conversion function: `Struct1: (self: Struct2) -> Struct1`.

> TBD: Using `<=` inside a conversion function to fill the fields with matching names and set the rest explicitly. The target is immutable, so this needs a way to combine `<=` with extra field values (a field list?). Something like `s :<= self + {fld3 = self.z.Str()}`?

| .NET emits | .NET imports |
| -- | -- |
| Generated property assignments at compile time, no reflection. A conversion function is emitted as described in [Type Constructor](functions.md#type-constructor-and-conversion-functions). | `<=` maps to and from .NET types through their public fields and properties. A .NET target is created by the [.NET construction](#field-lists) rules. |

---

## Field Validation

Validation rules are written after the fields. A line starting with `#` is a rule: the compiler generates the validation code. Rules can check a single field (as with [Custom Data Constraints](types.md#custom-data-constraints)) or the relation between fields, so all rules of a structure are in one place. All rules must pass.

```csharp
MyStruct
    fld1: U8
    fld2: Str
    # fld1 > 0
    // the length of the string must be less than the value of fld1
    # fld2.Length < fld1
```

The compiler generates a static validation function with the fields as parameters. It returns an `Error` (with the messages of the rules that failed) and is called before any state of the instance changes: before an instance is created and, for a mutable type, before a field is changed. Dependent fields of a mutable instance are changed together with `<|=`, which validates once. Code can also call the validation function itself, for example to check user input before creating an instance.

```csharp
MyStruct.validate(42, "42")     // Error or nothing
s: MyStruct = { fld1 = 0, fld2 = "42" }   // Error: fld1 > 0
```

A failed rule is an `Error`: it propagates and is handled with `match` (see [Error Handling](errors.md)). Where the values are known at compile time, the compiler checks the rules at compile time.

The same mechanism is used for [Custom Data Constraints](types.md#custom-data-constraints) and [Parameter Validation](functions.md#parameter-validation).

The validation function is the [type function](functions.md#type-functions) `validate`.

> TBD: Custom error messages per rule (see [Custom Data Constraints](types.md#custom-data-constraints)).

| .NET emits | .NET imports |
| -- | -- |
| A static validation method, public when the structure is public, so .NET code can call it. The setters and the code that creates an instance call it first. A C# object initializer bypasses it. | n/a. TBD: support .NET `DataAnnotations` attributes as validation rules? |
