# Scope

`scope` disposes an `IDisposable` value at the end of the current scope, like C# `using`. Nothing is disposed automatically: a value is only disposed by `scope`, or by calling `Dispose()` explicitly.

```csharp
scope resource := AcquireResource()
// code here works with 'resource'

// <= end of scope calls resource.Dispose()

scope a.Lock(500)     // also on an expression that is not stored
```

With an indented block, the value is disposed at the end of the block:

```csharp
scope resource
    // work with resource here
// <= resource.Dispose() is called here
```

A disposable value cannot be left 'floating'. It must be scoped, stored, passed to a function or returned. Otherwise it is a compile error. Storing it without `scope` is the explicit way to not dispose it:

```csharp
resource := AcquireResource()      // stored, not disposed
```

There is no on-error variant: cleanup that should only happen when leaving with an error is written out, and calls `Dispose()` explicitly.

| .NET emits | .NET imports |
| -- | -- |
| A `try`/`finally` that calls `Dispose()`, like C# `using`. | Any .NET type that implements `IDisposable` can be used with `scope`. |

---

> TBD

Have a way to match 'open' and 'close' function-pairs for non `IDisposable` return types: `#dispose Marshal.AllocHGlobal -> Marshal.FreeHGlobal` so they can also be used with `scope`.
