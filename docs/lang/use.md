# Use

`use` disposes an `IDisposable` value at the end of the current scope. It is the same as deferring its `Dispose()`. Nothing is disposed automatically: only `use` (or `defer`) disposes a value.

```csharp
use resource := AcquireResource()
// code here uses 'resource'

// <= end of scope calls resource.Dispose()

use a.Lock(500)     // also on an expression that is not stored
```

A disposable value cannot be left 'floating'. It must be disposed (`use` or `defer`), stored, passed to a function or returned. Otherwise it is a compile error. Ignoring a disposable value is explicit:

```csharp
resource := AcquireResource()      // no use, not disposed
```

With an indented block, the value is disposed at the end of the block:

```csharp
use resource
    // use resource here
// <= resource.Dispose() is called here
```

| .NET emits | .NET imports |
| -- | -- |
| A `try`/`finally` that calls `Dispose()`, like C# `using`. | Any .NET type that implements `IDisposable` can be used with `use`. |

## ErrUse

To only dispose a resource in case of an error, use the `erruse` keyword.

```csharp
createResourceFn: () -> Resource! =
    erruse a := AcquireResource(42) // name open
    a.b = AcquireResource(42)       // fails -> a disposed
    return a                        // success -> nothing happens
```

> `erruse` runs for both a propagating `Err` and a propagating exception.

---

> TBD

Have a way to match 'open' and 'close' function-pairs for non `IDisposable` return types: `#dispose Marshal.AllocHGlobal -> Marshal.FreeHGlobal` so they can also be used with `use` and `erruse`.
