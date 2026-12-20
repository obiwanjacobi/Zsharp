# Pub

By default all code in a module is private to that module (file). One could think of it as being inside an anonymous namespace.

The `pub` pragma publishes the code identified by the name to be used by other modules.

The following types of identifiers can be public:

- Types
- Functions
- Immutable Variables

> Mutable variables cannot be public! They need an accessor function.

Here is an example of making a function public:

```C#
#pub MyFunction
// -or-
#pub
    MyFunction
    // more functions here...

MyFunction: () =
    ...
```

The `pub` pragma can also be applied directly to the code identifier to be made publicly available:

```C#
#pub MyFunction: ()
    ...
```

> How we make clear(er) this is not a compile-time function?

---

| .NET emits | .NET imports |
| -- | -- |
| `#pub` becomes `public` when the module is public in the assembly, otherwise `internal` (see [Assembly](assembly.md)). Other symbols are `private`; a `_` field of a public structure is `internal` (see [Private](../lexical/identifiers.md#private)). | Only accessible members are visible. All C# accessibility levels: see [Accessibility](../interop/zsharp.md#accessibility). TBD: `protected`. |

## Aliasing

By using an alias the name of the public item can be renamed to something new.
An alias name cannot contain a `.`: namespaces are made with folders (see [Namespaces](module.md#namespaces)).

> TBD: Can aliases be module-public and/or assembly-public? This depends on [Assembly](assembly.md) and how accessibility is done at that level.

```C#
#module alias_example
#pub NewFunc = MyFunc

MyFunc: () =
    ...
```

```C#
#use alias_example

alias_example.NewFunc()
```

---

> TBD: Use `_` (`_myFunction`) as a way to keep symbols internal. Everything else is public automatically. That would also mean that types get to use the `_` (`_MyStruct`)...
>
> Decided: a leading `_` makes any identifier private to its module (see [Identifiers](../lexical/identifiers.md#private)). It is mainly meant for struct fields (public by default). On module-level symbols it is allowed as a code style; they are private by default and `#pub` makes them public. A `_` identifier cannot be made public with `#pub`.
