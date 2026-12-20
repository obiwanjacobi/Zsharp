# Map

A key-value map.

```C#
capacity = 42
m = Map<Str, U8>(capacity)

m["key1"] = 1
m["key2"] = 2
m["key3"] = 42

// how do these indexers work on objects?
indexer: <K, V>(self: Map<K, V>, key: K, val: V) =
    ...
```

---

## Map Initializers

A map is initialized with a [field list](../lang/structures.md#field-lists) of indexer entries: `[key] = value`.

```csharp
m: Map<Str, U8> = { ["key1"] = 1, ["key2"] = 2, ["key3"] = 42 }
m := { ["key1"] = 1, ["key2"] = 2 }     // inferred: Map<Str, U8>
m: Map<Str, U8> =
    ["key1"] = 1
    ["key2"] = 2
```

Without an expected type, the map type is inferred from the entries. When it cannot be inferred, it is a compile error. A bare name is always a field, never a key: `{ key1 = 1 }` is not a map.

Construction parameters are passed to the type constructor function: `m := Map<Str, U8>(42)` (capacity).

> TBD: Combining construction parameters and a field list.

| .NET emits | .NET imports |
| -- | -- |
| Indexer sets after construction, like a C# index initializer. | Any .NET type with an indexer can be initialized with `[key] = value` entries. |

---

> TBD

Support mapping a map to and from a structure.

```csharp
s := Struct
    fld1 = 42
    fld2 = "42"

// untyped map to allow any value type?
m: Map <= s
m: Map<Str, Any> <= s   // or explicitly typed
// 'fld1' = 42
// 'fld2' = '42'

// map back to structure
x: Struct <= m

// TBD: throw errors when missing members?
// how to opt-in/out?
x: Struct <=! m     // throw errors
x: Struct <=? m     // don't throw errors
```

> Current model (the examples here explore syntax, they are not decided):
>
> - `<=` maps (by name) into the shape of the left. It only works on structured types. See [Structural Operators](../lexical/operators.md#structural-operators).
> - A modifier after `=` changes the value ([Symbol Charter](../lexical/symbols.md), Composition): `<=!` would result in `Err<Struct>`, `<=?` in `Opt<Struct>`.
> - Without a modifier, a failing map propagates automatically like any other failure. See [Errors](../lang/errors.md).

Allow maps to be passed as parameters to any function.

```csharp
fn: (p1: U8, p2: Str) =
    ...

m := { ["p1"] = 42, ["p2"] = "42" }
fn(m)

fn2: (p1: U8, p2: Str, p3: U16?) =
    ...

// ok, optional p3 is not specified (Nothing)
fn2(m)
```

> Keys MUST match field (struct) or parameter (function) names! (cannot fully check at compile time)
> Throw errors or not?
>
> Current model: object literals initialize fields with `=` (`{ fld1 = 42 }`) and indexer entries with `[key] = value`. `<=` is the mapping operator, not a field initializer.

---

Allow map syntax to be equal to object syntax - as a dynamic object.

```csharp
m := { ["a"] = 42, ["b"] = "42" }

// what is the syntax for accessing dynamic properties?
x := m.a
m.a = 101
// creates a new entry in the map
m.x := x     // 'x'=<value of x>
```

---

> For .NET interop we could use `Dictionary<TKey, TValue>` and not use a `Map` type at all.
