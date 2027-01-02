# Templates and Generics

Templates are processed at compile time. A template has one or more template parameters inside `< >`.

In light of supporting .NET generics the type names for templates are to be prefixed with a `#` on the definition to indicate compile-time processing, where as .NET generics are not prefixed - to indicate runtime processing.

Naming Convention for template and generic type parameters:

| Name | Application | Description |
| -- | -- | -- |
| R | Return Type | Return type of a function |
| S | Self Type | Self function parameter type |
| T | Item Type | Use when only a single template parameter. |

All other template and generic parameter names start with a capital letter and end with `T`.

Example:
`transform<#InputT, #OutputT>(input: InputT, output: OutputT)`

---

## Structure Templates

```csharp
MyStruct<#T>
    f: T

s : MyStruct<U8> =
    f = 42
```

This will also work:

```csharp
MyStruct<#T>: T
    ...

s : MyStruct<OtherStruct>
```

As well as the Curiously Recurring Template Pattern (CRTP). The base must be a reference-struct: a structure would contain itself.

```csharp
CRTP<#T>: Open<Ref>
    Super: T

Usage: CRTP<Usage>
    //Super: Usage
```

CRTP: https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern

---

## Function Templates

```csharp
typedFn: <#T>(p: T) =
    ...

// type inferred
typedFn(42)
// type explicit
typedFn<U8>(42)
```

```csharp
// return values
typedRet: <#T>() -> T =
    ...

x := typedRet<U8>()
y: U8 = typedRet()  // T inferred from the expected type
z := typedRet()      // Error! cannot determine type
```

---

## Template Parameters

Template parameters are applied at compile time. A parameter name (first char) _MUST_ be capitalized when it is used as a Type.

In most cases Template Type parameters can be inferred from it's usage. Explicitly specifying them is only needed when inference is ambiguous.
`_` can be used in places where the Template parameter needs to be inferred when in combination with other type parameters that are explicitly stated.
`fn<_, Str>(42, "42")`
All type parameters can be omitted when they can be inferred from usage.

---

### Restricting Template Parameters

You might want to use a template with type restriction instead of a normal functions or struct with just the type, in order to keep the specific type without having to cast. For instance in case of a function return type or a structure field.

```csharp
MyRefStruct: Ref
    ...
OtherRefStruct: MyRefStruct // derive from MyRefStruct
    ...

typedFn: <#T: MyRefStruct>(p: T) =   // accept MyRefStruct or a reference-struct derived from it
    ...

o := OtherRefStruct          // instantiate reference-struct
    ...

typedFn(o)                  // type inferred and checked
typedFn<MyRefStruct>(o)     // base type explicit
typedFn<OtherRefStruct>(o)  // derived type explicit
```

A structure has no derived types (see [Composition](structures.md#composition)): `<#T: MyStruct>` only accepts `MyStruct` itself.

Restricting the allowed types for a template parameter by using a constrained variant.

```csharp
Choice: U8 or U16 or U32
tfn: <#T: Choice>(p: T) -> U8 =
    ...

a := tfn(42)     // ok, U8
a := tfn("42")   // error, Str not in Choice
```

Restrict the template parameter based on metadata with rule lines (see [Field Validation](structures.md#field-validation)). The rules are checked at compile time.

```csharp
TemplateType<#T=U8>
    # T.#bits = 8
    field: T
```

Require a parameterless constructor function.

```csharp
// require parameterless construction
factory: <#T: ()>() =
    return T()      // the type constructor function must exist

// require specific type (or a derived reference-struct) with parameterless construction
create: <#T: MyStruct()>() =
    return T()

// function U8() must exist
f := factory<U8>()       // f: U8 (0 = default)
// function MyStruct() must exist
c := create<MyStruct>()  // c: MyStruct (all fields default)
```

---

### Type Template Parameter Inference

Type parameters can be inferred from the context they're used in.

```csharp
templateFn: <#S, #T, #R>(s: S, p: T) -> R =
    ...

// partial (positional) => Error
r := templateFn<U16, U8>(42, 101)    // unclear what types are specified

// Error: parameters inferred, unclear what type is specified
r := templateFn<U16>(42, 101)

// ok, specified explicitly
r := templateFn<U8, U8, U16>(42, 101)

// ok, parameters and return type inferred
r: U16 = templateFn(42, 101)

// ok, explicitly name the template param
r := templateFn<R=U8>(42, 101)
```

A (self) bound function can use type inference to discover the template/generic parameters used in its `self` parameter.

```csharp
MyType<G, #T>
    GenFld: G
    TmplFld: T

// type inference fixes the issue
boundFn: <G, #T>(self: MyType<G, #T>) =
    ...
```

Parameters can also be inferred from the restriction of another parameter. The compiler emits the inferred types explicitly, so this also works for generics.

```csharp
first: <#C: Array<E>, #E>(items: C) -> E =
    ...

x := first(names)       // C = Array<Str>, so E = Str
```

This also covers nested template parameters: a template parameter that is itself a template of another parameter.

```csharp
// M is a template of T; T is inferred from M
MyType<#M: Array<T>, #T>
    ...

// with a restriction on T
MyType<#M: Struct<T>, #T: OtherStruct>
    ...

t: MyType<Array<U8>>        // T = U8
```

Passing a template without its parameters (`MyType<Array>`, applied inside the template) is not allowed.

A value parameter can also be derived from or matched with the arguments. Here `R` and `C` are derived and the shared `K` must match at compile time:

```csharp
// #rows, #cols: compile-time value parameters (see Non-Type Template Parameters below)
Matrix(#rows: U8, #cols: U8)
    ...

multiply: (a: Matrix(R, K), b: Matrix(K, C)) -> Matrix(R, C) =
    ...

m := multiply(a3x2, b2x4)   // Matrix(3, 4)
x := multiply(a3x2, b3x4)   // Error: 2 != 3
```

---

### Non-Type Template Parameters

Types are passed in `< >`. Compile-time values are passed in `( )`, like a regular function parameter, with a `#` before the parameter name. The value is applied to the code (replaced if you will) at compile time and the argument must be a compile-time constant. The name does not have to be capitalized.

```csharp
// use '#' before name to indicate a compile-time template param
repeatX: (#count: U16) =
    loop count      // don't use '#' in code
        ...
```

```csharp
// not using '#' before name makes it a normal parameter
repeatX: (count: U16) =     // present at runtime
    ...
```

```csharp
// Error: cannot use the same name for template and function parameters
repeatX: (#count: U16, count: U16) =
    ...
```

A function can be overloaded on `#`: when the argument is a compile-time constant (a literal or a constant expression) the `#` version is chosen, otherwise the runtime version.

```csharp
toText: (#v: U8) -> Str =           // constant argument: immutable result
    ...
toText: (v: U8) -> Mut<Str> =       // runtime value
    ...

a := toText(42)     // # version
b := toText(x)      // runtime version
```

Example

```csharp
fn: <#T>(#ret: T) -> T =
    return ret

n := fn(42)          // n: U8 = 42
s := fn("Hello")     // s: Str = 'Hello'
```

Types can have compile-time value parameters too. In a type position it is a type; in an expression `Type(...)` is always a call to a type constructor function (instances are created with a [field list](structures.md#field-lists)).

```csharp
DataStruct<#T>(#init: T)
    fld1: T = init

s: DataStruct<U8>(42) = { }
```

> TBD: Fixed-size arrays: the length is part of the type and the elements are stored inline (in a structure or on the stack), unlike `Array<T>` (a .NET `T[]`: a reference, length at runtime). Emitted as a .NET `[InlineArray(N)]` struct: one generated type per element type and length, usable as a `Span<T>`. Open:
>
> - Name and syntax: `Array<Str>(5)` (same name, different kind: value vs reference) or a separate type (`Fixed<Str>(5)`, `Buffer<Str>(5)`)? `Str[5]` is not possible: `[ ]` selects.
> - Where can it be used: only as a structure field, or also as a local variable and parameter (`in` / `ref` like structures)?
> - Conversion: to `Array<T>` with `<=` (copy); a range gives a view.

| .NET emits | .NET imports |
| -- | -- |
| The values are replaced at compile time: one concrete function or type per value. | n/a |

---

### Code Template Parameters (inlining)

A function can be passed as a compile-time (`#`) template parameter: a [`MetaFn`](../compiler/meta.md#meta-types). Each instantiation is compiled for that function.

- A runtime function is called directly by the instantiation (no delegate).
- A compile-time only function (declared with `#`, not emitted into the binary as an entity) is copied into the instantiation as a local function and called there. Its names and `return` stay in its own scope.

```csharp
// takes a function as a compile-time template parameter
repeat: (c: U8, #fn: MetaFn<(U8)>) =
    loop n in (0..c)
        fn(n)                       // no '#' in code

// compile-time only: not emitted into the binary
#doThisFn: (p: U8) =
    ...                             // copied into the instantiation as a local function

repeat(42, doThisFn)
// will execute doThisFn 42 times (p=0-41)

repeat(42, runtimeFn)               // a runtime function: called directly
```

| .NET emits | .NET imports |
| -- | -- |
| One instantiation per function argument. A runtime function is called directly; a compile-time only function becomes a local function of the instantiation. | n/a |

A field as a template parameter is a special case of a code template parameter: code written once that works on a field chosen by the caller. The field reference (`#Order.amount`) is a [`MetaProperty<T, V>`](../compiler/meta.md#meta-types): the structure type and the field type. The field access is substituted in the instantiated code.

```csharp
sumField: <#T>(#field: MetaProperty<T, U32>, items: Array<T>) -> U32 =
    total :=^ 0
    loop item in items
        total = total + item[field]     // substituted: item.amount
    return total

sumField(#Order.amount, orders)
```

---

### Template Parameter Defaults

Template parameters can be set to a default value that can be overridden at the 'call site'.

```csharp
TemplateType<#T=U8>
    field1: T

// use default
t := TemplateType
    field1 = 42         // U8

// override default
t := TemplateType<Str>
    field1 = "42"       // Str
```

A default can refer to the parameters before it (left to right).

```csharp
ReuseType<#T1, #T2=T1>
    ...

r: ReuseType<U8>          // T2 = U8
```

| .NET emits | .NET imports |
| -- | -- |
| The compiler fills in the defaults at every use and emits the types explicitly. .NET generics have no defaults: C# callers specify all type arguments. | n/a |

---

### Variable Number of Template Parameters

> Not supported.

We really want to keep this as simple as possible.

`.NET` does not support a variable number of generic type parameters.

---

## Template Alias

A new name for an existing template resolved at compile time. The alias name will not appear in the binary.

```csharp
// template type alias
AliasTemplate<#T1, #T2> = SomeType<T1, OtherType<T1, T2>>
// template function alias with partial application
templateFn<#T> = fnTempl<T, U8>
```

Aliases are declared at module level only, not inside code blocks or function bodies (there `x = y` is an assignment).

---

## Template Specialization

When use of specific template parameter values require specific code.

```csharp
typedFn: <#T>(p: T) =
    ...
// Identified to be a specialization by name and function type (pattern).
typedFn: <Bool>(p: Bool)    // repeat '<Bool>'? (yes)
typedFn: (p: Bool) =          // or infer from usage? (no, this is a non-template overload)
    ...

typedFn(42)         // default typedFn<T> called
typedFn(true)       // specialization typedFn<Bool> called
```

When all template parameters are specialized a concrete type or function is created that is used as a template instantiation.

---

### Partial Specialization

Partial specialization means partly specifying the template parameters (not all of them). The result is another template.

Comparable to how function composition works where partially specifying function parameters yields another function.

```csharp
templateFn: <#S, #T>(s: S, t: T) -> Str =
    ...

// specialized for first parameter of Bool.
templateFn: <Bool, #T>(s: Bool, t: T) -> Str =
    ...
```

### Specialization by Condition

> TBD: A concept to explore later.

One template parameter determines the type of another template parameter: specialization by a condition instead of an exact value. For a type that determines a type this is plain specialization of a template alias:

```csharp
AccOf<#T> = T
AccOf<U8> = U32
AccOf<F32> = F64

sum: <#T>(items: Array<T>) -> AccOf<T>
```

For a value that determines a type, a condition is needed: a parameter that indicates a size in bytes or bits and a type that is sized to it.

```csharp
fnBits: <#T>(#size: U8) -> T =
    // T.#size is set to the #size parameter

byte := fnBits(8)       // U8
short := fnBits(16)     // U16
thirty2 := fnBits(32)   // U32

// what happens when you specify sub-values of data type size?
twenty4 := fnBits(24)   // U32?
```

> With [`MetaType`](../compiler/meta.md#metatype) (decided) a compile-time function can pick the type. Open: whether a return type can be a compile-time expression over a `#` parameter.
>
> ```csharp
> #bitsType: (#size: U8) -> MetaType =
>     size =< 8 ? #U8 ; size =< 16 ? #U16 ; size =< 32 ? #U32 ; #U64
>
> fnBits: (#size: U8) -> bitsType(size) =
>     ...
> ```

Perhaps some rule to govern the relations between these template parameters?

```csharp
fnBits: <T>(#size: U8) -> T =
    #size =< 8 -> U8
    #size =< 16 -> U16
    #size =< 32 -> U32

// syntax of rule table?
fnBits: <T>(#size: U8) -> T =
    #size =< 8 ? U8 ;
    #size =< 16 ? U16 ;
    #size =< 32 ? U32 ; U64
```

---

## Template Groups

> TBD

A set of template types and functions that can be instantiated as a whole.
Could be used to implement patterns or mechanisms.

```csharp
// define a group
WithParent<T> {     // syntax?
    Parent: T
    hasParent: <T>(self: T) -> Bool =
        ...
    trySetParent: (self: T, parent: T) -> Bool =
        ...
}

// use with custom type
MyStruct : WithParent<MyStruct>
    fld1: U8

p := MyStruct
s := MyStruct

if not s.hasParent()
    s.trySetParent(p)

// access extra field
s.Parent        // set to p
```

> Collides with [Embedding](structures.md#embedding): embedding copies fields, not functions. Needs more work.

---

## Generics

For .NET interoperability we need to distinguish between .NET generics and Z# compile-time template parameters.

```csharp
// run time
generic<G>      // emits 'generic<G>'
    ...

// compile time
template<#T>    // emits 'template'
    ...

// combination
hybrid<#T, G>   // emits 'hybrid<G>'
    ...
```

The .NET `where` constraints can be specified on generic parameter as restrictions in the same way as on template parameters.

| | Template `#T` | Generic `T` |
| -- | -- | -- |
| Restrictions | Anything: a type, a choice (`U8 or U16`), rules, fields, interfaces. | Only what maps to a .NET constraint: an interface, a base reference-struct, `T()`, structure or reference-struct. Anything else is a compile error. |
| Duck typing | Yes, checked when instantiated. | No: requires an [interface](interfaces.md) (interfaces can have fields). |
| Specialization | Yes. | No. |
| Embedding (`MyStruct<#T>: T`) | Yes. | No. |
| Across assemblies | Only Z# can use them (the source is stored in the assembly). | Normal .NET generics, usable from C#. |

| .NET emits | .NET imports |
| -- | -- |
| A template becomes one concrete type or function per instantiation (generated name). A generic becomes a .NET generic with `where` constraints (interface, base class, `new()`, `struct` / `class`). | .NET generics are generics. .NET has no templates. |

> TBD: Variance of generic parameters (covariant `out T`, contravariant `in T` in .NET). It only applies to generics: a template instantiation is a concrete type, with no .NET relation to other instantiations. .NET only allows variance on interfaces and delegates, and only for reference type arguments: Z# structures are value types and never variant.
>
> - Using .NET variance (no syntax): the compiler follows the variance of imported interfaces and delegates when checking an assignment: an `IEnumerable<MyRef>` is assignable to `IEnumerable<Object>`. This includes `Fn<...>` values, which become `Func` / `Action` (see the delegate assignment TBD in [Functions](functions.md#function-type)).
> - Declaring variance on Z# generic interfaces and function interfaces (emitted as delegates). Options:
>   - Not supported: Z# generics are always invariant.
>   - Inferred from how the parameter is used: only output is covariant, only input contravariant. Immutable by default makes many interfaces covariant; a `Mut<T>` member makes `T` invariant. A changed member silently changes the variance: a breaking change in a public API.
>   - Explicit, checked by the compiler against the use of the parameter. Marker candidates: `in` / `out` (`in` is used in `loop c in s`; `out` is next to the `Out<T>` parameter wrapper), `+T` / `-T` (prefix `-` is negate, prefix `+` is undefined in the [Symbol Charter](../lexical/symbols.md)). `<T` / `T>` is out: `T>` breaks `List<U8>>`.
> - Proposed: follow imported variance in any case, declare explicitly (variance is part of an API contract, as with the explicit values of an exported enum). The marker symbol is open.

---

The source code of any templated functions and types that are public (exported) are stored as a resources in the resulting assembly. This way the source code can be reused by the Z# compiler when an external module tries to use the templated function or type.

Instead of the actual source code, we could also store the serialized AST for performance - but that would make it compiler version dependent.

Perhaps also generate a class with loader methods for each symbol name that can have custom code attributes for the Z# compiler to discover.

| .NET emits | .NET imports |
| -- | -- |
| The source (or AST) of public templates is stored in the assembly for Z# callers. C# callers only see the instantiations. | Z# templates from Z# assemblies. |

---

## Duck Typing

As an example here's a template that requires the type to have a property `Name` but it does not matter what Type it is specifically.
Dependencies in templates are not formalized but are deferred until actual compilation.

```csharp
// template function
GetNameFrom: <#S>(self: S) -> Str =
    return self.Name

MyStruct
    Name: Str

s := MyStruct
    Name = "Name"
n := GetNameFrom(s)  // ok, name field

// anonymous struct
a := { Name = "MyName" }
n := GetNameFrom(a)  // ok, name field

x := 42
n := GetNameFrom(x)  // Error - no Name field
```

This allows a sort of duck-typing. As long as the `self` parameter has a `Name` field the code can be compiled. Only templates (`#S`) allow this: a generic parameter requires an interface with a `Name` field.

---

## Pre-Instantiation

Here is syntax for instantiating templates separate from using the template. After which the new concrete template instance can be passed around.

```csharp
fnT: <#T>(p: T) -> T =
    ...

fnI32 = fnT<I32>      // alias of the instance (compile time)
f := fnT<I32>         // delegate to the instance (runtime value)

v := f(42)
s := f("42")          // error, type needs to be I32
```

Types can be pre-instantiated with the existing [Type Alias](types.md#type-alias) and [Template Alias](#template-alias) syntax:

```csharp
MyStruct<#T>
    fld: T

// a real new type: emitted under this name (visible to C# callers)
U8Struct: MyStruct<U8> _

// an alias: replaced by MyStruct<U8> during compilation
U8Alias = MyStruct<U8>
```

`U8Struct` is a new type with the fields of `MyStruct<U8>` (see [Embedding](structures.md#embedding)): it is not the same type as `MyStruct<U8>`.
