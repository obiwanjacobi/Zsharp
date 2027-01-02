# Meta Programming

Z# code that runs at compile time, to shift as much work as possible to the compiler.

Meta programming is built up in three layers, each on top of the one before:

| Layer | What it produces | Doc |
| -- | -- | -- |
| 1. Compile-time evaluation | Values: constants, `Meta` values, types | this page |
| 2. Code production | Declarations: generated types and functions | [Code Generation](generation.md) |
| 3. Extensions | Hooks into the compilation: decorators, structured literals (TBD), analyzers | [Extensions](extensions.md) |

How compile-time code is compiled and run is described in [Build](build.md#compile-time-code).

---

## Compile-time Evaluation

The compiler evaluates a Z# expression and puts the result in the compiled code. Compile-time code is any Z# code: it can call other compile-time functions, runtime functions and imported .NET code.

A `#` switches code to compile time. These run at compile time:

- the value of a compile-time variable (`#x := ...`)
- a call with `#` before the function name (`#runtimeFn(...)`)
- a template argument and a `#` argument (see [Templates](../lang/templates.md))
- the condition of `#if`, the collection of `#loop` and the value of `#match` (see [Compile-time Control Flow](generation.md#compile-time-control-flow))
- the arguments of a compile-time decorator (`[#deprecated("2.0")]`, see [Decorators](extensions.md#decorators))
- the arguments of a compiler function (`#assert(...)`, see [Compiler Functions](#compiler-functions))
- a call to a compile-time function (`#fn: ...`): it can only run at compile time

A compile-time function is a normal function that runs at compile time and is not emitted. The same rules apply in its body as in the body of a runtime function:

- Plain statements run when the function runs: for a compile-time function at compile time. A call in its body runs then too, without a `#`.
- `#` statements (`#if`, `#loop`, `#match`) decide which code exists in the body when the function is compiled, as in any function.

```csharp
#max := 42                      // compile-time variable
#square: (x: U8) -> U16 =       // compile-time function: only runs at compile time
    return x * x                // a call in here also runs at compile time

runtimeFn: (x: U8) -> U16 =     // runtime function: in the binary
    return x * 2

a := square(max)                // a = 1764: square only runs at compile time, no # needed
b := runtimeFn(max)             // call at run time
c := #runtimeFn(max)            // call at compile time: c = 84
```

- `#fn: ...` declares a compile-time function. It is not emitted as an entity. A direct call runs at compile time; passed as a [code template parameter](../lang/templates.md#code-template-parameters-inlining) it is copied into the instantiation.
- A runtime function can be called at compile time with `#` before the name: `#runtimeFn(max)`. It is a compile error when its body cannot run at compile time.
- An attached `#` (no space) is compile time: `#max := 42`, `#fn(...)`. A `#` followed by a space starts a rule line (`# value > 0`, see [Field Validation](../lang/structures.md#field-validation)).

| .NET emits | .NET imports |
| -- | -- |
| The result of the evaluation as a C# literal or `const`. A compile-time function emits nothing. | A .NET method can be called at compile time like any runtime function. |

### Compile-time Results

The result of a compile-time evaluation that is used in runtime code must be expressible as a C# literal or initializer:

- numbers, `Bool`, `Char`, `Str` and enums
- arrays of those
- structures whose fields are of those types

Any other value (a `FileStream` returned by a .NET call, for example) used in runtime code is a compile error. [Meta types](#meta-types) are only used in compile-time contexts.

### Dependencies and Cycles

Compile-time code can depend on any other code: compile-time functions, runtime functions and types of the same project. The compiler evaluates the dependencies first.

A definition that depends on the evaluation of itself is a cycle: a compile error.

```csharp
#sizeOf: <#T>() -> U8 = T.#size

MyStruct
    buf: Array<U8>(#sizeOf<MyStruct>())     // error: the size of MyStruct depends on the size of MyStruct
```

### Mutable Compile-time Variables

A mutable compile-time variable changes while the compiler goes through the code. It is only allowed inside one function body (runtime or compile-time), where the order is the order of the statements. See [Compile Time Variables](../lang/variables.md#compile-time-variables).

### Calling .NET

Compile-time code can call any referenced .NET code. A dependency that is only used at compile time is registered in the [assembly file](../modules/assembly.md#compile-time-dependencies-and-assets), so it does not end up in the runtime output.

Files that compile-time code reads (data files, templates) are declared as assets in the assembly file. The compiler then knows when to evaluate again (for example the language server after a file changes).

There is no sandbox: compile-time code can do anything .NET code can do. Undeclared file access is the responsibility of the developer; the compiler does not know to evaluate again when such a file changes.

---

## Meta Types

Compile-time code reads the code and the project through `Meta` types. They give the same read-only view on Z# code and on imported .NET code. For .NET code the compiler reads the assembly metadata: this is not runtime reflection.

The `Meta` types exist only in the compiler. They are never emitted and can only be used for `#` (compile-time) parameters and compile-time code. Their names start with `Meta`.

| Type | Value | Substituted as |
| -- | -- | -- |
| `MetaType` | A type: `#MyStruct`, `x.#type`, `#T` in a template | The type (in a compile-time context it can be used as a type, see [`MetaType`](#metatype)) |
| `MetaProperty<T, V>` | A field of `T` with value type `V`: `#Order.amount` | The field access: `item.amount` |
| `MetaFunction<...>` | A function | A direct call to a runtime function; a compile-time only (`#`) function is copied in as a local function (see [Code Template Parameters](../lang/templates.md#code-template-parameters-inlining)). The signature notation follows `Fn<>` (see [Functions](../lang/functions.md)). |
| `MetaParameter` | A parameter of a function | none |
| `MetaEnumOption` | An option of an enum | none |
| `MetaModule`, `MetaAssembly` | A module, an assembly | none |
| `MetaLocation` | A location in the source code: `#src` | none |
| `MetaProject` | The build properties: `#project` | none |

- Types are passed in `< >`. A `MetaType` is a compile-time value that describes a type. A compile-time `MetaType` value can be used as a type in a type position (`#T := pick(12)`, `List<T>`, `f.type?`). It only describes types that exist.
- A `Meta` type in a runtime position (a runtime parameter, a field, a variable) is a compile error.
- In runtime code a field reference is only used through a library function, which the compiler emits as .NET reflection: `propertyOf(#Order.amount)` becomes `typeof(Order).GetProperty("Amount")`.

| .NET emits | .NET imports |
| -- | -- |
| Nothing: the values are substituted at compile time. | n/a |

The information a `Meta` value holds is read through its members, with a plain `.`: `t.fields`, `f.name`. An intrinsic attribute (`.#`) on a variable is about the variable itself: for `f := #Order.amount`, `f.#name` is `'f'` and `f.name` is `'amount'`.

> TBD: The members of each `Meta` type. The member tables below are starting points.

### `MetaType`

A `MetaType` describes a type. It is what `#` gives for a type:

```csharp
#MyStruct               // MetaType of MyStruct: # covers the path, like a member reference
x.#type                 // MetaType of the declared type of x
#T                      // in a template: the MetaType of the type parameter T
#Order.amount.#type     // MetaType of a field type
```

A compile-time `MetaType` value can be used as a type, in any type position: a compile-time variable, a compile-time parameter or a member of another `Meta` value (`f.type`).

```csharp
#pick: (#bits: U8) -> MetaType =
    bits =< 8 ? #U8 ; bits =< 16 ? #U16 ; #U32

#T := pick(12)          // a MetaType: usable as a type
items: List<T>          // List<U16>
Acc = pick(24)          // type alias: U32
```

- A `MetaType` only describes a type that exists. Building new types is [layer 2](generation.md).
- `x.#type` is the declared (compile-time) type. The runtime type of an instance is a library function (see [Type Comparison](../lang/types.md#type-comparison--checking)).

| Member | Value |
| -- | -- |
| `name` | The name of the type. |
| `kind` | Structure, reference-struct, enum, interface, function interface or .NET class. |
| `module` | The `MetaModule` the type is declared in (for a .NET type: its namespace). |
| `base` | The base type, a `MetaType?`. |
| `interfaces` | The implemented interfaces, a list of `MetaType`. |
| `fields` | The fields, a list of [`MetaProperty`](#metaproperty). |
| `functions` | The self-bound and type functions, a list of [`MetaFunction`](#metafunction). |
| `options` | The options of an enum, a list of [`MetaEnumOption`](#metaenumoption). |
| `templateArguments` | The template and generic arguments, a list of `MetaType`. |
| `mutable` | `Bool`: the type has the `Mut` marker. |
| `location` | Where the type is declared, a [`MetaLocation`](#metalocation)`?` (Nothing for a .NET type). |

### `MetaProperty`

A `MetaProperty<T, V>` describes a field (or a .NET property) of type `T` with value type `V`. It is what a member reference to a field gives:

```csharp
#Order.amount               // MetaProperty<Order, U32>
#MyStruct.fields            // all fields: a list of MetaProperty
```

Passed as a `#` argument it is a [code template parameter](../lang/templates.md#code-template-parameters-inlining): the field access is substituted in the instantiated code (`item[field]` becomes `item.amount`).

- `MetaProperty` without type arguments is a field of an unknown type. The items of `fields` are of that type: their type is known through their members.
- A `MetaProperty` of a known field passes to a `MetaProperty<T, V>` parameter.

| Member | Value |
| -- | -- |
| `name` | The name of the field. |
| `type` | The value type, a `MetaType`. |
| `owner` | The type that declares the field, a `MetaType`. |
| `default` | `Bool`: the field has a default value. TBD: the value itself. |
| `mask`, `bitOffset` | The bit layout of a bit field (see [Bit Fields](../lang/structures.md#bit-fields)), `Nothing` for other fields. |
| `location` | Where the field is declared, a `MetaLocation?`. |

### `MetaFunction`

A `MetaFunction<...>` describes a function. The signature notation follows `Fn<...>` (see [Function Type](../lang/functions.md#function-type)). It is what a member reference to a function, or a function name as a `#` argument, gives:

```csharp
#Shape<Circle>.area                 // MetaFunction<(self: Circle) -> F64>
repeat(42, doThisFn)                // doThisFn passed as a MetaFunction (see Code Template Parameters)
#MyStruct.functions                 // all functions: a list of MetaFunction
```

Passed as a `#` argument it is a [code template parameter](../lang/templates.md#code-template-parameters-inlining): a runtime function is called directly, a compile-time function is copied in as a local function.

- `MetaFunction` without a signature is a function of an unknown signature. The items of `functions` are of that type.
- An overloaded function is ambiguous in a member reference: a compile error (see [Member References](../lang/types.md#member-references)). `functions` lists every overload.

| Member | Value |
| -- | -- |
| `name` | The name of the function. |
| `parameters` | The parameters, a list of [`MetaParameter`](#metaparameter) (including `self`). |
| `returnType` | The return type, a `MetaType` (`Void` when there is none). |
| `self` | The `self` parameter, a `MetaParameter?`: Nothing for a function that is not self-bound. |
| `templateParameters` | The template and generic parameters. |
| `async` | `Bool`: the function returns `Async<T>`. |
| `compileTime` | `Bool`: a compile-time only (`#`) function. |
| `module` | The `MetaModule` the function is declared in. |
| `location` | Where the function is declared, a `MetaLocation?`. |

### `MetaParameter`

A `MetaParameter` describes a parameter of a function. It is what the items of `MetaFunction.parameters` are.

```csharp
#describeParams: (#fn: MetaFunction) -> Str =
    txt :=^ "{fn.name}("
    loop p in fn.parameters
        txt <+= "{p.name}: {p.type.name} "
    return txt <+ ")"
```

| Member | Value |
| -- | -- |
| `name` | The name of the parameter. |
| `type` | The parameter type, a `MetaType`. |
| `position` | The position in the parameter list (0 based). |
| `kind` | Plain, `Mut` or `Out` (see [Out and ByRef Parameters](../lang/functions.md#out-and-byref-parameters)). |
| `compileTime` | `Bool`: a `#` parameter. |
| `default` | `Bool`: the parameter has a default value. TBD: the value itself. |

> Not to be confused with `fn.#parameters` (TBD, see [Parameter Containers](../lang/functions.md#parameter-containers)): that is a type, the anonymous structure of the parameters.

### `MetaEnumOption`

A `MetaEnumOption` describes an option of an enum. It is what a member reference to an enum option, or the items of `MetaType.options`, give.

```csharp
#MyEnum.opt2                // MetaEnumOption
#MyEnum.options             // all options: a list of MetaEnumOption
```

The intrinsic attributes `MyEnum.#values` and `MyEnum.#options` give the values and the names directly (see [Enums](../lang/enums.md)). A `MetaEnumOption` is needed when compile-time code works with both, or with other information of the option.

| Member | Value |
| -- | -- |
| `name` | The name of the option. |
| `value` | The value of the option, of the enum's base type. |
| `owner` | The enum, a `MetaType`. |
| `location` | Where the option is declared, a `MetaLocation?`. |

### `MetaModule` and `MetaAssembly`

A `MetaModule` describes a module (for .NET code: a namespace or static class), a `MetaAssembly` an assembly.

```csharp
#src.module                 // the MetaModule of the code being compiled
#project.assembly           // the MetaAssembly being compiled
```

> TBD: A member reference to a module (`#MyModule`, `#System.IO`). It has the same shape as a member reference to a type.

| Member (`MetaModule`) | Value |
| -- | -- |
| `name` | The (qualified) name of the module. |
| `types` | The types declared in the module, a list of `MetaType`. |
| `functions` | The module functions, a list of `MetaFunction`. |
| `assembly` | The `MetaAssembly` the module is part of. |

| Member (`MetaAssembly`) | Value |
| -- | -- |
| `name` | The name of the assembly. |
| `version` | The version of the assembly. |
| `modules` | The modules of the assembly, a list of `MetaModule`. |
| `references` | The referenced assemblies, a list of `MetaAssembly`. |

- For another assembly only the public (`#pub`) symbols are visible; for the assembly being compiled all symbols.

### `MetaLocation`

A `MetaLocation` describes a location in the source code. It is what `#src` gives, and the `location` member of the other `Meta` types.

```csharp
#src.line                           // the line where #src is written
#MyStruct.location.file             // the file MyStruct is declared in
```

| Member | Value |
| -- | -- |
| `file` | The source file. |
| `line` | The line number (1 based). |
| `col` | The column number (1 based). |
| `module` | The module, a `MetaModule`. |
| `symbol` | The name of the function or type that contains the location. |

> TBD: A formatted location (file, symbol, line and column in one text).

A `MetaLocation` is passed as `at` to the [compiler functions](#compiler-functions) that report: `#error(msg, at = f.location)`.

### `MetaProject`

A `MetaProject` holds the build properties (see [Project Properties](build.md#project-properties)). It is what `#project` gives.

```csharp
#if #project.configuration = "Debug"
    ...
```

| Member | Value |
| -- | -- |
| `configuration` | The build configuration: `Debug` or `Release` (or a custom one). |
| `targetFramework` | The target framework, for example `net10.0`. |
| `targetPath` | The full path of the assembly that is built. |
| `assembly` | The `MetaAssembly` being compiled. |

> TBD: Access to any build property by name (for example `#project.prop("Name")`). Access to the declared assets (see [Compile-time Dependencies and Assets](../modules/assembly.md#compile-time-dependencies-and-assets)).

### Code Example

```csharp
MyStruct
    fld1: U8
    fld2: Str

// compile-time only: not in the binary
#describe: <#T>() -> Str =
    txt :=^ "{T.#name}:"
    loop f in #T.fields
        txt <+= " {f.name}: {f.type.name}"
    return txt

info := describe<MyStruct>()        // 'MyStruct: fld1: U8 fld2: Str'
```

---

## Intrinsic Attributes

An intrinsic attribute is a value that the compiler knows about a symbol. It is written `.#attribute` after a type, a variable or a member reference. The value is always determined at compile time.

| Attribute | Description |
| -- | -- |
| `#type` | The (declared) type, a [`MetaType`](#metatype). |
| `#name` | The identifier (name). `$name` is short for `name.#name`. |
| `#min` | The minimum value possible. |
| `#max` | The maximum value possible. |
| `#bits` | The number of bits of the type. |
| `#count` | The number of elements. |
| `#size` | The size in bytes the type takes up in memory. |
| `#default` | The default value of the type. |
| `#mask` | The mask for retrieving a bit field value (see [Bit Fields](../lang/structures.md#bit-fields)). |
| `#bitOffset` | The position of the lowest bit of a bit field in the bit storage of a structure. |
| `#values`, `#options`, `#first`, `#last` | The values and names of an enum (see [Enums](../lang/enums.md)). |
| `#parameters` | The parameters of a function (TBD, see [Functions](../lang/functions.md#parameter-containers)). |

Not all types support all attributes. Accessing an attribute that the type does not support is a compile error.

```csharp
a := 42         // U8
a.#size         // 1
a.#bits         // 8
a.#min          // 0
a.#max          // 255
a.#name         // 'a'

U8.#size        // 1
U8.#name        // 'U8'

Bits(3).#size   // 1
Bits(3).#bits   // 3
Bits(3).#max    // 7
```

`#size` is only available when the compiler determines the memory layout: primitives, `Bits(n)`, enums and structures whose fields are of those types (the compiler emits a sequential layout for them). On the types whose size .NET determines at run time it is a compile error: reference-structs and other .NET reference types, `nint` / `nuint`, and structures that contain any of those.

| .NET emits | .NET imports |
| -- | -- |
| The value as a C# constant. | The attributes work on .NET types too (`Int32.#max`). `#size` follows the same rule: .NET structs with `LayoutKind.Auto` or reference fields are a compile error. |

---

## Context Data

The compiler supplies data about the place in the code and the build, grouped in objects. They are data: no `()`.

| Object | Members | Description |
| -- | -- | -- |
| `#src` | `file`, `line`, `col`, `module`, `symbol` | The location in the source code where `#src` is written: a [`MetaLocation`](#metalocation). `symbol` is the name of the function or type being compiled. |
| `#caller` | `file`, `line`, `symbol`, `expr(p)` | The call site, only as a default parameter value (see [Call-site Values](#call-site-values)). |
| `#project` | `configuration`, `targetPath`, `targetFramework`, `assembly`, ... | The build properties (see [Project Properties](build.md#project-properties)): a [`MetaProject`](#metaproject). |
| `#compiler` | `version`, ... | The compiler version and options. |

```csharp
msg := "Error in '{#src.file}' at line {#src.line}: {#src.symbol} is invalid."
```

> TBD: The members of `#compiler`.

### Call-site Values

`#caller` gives a function information about the place it is called from. It can only be used as the [default value](../lang/functions.md#default-parameter-values) of a parameter: it is filled in at the call site. Its members are exactly those that .NET supports with caller attributes, so C# callers get the same values.

| Member | Value |
| -- | -- |
| `#caller.file` | The source file of the call. |
| `#caller.line` | The line number of the call. |
| `#caller.symbol` | The name of the function (or type) that contains the call. |
| `#caller.expr(p)` | The source text of the argument passed for parameter `p` of the same function. |

```csharp
log: (msg: Str, file: Str = #caller.file, line: U32 = #caller.line, caller: Str = #caller.symbol) =
    ...

trace: (value: U8, expr: Str = #caller.expr(value)) =
    ...

trace(a + 1)        // expr = 'a + 1'
```

- `#caller` anywhere else than a default parameter value is a compile error.
- `#src` as a default value is the location of the function declaration, not of the call.

| .NET emits | .NET imports |
| -- | -- |
| A parameter with `#caller.file`, `#caller.line` or `#caller.symbol` as default gets the C# `[CallerFilePath]`, `[CallerLineNumber]` or `[CallerMemberName]` attribute; `#caller.expr(p)` gets `[CallerArgumentExpression("p")]`. C# callers get the same call-site values. | A .NET parameter with a caller attribute gets the call-site value from Z# calls, as in C#. |

---

## Compiler Functions

A compiler function is a compile-time function that the compiler supplies. It is called with `#` and `()`.

| Function | Description |
| -- | -- |
| `#assert(cond, msg)` | A compile error with `msg` when `cond` is false (see [Checked Functions](checked.md#at-compile-time)). |
| `#error(msg)` | A compile error. |
| `#warning(msg)` | A compile warning. |
| `#info(msg)` | A compile info message. |
| `#ignore(code)` | Disable a compiler warning from here on. |
| `#restore(code)` | Enable a disabled compiler warning again. |

```C#
#ignore("CW3091")       // ignore this warning
code_that_causes_CW3091
more_code_that_causes_CW3091
#restore("CW3091")      // back to normal

well_behaved_code

#assert(MyStruct.#size =< 16, "MyStruct must fit in 16 bytes")
```

### Report Location

A report (`#assert`, `#error`, `#warning`, `#info`) has an implicit location: the place in user code that started the compile-time evaluation (a decorator, a metagen call, a `#fn(...)` call, or the compile-time code itself). When the report is made in a function that was called from there (a decorator function, a metagen function), the location in that function is reported as well, as the instantiation chain of a template.

`at` adds a more precise location (a `MetaLocation`). It becomes the primary location; the implicit location is still reported.

```csharp
#loop f in #T.fields
    #if f.type = #Dyn
        #error("{f.name}: Dyn is not supported", at = f.location)
// reported at the field, with the decorator or call that started it
```

> TBD: Short forms: `#!` for `#error` and `#!?` for `#warning` (see [Symbols](../lexical/symbols.md#-compile-time)). `#$` cannot be the short form of `#info`: it is the [canonical string constant](../lexical/literals.md#canonical-string-constants).
>
> TBD: `#push` / `#pop` to push and pop the compiler configuration, `#enable` to turn on a compiler feature (checks).

| .NET emits | .NET imports |
| -- | -- |
| none: compile time only. | n/a |

---

## Directives

A directive tells the compiler how the code is organized: `#module`, `#use`, `#pub` (see [Modules](../modules/module.md)) and in the assembly file `#assembly`, `#ref`, `#sdk`, `#prop`, `#include`, `#exclude` and `#execute` (see [Assembly](../modules/assembly.md)).

Directives are not functions. The compiler needs them before it can bind or evaluate any code, so compile-time code cannot compute them. A directive can only depend on `#project` values (a `#ref` under `#if #project.configuration = "Debug"`, for example): these are known before the code is compiled.

---

## Conditional Compilation

`#if` and `if` on a compile-time value both remove code. See [Conditional Compilation](conditional.md).

---

## Member Exists

`#?s.field` is the optional member reference: it has no value when the member does not exist. `#?s.field?` is the `Bool` test. See [Member References](../lang/types.md#member-references).

```C#
MyStruct
    field1: U8

s := MyStruct
    ...

// does 'field1' exist at compile time?
if #?s.field1?
    ...

// does 'prop1' exist at runtime (dynamic)?
if d.prop1?
    ...
```

---

## Compiler Hints

Hints to the compiler how to compile code are compiler-provided decorators (see [Decorators](extensions.md#decorators)): `[#inline]`.

> TBD: The list of hints.

| Hint | Description |
| -- | -- |
| `inline` | Duplicate the function body at each call site (before optimization). |
| `align x` | Line a structure up at a memory address that is a multiple of the specified value. |
| `pack` | Pack a structure. |

> The expression body function syntax `=` could be used for inline functions...
>
> TBD: Allow call-site inlining? `b := #inline inlineFn(42)`
>
> Use standard .NET code attributes for align? (Those only work on .NET structs and not on classes.)

---

## Type Traits

> This needs to be redone.

> A Type-characteristic that defines a specific behavior.

- built-in traits
- custom traits

A lot of the `IsXxxx` properties on the .NET `Type` class are traits.

```csharp
fn: <#T>() =
    // special syntax?
    T::IsIntegral
    T::IsImmutable
    // traits as common template functions
    IsIntegral<T>()
    IsImmutable<T>()

// custom trait
#IsTrait: <#T>() -> Bool =
    ...
```

All traits are compile time functions. (You may want this at runtime?)

---

## Other Ideas

> TBD: Transparently pass custom meta programs to Roslyn source generators?

> Access to the type info of source code and extending it (pre and post processing of functions, implementing interfaces) is covered by [Code Generation](generation.md) and [Extensions](extensions.md).
>
> TBD: Influencing type inference decisions the compiler makes for generic or template types.
>
> TBD: `#run` to run a block of code at compile time.
