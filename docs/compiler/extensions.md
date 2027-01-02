# Extensions

Layer 3 of [meta programming](meta.md): compile-time code that hooks into the compilation at a point in the source code. An extension is [compile-time code](meta.md#compile-time-evaluation) (layer 1) that may [produce code](generation.md) (layer 2), attached to a declaration or a literal.

- [Decorators](#decorators): attached to a declaration, to check it, produce code for it or wrap it.
- [Structured literals](#structured-literals) (TBD): handled by a literal function.
- [Analyzers](#analyzers): checks that run for every declaration of a kind.

Extensions do not extend the language: there is no new syntax, only compile-time functions in known places.

An extension is an ordinary Z# library. A library with only compile-time code is referenced as a compile-time-only dependency (see [Calling .NET](meta.md#calling-net)); a library with runtime parts (wrap decorators, runtime helpers) is a runtime dependency. A packaged extension is compiled and loaded, as all compile-time code (see [Build](build.md#compile-time-code)). There is no separate plugin API.

---

## Decorators

There are three forms. They differ in when they act:

| Form | Is | Runs | Emitted |
| -- | -- | -- | -- |
| `[#name]`, `[#name(args)]` | A compile-time decorator: compiler-provided (`[#inline]`, `[#metagen]`, `[#operator("+")]`) or a compile-time function | compile time | no |
| `[(name)]`, `[(name(args))]` | A [wrap decorator](#wrap): a runtime function that wraps the calls of a function | run time | yes, as a normal function |
| `[<Name>]`, `[<Name(args)>]` | A .NET attribute: a type, written in `< >` as type arguments are | never (data) | yes, as a C# attribute |

```csharp
[#deprecated("2.0")]            // compile-time decorator
[<Obsolete("use newFn")>]       // .NET attribute
oldFn: () = ...
```

- The `Attribute` postfix of a .NET attribute type can be left out, as in C#: `[<Serializable>]`.
- Compile-time code reads the .NET attributes of a declaration through the `attributes` member of its [`Meta` value](meta.md#meta-types) (TBD: the member lists).
- Several decorators are written on separate lines or separated by a comma: `[#a, #b]`, `[<A, B>]`.

### Targets

A decorator on its own applies to the declaration below it. A decorator for a parameter names the parameter, a decorator for the return value starts with `:`:

```csharp
[#p: notEmpty]                  // parameter p
[<: NotNull>]                   // return value
[#deprecated("2.0")]            // the function
myFunction: (p: Str) -> Str
```

The order of the decorator lines does not matter, except for [wrap decorators](#wrap).

| .NET emits | .NET imports |
| -- | -- |
| A `[<...>]` becomes a C# attribute on the emitted construct (on the parameter, or `[return: ...]`). A `[#...]` emits nothing itself: only its effect. | .NET attributes of imported code are visible to compile-time code. |

### Compiler-provided Decorators

| Decorator | Applies to | Description |
| -- | -- | -- |
| `[#metagen]` | compile-time function | A [metagen function](generation.md#metagen-functions): produces declarations. |
| `[#inline]` | function | Duplicate the function body at each call site (see [Compiler Hints](meta.md#compiler-hints)). |
| `[#operator("+")]` | function | Binds the function to an operator (see [Operator Functions](../lang/functions.md#operator-functions)). |
| `[#analyzer(id)]` | compile-time function | An [analyzer](#analyzers). |
| `[#conditional(flag)]` | function | The function and its calls are only compiled when the flag is set (see [Checked Functions](checked.md#compile-time-conditions)). |
| `[#literal(holes = n)]` | function | TBD: a literal function for the `@` family (see [Structured Literals](#structured-literals)). |
| `[#override]` | alias | TBD: replace an existing name in a scope (see [Functions](../lang/functions.md)). |
| `[#align(n)]`, `[#pack]` | structure | TBD: memory layout hints (see [Compiler Hints](meta.md#compiler-hints)). |

### Decorator Functions

A compile-time decorator (`[#...]`) is a compile-time function. Its first parameter `self` has a [`Meta` type](meta.md#meta-types) that decides what it can decorate (a wrap decorator is a runtime function, see [Wrap](#wrap)):

| `self` type | Decorates |
| -- | -- |
| `MetaType` | a type |
| `MetaProperty` | a field |
| `MetaFunction` | a function (check, produce) |
| `MetaParameter` | a parameter |
| `MetaEnumOption` | an enum option |
| `MetaModule` | a module |

Applying a decorator is a call with the `Meta` value of the declaration as `self`; the other arguments come from the decorator:

```csharp
#deprecated: (self: MetaFunction, since: Str) = ...
#deprecated: (self: MetaType, since: Str) = ...       // overload: also for types

[#deprecated("2.0")]
oldFn: () = ...
// is: deprecated(#oldFn, "2.0"), at compile time
```

- A decorator that matches no overload for the declaration is a compile error.
- A decorator (as any compile-time function) can be called directly, also for a declaration in another assembly: `deprecated(#ThirdParty.fn, "2.0")`. This replaces remote decoration (see [parked](../_parked/parked.md#extensions-first-version)).

A compile-time decorator checks or produces (or both); a wrap decorator wraps.

### Check

A decorator checks the declaration and reports with `#error` / `#warning` (see [Compiler Functions](meta.md#compiler-functions)). The report is located at the decorator.

```csharp
#notEmpty: (self: MetaParameter) =
    #assert(self.type = #Str, "notEmpty is only for Str parameters")
```

### Produce

A decorator that is a [metagen function](generation.md#metagen-functions) produces declarations into the module of the decorated declaration.

```csharp
[#metagen]
#describable: (self: MetaType) =
    #assert(self.kind = .structure, "only for structures")      // top level: compile time
    T := self
    describe: (s: T) -> Str = ...                               // declaration: produced

[#describable]
MyStruct
    ...
// is: describable(#MyStruct)
```

A decorator cannot add fields to the decorated type (see [Rules for Metagen Code](generation.md#rules-for-metagen-code)): fields are added with embedding.

> TBD: The `self` of the decorator and the `self` of a produced self-bound function (`describe: (self: T)`) clash. Here the produced function uses another parameter name, which gives dot-call syntax but no binding (see [Type Bound (Self)](../lang/functions.md#type-bound-self)).

### Wrap

A wrap decorator wraps the calls of the decorated function. It is a runtime function, applied with `[( )]`. Its first parameter `self` is the call to the decorated function, a `Call<R>` (`R` is the return type of the function). `self.invoke()` calls the original function with the original arguments. The wrapper decides when to call the original, how often, and what happens with the result.

```csharp
retry: <R>(self: Call<R!>, times: U8) -> R! =
    loop n in (0..times)
        r := self.invoke()
        if r is not Err                 // TBD: the exact test
            return r
    return self.invoke()

[(retry(3))]
fetch: (url: Str) -> Data! = ...
```

- A wrap decorator is a normal runtime function: it is emitted, and the decorated function calls it. Its library is a runtime dependency.
- The original function stays as it is: `invoke` calls it. This also works for a function without Z# source (see the proxy below).
- A wrap cannot change the signature of the function: other code does not see it.
- Several wrap decorators on one function nest in the order they are written: the first is the outermost.
- The arguments of `[( )]` are runtime values, evaluated for each call.

A wrap decorator keeps state in its own module, as any function (with a [function capture](../lang/capture.md#function-capture)):

```csharp
callCounts :=^ Dictionary<Str, U32>()           // module-level state in the decorator's module

counted: <R>(self: Call<R>) -> R = |callCounts|
    callCounts[self.name] += 1                  // TBD: a missing key
    return self.invoke()
```

| Member of `Call<R>` | Value |
| -- | -- |
| `name` | The name of the decorated function. |
| `invoke()` | Calls the original function with the original arguments: an `R`. |

> TBD: The name `Call<R>`. `invoke(args)`: calling the original function with other arguments. Access to the arguments of the call.

A function of another assembly is wrapped through a proxy: a function with the same signature that calls it.

```csharp
[(retry(3))]
fetch: (url: Str) -> Data! = ThirdParty.fetch(url)     // proxy: calls to fetch go through the wrap
```

- Only the calls that go through the proxy are wrapped: calls inside the other assembly are not.
- .NET attributes can only be put on the proxy.

> TBD: An expression body function is a composition template that is not compiled into code (see [Partial Application](../lang/functional.md#partial-application)): the wrapped body would then be inlined at each call. A proxy that keeps the original name relates to scope overridden functions in [Functions](../lang/functions.md) (an alias with a decorator, `[#override]`).

| .NET emits | .NET imports |
| -- | -- |
| The original body becomes a private method. The decorated function calls the wrapper with a `Call<R>` for the original call (TBD: a struct with the name and a `Func<R>` delegate that calls the private method). A proxy calls the imported function. | A .NET method is wrapped through a proxy. |

---

## Structured Literals

> TBD: The whole structured literal (`@`) family is open. See also [Structured String](../lexical/literals.md#structured-string).

A structured literal `@Name"..."` or `@Name"""..."""` is a runtime call to the literal function `Name`, with the content as a string argument: `@Json"""..."""` is `Json("""...""")`. The literal function is marked with the compiler-provided decorator `[#literal]`, which declares how many `$` the holes need (see [Structured String](../lexical/literals.md#structured-string)).

The content is a C# interpolated string: C# fills the holes. The parameter type of the literal function decides what it receives, by the C# rules:

| Parameter type | Receives |
| -- | -- |
| `Str` | The formatted string. |
| `FormattableString` | The format and the hole values. |
| A .NET interpolated string handler type | The text parts and the typed hole values, one by one, without allocating a string. |

The holes are expressions, evaluated where the literal is written, as in any string.

> TBD: A check of the text parts at compile time, for every use of a runtime literal: a check function named in the decorator (`[#literal(holes = 2, check = jsonCheck)]`) that receives the text parts and the types of the holes (not their values).
>
> TBD: Overriding the `$` count for a single literal at the call site. Where `[#literal]` goes when the literal function has overloads (on each overload, or once for the name).

| .NET emits | .NET imports |
| -- | -- |
| TBD: a call to the literal function with a C# raw interpolated string (`$$"""..."""`, as many `$` as declared). | TBD: a .NET method with a string, `FormattableString` or interpolated string handler parameter as a literal function, through a proxy marked with `[#literal]`. |

---

## Analyzers

An analyzer is a compile-time function marked with `[#analyzer(id)]`. It runs for every declaration of its `self` type in the project, and reports with `#error` / `#warning`.

```csharp
[#analyzer("ZS1001")]
#boolParamNames: (self: MetaFunction) =
    loop p in self.parameters
        if p.type = #Bool and p.name.Length < 3
            #warning("Use a descriptive name for Bool parameter {p.name}", at = p.location)
```

- An analyzer is a compile-time function, not a metagen function: it only reads and cannot produce code.
- The report is located at the declaration the analyzer examines (and at `at`, when given).
- The [compiler profile](options.md) turns analyzers on or off, or raises them to an error, by id.

---

## Traits

> TBD: Traits (see [Functions](../lang/functions.md)) as decorators. A trait that puts requirements on the functions a function calls needs the calls of a function body in the meta model (a `calls` member of `MetaFunction`).

---

## Compiler Design

- Produce decorators run with the declarations, as metagen calls (see [Resolution and Checking](generation.md#resolution-and-checking)).
- Check decorators and analyzers run after binding.
- Wrap decorators do not change the semantic model: the decorated function keeps its signature, its emitted body calls the wrapper.
