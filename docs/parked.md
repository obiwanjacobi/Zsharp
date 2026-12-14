# Parked Ideas

Ideas that didn't make the cut.

## Functions

> TBD: Allow local functions? and types to be made public. See also the discussion about calling public nested functions in [Fluent Functions](./lang/functions.md#Fluent-Functions) and the `.>` operator.

> TBD: Auto-Fluent syntax? `Build(p: MyStruct).>Into(target: Stream)`

```csharp
baseFn: (p: Str)
    // export local function makes it available
    pub nestedFn: (p: U8): Bool
        ...

s := "42"
// have to 'instantiate' the parent function...
b := baseFn(s).>nestedFn(42)
```

We do need a new operator `.>` because the standard `.` would indicate the (nested) function is called on the return value of the parent function.

---

A syntax to force fluent interface regardless of return type

```csharp
// return type of add is void!
// need a new operator?
c.add(4)>.sub(2)
// disregards result (even if void) and returns self-instance (c)
c..add(4)..sub(2)
```

---

## Errors

> In light of .NET support we may have to switch to using Exceptions. We could allow use of the error mechanism for Z# code only as an alternative to exceptions although exceptions will always be part of the possible error conditions. A .NET assembly will see the `Err<T>` type as a 'OneOf<T>' of the Z# Error object and T.

The error mechanism in Z# is not based on exceptions.
On the other hand, naked error value passing is tedious, error prone and does not guarantee handling of the error.

To create a robust error handling mechanism, it has been incorporated into the language. There are two keywords that deal with handling errors and syntax to specify errors can be returned from a function.

Errors are values returned from a function that cannot be ignored by the caller (When .NET exceptions are used, this becomes a problem).

The story starts when an error condition is detected and a function returns an error:

```C#
errorFn: (): U8!
    return Error("Failed")
```

The `!` on the return type indicates that you should pay attention, because this function can return an error!

Details on [using the `Error` type can be read here]('../types/error.md').

The calling code needs to have a way to deal with either a good return value from a function or handling the error. The primary keyword to use is `catch`, like so:

```C#
couldWork: (): U8!
    return Error("Sorry, I can't do that Dave.")

v = couldWork() catch(err)
    print(err.message())    // access error message
    return                  // exit control flow
use(v)
```

The catch keyword is specified after the function that could return the error, and it introduces a scope. This scope is where the handler code goes in case there is an error. The variable name that is used to hand the code the `Error` is specified inside the parentheses.

> TBD: use a more lambda-like syntax: `v = fn() catch -> (err)`? That would align more with [Error Handlers](#Error-Handlers).

Alternate way of handling more complex error conditions using a `match` expression.

```csharp
FnErr: (): U8!
    ...

a := match FnErr()
    err: Error -> 0
    custom: MyError -> return custom.fld    // return exits the function
    n: U8 -> n
```

A (predicted) common pattern is that a function will call many functions itself and as soon as one errors out, the function itself will simply stop and propagate the error to its caller. The `try` keyword is syntactic sugar for '`catch(err) return err`' and is specified in front of the function call. It can be used as follows:

```C#
MyFunc: (): Bool!
    // propagate error from function
    b := try couldWork() // try -> catch(err) return err
    // b is the plain type - without the Err<> wrapper type.
    use(b)
```

It takes away some of the noise of simple error handling.

The explicit keywords `catch` and `try` -and in a lesser sense `match` are explicitly chosen to make it clear how these errors are handled in the code.

Note that both `catch` and `try` strip of the `Err<T>` part from the return value of the function. So variable has no `Err<T>` component/decorator type, it's just its plain Type (`T`).

> TBD: use the `try` keyword for converting errors to exceptions?

> TBD: Use the `catch` keyword for convering exceptions to errors?

```csharp
throwsException: ()
    throw ...
returnsError: (): Void!
    return Error(...)

// using errors
throwsException() catch(err)

// using exceptions
try returnsError()
// what type of exception?
```

This would require the previous examples to use different keywords. Perhaps `tryError` and `catchError`? (then rename try and catch to `tryException` and `catchException`?) (`try-error` and `catch-error` / `try-expection` and `catch-expection`)

Or leave `try` and `catch` for exceptions (like in C#) and use `catchErr` and `tryErr` for errors?

Use `!` to propagate errors instead of `try`? What to use for exceptions?

```csharp
actionOrError: (): Void!
    // use ! to propagete errors
    v := couldWork()!
    use(v)
```

> What if multiple transitions between errors and exceptions take place? How do you preserve the original error/exception type? Have an `Exception` field in `Error` and store error instances in context data (under a fixed key) in an exception.

It would be benificial to have the option to handle exceptions on per call basis as this would blend better with the (Z#) error handling mechanism.

The `catch` and `try` keywords can only be used on functions that actually return errors.

```C#
myFunc: (): Bool
    ...

b := myFunc() catch(err)  // error! myFunc does not return errors
    ...
```

It is also possible to return an Error from a `Void` function - a function that has no return value.

```C#
voidFn: (): Void!       // Void with Err
    return Error("Failed")  // ok, exit function

// handle error on Void! fn
voidFn() catch(err)
    // handle error
    ...
```

It is also possible to trigger a `FatalError` anywhere.

```C#
noErrorFn: ()       // no Err return value specified
    return Error("Failed")  // error! no error return type
    FatalError("Abort!")    // ok, exit program
```

You can use the `return` keyword in a function to exit its execution of course.

---

### Error Scopes

For .NET Interop, we need a way to use the `try` and `catch` keywords for a block of code. Perhaps we could pin this to [Captures](capture.md)? Although both the capture and the `catch` keyword introduce an indent.

```csharp
fn: (): U8!     // can return Error
    a := 42
    try |a|     // any Error out of this block is forwarded
        // code here inside capture
    
    try |a|
        // capture code
    catch(err)
        // capture error code
```

Alternate idea:

The `Err<T>` type is not used at all*. `try` is not used on a per function basis but as a scope (typical try-catch usage) optionally used as a capture block.
`catch` can be still per function or as a try-handler - implicitly wrapping the function call in a try-block. The 'finally' block is implicit by using the defer keyword.

*) `Error<T>` can instead be (re)defined as `Error<T>: Exception or T` and used as a way to return exceptions or return values from a function invocation.

```csharp
// starts scope (optionally a capture)
try
    // catch-lambda (with exception type) for local handling
    handle := File.Open("file.txt") catch -> (err: FileNotFoundException)
        // handle FileNotFound
    ...
catch -> (err)      // err: Exception
    ...
```

Use multiple `catch` blocks.

```csharp
try
    ...
// order of appearance is important
catch -> (err: FileNotFoundException)
    ...
catch -> (err: EndOfFileException)
    ...
// Exception is propagated if not caught 
```

A 'finally' handler?

```csharp
try
    ...
finally 
    ...     // always executed even if error

...         // executed but not if error
```

Not the same as 'defer'

```csharp
try
    defer ...
    errdefer ...

...     // executed but not if error
// defer list always executed even if error
// errdefer list only executed if error
```

Throw a new Exception:

```csharp
err = ArgumentException("Not good", "param1")

// throw exception
Error(err)
err.throw()
exit err    // implies exit-fn at minimum
```

```csharp
// params in the same order as ctor of Exception (brittle)
Error<ArgumentException>("Not good", "param1")

// use named parameters
Error<ArgumentException>(message="Not good", paramName="param1")

// as tuple
p = { message="Not good", paramName="param1" }
Error<ArgumentException>(p)
```

> Are param names available on imported external assemblies?

Rethrow an existing Exception:

```csharp
// catch (Exception e) {
//     throw;
// }
catch -> (err)
    err.throw()     // can we track usage to generate 'throw'?
    Error(err)
    err.rethrow()   // make it explicit?
```

`throw` and `rethrow` functions are bound to the `Exception` type that will be emitted as a C# `throw` statement.

> TBD: use pattern matching to handle errors at location.

I like this option best. No exception try-catch. No error-catch stuff. Just this.

```csharp
// we don't have syntax yet that explicitly indicates throwing exceptions
exceptionFn : (): U8! = { ... }

// match expression returns a value
v := match exceptionFn()
    U8 value -> value
    // if not matched here, will bubble up, like normal exception
    Exception ex -> ... // implicit try-catch
    // if not matched here, will return error
    // must handle if function does not have an error-return
    Error err -> ...    // implicit error-hanlder
```

Do we want to allow exceptions (and errors) to be caught at a higher level? => Yes.

---

### Error Handlers

> We'll probably drop this for it does not add any value in a .NET context.

Use `catch` with a handler function instead of an inline handler? Function Interface needed for the error-handler function.

> How can the handler-function direct control-flow?

```C#
errorHandler: (err: Error): Bool!
    return err          // try functionality, same as...
    return false        // could not handle, propagate err
    return true         // error is handled, continue
    return Error("New Error", err)

errorFn: (): U8!
    return Error("Failed")

v := errorFn() catch(errorHandler)
```

> Test for error type

How to test for the type of error or if a field is available.
Cannot use compile-time extensions because type of error is determined at runtime.

```C#
errorFn: (p: U8) U8!
    if p = 42
        err42 = MyError     // custom error type
            ...
        return Error("Custom Error Type", err42)
    else
        return Error("Standard Error")

v := errorFn(42) catch(err)
    // control flow: using typeid
    if err#typeId = MyError#typeId
        ...

v := errorFn(42) catch(err)
    // value: match
    a := match err
        myErr: MyError -> ...
        _ -> ...

v := match errorFn(42)
    n: U8 -> // use normal return value
    myErr: MyError -> ...
    _ -> ...
```

> We may need to capture local variables for the error handler to access. How will that work?

---

### Fatal Errors

What some call 'panic' also known as exit().

For some type of errors you want to crash and have diagnostics.

```C#
// exits program
FatalError("panic!")
FatalError("panic!", err)
```

> What errors are fatal? DivideByZero, StackOverflow, OutOfMemory, ... ??

---

### Error Trace

When an error is returned from a function and it naturally bubbles up the call stack, a trace can be made of all the code sites it visits.

This diagnostic information can be useful for tracking down problems.

---

> How to access standard errors (make a list of standard errors?)?

---

## Modules

### Multi-file Modules

Multiple code files can be part of the same module within the same assembly.

> Should there be a way to mark a module as open/closed for extension?
 No. Only multiple files within the same assembly (compilation).

> What about file-scope state?

```csharp
// file-scope
#module this_is_my_module
globalVar: U8 = 42  // accessible by all files in module?
```

Yes. module-static state is accessible by all module files.

From [Variables](lang/variables.md), Global Variables:

> TBD: in file scope or module (multiple files) scope?

### Dotted Module Names

From [Use](modules/use.md). Module names can no longer contain a `.`: the folder hierarchy is the namespace hierarchy.

When module names look the same:

```C#
// module #1
#module MyModule
#pub MyFunc

// module #2
#module MyModule.MyFunc

// module #3
#module UsingModule
#use
    // imports module #2
    MyModule.MyFunc
    // imports module #1 - MyFunc
    Alias = MyModule.MyFunc
```

### Dotted Pub Aliases

From [Pub](modules/pub.md). Alias names can no longer contain a `.`: namespaces are made with folders.

By using an alias the name of the public item can be renamed to something new. It can also be a way to simulate namespaces.

```C#
#module alias_example
#pub MyNamespace.MyFunc = MyFunc

MyFunc: ()
    ...
```

```C#
#use alias_example

MyNamespace.MyFunc()
```

> TBD: This can conflict with module names with namespaces. Drop this?

### Explicit Include of Project Modules

From [Assembly](modules/assembly.md). Dropped: all compiler assets in the project folder hierarchy are included automatically.

Here an example of an assembly that includes module1 and module2 that are compiled in this project (not external):

```csharp
#assembly Name.OfMy.Assembly

// included in the compiled assembly
#include
    implModule1
    implModule2
```

The `include` keyword includes the compiled source code module into the specified assembly.

> TBD: include by file names?

```csharp
#assembly Name.OfMy.Assembly

// included in the compiled assembly
#include
    file1.zs
    file2.zs
```

> TBD: Include all by default and Exclude files specifically?

> TBD: if local modules are included by file name, they could be specified using the `use` keyword and we would not need the `include` keyword. Then again, the `include` keyword could be a general way to include a file's content into another file. However that is not how it is used here. `include` in the assembly file could (be made to) mean to include a library as source code (point to -remote- root folder).

> Or perhaps introduce a `load` that distinguishes between different `include` flavors?

```csharp
#assembly Name.OfMy.Assembly

// included in the compiled assembly
#include
    file1.zs
    folder/src  // include a folder (recursive)
    'http://project.github.com/master/src'    // remote source
```

### Use with a File Path

From [Use](modules/use.md). Dropped: folders are namespaces, so a module is referenced with its qualified (dotted) name.

```csharp
#use subdir/folder/file      // no .z extension necessary
```

### Multiple Modules in One File

> TBD: Allow multiple modules to be defined in the same file.

```csharp
#module Module1
    // code for Module1 goes here (indented)

#module Module2
    // code for Module2 goes here (indented)
```

The only difference between global and scope `module` directive is that the next line either is indented or not. That may be a bit tricky.

## Types

### Type Manipulation Operators

From [Types](lang/types.md). Replaced by the structural operators (`<+` `<-` `<|` `<&` `<^`), see [Structural Type Construction](lang/types.md#structural-type-construction).

The `|`, `&` and `^` operators act on the memory of a type (sort of).

`and` and `or` operate on the logical type.

#### Type Commonality

Common fields in all types.

```C#
MyStruct: Struct1 & Struct2
```

A compiler error is generated if no fields are common - the type defined is empty.

---

#### Type difference

Think of this as an inverse union.

```C#
Difference: Struct1 ^ Struct2
```

> Can the `|`, `&` and `^` be combined in one declaration? What is the precedence of these operators? => No precedence, use brackets.

```csharp
MyStruct: (Struct1 & Struct2) | (Struct3 ^ Struct4)
```

---

#### Subtracting from Types

Create a new type based on an existing type minus some fields.

```csharp
// syntax?
MyStruct: BaseStruct - { fld1: Str, fld2: I32 }
```

Adding to types is a simple matter of:

```csharp
MyStruct : BaseStruct
    addFld1: Str
    addFld2: I32
```

> This suggests inheritance and .NET does not allow inheritance on structs.

But more consistent would be something like:

```csharp
MyStruct: BaseStruct + { fld1: Str, fld2: I32 }
```

Or can we write subtracting like this?

```csharp
MyStruct: BaseStruct - 
    fld1: Str
    fld2: I32
```

Which is kind of confusing...

---

#### Multiple Inheritance

> Not real inheritance!

Type addition.

```C#
MyStruct: Struct1 and Struct2
```

Laid out in memory in order of definition.

> How to move the 'self' pointer? => All info is available at compile-time.

```csharp
MyStruct: Struct1 and Struct2
structFn(self: Struct2, U8)
    ...

s: MyStruct
    ...

s.structFn(42)      // the 'reference' to the structFn has to go past Struct1
// Also goes for Ptr's to sub-parts

// explicit offset? (verbose!)
structFn(s#offset(Struct2), 42)
```

### Structure Composition

From [Structures](lang/structures.md). Replaced by containment for structures and inheritance for classes, see [Composition](lang/structures.md#composition).

New structure types can be made from other structure types by the following methods:

- Inheritance
- Containment

...or a combination of these.

Here is an example of inheritance:

```C#
MyStruct
    field1: U8

MyDerived: MyStruct
    field2: Str
```

`MyDerived` has two fields: `field1` and `field2`. An instance of  the `MyDerived` structure can be treated as an instance of the `MyStruct` structure.

Inheritance makes the structure bigger.

> Multiple inheritance will not be supported.

> TBD: default to 'closed' structured and explicitly 'opening' them up for inheritance. Syntax is iffy.

```csharp
// Any looks weird
MyStruct: Open<>
MyStruct: Open<Any>
    ...

OpenDerived: MyStruct+      // open type-operator?
OpenDerived: Open<MyStruct>
    ...

// closed even if MyStruct is open
ClosedDerived: MyStruct
    ...
```

Here is an example of containment:

```C#
MyStruct
    field1: U8

MyContainer
    cnt: MyStruct   // can this be anymous?
    field2: Str
```

The `MyContainer` structure still has the `field1` from `MyStruct` but it has to be reached by the `cnt` field. Here is how the structure would be initialized:

```C#
s : MyContainer =
    cnt.field1 = 42
    field2 = "OK"
```

> Unions in structures are not supported at this moment. C#15 does support unions.

The interop .NET keyword (class,record,struct) used for each case is TBD. Once a (.NET) struct, it cannot be derived from.


### Struct to Record Mapping

From [Reference](lang/reference.md). A structure is now a .NET `struct` and a class (`: Ref`) a .NET class.

| Z# | C# |Description
|--|--|--
| struct | record | Reference Type with value semantics
| custom data type | struct | A value object

### Struct Derivation

Replaced: structures embed their base type, only classes derive (see [Composition](lang/structures.md#composition)). The original text:

From [lang/templates.md](lang/templates.md):

```csharp
MyStruct
    ...
OtherStruct: MyStruct       // derive from MyStruct
    ...

typedFn: <#T: MyStruct>(p: T)  // accept type (derived from) MyStruct
    ...

o := OtherStruct             // instantiate struct
    ...

typedFn(o)                  // type inferred and checked
typedFn<MyStruct>(o)        // base type explicit
typedFn<OtherStruct>(o)     // derived type explicit
```

From [lang/templates.md](lang/templates.md):

// require specific type (or derived) with parameterless construction

From [lang/interfaces.md](lang/interfaces.md):

// The interface can only be implemented on MyStruct (or derived) types.

From [lang/interfaces.md](lang/interfaces.md):

Derived Types can override functions and call 'base' implementations.

```csharp
// as a specialized template?
TypeInterface<MyStruct>
    staticFn: (p: U8): U8
        // implementation here

TypeInterface<DerivedFromMyStruct>
    staticFn: (p: U8): U8
        // call 'base' as normal 'static' function
        return MyStruct.staticFn(p)
```

From [types/error.md](types/error.md):

The `Error` type can be used to derive from to create custom errors with extra data fields.

From [types/error.md](types/error.md):

    err := MyError                   // just like any struct

From [lexical/symbols.md](lexical/symbols.md):

| `T` | `MyStruct: Base` derive / based on | ✅ |

### Structure Assignment by Reference

From [Assignment](lang/assignment.md). Replaced: a structure is copied by value, a reference-struct by reference, and mutability is part of the type (see [Structure Assignment](lang/assignment.md#structure-assignment)).

Assigning structures works the same as scalar values but for structures only the reference is copied.

```csharp
s := MyStruct
    fld1 = 42
    fld2 = "42"

// reference passing
x := s

// this will make a new copy of Struct
// '<=' copies the instance
// '^' makes the result mutable
// ':' inferres the type for the var
x :<=^ s     // mutable assignment

// only changes x, not s
x.fld1 = 101

b := (s.fld1 = 42)
// b = true
```

For more on the `<=` operator, see [Structure Transformation](./structures.md#transformation-mapping).

| .NET emits | .NET imports |
| -- | -- |
| TBD: Depends on whether a Z# struct becomes a .NET `struct` or a `record` class (see [Z# to .NET](../interop/dotnet.md#todo)). Copying only the reference requires a reference type; `<=` then maps to a clone (record `with`). For a .NET `struct`, plain assignment already copies. | TBD: Assigning a .NET class instance copies the reference, which matches. Assigning a .NET struct copies the value, which does not match the rule above. |

### Immutable Types TBD

From [Types](lang/types.md#immutable-types). Resolved: `Imm<T>` enforces immutability.

> TBD: now that the default is immutable, this should perhaps be reconsidered.

### Conditional Assignment on .NET null

From [Assignment](lang/assignment.md#conditional-assignment). .NET nullables are imported as `Opt<T>` (see [Optional Values](lang/optional.md)).

Only works with `Opt<T>` values or dotnet `null` types.

### Atomic Multi-field Assignment

From [Assignment](lang/assignment.md#atomic-type). Resolved: `<|=` sets several fields under one lock, a capture block holds the lock and works on the instance itself.

> TBD: Syntax to set multiple fields under lock?

```csharp
Struct
    fld1: U8
    fld2: Str

s: Atom<Struct>
// using object notation?
s = {fld1: 42, fld2: "42"}  // Atom overrides = operator

// or a capture?
|s|
    s.fld1 = 101
    s.fld2 = "101"
```

### Capture Write-back

From [Capture](lang/capture.md). Dropped: a capture block on an `Atom<T>` works on the instance itself (see [Atomic Type](lang/assignment.md#atomic-type)).

In case of a mutable capture, it's value is written back to the original storage when the block of code is completed (thread-safe?).

> We do need a mechanism to handle conflicts when writing back captured data? Or is this managed by using the correct Data type wrapper (`Atom<T>`)?

Captures also may be used as a synchronization mechanism for shared data. At the start of a capture a copy is made of the data and the code (function) works with that copy. The actual value may be changed (by another thread) in the meantime.

Function-captures may want to use different mechanism to synchronize access to shared/global state. We could use data type wrappers like `Atom<T>` to indicate this strategy. By default a global variable state is read at first access by the function and compared with the actual value before a new value is written at the end of the function (optimistic locking).

### Atom Disposal

From [Assignment](lang/assignment.md#atomic-type). Replaced: `Lock()` returns a scope that unlocks when disposed.

`Atom<T>` implements IDisposable and unlocks automatically on destruction when going out of scope.

### Other Uses of `use`

The `use` keyword now disposes an `IDisposable` (see [Use](lang/defer.md#use)). The `#use` directive is unchanged. The other uses of `use` that were explored:

From [lang/defer.md](lang/defer.md):

> TBD: can the whole `defer` mechanism be replaced by simply following the C# `using` (IDispose) mechanism? How useful is `defer` in a Garbage-Collected language?

```csharp
// scoped
resource := AcquireResource()
use resource
    // use resource here

// dispose
```

```csharp
// auto scoped
isRunning :=^ true  // ^ mutable
use
    isRunning = false

// execute use block
```

From [lexical/keywords.md](lexical/keywords.md):

> TBD: `use` keyword to bring other things in scope besides modules.

```csharp
MyStruct
    fld1: U8
    fld2: Str
s = MyStruct
    ...

// with scope/indent?
use s
    fld1 = 42   // MyStruct.fld1 of s

// without scope/indent?
use s
fld1 = 42   // MyStruct.fld1 of s
```

From [lexical/keywords.md](lexical/keywords.md):

| `use` | inline module imports? IDisposable wrapper?

From [lang/functions.md](lang/functions.md):

use s       // use 'use' keyword
    .fn1()  // continue with indent
    .fn2()
    .fn3()
    .fn4()
```

From [lang/functions.md](lang/functions.md):

// use / with
use c
with c

From [lang/variables.md](lang/variables.md):

with x
    ...

use x
    ...

From [modules/use.md](modules/use.md):

    use mod1        // load at runtime?

From [modules/use.md](modules/use.md):

Does loading at runtime (`use`) require the containing function to have an `Err<T>` return type? Will the program be aborted when the module is not found or can it be handled gracefully? (yes)

From [lang/assignment.md](lang/assignment.md):

`Lock()` returns a scope (`IDisposable`) that unlocks the atom when it is disposed at the end of the scope.

### Lock and Floating Disposables

Resolved: `use a.Lock(500)` unlocks, `Lock()` returns an error on timeout, and a disposable value must be disposed, stored, passed on or ignored explicitly (see [Use](lang/defer.md#use)).

From [lang/assignment.md](lang/assignment.md):

a.Lock(500)         // mandatory timeout
defer a.Unlock()    // defer keyword

use a.Lock(500)     // explicit IDisposable scope

From [lang/assignment.md](lang/assignment.md):

> TBD: What does `Lock()` do when the timeout expires?

From [lang/defer.md](lang/defer.md):

> TBD: can the compiler figure out what disposable resources are left 'floating' when it exits the function and automatically clean those up?

- The disposable resource that was not passed to any function, assigned to a (global) variable or returned from the function.

### Volatile Memory Fences

From [Assignment](lang/assignment.md#volatile). Resolved: the .NET memory model, see [Volatile](lang/assignment.md#volatile).

> TBD: Memory Fences! => default .NET

Implemented with the `Volatile` dotnet class.

| .NET emits | .NET imports |
| -- | -- |
| TBD: Reads and writes become `Volatile.Read` and `Volatile.Write` (see above). Memory fences: see the TBD above. | TBD: How is a .NET field marked `volatile` seen in Z#? As `Volatile<T>`? |

### Array Literal Syntax

From [Array](types/array.md). Resolved: creating data uses `()`, indexing and ranges use `[]`. The array literals in array.md were changed from `[1, 2, 3]` to `(1, 2, 3)`.

Should creating data use the same operator/syntax as indexing?
Introduce a syntax difference between indexing/ranges `[]` and making data `()`?

### Range Syntax

From [Range](types/range.md). Resolved: `[a..b]` is an index range (selects), `(a..b)` is a number sequence (makes data). The replaced text:

## Syntax

> Note: Range's stop or end term is exclusive!

```csharp
[1..4]      // closed range (skip first)
[..4]       // from start
[4..]       // till end
[..]        // all
[0]         // first
[-1]        // last
[..-1]      // till one before end

// TBD
[3..=9]     // inclusive end?
[a..=z]     // allow chars?
```

> Note negative values in ranges used for indexing arrays and lists, mean 'count backward from the end of the array'. Negative numbers in range expressions to generate number sequences mean literal negative numbers.

```csharp
rng := Range(1, 6)     // allow??
```

```csharp
arr := (1, 2, 3, 4, 5, 6)
// index-based array composition?
x := arr[0, 3, 1, 4]
// x: Array<U8> = (1, 4, 2, 5)
// x cannot be a Slice
```

> TBD

A range results in a (virtual) list with numbers. So shouldn't the syntax reflect a list?

```csharp
rng := (0..10)       // range from 0 to 9 -incl.
stp := (0..10: 2)    // 0, 2, 4, 6, 8
stp := (0..10+ 2)    // alternate syntax? (bc ':' is for type)
stp := (0..10; 2)
stp := (0..10, 2)
```

> TBD: use list syntax `()` when creating range objects. Use index syntax `[]` when extracting from Array or List objects.

### Step

A third optional parameter for a range is the step the value takes on each iteration.

```csharp
// forward
[0..5]
[0..5: 1]   // same
[5..0: 1]   // does not iterate.

// backward
[5..0: -1]
```

If no step is specified it is always 1. This means that non-normalized ranges with start > end, will not iterate - a behavior that is most useful/common/expected I think.

> `.NET`: how does C# behave concerning non-normalized ranges and iteration? => Throws an `ArgumentOutOfRangeException` on `Range` ctor.

if x in [0..100]

flt := [0.0..1.0: 0.2]  // 0.0, 0.2, 0.4, 0.6, 0.8

> TBD

Add a negative sign to do a reverse range?

```csharp
loop n in [8..0]    // reverse range
loop n in -[0..8]   // neg operator on fwd range
    for_n_7_6_5_4_3_2_1_0
```

---

---

> TBD

Use a specific range syntax to indicate if the indices are inclusive or exclusive.

```csharp
incl := [1..6]       // 1 and 6 are both part of the range
excl := (1..6)       // 1 and 6 are not part of the range
half := [1..6)       // 1 is incl, 6 is excl
other := (1..6]      // 1 is excl, 6 is incl
```

https://www.cuemath.com/algebra/interval-notation

From [Symbol Charter](lexical/symbols.md):

| `Pre` | `-a` negate, `-[0..5]` reversed range | ✅ |
| `D` | `[0..10 / 2]` range step | ✅ divide the range into steps |
`x in [0..9]`
| `D` | `(0..10)` range in list syntax | ✅ No collision now the cascade is gone: `..` always means range. |

From [Range](types/range.md), Range Type (index ranges have no step):

```csharp
Range
    begin: U32?
    end: U32?
    step: U32 = 1
```

From [Flow](lang/flow.md):

```csharp
// or using step?
loop n in (0..5:-1)
```

### Negative Steps

Dropped: a step is always positive, reverse a sequence with `-(…)` (see [Range](types/range.md#step)).

From [types/range.md](types/range.md):

```csharp
// forward
(0..5)
(0..5 / 1)      // same
(5..0 / 1)      // does not iterate.

// backward
(5..0 / -1)
```

If no step is specified it is always 1. This means that non-normalized ranges with start > end, will not iterate - a behavior that is most useful/common/expected I think.

From [lang/flow.md](lang/flow.md):

// or using step
loop n in (5..0 / -1)
    ...

From [lexical/symbols.md](lexical/symbols.md):

| ✅ divide the sequence into steps. Not on index ranges (for now). |

### Variable Number of Parameters

From [Functions](lang/functions.md#variable-number-of-parameters). Resolved: `Params<T>` with separate arguments and `...` spread, emitted as `params ReadOnlySpan<T>`.

Not really supported but you can fake it with an Array: all of same type. For .NET interop an `Any` (object) type is available.

> TBD `Params<T>` type as a way to specify an array as parameters... (C#: `params object[] p`)

```C#
varFunc: (p: U8, varP: Array<Any>)
    ...
varFuncTempl: <#T>(p: U8, varP: Array<T>)
    ...
varFuncParams: (p: U8, varP: Params<Any>)
    ...
varFuncSpread: <#T>(p: U8, ...varP: Array<T>)
    ...

// different types allowed for 'Any'
varFunc(42, (1, 3.14, "42"))

// same types (or derived) for template
varFuncTempl(42, (1, 2, 3, 4, 5, 6))

// different types as parameters
varFunc(42, 1, 3.14, "42")
```

### Deconstruct with Ref Parameters

Resolved: `deconstruct` is self-bound and uses `Out<T>` parameters (see [Deconstructing a Structure](lang/assignment.md#deconstructing-a-structure)).

From [lang/assignment.md](lang/assignment.md):

```csharp
//  override the function name for deconstruct (overloads)
deconstruct: (fld1: Ref<U8>, fld2: Ref<Str>)
```

From [lang/assignment.md](lang/assignment.md):

| TBD: A custom `deconstruct` becomes a `Deconstruct` method with `out` parameters for the `Ref<T>` parameters. Deconstructing by field name is resolved at compile time and has no .NET form. | TBD: .NET types with a `Deconstruct` method (records, tuples) deconstruct in order. Can they also deconstruct by name? |

From [lang/types.md](lang/types.md):

| `Out<T>` | Out parameter (TBD) Use `Mut<T>` as out parameter? |

### Type and Variable Mutability

Replaced: the type decides field mutability (`Mut` marker), the variable decides reassignment (`=^`), parameters never copy (see [Structure Assignment](lang/assignment.md#structure-assignment) and [Mutability](lang/structures.md#mutability)).

From [lang/assignment.md](lang/assignment.md):

### Structure Assignment

The mutability of structures and reference-structs is part of their type (see [Type Manipulation](types.md#type-manipulation)): `MyStruct` is immutable, `Mut<MyStruct>` (`MyStruct^`) is its mutable counterpart. For scalar values, including custom data types, mutability is tracked on the variable.

Assigning (`=`) a structure copies its value. Assigning a reference-struct copies the reference: both variables refer to the same instance. As long as the type is immutable, this difference cannot be observed, so `=` works the same for both.

```csharp
s := MyStruct
    fld1 = 42
    fld2 = "42"

x := s          // structure: a copy, reference-struct: the same instance

b := (s.fld1 = 42)
// b = true
```

Use `<=` to copy an instance. Adding `^` gives the copy the mutable type: the compiler uses the obvious mutable type for `MyStruct`. When there is none, or the choice is ambiguous, it is a compile error. This works the same for structures and reference-structs.

```csharp
// '<=' copies the instance
// '^' makes the result mutable
// ':' infers the type for the var
x :<=^ s        // mutable copy

// only changes x, not s
x.fld1 = 101
```

An immutable type (or variable) is never converted to a mutable one implicitly. The other way around is fine.

```csharp
x :=^ s             // error! s has an immutable type: use x :<=^ s

m :<=^ s
i: MyStruct = m     // ok: mutable to immutable
```

For a reference-struct, mutable to immutable gives a read-only view on the same instance: the instance cannot be changed through the immutable variable, but changes made through the mutable variable are visible. Use `<=` for an immutable copy, or `Imm<T>` to enforce immutability (see [Immutable Types](types.md#immutable-types)).

```csharp
m :<=^ r                    // mutable reference-struct
v: MyRefStruct = m          // view: sees changes made through m
c: MyRefStruct <= m         // copy
k: Imm<MyRefStruct> = m     // error! m is mutable: use k: Imm<MyRefStruct> <= m
```

A copy is always explicit in code. Assigning a mutable structure with `=` to a mutable target would copy it silently, so that is a compile error: use `<=`. This includes passing it as an argument for a mutable parameter, and returning it. A mutable reference-struct can be assigned with `=`: both variables refer to the same instance.

```csharp
m :<=^ s
m2 := m             // error! m is a mutable structure: use m2 :<=^ m

fnMut: (p: MyStruct^)
    ...
fnMut(m)            // error! pass a reference (Ref<T>) or copy explicitly
```

For more on the `<=` operator, see [Structure Transformation](./structures.md#transformation-mapping).

| .NET emits | .NET imports |
| -- | -- |
| A structure assignment is a .NET `struct` copy, a reference-struct assignment a reference copy. `<=` on a structure is emitted as a plain .NET `struct` copy; on a reference-struct it creates a new instance (of the mutable type with `^`) with the fields copied. | A .NET `struct` is copied and a .NET class is assigned by reference, as with Z# structures and reference-structs. An imported .NET `struct` with fields that are not `readonly` is a mutable type. An immutable version of it is a new Z# type. |

From [lang/assignment.md](lang/assignment.md):

```csharp
Struct: Mut     // mutable struct type
    fld1: U8
Class: Mut<Ref> // mutable class type
    ...
s := Struct     // imm var of mut instance
    fld1 = 42

s.fld1 = 101    // does imm var protect field?

x :=^ s         // mut var of mut type
x = Struct      // reassign with new instance
    ...

ImmStruct
    ...
v :=^ ImmStruct
    ...
fnMut: (p: Mut<ImmStruct>)
    ...
fnMut(v)       // error: ImmStruct is imm (even if var is mut)

fnImm: (p: ImmStruct)
    ...
fnImm(v)        // imlicit copy!
fnImm(p <= v)   // use copy op?
```

From [lang/structures.md](lang/structures.md):

`Ref<T>` makes a reference-struct with the fields of a structure. The reference-struct has no relation to the structure (see [Type Manipulation](types.md#type-manipulation)). Fields can be added:

From [lang/types.md](lang/types.md):

A wrapper type means something different depending on where it is used. In a type definition (`:`) it transforms the type. In a declaration it modifies how the value is used.

| Wrapper | In a type definition | In a declaration |
| -- | -- | -- |
| `Opt<T>` / `T?` | `MyOpt: MyStruct?`: every field is optional | `x: MyStruct?`: the struct may be missing |
| `Mut<T>` / `T^` | `MyMut: Mut<MyStruct>`: every field is mutable | `x: Mut<MyStruct>`: the variable is mutable |
| `Ref<T>` | `MyRef: Ref<MyStruct>`: a reference type with the fields of `MyStruct` | `p: Ref<MyStruct>`: the value is passed or held by reference |

From [lang/types.md](lang/types.md):

> The same registry provides the mutable type that `:<=^` picks. Open: how a counterpart is registered, and what happens with several candidates.

From [lang/types.md](lang/types.md):

TODO:
- How is `Mut<T>` placed on a struct to make its member mutable?
- Do you have to individually mark them as such?
- How to make an immutable var to a mutable struct?
- How to make a mutable var to an immutable struct?

From [lang/types.md](lang/types.md):

| Erases `Mut<T>` and emit `T`: a `Mut` field becomes a plain field, an immutable field becomes `readonly`; nested positions (`List<Mut<T>>`, parameters, return types) get a `MutableAttribute` attribute. | A .NET field that is not `readonly` is `Mut`; a property is `Mut` when it has a setter. |

From [lexical/symbols.md](lexical/symbols.md):

| Value/type modifier | `! ? ^` after `=` | Wrap the assigned value: `=?` Opt, `=!` Err, `=^` Mut |

From [lang/functions.md](lang/functions.md):

### Mutable Parameters

Gives the caller an indication that the (out) parameter will be changed.

```csharp
immFn: (p: Mut<U8>)
// shorter using type operators
immFn: (p: ^U8)
```

### Mutability Sweep

Replaced by the type/variable mutability model (see [Structure Assignment](lang/assignment.md#structure-assignment)).

From [lang/assignment.md](lang/assignment.md):

```C#
MyStruct
    field1: U8

s: Mut<MyStruct>
s.field1 = 42
```

From [lang/assignment.md](lang/assignment.md):

| TBD: A swap through temporaries, like C# `(x, y) = (y, x)`. Is an anonymous struct created, or is it optimized away? | n/a |

From [lang/structures.md](lang/structures.md):

MutStruct: Mut<ImmStruct>       // mutable structure that embeds ImmStruct
MutRefStruct: Ref<ImmStruct>    // reference-struct that embeds ImmStruct
MyDerived: Mut<MyRefStruct>     // mutable reference-struct derived from MyRefStruct
```

Embedded fields take the mutability of the embedding type. A reference-struct derives only from a reference-struct with the same mutability (for now).

From [lang/structures.md](lang/structures.md):

```csharp
MyStruct
    fld1: U8
    fld2: Str

s = Mut<MyStruct> =      // mutable
    fld1 = 42
    fld2 = "42"

From [lang/types.md](lang/types.md):

> TBD: Can single fields be marked `Mut` in an immutable type (see below)?

```csharp
// mutable struct members
MyStruct
    fld1: Mut<U8>
    fld2: Mut<Str>
```

From [lang/types.md](lang/types.md):

```csharp
// mutable struct
MyStruct
    fld1: Mut<U8>
    fld2: Mut<Str>

// an immutable version of MyStruct
ImmStruct: Imm<MyStruct>
// ImmStruct
//   fld1: U8
//   fld2: Str
```

From [lang/types.md](lang/types.md):

// an mutable version of MyStruct
MutStruct: Mut<MyStruct>
// MutStruct
//   fld1: Mut<U8>
//   fld2: Mut<Str>

From [lang/types.md](lang/types.md):

// make type writable
MyReadOnlyStruct: Mut<MyStruct>
MyReadOnlyStruct: MyStruct^

From [lang/functions.md](lang/functions.md):

s := Mut<MyStruct>
    ...

a := s.constFn(42)

From [lang/functions.md](lang/functions.md):

There is no other way of passing parameters to functions than by value. That means, that the parameter value is _copied_ from the caller site into the context of the function.

From [lang/functions.md](lang/functions.md):

That also means that if a parameter is to be passed by reference, an explicit pointer to that value has to be constructed and passed to the function.

> The compiler can still use an immutable reference for optimizations. The by-value model is how you should think about it.

From [lang/variables.md](lang/variables.md):

> TBD: Is there a difference between immutable variables and function parameter that are immutable?

```csharp
// this can never change
i := 42
// this can never become an immutable variable
m : Mut<U8> = 101

// error cannot (re)assign imm var
i = m

// guarantees that param will never be changed
fn: (constP: I8)
    ...

// can pass imm var to imm param
fn(i)
// can pass mutable var to imm param
fn(m)
```

This would mean that an imm var cannot be assigned (outside of initialization) but can be passed as an imm param.

Do we need different syntax (or type) for that?

### Field Store and Import Mutability

Resolved: imported .NET types with writable members are `Mut` types with individual read-only members (see [Assignment](lang/assignment.md)).

From [lang/assignment.md](lang/assignment.md):

| TBD: A field store on the struct instance. | TBD: Assigning to a .NET property calls its setter (`set_` prefix, see [Z# to .NET](../interop/dotnet.md)). Are imported .NET fields and properties always `Mut`, or only when they have a setter / are not `readonly`? |

From [lang/types.md](lang/types.md):

| A .NET field that is not `readonly` is `Mut`; a property is `Mut` when it has a setter. |

From [lang/structures.md](lang/structures.md):

| A .NET type with fields that are not `readonly` is a `Mut` type. |

### Spread Argument Count

From [Assignment](lang/assignment.md#deconstructing-function-parameters). Resolved: more items than parameters is a compile error, unless the last parameter is a `Params<T>`.

```C#
// what if the param count does not match array item count?
```

### Structures Cleanup

From [structures.md](lang/structures.md). Replaced by containment (structures are not substitutable), `...` deconstruction, `()` for lists and `{}` for structures, and the mutability model (`Mut` types, `=^` variables).

A name and a set of fields is required in order to define a structure. Structures (that do not derive) cannot be empty - have no fields.

// MyStruct : MyBase
s : MyBase = MyStruct
    field1 = 42
    field2 = "42"
```

> Use `{}` for object syntax?
> Use `()` for list syntax?

// deconstruct - creates new vars
(fld1, fld2) := a        // -or- (confusing: list-operator)
fld1, fld2 := a
fld1, fld2 := ...a       // spread operator?

- Have a different syntax for accessing mutable and immutable data. The source code will tell you explicitly. Not sure about the details.

### Field Lists

Replaced by [Field Lists](lang/structures.md#field-lists): in order, by name or mixed; `{ }` takes the expected type; the block form only in declarations.

From [structures.md](lang/structures.md), instances:

```csharp
// syntax?
fn({field1 = 42, field2 = "42"})
fn(MyStruct 
    field1 = 42
    field2 = "42")
```

From [structures.md](lang/structures.md), Tables:

> Find a way to allow to easily define tables of data using struct types in an array.

If we allow this, then we can also move towards easy structure instantiation (ala JS/Json).

```csharp
// TODO: a different syntax is used here!
// or any combination of these??
```

From [structures.md](lang/structures.md), Anonymous Structures:

> We want to line up the syntax (and semantics) with the parameters of a function call. Adopting a global rule that 'field-lists' (tuples, function params, deconstructs etc) can be build in-order or named or a combination (see function parameters). Array initialization too? `arr = (1, 2, 3, 4)` - has no field names!

From [functions.md](lang/functions.md), Parameter Containers:

```csharp
a := { s := "42", p := 42 }
```

### Map Literals and .NET Construction

Replaced by indexer entries in a [field list](lang/structures.md#field-lists) (`{ ["k"] = 1 }`) and .NET construction by name.

From map.md:

> TBD what would be the syntax to declaratively define a map?

```csharp
map := ["key1" = 1, "key2" = 2, "key3" = 42]
map := {
    "key1" = 1
    "key2" = 2
    "key3" = 42
}
```

From map.md:

```csharp
// use tuple syntax to create maps?
// How is this not a struct?
m := {p1 = 42, p2 = "42"}
// special syntax?
m := {p1 <= 42, p2 <= "42"}
m := {p1 .= 42, p2 .= "42"}     // for structs specifically?
fn(m)
```

From map.md:

> Current model: object literals initialize fields with `=` (`{ fld1 = 42 }`). `<=` is the mapping operator, not a field initializer. The map literal syntax is open (Symbol Charter, open decision 10).

From map.md:

```csharp
// use array/list syntax to create maps? (associative arrays)
m := (a = 42, b = "42")
// or object syntax?
m := {p1 = 42, p2 = "42"}
// or special object syntax?
m := {p1 <= 42, p2 <= "42"}  // '<=' is reserved for mapping!
m := {p1 = 42; p2 = "42"}    // different separator?
```

From structures.md, Field Lists .NET table:

| Named arguments become C# named arguments. Values in order and mixed values are matched to the slots at compile time. | The field order of a .NET type is not reliable: create a .NET type from values by name. |

From structures.md, intro .NET imports cell:

A .NET `struct` is a structure: create it by setting its fields by name. TBD: how a .NET constructor with parameters is called.

From symbols.md, `[ ]` row:

map literal `["k" = 1]` ❓

From symbols.md, Open Decisions:

10. Map literal: `{ "k" = 1 }`, `[ "k" = 1 ]`, or constructor only?

From interop/zsharp.md:

> How do you instantiate a new instance of a .NET class?

### Embedding as a Part

Replaced by [Embedding](lang/structures.md#embedding): `_` copies the field definitions; the embedded type is gone after the definition. Name the field to refer to it as a whole. Unions (shared memory) in structures parked.

From structures.md, Embedding:

When the contained field is named `_`, the fields of the contained structure are on the defining structure itself:

From structures.md, Embedding:

> TBD: To reach an embedded structure as a whole, name the field instead of using `_`?

From structures.md, Composition:

> Unions in structures are not supported at this moment. C#15 does support unions.

From structures.md, Composition .NET table:

A contained or embedded structure becomes a field of that `struct`. TBD: the .NET name of a `_` field?

From interop/dotnet.md, Struct:

A value type or struct in .NET cannot be inherited. Z# defined structs with base types can be written out where the base fields are duplicated in the derived type (in order).

For polymorphism in Z#, the compiler has to check if the fields (in order) match those of the requested type. This leans towards duck-typing in that if the fields match - you must be the same type, which is also how Z# handles interfaces: if the functions match, you must be the same interface.

### Basing a Structure on a Reference-struct

Replaced: basing a type on a reference-struct derives a reference-struct; a structure with its fields uses a structural operator.

From structures.md, Embedding:

A structure does not satisfy an interface through the functions of a structure it embeds. A reference-structure does.

From structures.md, Embedding:

A structure cannot be based on a reference-struct: `MyStruct: MyRefStruct` is a compile error.

From types.md, Structural Type Construction .NET table:

| A new type with the copied fields, without a base type relation to the source types. TBD: a value type becomes a .NET `struct` and a `Ref<...>` type a class? | n/a |

### Closed Types and Record Emit

Replaced by the `Open` marker ([Inheritance](lang/structures.md#inheritance)) and the `Id` marker ([Equality](lang/structures.md#equality)).

From structures.md, Reference-structs:

> TBD: default to 'closed' structured and explicitly 'opening' them up for inheritance. Syntax is iffy.

```csharp
// Any looks weird
MyStruct: Open<>
MyStruct: Open<Any>
    ...

OpenDerived: MyStruct+      // open type-operator?
OpenDerived: Open<MyStruct>
    ...

// closed even if MyStruct is open
ClosedDerived: MyStruct
    ...
```

| .NET emits | .NET imports |
| -- | -- |
| A reference-struct becomes a .NET class. TBD: a `record` class or not? Inheritance becomes .NET inheritance. | A .NET class is used as a reference-struct and can be derived from. |

### Record Mentions

Outdated: a structure is a .NET `struct`, a reference-struct a class (see [Reference-structs](lang/structures.md#reference-structs)).

From types.md, Type Constructors:

Struct will probably be .NET `record struct`s and cannot be returned by `ref`.

From templates.md:

Depending on our choice of how to represent Z# structs in .NET - which will probably be `record`s, a `class` constraint will be added by default. If the compiler can determine it is safe for value types as well (for example in Z# structs), it can be omitted (only when no explicit type restriction was specified).

### Bit Fields

Replaced: `Bit<T>` renamed to `Bits(n)`; the compiler packs all bit fields together; `#bitOffset` and `#mask`; bit fields are always properties in .NET.

From structures.md, Bit Fields:

## Bit Fields

> This needs to be revised for .NET interop.

A structure can contain bit fields using the `Bit<T>` type.

So the following example will only take up 1 byte:

```C#
MyStruct
    field1: Bit<2>      // bit 0-1
    field2: Bit<3>      // bit 2-4
    field3: Bit<3>      // bit 5-7
```

Bit fields can be combined with other types.

```C#
MyStruct
    field1: Bit<2>
    field2: Bit<4>
    field3: Bit<4>
    other: U8
    field4: Bit<4>
    field5: Bit<4>
```

The resulting structure has 3 bytes worth of bit fields and one byte for the other field.

> What will be the #offset for a bit field? (byte-offset/bit-offset)

| .NET emits | .NET imports |
| -- | -- |
| TBD: a backing integer field with generated properties that mask and shift the bits. | n/a: .NET has no bit fields. |

From types.md, Bits:

### Bits

The `Bit` type is parameterized to specify the number of bits the value contains.

Here the example declares a `Bit` type that contains 4 bits (nibble):

```C#
b: Bit(4)
```

When `Bit`s are stored, the closest fitting data type is used. So a `Bit(6)` would take up a single byte `U8`, while a `Bit(12)` would take up two bytes `U16`. `Bit`s are always interpreted as unsigned and stored in the lower bits of the storage type. The upper unused bits are reset to zero.

This type maps the .NET `System.Collections.BitArray` or `System.Collections.Specialized.BitVector32`. Possibly some of `System.Numerics.BitOperations` will be used for some of the operations.

> Perhaps rename the type to `Bits` and reserve `Bit` to perform masking operations?

From meta.md, attributes table (`#offset` parked: structures use `LayoutKind.Auto`, so .NET decides the byte layout at runtime and the compiler cannot supply a byte offset):

| `#offset` | Byte offset from the start of a structure to a field.

### Fields Emitted as Fields

Replaced: all fields are emitted as .NET properties; passing a property to a `Mut` parameter and storing through a contained structure are TBD (compiler-generated copies).

From structures.md, intro .NET table:

Creating an instance sets its fields at construction. Default values become field initializers.

From structures.md, Composition .NET table:

A contained structure becomes a field of that `struct`. Embedded fields are fields of the `struct` itself.

From structures.md, Mutability .NET table:

| An immutable structure becomes a `readonly struct`, an immutable reference-struct a class with `readonly` fields. A `Mut` type has plain fields. |

From structures.md, Field Indexing .NET table:

Dot notation and `s[MyStruct#fld2]` become a field access.

From structures.md, Bit Fields:

> TBD: More than 128 bits of bit fields: can a field cross the boundary between two storage units?

From structures.md, Bit Fields:

MyStruct#field2#mask        // 0b11100
```

From structures.md, Bit Fields:

A bit field has no address of its own: passing it to a `Mut` parameter, `Ref<T>` or a `Ptr` is a compile error.

From assignment.md, field store .NET table:

| A store into the field of the instance. For a structure it goes into the variable's own storage, or through the `ref` of a `Mut` parameter. |

From assignment.md, Structure Assignment .NET table:

An immutable structure parameter is an `in` parameter, a `Mut` structure parameter a `ref` parameter. |

From assignment.md, Atomic Type .NET table:

Other types become a runtime `Atom<T>` holding the value and a `System.Threading.Lock`; `Lock()` returns its scope and a capture block becomes a `lock`. |

From assignment.md, Volatile .NET table:

| A `Volatile<T>` field becomes a .NET `volatile` field.

From types.md, Mut<T> .NET table:

| Erases `Mut<T>` and emit `T`: a `Mut` type has plain fields, an immutable type `readonly` fields;

### Nested Declaration

Replaced: a nested type is an ordinary type (visibility and mutability of its containing type), referenced as `Outer.Nested`; anonymous nested types use `{ ... }`.

From structures.md:

## Nested Declaration

Structures can be declared in a nested fashion:

```csharp
Struct
    nested: NestedStruct
        fld1: U8
        fld2: Str
    name: Str
```

However the `NestedStruct` type is not available outside the structure it was declared in.

> TBD: Can the nested type be anonymous?

```csharp
Struct
    nested
        fld1: U8
        fld2: Str
    name: Str
```

Nested inside a function? (yes)

```csharp
someFn: (p: U8)
    LocalStruct     // only visible inside this function
        fld1: U8
        fld2: Str
    
    s : LocalStruct =    // use it
        fld1 = 42
        fld2 = "42"

    ...
```

| .NET emits | .NET imports |
| -- | -- |
| A nested type becomes a `private` nested .NET type. A type declared in a function becomes a `private` type next to the function. | TBD: how a public nested .NET type is referenced (`Outer#Nested`?). |

### Runtime Field Access

Replaced: accessing a field by a runtime name is a library function (reflection).

From structures.md, Field Indexing:

```csharp
name = ...
f2 := s[name]          // indexed by name at runtime time/reflection (variable)
s[name] = 42
// Error if field with 'name' does not exist? What if the field type is incompatible with the value type? Auto-Convert?
```

From structures.md, Field Indexing .NET table:

TBD: `s[name]` through reflection or a generated lookup?

### Reference Sub-structures

Replaced: a nested type is referenced as `Outer.Nested`.

From structures.md, Field Indexing:

> TBD: Reference sub-structures

```csharp
Struct
    nested: NestedStruct
        fld1: U8
        fld2: Str
    name: Str

// declares a var 'sub' that has the type of 'NestedStruct' (also works with anonymous nested types)
sub : Struct#nested
```

## Anonymous Structures Emit

From [structures.md](lang/structures.md#anonymous-structures). Resolved: emitted as `ValueTuple` (as C#), positional, names inferred from variables, always immutable.

> `.NET` makes a distinction between (two types of) tuples and anonymous types - Z# does not. We do need to choose how Z# is going to leverage these .NET Tuples in the code generation.

```csharp
// C# does this (not for ValueTuple though):
x.Item1 // Error: Item1 does not exist
```

| TBD: a `ValueTuple` (field names recorded by attribute, as C# does) or a generated `struct`? |

## Transformation (Mapping)

From [structures.md](lang/structures.md#transformation-mapping). Replaced: `<=` maps by name for the easy cases; anything custom is a conversion function called by name. Kept here as a starting point for a mapping library.

> TBD

Allow fields of one structure to be mapped easily to fill fields of another structure.

> What operator to use? `<=`?

```csharp
s1 : Struct1
// manual
s2 : Struct2 =
    fld1 = s1.x
    fld2 = s1.y

// by convention
s2: Struct2 <= s1
```

Transform using a custom Type and rules/constraints?

Requires some library plumbing code.

```csharp
// marker type for compiler
Transform<T1, T2>
    ...
// these functions are templates where the mapping rules are compiled into
transform: <T1, T2>(self: Transform<T1, T2>, source: T1): T2
    ...
reverseTransform: <T1, T2>(self: Transform<T1, T2>, source: T2): T1
    ...
```

```csharp
// Transform is the compiler supported marker type.
MapS1ToS2: Transform<Struct1, Struct2>
    #Struct2.fld1 = #Struct1.x
    #Struct2.fld2 = #Struct1.y

// transform: <T: Transform<S, D>, S, D>(self: T, source: S): D
s2 := MapS1ToS2.transform(s1)
// reverseTransform: <T: Transform<S, D>, S, D>(self: T, source: D): S
s1 := MapS1ToS2.reverseTransform(s2)

// additive api: allows parameters to be passed to multiple transformations

// transform: <T: Transform<S, D>, S, D>(self: T, source: S, destination: D)
MapS1ToS2.transform(s1, s2)
// reverseTransform: <T: Transform<S, D>, S, D>(self: T, source: D, destination: S)
MapS1ToS2.reverseTransform(s2, s1)
```

```csharp
// Transform could support all kinds of hooks (overrides)
afterTransform: (self: MapS1ToS2)
    self.Target.fld3 = self.Source.z.Str()

// execution of these hooks would not be obvious!
```

Rule base mapping could use specific operators to indicate what rules to use for normal or reverse mapping.

```csharp
// Transform<Source, Destination>
MapStruct1Struct2: Transform<Struct1, Struct2>
    #Struct2.fld1 <= #Struct1.x     // src => dest
    #Struct2.fld2 <=> #Struct1.y    // src => dest and reverse
    #Struct2.fld3 => #Struct1.z     // dest => src
```

> TBD: More complex mappings:

- Splitting or joining fields?
- Conditional mapping/logic?
- External dependencies?
- Calling helpers for transformation?
- Nested objects/object trees?

```csharp
CustomFn1: (Struct1 self): U16
    ...
Deconstruct2
    x: U16
    z: U16
CustomFn2: (Struct2: self): Deconstruct2
    ...
CustomFn3: (Struct1: self, x: U16, y: U16)
    ...

// Transform<Source, Destination>
MapStruct1Struct2: Transform<Struct1, Struct2>
    // CustomFn1 yields mapping result
    #Struct2.fld1 <= #Struct1.CustomFn1
    // CustomFn2's result is deconstructed onto target fields
    #Struct2.CustomFn2 => #Struct1.x, Struct1.z
    // CustomFn3 receives 2 parameters
    #Struct2.CustomFn3 <= #Struct1.x, Struct1.y
```

```csharp
MapStruct1Struct2: Transform<Struct1, Struct2>
    // match fields by name (2-way)
    #Struct1 <=> #Struct2
```

If no mapping rule structure is defined the field names are matched on a 1:1 basis in both directions using [Identifier](..\lexical\identifiers.md) name matching rules.

| .NET emits | .NET imports |
| -- | -- |
| TBD: mapping code generated at compile time, no runtime reflection. | TBD: mapping works on .NET types through their public fields and properties. |

## Dependent Field Validation

Replaced by [Field Validation](lang/structures.md#field-validation): `#` rule lines, a generated static validation function called before any state change, failure is an `Error`; the same mechanism for data type constraints and parameters.

From structures.md:

## Dependent Field Validation

Add validation rules between fields. For example: `#fld1 > fld2`

When/how are these rules enforced?

```csharp
MyStruct
    fld1: U8
    fld2: Str
    // the length of the string must be less than value of fld1
    #fld2.Length < fld1
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: checks generated where fields are set (construction, assignment). | n/a |

From functions.md:

> TBD

Some way to do basic parameter validation in a structured manner.

```csharp
fn: |c|<T>(p1: U8, p2: Str): Bool
    // same rules as for types?
    #p1 =< 42
    #p2.Length < 100
    ...
```

These validation rules could then be emitted as a separate function that can be inlined at the call site to prevent 'expensive' calls only to find out the params were not valid.
This is only useful when the calls are expensive enough, so not for normal in process calls that require no dispatching, marshalling or any other type of processing. Then the validation is done inside the function.

From types.md:

> TBD: type validation after construction? This is a general issue...

## Type Functions

Resolved: `MyStruct.Fn:` declares a type function (static), called as `MyStruct.Fn(...)`; static extension members for types from other assemblies; factories are called by name; the validation function is `validate`.

From functions.md:

> TBD

Type Functions

Functions that live inside the namespace of a type.
Static methods in C#.

To avoid a clash with alternate syntax for bound functions - where the typename indicates the type of the `self` parameter. Not needed if the syntax can be parsed and the symbols resolved.

```csharp
MyStruct
    ...

// use 'namespace' syntax?
MyStruct.Fn: (p: U8): Bool
    ...

// call
b := MyStruct.Fn(42)
```

From functions.md:

Alternate syntax?

```csharp
// implicit self
MyStruct.boundFn: (p: U8)
    // still use the 'self' keyword
    self.fld1 = p
    // or a shortened version?
    .fld1 = p
```

From functions.md:

TBD: a static factory method (`Create`) as a type constructor function: the rules.

From structures.md:

> TBD: the name and call syntax of the validation function (static type functions are TBD, see [Functions](functions.md)).

From functions.md, Type Bound (Self):

Alternate syntax?

```csharp
// isolate explicit self from params
boundFn: (self: MyStruct)(p: U8)
    self.fld1 = p
    // or a shortened version?
    .fld1 = p
```

## Inline Hierarchical Data

Merged into the "Declarative code" TBD in [functions.md](lang/functions.md#tbd).

From structures.md:

> TBD

- Allow YAML/JSON/XAML/XML to be used inline for declaring hierarchical data? Not sure how to separate the YAML/JSON/XAML/XML syntax from the Z# syntax.

This is different from literal `@Xml` compiler extension code. This is about writing it down in a structured way.

## Interfaces

Replaced by the rewrite of [interfaces.md](lang/interfaces.md): always a .NET interface, implicit implementation, used as restriction or value (`<=` copy for structures), `match` for runtime tests, functions without `self` are type functions, fields allowed, default implementations. Behavior/contracts and traits parked here. The old text:

### Function Interface

Function interfaces are a prototype for a singe function. Usually used as a callback or delegate.

A named function type.

A function interface declares only one function and does _not_ use the `self` keyword.

```C#
FunctionInterface: (p1: U16): U8 _

callFn(ptrFn: Ptr<FunctionInterface>): U8
    return ptrFn(0x4242)

fnImpl: FunctionInterface
// may use declaration for readability
fnImpl: (p1: U16): U8
    return p1.U8([4..12])

// matches on fn signature
r := callFn(fnImpl)      // r = 0x24
```

The function interface is simply a function declaration. It ends with a `_` to indicate it is not a function definition and contains no implementation.

Function interfaces are syntactically different from Object interfaces - so an object interface with one function cannot be mixed up/interchanged with a function interface.

---

### Object Interface

> TBD Not sure about the interface 'type' with functions in its scope.

Object interfaces are a template for one or more functions. Usually used as a means to polymorphism.

An object interface can declare one or more functions. It must have the `self` keyword as a first parameter.

```C#
ObjectInterface<#S>
    lowByte: (self: S, p1: U16): U8 _
    hiByte: (self: S, p1: U16): U8 _
```

The Type of `self` is set as a template parameter, for it is not known (or fixed) at this point.

Also note that there is no implementation `_`.

An interface can have more template parameters however:

```C#
TemplateInterface<#S, #T>
    lowByte: (self: S, p1: U16): T _
    hiByte: (self: S, p1: U16): T _
```

Normal template parameter restrictions can be applied:

```csharp
// recommended way to restrict self
MyStruct
    ...
RestrictedInterface<#S: MyStruct>
    lowByte: (self: S, p1: U16): U8 _
    hiByte: (self: S, p1: U16): U8 _
// The interface can only be implemented on MyStruct (if MyStruct is a reference-struct: also on derived reference-structs).

CompanionInterface<#S: TemplateInterface>
    fn: (self: S, p1: U8): Str _
// The interface can only be implemented on types that also implement TemplateInterface.
```

---

### Implement an interface

```C#
MyInterface<#S>
    interfunc: (self: S, p: U8) _

MyStruct
    ...
// function name must match and template parameters must satisfy restrictions (none here)
interfunc: (self: MyStruct, p: U8)
    ...

// make struct instance
s = MyStruct
    ...

// will check if all interface functions are implemented for MyStruct
// it is a 'pointer' to the interface
a: MyInterface = s

// call (both the same)
a.interfunc(42)         // because 'self'
interfunc(a, 42)
```

The interface implementation functions are matched based on the function name, template parameters, function parameter types and its return type. The `self` parameter type may be derived from other types but must match exactly.

A compile time error is generated when the compiler detects that an interface is not fully implemented for a specific type of `self`.

---

### Test for Interface Implementation

How to test dynamically (at runtime) if an object implements an interface?

```csharp
// interface definition
MyInterface<#S>
    fn1: (self: S, p: U16): U8 _

// struct definition
MyStruct
    ...

// interface implementation on MyStruct
fn1: (self: MyStruct, p: U16): U8
    ...

// MyStruct instance initialization
s = MyStruct
    ...

// non-optional interface type will Error if not implemented
i: MyInterface = s
// optional interface type will be 'Nothing' is not implemented
o: MyInterface? = s

// test before use
if o
    a := o.fn1(42)
```

The compiler has to check if the specified `self` type has implementation for all the functions of the interface.

Here are the options:

```csharp
MyInterface<#S>
    interfunc: (self: S, p: U8) _

s: Struct
    ...

// non-optional => Error if not exists
i: MyInterface = s
// optional => 'Nothing' if not exists
o: MyInterface? = s

// use builtin functions for runtime checking
b := s.Is<MyInterface<Struct>>()     // retval: Bool
i := s.As<MyInterface<Struct>>()     // cast/convert (Opt<T>)

// use intrinsic/pragma for compile time checking
b := s?#MyInterface<Struct>  // similar to check if field exists
```

---

>TBD

Allow interface definition with types?

```csharp
ObjectInterface<#S, #T>
    fld1: U8
    fld2: Str
    fn1: (self: S, p1: U16): U8 _
    fn2: (self: T, p1: U16): U8 _
```

---

>TBD

Interfaces as traits. Traits are aspects or attributes of an object.

`IHandleMessages`, `IProvideConfiguration`, `IConvertToString`, `ISerialize`...

---

Interface Jackets: a wrapper around something else that implement a certain interface. Think Extension Methods for objects/interfaces.
I think Swift uses protocol for this?

---

> TBD

Static interfaces?

An interface on a type definition (not an instance).
Derived reference-structs can override functions and call 'base' implementations.

```csharp
// as a specialized template?
TypeInterface<MyRefStruct>
    staticFn: (p: U8): U8
        // implementation here

TypeInterface<DerivedFromMyRefStruct>
    staticFn: (p: U8): U8
        // call 'base' as normal 'static' function
        return MyRefStruct.staticFn(p)
```

---

(moved to templates.md, Template Groups)
---

### Behavior

> TBD

Often the behavior of a function or interface is overlooked or ignored.
An interface is a contract, not just of the programmatic structure but also of it's (expected) behavior.
We would need something like (.NET) code-contracts to be able to tag (interface) functions with rules it will respect.

Simple pre- and post-conditions would be a start:

```csharp
fnContract: (p: Str): I32
    // syntax TBD
    #p is not null or empty     // pre-condition
    #fnContract > 0 and < 100   // post-condition
    ...
```

The compiler could generate additional (test) code to enforce the rules.
Pre-conditions would be parameter validation and post-conditions would be an unit test.
See also [Parameter Validation in Functions](functions.md#parameter-validation).

It is much harder to define the behavior of a function it has on state or the logical relation of it's return values.

## Templates

From [templates.md](lang/templates.md). Resolved: compile-time values in `( )` with `#`, types in `< >`; rule lines for metadata restrictions; CRTP on a reference-struct.

As well as

```csharp
CRTP<T>
    Super: T

Usage : CRTP<Usage>
    //Super: Usage
```

Restrict the template parameter based on metadata (traits?).

```csharp
// restricting on metadata?
// Type rules syntax? See Custom Data Types
// Two '#' chars looks weird
TemplateType<#T#bits=8>  // '=' conflicts with parameter default
    field: T

// in combination with parameter default
TemplateType<#T#bits(8)=U8>  // not same as type rules syntax
    field: T

// special custom data type syntax?
ParamType:
    #bits = 8
// apply rules to T and have parameter default (U8)
TemplateType<#T: ParamType=U8>
    field: T
```

fn<#T>(#ret: T): T
    return ret

// Can we infer T?
n := fn<42>()        // n: U8 = 42
s := fn<"Hello">()   // s: Str = 'Hello'

Dimensioning data structures. Structure parameters.

```csharp
DataStruct(#count: U16):
    Names: Str[count]           // <= TDB
    Names: Array<Str>(count)    // or this?

// both type template and compile-time parameter
DataStruct<#T>(#init: T):
    fld1: T = init

s := DataStruct<U8>(42)

// can structures also have normal parameters?
// interpret this as a primary constructor?
// No: we have syntax for constructing a struct
DataStruct(count: U16):
    Names: Str[count]           // <= TDB
    Names: Array<Str>(count)    // or this?

//!!!! ambiguous syntax
// function calls look the same as type instantiation
s := MyStructure<U8>(42)    // type init
f := MyFunction<U8>(42)     // function invocation

// fix by changing the type syntax
s : MyStructure<U8>(42) = { ... }   // type init
f := MyStructure(42)                // constructor/convertor function
```

> We don't have syntax for statically dimensioning an array (list), yet!

```csharp
sumField: <T, #F>(items: Array<T>): U32
    total :=^ 0
    loop item in items
        total = total + item[F]     // F is a field reference
    return total

sumField<Order, Order#amount>(orders)
```

> TBD

- Generics: Auto extract a non-generic base representation that contains all non-generic code of a templated generic definition. This extraction considers all types and their (self) bound functions without any generic parameters. The result would be a C# base class with all the non-generic members and derived from that the specific generic class with all the generic members. Perhaps have a code decorator to opt-in into this 'feature'.

From templates.md, Type Template Parameter Inference (replaced by an example without the parked `Transform`):

Can we get this to work also?

```csharp
transform: <T: Transform<S, D>, S, D>(self: T, source: S): D

// from the specified 'T' the 'S' and 'D' types are inferred.

t: Transform<Struct1, Struct2> = ...
s1 := ...
s2 := transform(t, s1)
```

## Compile-time Types

Resolved: own `Meta*` compile-time types (`MetaProperty<T, V>`, `MetaFn`), only for `#` parameters; runtime reflection through a library function. See [Compile-time Types](lang/types.md#compile-time-types).

> TBD: A field as a template parameter (probably yes), a special case of a code template parameter: code written once that works on a field chosen by the caller, using a compile-time field reference (see [Field Indexing](structures.md#field-indexing)).

> TBD: The compile-time form `s[MyStruct#fld2]` is for a field as a template parameter (see [Templates](templates.md#code-template-parameters-inlining)).

From templates.md (covered by inference from a restriction; unapplied templates are not allowed):

> TBD

Allow for multiple/nested levels of type params?

```csharp
MyType<#M<#T>>    // requires M to have one T
    ...         // use M and T?
```

With restrictions:

```csharp
MyType<#M: Struct<#T: OtherStruct>>
```

From templates.md (covered by inference from a restriction, Template Alias and Template Parameter Defaults):

> TBD

Usage of the same template parameter at different places.

```csharp
// usage
MyType<OtherType<SameType1, SameType2>, SameType1, SameType2> myType

// type template alias
MyOtherType<T1, T2> = MyType<OtherType<T1, T2>, T1, T2>
// usage of alias
MyOtherType<SameType1, SameType2> myOtherType

// use template param as default for other template param
ReuseType<T1, T2=T1>
    ...
```

From templates.md, Code Template Parameters (resolved: runtime function called directly, `#` function copied in as a local function):

> TBD

Have a code block be substituted for a (non-type) template parameter: a [`MetaFn`](types.md#compile-time-types). Depends on `Fn<>` (see [Functions](functions.md)).
For that we need a compile-time code reference / function pointer.

The goal is to insert code into a template that is compiled as a new whole. The function will (probably) be inserted into the template instantiation as a local function.

```csharp
// takes a (non-type) function template parameter 'as code'
repeat: (c: U8, #fn: Fn<U8>)
    loop n in (0..c)
        fn(n)   // need '#'? => no

// optionally use # to not emit the fn in the binary
#doThisFn: (p: U8)
    ...             // <= body is inserted into the template

// compiled as a new function (body)
repeat(42, doThisFn)
// will execute doThisFn (body) 42 times (p=0-41)
```
