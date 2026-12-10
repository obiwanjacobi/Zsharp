# Module

One code file is one module.

By default the module name is the file name. The `module` directive changes the name of the module.
This name is also used with [`use`](use.md).

If the file name is not a valid module name ([Identifier](../lexical/identifiers.md)), it is a compile error, unless the `module` directive is used.

The `module` directive must be at the top of the file. Only comments can precede it.

```C#
#module math
```

Note the use of the `#` pragma syntax, for the module functionality is a compiler feature that is performed at compile-time.

Module names are [Identifiers](../lexical/identifiers.md) too. A module name cannot contain a `.` (a `_` is valid).
This is a valid module name:

```C#
#module Custom_String1
```

---

## Namespaces

The folder hierarchy is the namespace hierarchy. The root of the hierarchy is the location of the [assembly file](assembly.md) (the project root).

```txt
(assembly file)         // project root
math.zs                 // module 'math'
utils/
    strings.zs          // module 'utils.strings'
```

The module name is the last part of the qualified name; the folders make up the namespace. A module is referenced by its qualified name: `utils.strings`.

The `module` directive only changes the module name, not its namespace. A module cannot be moved to a different namespace.

- Folder names must be valid identifiers when the folder contains compiler assets (`.zs` files). An invalid name is then a compile error. Folders without compiler assets are ignored.
- Folder and file names that are the same identifier by the Z# matching rules (for instance `my_lib` and `mylib`) but are different on disk, are a compile error.
- When a folder and a module have the same name in the same folder (`utils/` and `utils.zs`), the compiler tries to resolve a qualified name by what fits. If it is ambiguous, it is a compile error.

> TBD: Strip out invalid characters from folder names instead of a compile error?

---

## Partial Implementation

The code of one module can be split over multiple files using the file name convention `module.part.zs`.
This is the only exception to 'one code file is one module'.

```txt
math.zs                 // module 'math' (main file)
math.vector.zs          // partial: also module 'math'
math.matrix.zs          // partial: also module 'math'
```

- A partial file is matched to its main file by file name: the part before the first `.` is the file name of the main file (`math.vector.zs` belongs to `math.zs`). This is the only exception to the rule that the file name must be a valid module name.
- The main file must exist.
- Partial files are matched on the file name, not on the module name: when the main file uses `#module` to change the module name, its partial files belong to that renamed module.
- The `module` directive is only allowed in the main file. A partial file cannot use it.
- All parts are one module: private (`_`) identifiers are visible in all parts.

> TBD: In what order are the top-level statements of the parts run when the module is initialized?

In a sense, the module name is also the namespace of the code in the file.

A module file can contain type, variable and function declarations as well as (top-level) statements.
The statements will be run in order (top to bottom) when the module is initialized.

> Packaging libraries is not part of the language but a function of the compiler. It uses modules to group code together. The module identifies all the code -not just the public identifiers.

---

> Should the `use` statement only be used at the top of the file, or can it appear anywhere?

> `.NET`: Circular Assembly references are not supported. Multiple modules can go into one Assembly.

---

> TBD

- private modules?
- explicit namespace handling?

---

> TBD: Services

Module as a boundary for implementing 'services'?

A service would be an 'object' that communicates via messaging - the original OO concept.

Services as single threaded and concurrent. No additional threads allowed inside a service.

Public functions are the public API for the service and the function parameters are the fields inside the request-message it receives.
The return value (which can be a tuple) is the response message the client receives.

Async/await is a separate concern and is mainly used as a .NET interop feature.

A runtime framework is needed to host these services.
I don't think HTTP would be a good fit. Something like gRPC would do better perhaps? Or configurable?

Maybe have a service be the conventional remote API and a component be the in-memory implementation for it? That way a component can be wrapped in different types of Service endpoints (REST/gRPC/JSON/XML)...?

> Actor Model / Active Object Pattern? An isolated component with an Event/Message Queue and a private (pooled?) processing thread... Preferably stateless? No (non-constant) data sharing across threads, ever.

We may want to add a proxy to immutable objects to share the proxy (identity) and not the object itself (Clojure does this) - so that changes to the immutable object -becoming a new instance- can be pointed to by the proxy?

---

> TBD

The principle of declaring a file to be part of a module can be extended to OO classes/records as well.
A future extension could introduce the `class` or `record` keyword to interpret the file as a class implementation.
Although currently the idea is selectively generate C# records based on the presence of self-bound functions.

- `module`: a namespace for 'flat' code
- `class`/`record`: .NET class or record
- `struct`: how to differentiate between class and struct?
- `service`: rpc-style distributed (stateless) 'module'
- `actor`: message based stateful object
- `workflow`: stateful orchestration
- `unittest`: a unit test file that is compiled into a separate assembly and can be run in unit test runners.

> TBD: class,struct,record => how to define these characteristics/properties in a more generic way?

| Attribute | class | struct | record-class | record-struct |
| -- | -- | -- | -- | -- |
| Immutable | o | `readonly` | o | `readonly` |
| Mutable | x | x | x | x |
| Value ref | - | x | - | x |
| Reference ref | x | - | x | - |
| Value equal | o |  x | x | x |
| Reference equal | x |  - | x | - |
| Stack allocated | - | x (`ref`) | - | x |
| Heap Allocated | x | - (box) | x | - (box) |
| Inheritence | x | - | x | x |

`x` => available by default
`o` => can be generated
`-` => not available
