# Capture

Captures are read-only snapshots (copies) or references to contextual state -like local variables- that accompany a child context.

```csharp
x := 42
// basic capture syntax
|x|
    ...
```

Captures as defined on the declaration side of code not on the calling site (mainly for functions).

---

## Function Capture

Function can use captures to be able to reference global variables in their body. All dependencies of a function are explicitly declared either as normal parameters or captures.

The function capture follows the `=`, the same as a block capture.

```csharp
x = 42
fn: (p: U8) -> Bool = |x|
    return p = x        // true if p = 42
```

Captures are made when the function value is created, not on each call. Every call, including a recursive call, sees the same captured values (a mutable capture is shared by all calls).

Lambda's can use captures to be able to reference data in their vicinity to use during execution of the lambda.

```csharp
fn: (p: U8, predicate: Fn<(U8) -> Bool>) =
    if predicate(p)
        ...

x = 42
// lambda captures x to compare with: the capture follows the '=>'
fn(42, (p) => |x| p = x)
```

> TBD: A function capture (`fn: () = |x|`) is made when the function value is created. Are calls in its body then given `x` implicitly?

---

## Capture Block

This syntax allows capturing dependencies of any code block. This may be a valuable feature when reviewing or refactoring code.

Nested captures are stacked: an inner capture overrides an outer one, and the lookup goes from the most nested capture outwards. The first match is used.

```csharp
v := 42
// following code is dependent on v
|v|
    // use v here
```

Lambda-captures may outlive the function they're declared in. Not sure how pointer-captures would work in that scenario?

Block-captures work as functions would.

```csharp
x := 42
fn: (p: U8) -> Bool = |x|
    return x = p

// no capture has to be specified in call
sameAsX = fn(42)   // true
```

---

> How does capture work inside loops?

```csharp
// Fn<()>: no parameters, no return value
l = List<Fn>(10)
loop c in (0..10)
    l.Add(() => |c| Print(c))
for fn in l
    fn();   // what does it print?
```

`|c|` is capturing by value, so it should print 0-9.

---

Capture state is not 'committed' when the capture scope is exited in an error condition (exception).

```csharp
x := 42
|x|
    x = 101
    Error("Oh no!")

// x = 42
```

---

## Capture Aliases

Like all Aliases, using the assignment operator will rename the capture for (inside) the function/capture scope.

```csharp
x := 42
fn: (p: U8) -> Bool = |y=x|
    return y = p    // true if p = 42
```

---

## Implicit Arguments

An implicit argument is an argument that the call site leaves out. The function declares a regular parameter; the value comes from a capture around the call that marks the variable with `use`. This helps with passing arguments that are necessary but tell the reader nothing, such as a `CancellationToken` or a logger.

```csharp
fn: (p: U8, ct: CancellationToken) -> U8 =
    ...

ct: CancellationToken = ...

fn(42, ct)      // explicit argument
|use ct|
    fn(42)      // ct is passed implicitly
```

The function declaration does not change: any parameter can receive an implicit argument. Dependencies stay explicit: the capture lists what is passed implicitly (see [Function Capture](#function-capture)). A capture without `use` is a plain capture and passes nothing implicitly.

An argument that is specified at the call site overrules the implicit argument.

Implicit Arguments are matched on type. Ambiguity is a compile error and have to be fixed by explicitly specifying the argument.

Bound function `self` parameters can also be an implicit argument.

```csharp
fn: (self: MyStruct, p: U8) =
    ...
pred: (p: U8) -> Bool =
    return p = 42

s := MyStruct
    ...
v := 42

|use s, v|
    // matches parameters on type (U8) - v
    if pred()
        // specified U8 -> overrules the implicit argument
        // self-arg 's' is implicit
        fn(101)
```

---

## Capture List (TBD)

> TBD: Use captures as a dependency list to run a function when one of the captured values changes?

```csharp
x :=^ 42        // mutable
fn: (p: U8) = |x|
    ...

// some sort of registration?
// what will be the parameter values when the function re-triggers?
Reactive.OnCaptureChange(fn, p = 42)    // lifts the captures as dependencies
// what happens to any return value from fn?
// returned from Reactive.OnCaptureChange as an (async) enumerator?

x = 101     // trigger fn
x = 2112    // trigger fn

// how is the variable x hooked in order to produce a trigger?
```

---

## Debug Capture (TBD)

> TBD: debug-only captures?

---

## Capture Context (TBD)

> TBD

A syntax that allows capturing current state of an object before assigning new values to it's properties.
This is returned as an IDisposable object that will reinstate the previous property values on Dispose.

```csharp
o := {x = 1, y = 2}

||o||
    o.x = 42
    o.y = 101
    // work with those values here

// Dispose/Revert on leaving capture scope

// o.x == 1
// o.y == 2
```

That would also suggest that capture blocks themselves could be multi-threading / execute separately from other parts of the function if the dependencies would allow it. Not sure if this 'feature' would be desirable for it would make reasoning about the code harder.

```csharp
v := 42
async |v|
    // async code block (async TBD)
```

> How do we allow to opt-in for all these different capture behaviors?

> Add syntax/semantics for auto-disposing captured vars?

> Do captures also wait for nested async calls (join) until exiting their scope? - Yes.

Read-only capture are never a problem, the problem exists when using pointer-captures that are written to sometime during the execution of the function/lambda or code block.

We might not always want to make a hidden state object to store their 'captures'. New in dotnet is `static` lambdas...
