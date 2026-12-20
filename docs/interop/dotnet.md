# Z\# to .NET

How are the various Z# language constructs represented in .NET.
Are there any features that do not map to C# in any way?

| Z# | .NET (C#) | Parent |
| -- | -- | -- |
| project [name] | namespace [name] | Assembly [name] |
| folder [name] | namespace [project].[folder].[...] | project namespace |
| module [name] | public static class [name] | (folder) namespace |
| \<module w/o exports> | private static class [name] | (folder) namespace |
| partial module file | partial static class [name] | (folder) namespace |
| pub function [name] | public static [name] | module class |
| function [name] | private static [name] | module class |
| function [name] (self) | private \<Self> [name] | Self class |
| pub function [name] (self) | public \<Self> [name] | Self class |
| pub structure [name] | public struct [name] | module class |
| structure [name] | private struct [name] | module class |
| pub reference-struct [name] | public (sealed) class [name] | module class |
| reference-struct [name] | private (sealed) class [name] | module class |
| pub enum [name] | public enum [name] | module class |
| enum [name] | private enum [name] | module class |
| pub type [name] | public struct [name] | module class |
| type [name] | private struct [name] | module class |
| \- or - | Primitive .NET Type | |
| module variable [name] | private static {Type} [name] | module class |
| function variable [name] | local {Type} [name] | static method |
| function self parameter | this parameter | static method |

---

Hidden function prefixes:

- `get_` Property getter.
- `set_` Property setter.
- `init_` Property initializer. Are C# init props translated to `set_`??
- `op_` Operator implementation.

## Enum

.NET only supports integer base types for enums. That means that our `Str` and `F32` or `F64` examples do not translate directly into a .NET enum. Instead they will be generated as a static class with constant field values for these specific (base) types.

## Struct

See [Composition](../lang/structures.md#composition): a structure becomes a .NET `struct`, and embedded fields are fields of the `struct` itself.

For Custom Data Types like `MyType: U8` where a struct derives from a native Type, we may need to introduce a hidden field (starts with '`_`') with a fixed name (like `_base`).

---

## TODO

Related to this is Z#'s notion of the `Ptr<T>` wrapper type. I cannot see a good way to manage object references per variable reference when .NET attaches this semantic to the (reference) type. A variable to a reference type cannot ever not-be a reference (pointer). A value type can be passed by reference though. Ptr was never intended as an unmanaged interop memory pointer (* in C#).

The second problem is error handling. Z# has no support for exceptions (as of yet) and translating that to method based error handling on function return values is problematic. We may be forced to support exception and try-catch-finally.

- expressions
- error handling (exceptions/Error/Err\<T>)
- defer
- arrays
- Imm\<T>
- Opt\<T>
- Bits(n)
- Ptr\<T>
- Range/Iter/Slice (Span\<T>)
- Union Types may be difficult (OneOf library on github?)
- name/identifier matching and representation (case insensitive)
- Memory Heap Allocation. Could be as simple as a wrapper `class HeapAlloc<T> where T : struct` to get a struct on the heap. Look into Boxing.  There only need to be a (simple) way to indicate a heap target.
- Mismatch between Z# tuple/anonymous type (considered the same) and the different C# tuple flavors and anonymous type.

How to indicate in the syntax an object is on the heap?

```csharp
fn: () =
    // stack
    a = 42
    // heap
    b: Mem<U8> = 42     // wrapper type
    c = Mem(42)         // conversion with type infer
```

Cannot reuse `Ptr<T>` type operator `*` because a Z# struct is also a `struct` in .NET (what if we used record?). A pointer to a struct would be a `ref struct`. A pointer to a heap-allocated instance would simply be a .NET managed reference.

---

> See if we can favor Span<T> in order to make it easy to use constructs that promote performance.
