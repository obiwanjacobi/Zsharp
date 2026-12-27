# Defer

The `defer` keyword can be used in scenarios where execution of a code needs to happen at a later moment.

This pattern is useful for instance when cleaning up resources.

```csharp
useResourceFn: () -> Bool! =
    // allocate a resource
    r := try AcquireResource(42)
    // schedule closing the resource
    defer r.Close()

    // code here uses 'r'

    // <= end of scope executes defer statement
    return true
```

A defer statement is evaluated at runtime. This means runtime conditions can decide when or what to defer.

```csharp
useResourceFn: () -> Bool =
    // allocate a resource
    a := AcquireResource(42)
    r := match a
        Error => return false // exit function
        // schedule closing the resource
        _ -> defer r.Close()

    // code here uses 'r'

    // <= end of scope executes defer statement
    return true
```

Multiple defer statements can be executed, which are stored on a stack. When the -usually function- scope ends, the deferred entries on the stack are popped off and run - resulting in a reversed order.

```csharp
// defer an entire block of code
defer
    ...

// conditionally defer a block
defer if x = 42
    ...
```

---

## Error Conditions

In more complex scenarios it is sometimes necessary to only cleanup if an error condition occurs. For this the `errdefer` keyword can be used.

```csharp
createResourceFn: () -> Resource! =
    // allocate a resource
    a := try AcquireResource(42)
    errdefer a.Close()

    // we only want to return a if b succeeds
    a.b = try AcquireResource(42)

    // <= if Err then executes errdefer statement
    return a
```

---

> TBD

Can we use `defer` for other deferred execution?
Linq does deferred execution and it is common in functional programming to defer actual execution of (composed) functions until a value is requested (a function that returns an 'infinite' set of values, but only providing one value at a time). `defFn := defer(() => fn(42))`

---

Can we tag functions that require `defer` to cleanup resource acquired by another (tagged) function?

```csharp
// how??
Open: (identity: Str) -> Resource =
    ...
Close: (self: Resource) =     // ??
    ...

// mark as a defer candidate
Close: (self: Resource) defer
defer Close: (self: Resource)

// mark as defer with return type
Close: (self: Resource) -> Defer
Close: (self: Resource) -> Defer<Bool>    // if Close would return non-void

d: Dispose<Resource> = Open("...")
defer d.Dispose()       // implicit
// calls Dispose(self: Resource) on exit
```

---

## Use

`use` disposes an `IDisposable` value at the end of the current scope. It is the same as deferring its `Dispose()`. Nothing is disposed automatically: only `use` (or `defer`) disposes a value.

```csharp
resource := AcquireResource()
use resource
// code here uses 'resource'

// <= end of scope calls resource.Dispose()

use a.Lock(500)     // also on an expression that is not stored
```

A disposable value cannot be left 'floating'. It must be disposed (`use` or `defer`), stored, passed to a function or returned. Otherwise it is a compile error. Ignoring a disposable value is explicit:

```csharp
_ := AcquireResource()      // explicitly ignored, not disposed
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

---

## Def<T>

> TBD: A type operator for defer: `Def<T>`.

```csharp
// plain
ptr := Allocate(42)
defer Free(ptr)

// Caller determines use of Def<T>.
// Def<T> ctor takes value and function to call on cleanup.
defScope := Def<Ptr<u8>>(Allocate(42), Free, _)
defScope := Def(Allocate(42), Free, _)  // type inferred
_ := Def<Ptr<u8>>(Allocate(42), Free, _)   // when retval not actively needed
// when only defer-on-error is needed.
defScope := Def<Ptr<u8>>(Allocate(42), _, Free)
// ...  out of scope calls IDisposable.Dispose on the Def<T> type

raw := defScope.Detach() // unhook from (err)defer auto run (Dispose)
// when defScope goes out of scope, nothing happens.
```

Not all 'deferrable' values will be released inside the scope they were acquired. In that case, don't catch the return value as a `Def<T>` type.

---

> TBD

Have a way to match 'open' and 'close' function-pairs for non `IDisposable` return types: `#dispose Marshal.AllocHGlobal -> Marshal.FreeHGlobal`
