# Code Generation

Layer 2 of [meta programming](meta.md): compile-time code that produces declarations (types, functions and function bodies), where [layer 1](meta.md#compile-time-evaluation) produces values.

Code is produced with templates. A template already produces one concrete type or function for each instantiation (see [Templates](../lang/templates.md)). Layer 2 adds:

- [compile-time control flow](#compile-time-control-flow) inside template bodies: `#if`, `#loop`, `#match`, ...
- [computed names](#computed-names): a declaration whose name is computed at compile time
- [metagen functions](#metagen-functions): a set of types and functions that is instantiated as a whole

Generated code is produced when it is used, like any template instantiation: there is no separate generation step.

---

## Compile-time Control Flow

Compile-time control flow decides which code exists. It can be used in any function body (runtime or compile-time), in the body of a template type and in a [metagen function](#metagen-functions). The statements are the runtime statements with a `#`:

| Statement | Produces |
| -- | -- |
| `#if` / `#else if` / `#else` | The code of the branch that is taken (see [Conditional Compilation](conditional.md#if)). |
| `#loop x in coll` | Its body once for each item: the loop is unrolled. |
| `#loop ... #else` | The `#else` body when the collection is empty (as [Loop or Else](../lang/flow.md#loop-or-else)). |
| `#continue` | Inside `#loop`: nothing more for this item. |
| `#break` | Inside `#loop`: nothing more for this and the remaining items. |
| `#match v` | The code of the first arm that matches (see [`#match`](#match)). |
| `#return` | In a metagen function: nothing more at all (early exit). |

- The condition, the collection and the matched value are compile-time values, usually [`Meta` values](meta.md#meta-types).
- `#loop` takes the loop head forms of `loop` that iterate a collection or a range: `#loop i in (0..n)`, the loop index `#loop (f, i) in #T.fields`, the reverse loop `#loop i in -(0..n)`.
- There is no `#loop` without a collection (while or endless loop): the unrolling might never end. Multi loops, parallel and async loops, `yield` and scopes have no `#` form: they only have a meaning at run time.
- The `#` is needed on `#continue`, `#break` and `#return`: inside the body of a `#loop` a plain `break` is produced code that belongs to a runtime loop.

### `#` Decides What Exists

The same rules apply in every function:

- `#` control flow decides which code exists, when the function is compiled (for a template: for each instantiation). Its body is produced (or not).
- Plain control flow runs when the function runs: at run time in a runtime function, at compile time in a compile-time function or a metagen function (outside the declarations it produces).

```csharp
describe: <#T>(self: T) -> Str =
    txt :=^ "{T.#name}:"
    #loop (f, i) in #T.fields               // compile time: unrolled
        #if i > 0
            txt <+= ","
        txt <+= " {f.name} = {self[f]}"
    if txt.Length > 80                      // runtime: produced as is
        txt = txt.Substring(0, 80)
    return txt

s.describe()                                // any structure, the template is inferred
// for MyStruct { fld1: U8, fld2: Str } the instantiation is:
//     txt :=^ "MyStruct:"
//     txt <+= " fld1 = {self.fld1}"
//     txt <+= ","
//     txt <+= " fld2 = {self.fld2}"
//     ...
```

The same approach covers equality, hashing, mapping, serialization and validation over the fields of a type.

### `#match`

`#match` chooses the code for the first arm that matches. An arm produces the code in its indented block.

```csharp
#loop f in #T.fields
    #match f.type
        #U8, #U16 ->
            writeInt(self[f])
        #Str ->
            writeStr(self[f])
        _ ->
            #error("{f.name}: type {f.type.name} is not supported")
```

- A `MetaType` arm is a value pattern: `#U8 ->`. A type pattern (`U8 ->`) would test the type of the `Meta` value itself and never match: in a `#match` on a `MetaType` it is a compile error.
- The other patterns of [match](../expressions/match.md#patterns) work as in a runtime `match`, on compile-time values.

### In a Type Body

```csharp
Patch<#T>
    #loop f in #T.fields
        #(f.name): f.type?                  // every field of T, optional

p: Patch<Order>                             // { amount: U32?, customer: Str? }
```

| .NET emits | .NET imports |
| -- | -- |
| The unrolled code of each instantiation, as any template instantiation. | n/a |

---

## Computed Names

`#(expr)` in the name position of a declaration is a name computed at compile time from a `Str` expression.

```csharp
[#metagen]
#hasFunctions: <#T>() =
    #loop f in #T.fields
        #("has" <+ f.name): (self: Patch<T>) -> Bool = self[f]?

hasFunctions<Order>()               // module level: hasAmount, hasCustomer
```

- The result must be a valid [identifier](../lexical/identifiers.md); the capitalization rules apply (a type name starts with an upper case letter).
- A computed name is the only way generated code adds a name that user code can refer to. The other names in generated code (locals) stay in its own scope.
- `#(expr)` has no name before the `(`: it is not a compile-time call `#fn(...)`.

| .NET emits | .NET imports |
| -- | -- |
| The computed name, as any other name. | n/a |

---

## Metagen Functions

A metagen function is a compile-time function that produces a set of types and functions, which are instantiated as a whole (the [template group](../lang/templates.md#template-groups) idea). It is marked with the compiler-provided decorator `[#metagen]`.

> TBD: The name `metagen`. The decorator syntax is described in [Extensions](extensions.md#decorators).
>
> TBD: Mark a metagen function with a return type instead of a decorator (for example `-> MetaGroup`).

```csharp
[#metagen]
#withParent: <#T>() =
    ParentLink<T>                           // produced for each instantiation: ParentLink<MyNode>
        parent: T?
    hasParent: (self: T) -> Bool = self.parent?
    trySetParent: (self: T^, p: T) -> Bool = ...

withParent<MyNode>()                        // instantiate: the declarations are placed here

MyNode: Ref
    _: ParentLink<MyNode>                   // fields are added with embedding
    fld1: U8
```

### Rules for Metagen Code

**Output**

- The declarations (types and functions) at the top level of a metagen function are its output: they are produced into the module where it is called.
- A metagen function has no local functions or types: every declaration is output. Helpers are module-level `#` functions.
- A metagen function has no return value. `#return` ends the production early.

**Control flow**

- `#if`, `#loop`, `#match`, `#continue`, `#break` and `#return` decide which declarations are produced (see [Compile-time Control Flow](#compile-time-control-flow)).
- Plain statements at the top level (outside the produced declarations) run at compile time: compile-time locals, calls to compile-time functions, `#assert(...)` and `#error(...)`.
- Inside a produced function body, the code is produced: plain statements are runtime code, `#` statements decide which of that code exists.

**Calling**

- A metagen function is called without `#`, like every call to a compile-time function. It can be called anywhere compile-time code runs: at module level, in another metagen function, in a decorator or in any compile-time function.
- The declarations are produced into the module where user code started the chain of compile-time calls (the module-level call, the decorator or the `#fn(...)` call). Called from inside a function body, it still produces module-level declarations, not local ones.
- A metagen function with a `self: Meta*` first parameter can be used as a decorator (see [Produce](extensions.md#produce)).
- It has template and value parameters like any function: `getters<Order>(prefix = "get")`.

**Names**

- A type declared with the arguments of the metagen function as template arguments (`ParentLink<T>`) is produced for each instantiation. Its name includes the arguments, as a template instance: `ParentLink<MyNode>` and `ParentLink<Other>` do not clash.
- A type or function declared with a plain name is produced again by every instantiation: a second instantiation is a name clash. Use the arguments or a [computed name](#computed-names).
- Instantiating a metagen function twice with the same arguments produces the same declarations twice: a name clash.
- The compile-time locals of a metagen function are not produced: they are not visible to the module.

**Adding to existing code**

- Layer 2 only adds code: it cannot add fields to an existing type. Fields are added with [embedding](../lang/structures.md#embedding) of a type that the metagen function produces.
- Self-bound functions are produced as any other function: they add functions to an existing type without changing its declaration.

> TBD: Visibility of the produced declarations: `#pub` inside the metagen function (`#pub hasParent: ...`), on the call (`#pub withParent<MyNode>()`), or both.

| .NET emits | .NET imports |
| -- | -- |
| The produced declarations, as if they were written in the calling module. A self-bound function is a method of its type when the type is compiled in the same project (so it can implement a .NET interface), otherwise an extension method. A produced type gets a generated name, as a template instance. | n/a |

---

## Resolution and Checking

- The compiler postpones resolving types until they are known: generated code is produced first and checked against the concrete types afterwards. A metagen function can read the members of `#T`, also when `T` embeds a type the metagen function produces.
- A declaration that depends on itself is a compile error, for example a type that embeds a type produced from its own fields.
- Generated declarations are not visible to a `#loop` over the declarations of a module (`module.types`, `module.functions`): produced code does not trigger more production.
- What does not depend on a `#` parameter is checked when the template is declared. The rest is checked for each instantiation; an error reports the instantiation chain (`in Patch<Order>, from main.zs:12`).
- The emitted `#line` directives point to the template source (see [Build](build.md#line-mapping)): the debugger steps through the template code, an unrolled loop through the lines of the loop body.

---

## Text and File Generation

> TBD: Later.

Generate text at compile time: code, data or any other text, even binary data.

- A compile-time function that returns a `Str` is already [layer 1](meta.md#compile-time-evaluation).
- The target would be a string or a file. Files that are written would be declared as outputs in the [assembly file](../modules/assembly.md), as the assets that are read.
- Multiple strings or files can be generated and consumed.
- Comparison if generated (file) content has changed.
- Extend generated code with custom file content (partial).

Embed any language inside the Z# code with some kind of marker that indicates the interpreter/compiler/source generator.

```csharp
[#csharpCode]
#SomeName     // unique name passed to the generator
"""             // what code block delimiters to use?
    var i = 0;
    for (int i; i < 42; i++)
        ...
"""
```

> Because Z# emits C#, C# code could be passed through. It would not be checked by the Z# compiler nor mapped back to Z# source.
