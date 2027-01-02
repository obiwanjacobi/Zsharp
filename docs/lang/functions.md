# Functions

A function is a block of code that can be called from another function. The function can take parameters and optionally return a value of any type.

A program starts when its entry point (main) function is called.

A function has a name that identifies it uniquely. See [Identifiers](../lexical/identifiers.md).

Here is the full syntax of a function. It follows the syntax of a variable declaration (`name: Type = value`): the signature is the type and the body is the value.

```txt
functionName: InterfaceName <template>(parameters) -> returnType = |captures| body
```

`functionName`: (optional) All functions except lambdas (anonymous -inline- functions) have a name. Standard [Identifier](../lexical/identifiers.md) rules apply. Only lambdas do not need a name because they are declared inline at the location they're used.

`InterfaceName`: (optional) When basing the type of the function of off a function interface. In that case the declaration of the `types`, `parameters` and `returnType` may be repeated for readability. The function interface name is a type name so it starts with an upper case first letter.

`<template>`: (optional) Template or Generic Parameters that the function uses in its implementation. Type parameters must start with a upper case first letter. Template parameters are prefixed with a `#`. Comma separated.

`(parameters)`: (optional) The parameters the function acts on. Comma separated.

`-> returnType`: (optional) The Type of the function result. `Void` if not specified.

`= |captures|`: (optional) This captures variables external to the function for its execution, like a [block capture](capture.md). For 'normal' function these would be global variables. For lambda's these could be function-local variables that are used inside the lambda. The name of the capture refers to a variable (or parameter) and that name is also used in the function's implementation. Comma separated.

`body`: An expression on the same line, or an indented code block on the next lines. `= _` declares a function without an implementation (in an interface or function interface).

```csharp
// block body
fn: (p: U8) -> U8 =
    return p + 1

// expression body
add: (x: U8, y: U8) -> U16 = x + y

// no implementation
proto: (p: U8) -> Str = _

// templates and generics
fn: <#T>() -> T = ...
fn: <#T, #R>(p: T) -> R = ...
fn: <G, R>(p: G) -> R = ...

// captures: after the '=', like a block capture
fn: <T>(p: T) -> Bool = |c|
    ...

// function interface as the type
fn: InterfaceName = |c|
    ...
// repeated function type for readability
fn: InterfaceName <T>(p: T) -> Bool = |c|
    ...
```

A bare signature after the `:` always declares a function: the right side of the `=` is its body. A variable or field that holds a function uses the [function type](#function-type) `Fn<...>`:

```csharp
f: Fn<(U8) -> U8> = fn      // a variable holding a function
f := fn                     // same, type inferred
aliasFn = fn                // an alias (module level only)
```

A member reference `#X.member` in the signature position reuses the signature of a member of any type (Z# or .NET), including its parameter names (see [Member References](types.md#member-references)).

```csharp
Shape<#S>
    area: (self: S) -> F64 = _

circleArea: #Shape<Circle>.area =            // (self: Circle) -> F64
    return self.radius * self.radius * Pi

compare: #IComparer<U8>.Compare =            // .NET import: (x: U8, y: U8) -> I32
    return x - y
```

- A Z# interface function has an explicit `self: S`: the interface needs its self type (`#Shape<Circle>.area`). The `this` of a .NET instance method is not part of the signature.
- An overloaded member is ambiguous: a compile error.

> TBD: Selecting one overload of an overloaded member.

---

## Parameters

> `Ptr<T>` will probably be targeted toward representing an unsafe C# memory pointer. A managed reference parameter is a `Mut<T>` parameter (see [Out and ByRef Parameters](#out-and-byref-parameters)).

A function as an argument uses the [function type](#function-type):

```csharp
filter: (predicate: Fn<(p: U8) -> Bool>) =
    ...
```

A function can be overloaded for constant (literal) arguments with a `#` parameter (see [Non-Type Template Parameters](templates.md#non-type-template-parameters)).

### First Parameter

All functions with parameters can be called with a 'dot-call' on the first parameter.

```csharp
fn: (p: U8) -> U8 =
    ...

fn(42)      // normal call
42.fn()     // dot-call
```

---

### Optional Parameters

An optional parameter has an optional type: `?` or `Opt<T>`. "Optional" means the value may be missing (Nothing), not that the argument may be left out: it is always passed, unless it has a [default value](#default-parameter-values) (`p: U8? = _`).

```csharp
hasParam: (p: U8?) -> Bool =
    return p        // error! no implicit conversion to Bool
    return p?       // has a value

hasParam(42)        // a plain value passes to an optional parameter
hasParam(_)         // Nothing
```

An optional argument for a non-optional parameter is only allowed with the `?` prefix: the call is only made when the value is present. The prefix can also be used for an optional parameter, to skip the call instead of passing Nothing. The result of the call is then optional (`R?`): Nothing when the call was skipped. A `Void` function is skipped.

- The result is always optional: `s: Str = fn(?v)` is a compile error.
- When `fn` already returns an optional (`R?`), the result stays `R?` (a wrapper type cannot be nested in itself, see [Wrapper Types](types.md)). When `fn` returns an error (`R!`), the result is `R!?` (`Opt<Err<R>>`).

```csharp
fn: (p: U8) -> Str =
    ...

v: Opt<U8>          // not set

s := fn(?v)         // per argument: call only if v has a value; s: Str?
s := ?fn(v, w)      // all optional arguments must have a value
fn(v)               // error: v is optional
b := hasParam(?v)   // not called when v is Nothing (even though the parameter is optional); b: Bool?
```

This is the same mechanism as safe navigation: `x?.y` per step and `?root.a.b` over the whole path (see [Operators](../lexical/operators.md)). A prefix `?` on an expression makes it skip when any optional value in it is missing.

| .NET emits | .NET imports |
| -- | -- |
| An `Opt<T>` parameter is a `Nullable<T>` or a nullable reference. `fn(?v)` becomes `v.HasValue ? fn(v.Value) : null`. | Nullable parameters are `Opt<T>` parameters. A .NET optional parameter (with a default value) is a parameter with a default value. |

---

### Default Parameter Values

Assign a default value to a function parameter.
Function parameters with defaults cannot be in front of parameters without a default value assigned.

```csharp
fn: (p: U8, q: U8 = 101) =
    ...

fn(42)  // fn(42, 101)
```

A default value can be any expression. It can be evaluated at the call site unless it is a plain value compatible with C#.

A default can refer to the parameters before it (left to right). The arguments given are evaluated first, in call-site order; then the missing defaults, in declaration order.

```csharp
fn: (p: U8 = 42, q: U8 = p) =
    ...

fn()            // fn(42, 42)
fn(7)           // fn(7, 7)
fn(q = 1)       // fn(42, 1)
```

- An optional parameter can have any default value: `p: U8? = 42`. Leaving the argument out passes 42, `_` passes Nothing.
- `Mut` and `Out` parameters cannot have a default value.
- A `Params<T>` parameter cannot have a default value: without arguments it is empty.
- Lambdas cannot have default values.
- Default values are not part of the [function type](#function-type): a function with defaults does not fit a shorter `Fn<...>`, and a call through an `Fn` value passes all arguments.
- An interface implementation or an override must use the same parameter names, but can declare its own default values (as in .NET). The call uses the defaults of the declaration it is bound to at compile time: a call through the interface or base type uses theirs, a call on the concrete type uses the implementation's.
- Default values that make two overloads match the same call are a compile error (see [Overloads](#function-overloads)).
- A default value is evaluated at the call site, so it can only refer to symbols that are visible wherever the function is visible. A default of a `#pub` function that refers to a non-public symbol is a compile error.

> TBD (nice to have): omit the type, as with variables. A numeric literal infers to its smallest type (`p := 42` is `U8`), see [Literals](../lexical/literals.md).

```csharp
fn: (p := 42, s := "42") =
    ...
```

| .NET emits | .NET imports |
| -- | -- |
| A constant default becomes a .NET optional parameter (`[Optional, DefaultParameterValue]`). The compiler fills in a non-constant default (an expression, an earlier parameter) at each Z# call site; in .NET the parameter has no default and C# callers pass it. Defaults are copied into the calling assembly: changing a default needs the callers to be recompiled. | A .NET optional parameter is a parameter with a default value. |

---

### Named Parameter

Function Parameters can be specified by name at the call site.

```C#
namedFn: (p: U8, p2: U16) =
    ...

namedFn(p = 42, p2 = 0x4242)    // ok, both named
namedFn(p2 = 0x4242, p = 42)    // ok, out of order, but named
namedFn(42, p2 = 0x4242)        // ok, p in order, rest named
namedFn(0x4242, p = 42)         // ok, unnamed is only one left
```

Arguments are a field list, see [Field Lists](structures.md#field-lists).

- A name matches a parameter by the [identifier rules](../lexical/identifiers.md#case-sensitivity): the first letter exactly, the other letters case insensitive. This also applies to the parameter names of imported .NET methods.
- A call through an `Fn` value cannot use names: the parameter names of a [function type](#function-type) are documentation only.
- A `Mut` or `Out` argument keeps its call-site marker: `fn(p = v^)` (see [Immutable Self](#immutable-self)).
- A `Params<T>` parameter can only be named with a single collection, spread: `varFunc(42, varP = ...arr)` (as in C#, where a named `params` argument takes the array).
- The parameter names are part of the public API: renaming a parameter breaks callers that use the name.

| .NET emits | .NET imports |
| -- | -- |
| Parameter names become the .NET parameter names: C# callers can use them as named arguments. Named arguments in Z# calls are matched to positions at compile time. | The parameter names of a .NET method can be used as names, matched by the Z# identifier rules. |

> TBD: A .NET parameter name can start with an upper case letter (`Value`), which a Z# parameter cannot. With the first letter matched exactly it is named `Value = 42`.

---

### Variable number of parameters

Use the `Params<T>` type for a variable number of parameters of type `T`. It is the last parameter. The values are passed as separate arguments. Use the spread operator `...` to pass an existing array or list.

```C#
varFunc: (p: U8, varP: Params<U8>) =
    ...

varFunc(42, 1, 2, 3)        // separate arguments
varFunc(42)                 // no extra arguments

arr := (1, 2, 3)
varFunc(42, ...arr)         // spread an existing array
```

For values of different types use `Params<Any>`:

```C#
varAny: (p: U8, varP: Params<Any>) =
    ...

varAny(42, 1, 3.14, "42")
```

| .NET emits | .NET imports |
| -- | -- |
| A `Params<T>` parameter becomes `params ReadOnlySpan<T>`. | Any .NET `params` parameter (array, span, interface or collection type) is a `Params<T>`. The compiler passes the matching collection: an array, a stack buffer for a span, or the concrete collection type. |

---

### Mutable Parameters

A parameter does not copy the instance. An immutable parameter gets read-only access to it. A `Mut` parameter gets the instance itself: the function can change it and the caller sees the change. The argument for a `Mut` parameter must be a mutable variable, and its type must be a mutable type (see [Structure Assignment](assignment.md#structure-assignment)).

```csharp
mutFn: (p: Mut<MyStruct>)
// shorter using type operators
mutFn: (p: MyStruct^)

mutFn(s^)       // ^: the call can change s (see Immutable Self)
```

This also holds for scalar values: `p: Mut<U8>` changes the caller's variable.

---

### Out and ByRef Parameters

```C#
// in parameter
fn: (p: U8) =
    ...
// ref (in/out) parameter: changes the caller's variable
fn: (p: Mut<U8>) =
    ...
// out parameter
fn: (p: Out<U8>) =
    ...

fn(x^)          // Mut and Out arguments are marked with ^ at the call site
```

`Ref` is only used to define reference-structs (see [Reference-structs](structures.md#reference-structs)), not for parameters.

| .NET emits | .NET imports |
| -- | -- |
| `Mut<T>` becomes a `ref` parameter for structures, `Out<T>` an `out` parameter, an immutable structure an `in` parameter. | A .NET `ref` parameter is a `Mut<T>`, an `out` parameter an `Out<T>`, an `in` parameter an immutable parameter. |

#### Out Parameter Call Styles

A function with `Out` parameters (Z# or imported .NET) can be called in several styles. The compiler maps each style to the real call.

| Style | Z# call | Available when |
| -- | -- | -- |
| Explicit | `ok := Int32.TryParse("42", i^)`, or declare `i` in the call: `i:=^` (see [Declare in a Call](variables.md#declare-in-a-call)) | Always. |
| Optional | `i := Int32.TryParse("42")` gives `i: I32?` | The function returns `Bool` and has `Out` parameters: the out values are only valid when it returns `true`. With several `Out` parameters the result is an optional anonymous structure: `{ value: I32, bytesConsumed: I32 }?`. |
| Structure | `ok, i := ...Int32.TryParse("42")` | Always: the return value (field `result`) and the out values (fields named after the parameters) as an anonymous structure. |

- A style that leaves out the `Out` arguments is not available when it matches the same call as another overload. Use the explicit style.
- `ref` parameters (`Mut<T>`) only have the explicit style.
- In the explicit style an out value can be discarded with `_`: `ok := Int32.TryParse("42", _)` (C# `out _`).

- Leaving out only some of the `Out` arguments is a compile error.

When the `Out` arguments are left out, the expected type of the result selects the style. Without an expected type it is Optional when available, otherwise Structure.

```csharp
ok, i := ...Int32.TryParse(s)                           // deconstruction: Structure
r: { result: Bool, value: I32 } = Int32.TryParse(s)     // anonymous structure: Structure
i: I32? = Int32.TryParse(s)                             // optional: Optional
i := Int32.TryParse(s)                                  // no expected type: Optional
q := Math.DivRem(a, b)                                  // no Bool return: Structure
fn(Int32.TryParse(s))                                   // the parameter type selects
fn(?Int32.TryParse(s))                                  // Optional, fn only called with a value
return Int32.TryParse(s)                                // the return type selects
```

| .NET emits | .NET imports |
| -- | -- |
| none: the styles are compile-time rewrites of the call; the function keeps its `out` parameters. | Every .NET method with `out` parameters can be called in these styles. |

---

### Illegal Parameter Types

A `Bool` argument says little about intent at the call site: `fn(true)`. A [compiler profile](../compiler/options.md) setting controls `Bool` function parameters. The setting is off by default.

```csharp
fn: (editable: Bool) =
    ...

fn(true)                // unnamed: ok; named: error
fn(editable = true)     // unnamed and named: ok
// notAllowed: the declaration of fn is an error
```

> TBD: Which functions the setting applies to: only exported (`#pub`) functions, as first explored, or all. The compiler profile setting also covers how to deal with .net imports.

| .NET emits | .NET imports |
| -- | -- |
| none: a compile-time check. The parameter is a `bool`; C# callers are not restricted. | Based on the compiler profile setting certain syntax is (not) allowed. |

---

### Parameter Arguments

> TBD

(Arguments would be at the calling site -invocation- not the function implementation side.)

Make a distinction in accessing parameters in the function implementation.

The goal is to separate parameter references from local variables (or captures).

```csharp
fn: (p: U8) -> Str =
    return Str(Args.p)      // local Args namespace?
    return Str(fn.p)        // nested inside function name(space)
```

---

### Parameter Containers

An anonymous structure or a structure can be spread into the arguments with `...` (see [Field Lists](structures.md#field-lists) and [Deconstructing Function Parameters](assignment.md#deconstructing-function-parameters)). The fields are matched to the parameters by name. Fields that the function has no parameter for are ignored. A parameter without a default value that no field covers is a compile error.

```csharp
fn: (p: U8, s: Str) =
    ...

// anonymous structure
a := { s = "42", p = 42 }
fn(...a)

// structure
MyStruct
    p: U8
    s: Str
    i: I64

s: MyStruct =
    ...

fn(...s)    // s.i is ignored
```

> A Dictionary or Hashtable cannot be spread: its keys are only known at runtime, and a spread is expanded at compile time.

A template accepts any structure that has the fields the function uses (see [Duck Typing](templates.md#duck-typing)).

```csharp
fn: <#A>(args: A) =
    x := args.param1
    y := args.param2

MyStruct
    param1: U8
    param2: Str
    other: I64

s := MyStruct
    ...

fn(s)       // A (MyStruct) must have param1 and param2 fields
```

| .NET emits | .NET imports |
| -- | -- |
| none: the spread is expanded at the call site. | See [Deconstructing Function Parameters](assignment.md#deconstructing-function-parameters). |

> TBD (nice to have): `fn.#parameters` is the parameters of a function as a compile-time type: the anonymous structure type of its parameters.
>
> - Pass it with a spread only: `fn(...p)`. A plain `fn(p)` would mean a function with one parameter of that type.
> - The compiler unpacks it at the call site: no overload is generated.
> - Each overload has its own parameter type. On an overloaded name the expected type selects the overload, as with `f: Fn<(U8)> = fn`.
> - Being a type, it can be filled from another object with `<=`: `p: fn.#parameters <= obj`.

```csharp
fn: (p: U8, s: Str) =
    ...

p: fn.#parameters = { p = 42, s = "42" }
fn(...p)        // fn(42, "42")
```

Perhaps a 'service' function type uses this principle but calls it a 'message' (like gRPC). Would also return a message in that case. Implementation could be gRPC for interop.

---

### Parameter Validation

Some types could have default validations without the code having to explicitly ask for it. These validations are not implicit because they are suggested in the code, just not explicitly stated.

- `null` (interop): automatically validate not-null based on ref-nullability.
- `Enum` (interop): validate standard .NET Enum values to lie inside the defined range.
- more?

Parameters are validated with rules, the same mechanism as [Field Validation](structures.md#field-validation): a line starting with `#` is a rule.

```csharp
fn: (p1: U8, p2: Str) -> Bool =
    # p1 =< 42
    # p2.Length < 100
    ...
```

The compiler generates a validation function with the same parameters. It is called before the function body runs, and callers can call it themselves. A failed rule is an `Error`.

| .NET emits | .NET imports |
| -- | -- |
| A validation method with the same parameters (same accessibility as the function), called at the start of the method. | n/a |

## Return values

Returning multiple values from a function is only possible using a (custom) structure type or a tuple/anonymous structure.

```csharp
MyStruct
    field1: U8
    field2: U16

// use an explicit struct for retval
MyFunc: (p: U8, p2: U16) -> MyStruct =
    return { field1 = p, field2 = p2 }
```

```csharp
// use an anonymous structure for retval
MyFunc: (p: U8, p2: U16) -> { field1: U8, field2: U16 } =
    return { field1 = p, field2 = p2 }

// unnamed return fields
MyFunc: (p: U8, p2: U16) -> { U8, U16 } =
    return { p, p2 }
```

The caller has to handle the return value. There is syntax to explicitly ignore the return value.

```C#
retFunc: () -> Bool =
    ...

b := retFunc()       // ok, retval caught
retFunc()           // error! uncaught retval

_ := retFunc()      // ok, explicitly not interested in retval
```

An override can return a more derived type than the function it overrides (covariant return type). Overloading on the return type alone is not possible.

Return values are named with an anonymous structure: the names are for the caller (field access and deconstruction).

```csharp
divide: (a: U8, b: U8) -> { quotient: U8, remainder: U8 } =
    return { quotient = a / b, remainder = a % b }

r := divide(7, 2)           // r.quotient, r.remainder
q, rem := ...divide(7, 2)   // deconstruction
```

| .NET emits | .NET imports |
| -- | -- |
| A single value is the return type. An anonymous structure becomes a `ValueTuple` with its field names recorded (`TupleElementNamesAttribute`). `Void` becomes `void`. An override can return a more derived type (C# covariant return). | A `void` method returns `Void`. A `ValueTuple` return is an anonymous structure. |

---

### Error

The return type of a function can contain an error `Err<T>`, Refer to [Errors](errors.md) for more details.

---

### Optional

The return type of a function can be optional `Opt<T>`. Refer to [Optional](optional.md) for more details.

---

### Void

`Void` means "no value", the same as .NET `void`. A function without a return type returns `Void`; `-> Void` may be written explicitly.

```csharp
MyFn: (p: U8) =             // returns Void
    ...
MyFn: (p: U8) -> Void =     // same
    ...

v := MyFn(42)               // error: no value
```

`Void` cannot be used as the type of a variable, parameter or field, or in a union.

---

## Function Overloads

Function overloading means that there are multiple functions with the same name but different parameter types. Overloading on the return type alone is not possible. The compiler picks the best fit for what overloaded function is actually called.

```csharp
fn: ()
fn: (p: U8)
fn: (p: U8, s: Str) -> Bool
```

Self/Type-bound functions can also be overloaded - by type and/or by parameters.

```csharp
fn: (self: Struct1)
fn: (self: Struct1, p: U8)
fn: (self: Struct2, p: U8)
```

[Type Constructor functions](./types.md#Type-Constructors) can also be overloaded.

The compiler resolves a call to one overload:

1. The argument types must match exactly; there are no implicit conversions. A derived type or an implemented interface also matches.
2. The most specific overload wins: a derived reference-struct before its base, a concrete type before an interface, a plain type (`T`) before an optional (`T?`) or error (`T!`) type.
3. A non-template overload wins over a template.
4. A `#` overload wins for compile-time constant arguments (see [Non-Type Template Parameters](templates.md#non-type-template-parameters)).
5. Named arguments must exist in the overload.
6. Anything ambiguous is a compile error. That includes overloads that only differ in `Mut` / `Out` parameters, and default parameter values that make two overloads match the same call.

```csharp
fn: (p: U8) =
    ...
fn: (p: U8, s: Str = "") =
    ...

fn(42)          // error: ambiguous
```

An overloaded function name used as a value needs the expected type to select one overload.

```csharp
f := fn                     // error: ambiguous
f: Fn<(U8)> = fn            // ok: fn(p: U8)
```

> TBD: Overloads of [custom data types](types.md#custom-data-types) (`fn: (a: Age)` and `fn: (u: U8)`) collide in .NET when a custom data type is emitted as its primitive .NET type. Decide with the custom data type emit.

An overload set can be composed from existing functions: an [alias](#function-aliases) for a list of functions. It is resolved at compile time and not emitted.

```csharp
intToString: (i: I32) -> Str =
    ...
boolToString: (b: Bool) -> Str =
    ...

toString = (intToString, boolToString)

s := toString(42)        // intToString
s := toString(true)      // boolToString
```

- The list is the complete overload set: the alias name is undeclared, so no other function can have that name in the module.
- An overloaded function in the list adds all its overloads.
- Two functions in the list with the same parameter types are a compile error at the alias.
- An imported name that is the same as the alias is a name collision (resolve it with [use aliasing](../modules/use.md#aliasing)).
- `toString := (intToString, boolToString)` is not an overload set: `:=` declares a variable (an array of functions).

| .NET emits | .NET imports |
| -- | -- |
| Overloads become .NET method overloads with the same name: module functions in the module's static class, self-bound functions on the type (or as extension methods), type constructors as constructors. | .NET overloads are Z# overloads. Overloads that differ only in `ref` / `out` / `in` are distinguished by `^`; when that is ambiguous it is a compile error. |

---

## Function Type

A function type describes the signature of a function: `Fn<(parameter-types) -> return-type>`. It is the type of a variable, field or parameter that holds a function.

```csharp
Fn<(U8) -> Str>         // one parameter, returns Str
Fn<(p: U8) -> Bool>     // parameter names are allowed (documentation only)
Fn<(Str, U8)>           // no return value
Fn<()>                  // no parameters, no return value
```

- Parameter names are documentation only: the type is positional (like [anonymous structures](structures.md#anonymous-structures)). `Fn<(p: U8) -> Bool>` and `Fn<(x: U8) -> Bool>` are the same type.
- A function type has no type parameters of its own (.NET delegates cannot be generic). A template or generic function is a value only after instantiation: `f := fnT<I32>` (see [Pre-Instantiation](templates.md#pre-instantiation)). The compile-time function type is [`MetaFn<...>`](../compiler/meta.md#meta-types), with the same notation.
- A [function interface](interfaces.md#function-interface) is a named function type; `Fn<...>` is the anonymous one. A function fits both when the signature matches.
- `Fn<...>` takes a signature or a named function type: a function interface (`Fn<Handler>`) or a member reference to a function (`Fn<#Shape<Circle>.area>`).
- A bare signature or function interface after the `:` declares a function; `Fn<...>` holds a function value (variable, field, parameter). A bare function interface as a parameter type is a compile error, like a bare signature.

```csharp
Handler: (sender: Object, args: EventArgs) = _     // function interface

onClick: Handler =              // declares a function that implements Handler
    ...
h: Fn<Handler> = onClick        // a variable holding a function
subscribe: (handler: Fn<Handler>) =
    ...
```

- A name for a function type is a type alias (module level): `Predicate = Fn<(U8) -> Bool>`.

| .NET emits | .NET imports |
| -- | -- |
| `Fn<(A, B) -> R>` becomes `Func<A, B, R>`, without a return value `Action<A, B>`. With `Mut` / `Out` / `in` parameters or more than 16 parameters a delegate type is generated. `Fn<X>` with a function interface becomes that delegate type itself (no wrapper). | `Func` / `Action` are `Fn<...>`; other delegate types are function interfaces. |

> TBD: Assigning across delegate types with the same signature: an `Fn<(Object, EventArgs)>` value (an `Action`) assigned to `Fn<EventHandler>`. .NET does not allow it; the compiler could wrap it (`new EventHandler(f.Invoke)`, an allocation), as Z# matches functions by signature.

---

## Function Aliases

A new name can be assigned to an existing function, called an alias.

```csharp
fn: (p: U8) =
    ...
aliasFn = fn

// calls fn(42)
aliasFn(42)
```

Aliases are syntactic sugar that are resolved at compile time. Aliases are declared at module level only, not inside code blocks or function bodies (there `x = y` is an assignment).

---

## Expression Body Functions

The body follows the `=` on the same line: the same syntax as a block body.

```csharp
add: (x: U8, y: U8) -> U16 = x + y
// return type is inferred
add: (x: U8, y: U8) = x + y

a := add(42, 101)
```

> TBD: Allow more complex expressions?

```csharp
// return type is inferred
add: (x: U8, y: U8) =
    if x > y
        return -(x + y)
    return x + y
```

This suggests that a code block (function body) is also an expression...?

---

## Type Bound (Self)

Using the `self` keyword as the (name of the) first parameter, a function can be bound to a type. In this example the function is bound to (a pointer to) the MyStruct type.

Dot-call syntax is not limited to `self`: any function can be called with dot-syntax on its first parameter (`42.fn()` is `fn(42)`). `self` is about _binding_: implementing (object) interfaces, overload resolution on the type of the instance and how the function is generated for .NET (class method or extension method).

```C#
boundFn: (self: MyStruct) =
    ...

s : MyStruct =
    ...

s.boundFn()
boundFn(s)
```

| .NET emits | .NET imports |
| -- | -- |
| A self-bound function is a member method of the type when the type is compiled in the same project. Otherwise it is an extension method. A `self: T?` function is an extension method on `Nullable<T>` (or the nullable reference). | Instance methods and extension methods of .NET types are self-bound functions, including extension methods on `Nullable<T>` (a `self: T?`). |

---

### Self Type Conversion

When calling a bound function, the `self` parameter can be used as an 'object' using a dot-notation or simply passed as a first parameter. There are no implicit conversions; the variable is matched to the `self` type as follows:

1. A variable of type `T` passes to `self: T`: read-only access, no copy.
2. `self: Mut<T>` needs a mutable variable of a mutable type, with the `^` marker at the call site: `s^.fn()` (see [Immutable Self](#immutable-self)).
3. A mutable variable passes to an immutable `self`: a read-only view.
4. An optional variable (`T?`) passes to `self: T?`. For `self: T` it never passes implicitly: use safe navigation `s?.fn()` or the optional call `?fn(s)`, the result is `R?` (see [Optional Parameters](#optional-parameters)). As with optional parameters, `?.` also skips a `self: T?` function instead of passing Nothing.

```csharp
boundFn: (self: MyStruct) -> Opt<MyStruct> =
    ...

s := MyStruct
    ...

_ := s?.boundFn()?.boundFn()    // safe navigation over multiple calls
```

The `self` parameter can be optional: the function is called on a value or on Nothing.

```csharp
orZero: (self: U8?) -> U8 =
    return self ?? 0

v: U8? = _
n := v.orZero()         // 0: called with Nothing
m := v?.orZero()        // m: U8?, Nothing: the call is skipped
k := 42.orZero()        // 42: a plain value passes to an optional self
```

The `self` parameter can be an error value (`T!`): the function is called on a value or on an error. An error variable passes to `self: T!`. For `self: T` no syntax is needed: an unmatched error result is used as `T` and the error propagates (see [Automatic Propagation](errors.md#automatic-propagation)).

```csharp
logIfError: (self: U8!) -> U8 =
    return match self
        n: U8 -> n
        err: Error ->
            log(err)
            0

r: U8! = couldWork()
n := r.logIfError()         // called with the value or the error
m := couldWork().double()   // double: (self: U8); an error propagates (the caller must be '!')
```

Any type can be used, for instance Enum types:

```C#
isMagicValue: (self: MyEnum) -> Bool =
    return self = MyEnum.MagicValue

e := MyEnum.MagicValue

b := e.isMagicValue()        // true
```

---

### Immutable Self

A function can publish its 'const-ness' by using an immutable self type.

```csharp
// this function will not change (the content of) self
constFn: (self: MyStruct, p: U8) -> Str       // immutable is default

// this function will change (the content of) self
nonConstFn: (self: Mut<MyStruct>, p: U8) -> Str   // Mut<>
```

A function that does not change self - or any other param for that matter - cannot call any other function on that parameter that DOES change its value. const-functions can only call other const-functions.

A call that can change an argument shows it at the call site with a postfix `^` on the variable: for `Mut` and `Out` parameters, including `self`. In a chain the `^` is only on the root.

```csharp
constFn: (self: MyStruct, p: U8) -> Str =
    ...
nonConstFn: (self: Mut<MyStruct>, p: U8) -> Str =
    ...

s :=^ MyStruct
    ...

a := s.constFn(42)          // does not change s
b := s^.nonConstFn(42)      // changes s
s^.fn1().fn2()              // only on the root
```

The marker is required by default. A [compiler profile](../compiler/options.md) setting can make it optional; the setting also applies to calls to imported .NET methods.

| .NET emits | .NET imports |
| -- | -- |
| The `^` is not emitted: the call always uses `ref` / `out` correctly. | Arguments for .NET `ref` / `out` parameters take the `^` (subject to the same compiler profile setting). |

---

### Bound Function Extensions

Attaching existing functions to a struct.

```csharp
Struct1
    fld1: U8
// stand alone fn
fn: (p: U8) -> U8 =
    ...
// expression body syntax for inline bound function
fnStruct: (self: Struct1) = fn(self.fld1)

s: Struct1
    ...

// calls fn(s.fld1)
x := s.fnStruct()
```

See [Type Bound (Self)](#type-bound-self) for how self-bound functions are emitted.

---

### Overriding Self Bound Functions

Only the functions of an `Open` reference-struct can be overridden (structures cannot be derived from). A self-bound function is not virtual by default: it must be marked as overridable (virtual), or as abstract (no implementation: the derived reference-struct must implement it).

A derived reference-struct overrides a function by declaring a self-bound function with the same name and parameters (names and types; default values can differ) for its own type. Calling a function that is not virtual on a derived instance calls the base implementation (resolved at compile time).

A function is virtual when its `self` is marked `Open`, the same marker that opens a type. An abstract function is a virtual function without a body (`= _`). A reference-struct with an abstract function is abstract: it cannot be created.

```csharp
Shape: Open<Ref>
    name: Str

area: (self: Open<Shape>) -> F64 =      // virtual: can be overridden
    return 0
draw: (self: Open<Shape>) = _           // abstract: Shape is abstract

Circle: Open<Shape>                     // open: can be derived from
    radius: F64

area: (self: Circle) -> F64 =           // override, closed (sealed)
    return 3.14 * self.radius * self.radius
draw: (self: Open<Circle>) =            // implements the abstract function, stays open
    Shape.draw(self)                    // error: abstract, no base implementation
```

- An override matches implicitly: a function with the same name and parameters on the derived type.
- An override is closed (sealed), like a type is closed by default. An override that can be overridden again marks its `self` with `Open` again.
- Declaring a function with the same name and parameters as a base function that is not virtual (hiding, C# `new`) is a compile error in Z# code. Imported .NET types can have hidden members.
- The base implementation is called with the function name qualified by the direct base type, passing `self`: `Shape.area(self)`. When the direct base type has no implementation of its own, the nearest one up the hierarchy is called. Only the direct base type is allowed (skipping a base type is a compile error), and only on `self` in a function of the derived type.

```csharp
area: (self: Open<Circle>) -> F64 =
    base := Shape.area(self)            // calls area of Shape
    ...
```

> TBD: An explicit override marker (instead of matching implicitly), and allowing hiding (C# `new`) in Z# code.

| .NET emits | .NET imports |
| -- | -- |
| A virtual function becomes a `virtual` method, an abstract function an `abstract` method (the reference-struct becomes `abstract`), an override a `sealed override` method (`override` with an `Open` self). Other self-bound functions are non-virtual methods. `Shape.area(self)` becomes `base.area()`. | `virtual` and `abstract` methods of an open .NET class can be overridden. All C# variations: see [Inheritance and Virtual Members](../interop/zsharp.md#inheritance-and-virtual-members). |

---

## Type Functions

A type function lives in the namespace of a type. It has no `self` parameter. It is declared at module level, outside the type block (inside the block it would read as a field).

```csharp
MyStruct
    ...

MyStruct.Fn: (p: U8) -> Bool =
    ...

// call
b := MyStruct.Fn(42)
```

Access follows the same rules as other module functions. A type function of a template type is declared as `MyStruct<T>.Fn`.

| .NET emits | .NET imports |
| -- | -- |
| A static method of the type when the type is compiled in the same project. Otherwise a C# 14 static extension member. | A .NET static method is a type function: `Console.WriteLine("")`. A static factory method is called by name: `Class.Create(...)`. |

---

## Type Constructor and Conversion Functions

A function with the same name as a (struct) type is considered a Type Constructor function. A conversion function is considered a variation of a type construction function.

The return type of the function is the type being constructed. A Type constructor or conversion function can have any number of parameters of any type including the type being constructed (which makes it a copy-constructor).

If both the return type as well as the first parameter type are the same and immutable, the constructor function will be called whenever the 'with' syntax is encountered for that immutable type. See [Immutable Types](types.md#Immutable-Types).
If multiple overloads exist, standard overload resolution is applied to choose the correct function to call.

More information on [Type Constructors](types.md#Type-Constructors) and [Conversions](conversions.md).

```csharp
// default ctor
MyType: () -> MyType
// ctor with params
MyType: (p: U8) -> MyType
// ctor enable deriving a type
MyType: (self: MyType)
// 'with' syntax support
MyType: (self: MyType, merge: Opt<MyType>) -> MyType
MyType: (self: MyType, merge: Mut<Opt<MyType>>) -> MyType
// conversion
ThatType: (self: MyType) -> ThatType
ThatType: (self: MyType, p: U8) -> ThatType
```

| .NET emits | .NET imports |
| -- | -- |
| A type constructor becomes a static factory method `Create` (overloads keep the name). A conversion function becomes a [type function](#type-functions) `From` on the target type: a static method when the target type is in the same project, otherwise a C# 14 static extension member. The instance is created with object initializers (`init`). A derived reference-struct gets constructors that pass the base constructor parameters on (`: base(...)`); the base constructors it needs are `protected`, other generated constructors are `private`. A structure always has a public parameterless constructor in .NET. | A .NET constructor is a type constructor function: `Struct<Str, U8>(42)`. A static factory method is a [type function](#type-functions), called by name: `Class.Create(...)`. |

---

## Infix Functions

A function that complies with specific requirements can be used in 'infix' notation, that is: in between its arguments.

An infix function:

- must have a `self` parameter
- must have exactly one addition parameter
- must have a return type

```csharp
plus: (self: U8, p: U8) -> U16 =
    return self + p

a := 42
x := a plus 101      // infix
x := a.plus(101)     // bound
x := plus(a, 101)    // flat

// chain
x := a plus 101 plus 12 plus 97 plus 4
```

Also valid

```csharp
plus: (self: U8, arr: Array<U8>) -> U16 =
    ...

a := 42
x := a plus (101, 12, 97, 4)     // array param
```

Note that this is different from the poor-mans property syntax where a getter has only a `self` parameter and a return type and a setter has a `self` and one parameter but no return type.

---

## Local Functions and Types

A local function is a function that is defined inside another function and is local to that scope - it cannot be used (seen) outside the function its defined in.

In other aspects they are no different from other functions.

```csharp
MyFunc: () -> U8 =
    LocalFun: (p: U8) -> U8 =
        return p << 1

    return LocalFun(42)
```

Local variables (or function parameters) can be captured by local functions using the capture `| |` syntax.

```csharp
OuterFn: (p: U8) =
    localFn: (c: U8) -> Bool = |p|
        return p = c

    if localFn(42)  // use
        ...
```

Local Functions can be declared at the end of the containing function. It is not allowed to declare local functions inside local functions.

Local Types are types (Enums, Structs etc.) declared in the local scope of the function and are invisible outside of that function scope. A local type is never public.

> The syntax for all local declarations is exactly the same as for other declarations.

```csharp
fn: () =
    MyLocalType
        fld1: U8
        fld2: Str

    lt = MyLocalType
        fld1 = 42
        fld2 = "42"
    
    ...
```

---

## Lambdas

A lambda is a nameless function declared inline at the place where it is used, usually as an argument for a parameter of a [function type](#function-type).

It follows the same makeup as a normal function except that there is no function name, and `=>` separates the parameters from the body (`->` is the return type).

```csharp
ForEach: <T>(self: Array<T>, fn: Fn<(T, U8)>) = ...

// a function works
arr.ForEach(myCallback)
// a lambda
arr.ForEach((v, i) => log("At {i}: {v}"))

// explicit parameter and return types
filter((p: U8) -> Bool => p > 42)

// captures follow the '=>', as they follow the '=' of a function
x := 42
filter((p) => |x| p = x)

// use indent for multiple lines
filter((p) =>
    y := p * 2
    return y > x
)
```

A lambda cannot call itself: the variable it is assigned to does not exist yet when the lambda is created. Use a named (local) function instead.

```csharp
f := (n: U8) -> U8 => n * f(n - 1)      // error: f is not defined yet
```

| .NET emits | .NET imports |
| -- | -- |
| A C# lambda (a delegate of the parameter's function type). | n/a |

Use short syntax when single parameter:

```csharp
Person
    Name: Str
    Age: U8

list: Array<Person> = (...)

// use '_' discard as replacement for parameter (name)?
list.Select _.Name
// return tuple
list.Select { _.Name, _.Age }
```

---

> We cannot use lambda's to make an anonymous 'object' like in JavaScript at this point. Do we want that?

```JS
return
    {
        fn1 = () => blabla
    };
```

---

## Coroutines

Coroutines are functions that execute in parts. A different part is executed each time the function is called.

The `yield` keyword indicates that a part in the function code has finished and the function should be exited. When the function is called next, execution will begin right after the yield statement that exited it last time.

The `return` keyword works as normal and also resets the state of the coroutine. The next call to the function will start from the beginning.

There are three (four) types of coroutines in respect to the function return value.

```C#
// multiple calls, no result
coroutine: (p: U8) =
    yield
    yield
    yield
    return  // optional

// multiple calls, one result
coroutine: (p: U8) -> U16? =
    yield _
    yield _
    yield _
    return p << 12

// multiple calls each with result
coroutine: (p: U8) -> IEnumerable<U16> =
    yield p
    yield p << 4
    yield p << 8
    return p << 12  // optional

// single call with multiple results
coroutine: (p: U8) -> IEnumerable<U16> =
    yield p
    yield p << 4
    yield p << 8
    return p << 12  // optional

```

> `.NET`: C# only supports the last option.

The Coroutine state is kept in hidden a parameter at the call site. It is needed for the correct function of the coroutine but does not show in its declaration.

> Do we need syntax to clearly identify a coroutine?

> What happens when calling the same co-routine (state) with different parameter values?

```csharp
coroutine: (state: Ptr, p: U8) // hidden state param

i :=^ 42            // mutable
s1 := 0             // (hidden) coroutine call state at call site
loop (0..3)
    coroutine(s1.Ptr(), i)     // ref, yield/return updates state
    i = i + 2
```

```csharp
// multiple coroutines
s1 := 0
s2 := 0
loop (0..3)
    coroutine(s1.Ptr(), 42)
    otherCoroutine(s2.Ptr(), 42)
```

> Do we implement co-routines with capture (as an object) that captures the parameters -so the can't change between calls- and maintains its execution state...?

Coroutines should be lazily evaluated. This should work and only execute the code inside the while loop when the next call to the coroutine is made.

```csharp
allInts: () -> IEnumerable<I32> =
    i = 0
    while i < I32.#max
        yield i
        i += 1
```

The state of the function is captured (closure) specific to each call-site.

---

## Event Handlers

> TBD: Events get language support: declaring an event (emitted as a .NET `event`) and using imported .NET events (subscribe and unsubscribe, `button.Click += handler` in C#). The ideas below are explorations.

The standard library could provide a function interface for general event handling.

Example progress reporting with event callback:

```csharp
IntPercent: U8
    # value = (0..101)   // 0-100
ProgressEventArg
    progress: IntPercent
ProgressEvent<T>: (self: T, arg: ProgressEventArg) = _

// use
reportProgress: <#T>(self: T, progressEvent: Fn<ProgressEvent<T>>) =
    progress = current * 100 / total
    progressEvent(self, progress)
```

> `.NET`: delegates and events?

In `.NET` a `delegate` is an encapsulation of a function pointer with an optional object (this) reference.
An `event` is a list of registered `delegate`s that all will be called when the event is raised.

```csharp
// .NET 'event' represented as a type
Event<T>

// function pointer to 'handler(any: Any, args: EventArgs)'
Delegate = Fn<(Any, EventArgs)>
event = Event<Delegate>

event.Add(ptrToHandler)
event.Raise(any, args)
event.Remove(ptrToHandler)
```

> TBD:

Perhaps a Reactive approach would be a nice solution for handling events in general?

Use RX.NET?

```csharp
// eventSource is an object that produces new data
eventSource.Subscribe(eventHandler)
    .where(...)

```

---

## Weak Functions

Weak functions are function declarations that allows external code to implement the function. It is a forward declaration that does not needs to be resolved.

If the weak function cannot be resolved it and its call sites are removed without compile errors.

.NET/C# calls this partial methods and has a whole bunch of restrictions on them (some have been lifted in C#9.0).

```csharp
weakFn: () = _

// not implemented => removed
weakFn()
```

```csharp
weakFn: () = _

// implementation
weakFn: () =
    return

// implemented => called
weakFn()
```

> There is no difference between a function declaration (ending in `_`) and a weak function definition. How do we distinct between weak functions and undefined function (references)?

---

## Operator Functions

All operators are implemented as functions. The operator is an (implicit) alias for the actual function.
The compiler supplies a set of standard implementations for common operators on common types.
All operator functions will be tested by the compiler if they confirm to the correct operator rules.

For the recommended function names and which operators can be overloaded, see [Operators](../lexical/operators.md#operator-functions).

Any type can implement an operator function: a regular function tagged with the `[[Operator]]` decorator and the operator symbol. The name of the function is free.

```csharp
[[Operator("symbol")]]
name: (self, other) -> ret
```

- `self`: the left operand. A function with only a `self` parameter implements a prefix operator.
- `other`: the right operand. Overload resolution first matches on the type of `self`, then on the exact type of `other` (if available). If the type is an `Array<T>` it can be passed multiple values at once, for syntax like `a += (1, 42, 101)`.
- `ret`: the result type. Usually the same type as `self`, but it can be different; the compiler respects it for further processing. For comparison and logical operators the result type is always `Bool`.

```csharp
// must follow the infix function rules.
[[Operator(">>|")]]
MyWeirdOperator: <T>(self: T, other: T) -> T =
    ...

a := 42
x := a >>| 101              // calls MyWeirdOperator
y := a.MyWeirdOperator(101) // operator functions can also be called directly

// prefix operator: only a self parameter
[[Operator("-")]]
MyUnaryOperator: <T>(self: T) -> T

// TBD: ternary operators?
[[Operator(">>|", "|<<")]]
MyTernaryOperator: <T>(self: T, other: T, third: T) -> T
```

The code decorators for operators also provide information on the operator laws. See [Operator overloads](../compiler/checked.md#operator-overloads).

Custom types compare by value out of the box: `=` compares the fields, unless the type is an identity object (see [Equality](structures.md#equality)).

---

### Custom operators

> Can custom operators be implemented? (like in F#)

```csharp
// .>>. is the operator. '' used to escape the chars.
''.>>.'': <T>(left: T, right: T) -> T =
    ...
```

Note: the `[[Operator]]` decorator can bind any symbol (`[[Operator(".>>.")]]`, see [Operator Functions](#operator-functions)): a quoted name is not needed for that.

> How are the operator rules identified the compiler checks implementations for? We could have some decorators for common operator behaviors.

---

## Top-Level Functions

Any function can be executed as a module is first accessed by placing the call at the top-level (scope) in a module file.

Code in the top-level (scope) will be executed in order of appearance (top to bottom). This code is placed in a static C# constructor for the module type.

```csharp
#module MyMod

x := 42
// will be called at first access
initFn(x)

initFn: (p: U8) =
    ...
```

---

## Compile-time Functions

Allows the function call and execution to take place only at compile time. The function will not be part of the binary.

```csharp
// # => compile time function (not in binary)
#compileTimeFn: () -> U8 =
    return 42

// use
a := compileTimeFn()
// results in (in binary)
// a = 42
```

A call to a compile-time function needs no `#`: it can only run at compile time. A runtime function is called at compile time with a `#` before its name: `#runtimeFn(42)`.

The result must be expressible as a C# literal when it is used in runtime code (see [Compile-time Results](../compiler/meta.md#compile-time-results)).

See also [Compile-time Evaluation](../compiler/meta.md#compile-time-evaluation)

---

## Generator Functions

> TBD: This entire section. A generator function needs a 'language' to direct the compiler what to emit: a sub-language in the programming language, possibly with a compiler object model (AST or similar) supplied to language macros.

A function that can be called to generate simple string based code at compile time. Use extensions to generate code using the compiler AST.

```csharp
#genFn: <#T>(c: U8) =    // as template
    // use '#' to indicate use of a template param
    // use a special '#<<' syntax?
    #<< Stub#T : #T
    #<$ Stub#T : #T
    loop c
        #<<     fld#c: Str
    // or a compiler pragma?
    #gen Stub#T : #T
    loop c
        #gen     fld#c: Str
    
    // implicit return value?

// function returns generated text?
txt := #genFn<MyStruct>(2)
// StubMyStruct : MyStruct
//     fld1: Str
//     fld2: Str
```

> Note: `Stub#T` and `fld#c` (an attached `#` that pastes a name together) are exploratory. Elsewhere an attached `X#y` is invalid: compile-time attributes are written `X.#y` (see [Symbols](../lexical/symbols.md#-compile-time)).

These functions only run during the build and therefor need some orchestration. Perhaps extend the syntax in the [assembly](../modules/assembly.md) file, although the generator functions should be run before build composition in order to include their output.

Some compiler functions to manipulate files would come in handy.

> A generator function (flavor) that uses Linq Expressions to generate code at runtime?

> Collides with [Compile-time Results](../compiler/meta.md#compile-time-results) (decided): a function value is not a C# literal. It could work like a [code template parameter](templates.md#code-template-parameters-inlining): the lambda is copied into the runtime code.

Allow a compile time function to return a lambda that is used at runtime.
This would enable to build (at compile time) a list work to do at runtime.
Not sure how this will work technically.

```csharp
#compileTimeFn: () -> Fn<() -> U8> =
    return () => 42

fn := compileTimeFn()
a := fn()    // 42
```

---

## Asynchronous Functions

> `.NET` compatibility for async/await.

Use `Async<T>` as return type to indicate an `async` function (state machine). `Async` is `Async<Void>`. `Async<T>` is syntactic sugar for the C# `async` keyword and the `Task<T>` return type, together with implicit `await`.

Inside an async function, a call to a function that returns `Async<T>` or `Task<T>` is awaited implicitly, unless the expected type is `Task<T>`: then the task itself is kept (started, not awaited). The same goes for `Async` and `Task` (no payload).

A function with a `Task<T>` or a normal `T` return type is a sync function: its calls to async functions are not awaited.

> All async functions MUST have a `CancellationToken` parameter.

```csharp
// C#: async Task<Byte> fnAsync()
fnAsync: () -> Async<U8> =
    x := workAsync()            // awaited (implicit)
    return x + 42

fnAsync: () -> Async<U8> =
    x: U8 = workAsync()         // awaited (implicit)
    return x + 42

// passing a task on, without an async state machine
fnAsync: () -> Task<U8> =
    return workAsync(42)        // not awaited

// in a sync function an async call is not awaited
syncFn: () -> U8 =
    return asyncFn(42)          // error: Task<U8> is not U8
```

A task that is kept in a `Task<T>` variable is awaited explicitly, inside an async function (in a sync function both are an error):

- A conversion to its result type: `U8(t)`.
- An expected type: `x: U8 = t`.

A capture awaits all the tasks it names on entry (`Task.WhenAll`) and collects their exceptions. Inside the capture the names are still tasks: their results are taken with a conversion or an expected type, which returns at once.

```csharp
fnAsync: () -> Async<U8> =
    t: Task<U8> = workAsync()   // started, not awaited
    // do other work
    x: U8 = t                   // awaited (expected type)
    return x + 42

fnAsync: () -> Async<U8> =
    t: Task<U8> = workAsync()
    // do other work
    return U8(t) + 42           // awaited (conversion)

// multiple tasks in parallel
fnAsync: () -> Async<U8> =
    t1: Task<U8> = work1Async()
    t2: Task<U8> = work2Async()
    |t1, t2|                    // Task.WhenAll
        return U8(t1) + U8(t2)  // t1, t2 are completed tasks
```

> We may decide to create a generic (template) `Result<T>(Task<T>)` function that can handle any type, if the standard conversion function syntax cannot handle error and/or option wrapped types.

Awaiting a failed task is an exception, an `Err` result is an error: they live beside each other, as everywhere (see [Errors](errors.md)). Unhandled they propagate; a `match` on the await handles either.

```csharp
// workAsync: () -> Async<U8!>
fnAsync: () -> Async<U8> =
    return match workAsync()        // awaited
        n: U8 -> n
        e: Error -> 0               // an Err result of workAsync
        ex: TimeoutException -> 0   // the task failed

fnAsync: () -> Async<U8> =
    t: Task<U8> = otherAsync()
    // do other work
    return match U8(t)              // awaited
        n: U8 -> n
        ex: TimeoutException -> 0   // the task failed
```

When a task failed, the capture throws on entry, after all tasks have completed: the first exception, as `await Task.WhenAll` does. The other tasks keep their own exception. For fine-grained control, await the `Task<T>` variables one by one, each with its own `match`.

```csharp
// async functions
asyncFn1: (p: U8) -> Task<Str> =
    ...
asyncFn2: () -> Task =
    ...
asyncFn3: (s: Str) -> Task<Bool> =
    ...

// run in parallel (using lambda's)
result = InvokeAsync(() => asyncFn1(42), asyncFn2, () => asyncFn3("42"))
r1, _, r3 := ...result // deconstruct result

// run in parallel and collect the results
r1, _, r3 :=>> (asyncFn1(42), asyncFn2(), asyncFn3("42"))
rs :=>> (asyncFn1(42), asyncFn3("42"))     // a single target: a tuple of the results
```

Only async calls can be used with `=>>`: a call that is not async is a compile error (see [Parallel Operators](../lexical/operators.md#parallel-operators)).

> `IAsyncEnumerable<T>` does not use a `Task<T>` as a return value: `public async IAsyncEnumerable<string> GetNamesAsync()`

---

### Async Task Cancellation

Use normal .NET `CancellationToken`.

But can we find a way to pass the cancellation token down the call hierarchy without having to specify it explicitly?

```csharp
task: (p: U8, s: Str, c: CancellationToken) -> Async =
    // exit condition ...
    |use c|
        // c passed as CancellationToken
        task(p, s)

cts := CancellationTokenSource

|use cts.Token|
    // passed as CancellationToken
    task(42, "42");
```

---

## Function Traits

> TBD

Function 'traits' that are part of the Function Type.

- Thread safe / Single threaded
- Pure function (no side effects)
- Recursive function
- Async (expressed in the return type)
- Blocking / non-blocking (Async/co-routine)
- Constant / Immutable self (expressed in the self parameter)
- Generic
- Dynamic (for Types mainly?)
- Static blueprint: a collection of types and functions that defines an architectural interface.

Are Template and/or Generic parameters part of the Function Type?
Template params => no, Generic params => yes.

Type (and in some cases Function) traits can also be used to constraint template (and generic) parameters.

Adding custom traits to a function (and Type) and requiring specific traits in functions could setup a nice guidance framework for writing code / libraries.

```csharp
// trait definition syntax: TBD

// Step trait definition
Step: Trait
    #Async  // a step must be async

// Workflow trait definition
Workflow: Trait
    #Async
    // how to indicate own traits (Async)
    // and code-content traits (Step)??
    #Step       // requiring Step trait

// random function, without traits
fn: (s: Str) -> Async

// step function
[[Step]]
sp: (s: Str) -> Async =
    ...

// workflow function
[[Workflow]]
wf: (p: U8) -> Async<Bool> =
    sp(p.Str())
    fn(p.Str())     // Error! Required 'Step' trait not present.
```

```csharp
[[Workflow]]
wfError: (p: U8) -> Bool =   // Error! Workflow trait requires 'Async'
    ...
```

Can traits be taken further? Research C++ concepts.

Defining traits also declare on what type of syntax element they can be applied to (multiple).

- Type
- Struct
    - Field
- Enum
    - Option (Field)
- Function
    - Template/Generic Parameter
    - Parameter
    - Return Type

> Is there a Z# assembly-level trait?

---

## TBD

Declarative code: see if we can find a syntax that would make it easy to call lots of functions in a declarative style. Think of the code that is needed to initialize a GUI with all its controls to create and properties to set.
https://github.com/apple/swift-evolution/blob/main/proposals/0289-result-builders.md

> not having to use `()` on function calls with one parameter could be a help here.

Also: writing hierarchical data inline (YAML/JSON/XAML/XML-like) in a structured way, as Z# code. The pure-data part is covered by [field lists](structures.md#field-lists) (nested `{ }`, the block form, `[key] =` entries). Open is the function-call part: children created by calls, and loops and conditions inside the tree. See also the embedded DSLs in [Literals](../lexical/literals.md).

---

Allow functions that have no literal implementation but a generator is called during compilation to supply the implementation. Works with decorators and weak functions references? (Same as Roslyn Source Generators)

```csharp
[[MyFnGenerator]]
Fn: <T>() -> T = _
```

This could be how mapping gets implemented.

---

> TBD

Temporal coupling to function execution. Disconnect the availability of the called function and the time of calling the function.

A call to a function is queued (persisted or not).
The calling site continues when a response is received.

---

> TBD

Scope overridden functions.

The ability to relink the definition of a function within a specific scope.

```csharp
fn: (p: U8) -> Bool =
    ...
myFn: (p: U8) -> Bool =
    ...

b := fn(42)      // calls fn

fn <= myFn      // syntax?  a local alias that overrides existing symbol
b := fn(42)      // calls myFn

// option: a normal alias with a decorator to opt-in to overriding
[[Override]]
fn = myFn       // ok: explicitly replaces fn in this scope
fn = myFn       // error: 'fn' already exists (use [[Override]])
```

> TBD: Overriding an existing name without opting in is an error. Which opt-in syntax? (`<=` collides with mapping)

---

> TBD

What is the syntax for an empty function.

```csharp
// empty function (indent)
emptyFn: (p1: U8) =  // No ret val
    _

// function interface
protoFn: (p1: U8) -> Str = _
```

---

> TBD

- simulate properties? thru type-bound functions?
Get\<T> / Set\<T> / Notify\<T> / Watch\<T[]>
