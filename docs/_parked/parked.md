# Parked Ideas

Ideas that didn't make the cut.

## Functions

> TBD: Allow local functions? and types to be made public. See also the discussion about calling public nested functions in [Fluent Functions](../../lang/functions.md#Fluent-Functions) and the `.>` operator.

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

For .NET Interop, we need a way to use the `try` and `catch` keywords for a block of code. Perhaps we could pin this to [Captures](../capture.md)? Although both the capture and the `catch` keyword introduce an indent.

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

From [Variables](../lang/variables.md), Global Variables:

> TBD: in file scope or module (multiple files) scope?

### Dotted Module Names

From [Use](../modules/use.md). Module names can no longer contain a `.`: the folder hierarchy is the namespace hierarchy.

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

From [Pub](../modules/pub.md). Alias names can no longer contain a `.`: namespaces are made with folders.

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

From [Assembly](../modules/assembly.md). Dropped: all compiler assets in the project folder hierarchy are included automatically.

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

From [Use](../modules/use.md). Dropped: folders are namespaces, so a module is referenced with its qualified (dotted) name.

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

From [Types](../lang/types.md). Replaced by the structural operators (`<+` `<-` `<|` `<&` `<^`), see [Structural Type Construction](../lang/types.md#structural-type-construction).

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

From [Structures](../lang/structures.md). Replaced by containment for structures and inheritance for classes, see [Composition](../lang/structures.md#composition).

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

From [Reference](reference.md). A structure is now a .NET `struct` and a class (`: Ref`) a .NET class.

| Z# | C# | Description |
| -- | -- | -- |
| struct | record | Reference Type with value semantics |
| custom data type | struct | A value object |

### Struct Derivation

Replaced: structures embed their base type, only classes derive (see [Composition](../lang/structures.md#composition)). The original text:

From [lang/templates.md](../lang/templates.md):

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

From [lang/templates.md](../lang/templates.md):

// require specific type (or derived) with parameterless construction

From [lang/interfaces.md](../lang/interfaces.md):

// The interface can only be implemented on MyStruct (or derived) types.

From [lang/interfaces.md](../lang/interfaces.md):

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

From [types/error.md](../types/error.md):

The `Error` type can be used to derive from to create custom errors with extra data fields.

From [types/error.md](../types/error.md):

    err := MyError                   // just like any struct

From [lexical/symbols.md](../lexical/symbols.md):

| `T` | `MyStruct: Base` derive / based on | ✅ |

### Structure Assignment by Reference

From [Assignment](../lang/assignment.md). Replaced: a structure is copied by value, a reference-struct by reference, and mutability is part of the type (see [Structure Assignment](../lang/assignment.md#structure-assignment)).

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

For more on the `<=` operator, see [Structure Transformation](../../structures.md#transformation-mapping).

| .NET emits | .NET imports |
| -- | -- |
| TBD: Depends on whether a Z# struct becomes a .NET `struct` or a `record` class (see [Z# to .NET](../../interop/dotnet.md#todo)). Copying only the reference requires a reference type; `<=` then maps to a clone (record `with`). For a .NET `struct`, plain assignment already copies. | TBD: Assigning a .NET class instance copies the reference, which matches. Assigning a .NET struct copies the value, which does not match the rule above. |

### Immutable Types TBD

From [Types](../lang/types.md#immutable-types). Resolved: `Imm<T>` enforces immutability.

> TBD: now that the default is immutable, this should perhaps be reconsidered.

### Conditional Assignment on .NET null

From [Assignment](../lang/assignment.md#conditional-assignment). .NET nullables are imported as `Opt<T>` (see [Optional Values](../lang/optional.md)).

Only works with `Opt<T>` values or dotnet `null` types.

### Atomic Multi-field Assignment

From [Assignment](../lang/assignment.md#atomic-type). Resolved: `<|=` sets several fields under one lock, a capture block holds the lock and works on the instance itself.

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

From [Capture](../lang/capture.md). Dropped: a capture block on an `Atom<T>` works on the instance itself (see [Atomic Type](../lang/assignment.md#atomic-type)).

In case of a mutable capture, it's value is written back to the original storage when the block of code is completed (thread-safe?).

> We do need a mechanism to handle conflicts when writing back captured data? Or is this managed by using the correct Data type wrapper (`Atom<T>`)?

Captures also may be used as a synchronization mechanism for shared data. At the start of a capture a copy is made of the data and the code (function) works with that copy. The actual value may be changed (by another thread) in the meantime.

Function-captures may want to use different mechanism to synchronize access to shared/global state. We could use data type wrappers like `Atom<T>` to indicate this strategy. By default a global variable state is read at first access by the function and compared with the actual value before a new value is written at the end of the function (optimistic locking).

### Atom Disposal

From [Assignment](../lang/assignment.md#atomic-type). Replaced: `Lock()` returns a scope that unlocks when disposed.

`Atom<T>` implements IDisposable and unlocks automatically on destruction when going out of scope.

### Other Uses of `use`

The `use` keyword now disposes an `IDisposable` (see [Use](defer.md#use)). The `#use` directive is unchanged. The other uses of `use` that were explored:

From [lang/defer.md](defer.md):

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

From [lexical/keywords.md](../lexical/keywords.md):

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

From [lexical/keywords.md](../lexical/keywords.md):

| `use` | inline module imports? IDisposable wrapper?

From [lang/functions.md](../lang/functions.md):

use s       // use 'use' keyword
    .fn1()  // continue with indent
    .fn2()
    .fn3()
    .fn4()
```

From [lang/functions.md](../lang/functions.md):

// use / with
use c
with c

From [lang/variables.md](../lang/variables.md):

with x
    ...

use x
    ...

From [modules/use.md](../modules/use.md):

    use mod1        // load at runtime?

From [modules/use.md](../modules/use.md):

Does loading at runtime (`use`) require the containing function to have an `Err<T>` return type? Will the program be aborted when the module is not found or can it be handled gracefully? (yes)

From [lang/assignment.md](../lang/assignment.md):

`Lock()` returns a scope (`IDisposable`) that unlocks the atom when it is disposed at the end of the scope.

### Lock and Floating Disposables

Resolved: `use a.Lock(500)` unlocks, `Lock()` returns an error on timeout, and a disposable value must be disposed, stored, passed on or ignored explicitly (see [Use](defer.md#use)).

From [lang/assignment.md](../lang/assignment.md):

a.Lock(500)         // mandatory timeout
defer a.Unlock()    // defer keyword

use a.Lock(500)     // explicit IDisposable scope

From [lang/assignment.md](../lang/assignment.md):

> TBD: What does `Lock()` do when the timeout expires?

From [lang/defer.md](defer.md):

> TBD: can the compiler figure out what disposable resources are left 'floating' when it exits the function and automatically clean those up?

- The disposable resource that was not passed to any function, assigned to a (global) variable or returned from the function.

### Volatile Memory Fences

From [Assignment](../lang/assignment.md#volatile). Resolved: the .NET memory model, see [Volatile](../lang/assignment.md#volatile).

> TBD: Memory Fences! => default .NET

Implemented with the `Volatile` dotnet class.

| .NET emits | .NET imports |
| -- | -- |
| TBD: Reads and writes become `Volatile.Read` and `Volatile.Write` (see above). Memory fences: see the TBD above. | TBD: How is a .NET field marked `volatile` seen in Z#? As `Volatile<T>`? |

### Array Literal Syntax

From [Array](../types/array.md). Resolved: creating data uses `()`, indexing and ranges use `[]`. The array literals in array.md were changed from `[1, 2, 3]` to `(1, 2, 3)`.

Should creating data use the same operator/syntax as indexing?
Introduce a syntax difference between indexing/ranges `[]` and making data `()`?

### Array Size and Storage

From [Array](../types/array.md). Replaced: an array stays close to the .NET array (`T[]`): the size is set at creation, the elements are on the heap. Fixed-size inline arrays are a TBD in [Non-Type Template Parameters](../lang/templates.md#non-type-template-parameters). The replaced text:

An array has a fixed size, determined at compile time that cannot be changed: the array cannot be made larger or smaller. All its data is stored on the stack (or in the global segment).

### Appending to an Array

From [Array](../types/array.md). Replaced: an array has a fixed size; `<+=` / `<-=` are a compile error on an array, `+=` adds to each element. The replaced text:

```csharp
// Array Initializers
arr :=^ Array<U8>(10)
arr += (1, 2, 3, 4, 5)

// Array specific index (types)
arr += 6    // add an item
i := 5       // now its okay?
```

### Slice Type

From [Array](../types/array.md), [Range](../types/range.md) and [Pointers](pointers.md). Replaced: `Slice` is a compiler intrinsic that returns a .NET `Span<T>` / `ReadOnlySpan<T>`; there is no `Slice<T>` type. Unequal range assignments: compile error when the lengths are known, .NET behavior otherwise. The replaced text:

The resulting type of a Range operation is a `Slice`. A slice is a view into the original array bounded by the range that created it. It is continuous and sequential, just like an array. Think of it as a subset.

A slice does not take up storage (other than a pointer and a length) and therefor is not a real concrete type. It is a virtual and dynamic type that is implemented by the compiler. A slice takes on the type of the array it originated from.

> Do we repeat (or truncate) range assignments of unequal length?

What operators does the Slice have overloaded?

```csharp
s := Slice(a, r)        // Slice<T> object
```

> A pointer and a length

```csharp
Slice<T>
    ptr: Ptr<T>     // ptr to first element
    length: U32

Slice<T>
    ptr: Ptr<T>     // pointer to object
    offset: U32     // offset to first element
    length: U32
```

> TODO: `Slice<T>`

### Array Pointers and Read-only

From [Array](../types/array.md). Parked as is.

To avoid copying over the complete array for a function call, it has to be passed by reference (pointer).

What will the syntax be when accessing (dereferencing) an array pointer?

```csharp
arrayFn: (Ptr<Array<U8>> arr)
    first = arr()[0]

arr := (12, 23, 34, 45, 56, 67)
arrayFn(arr.Ptr())
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: A .NET `T[]` is already a reference, so passing it does not copy the elements. Is `Ptr<Array<T>>` a `ref T[]`, or a `Span<T>` (see [Pointer to Arrays](pointers.md#pointer-to-arrays))? | TBD: A `ref T[]` parameter as `Ptr<Array<T>>`? |

---

> TBD

Difference between `readonly` and `immutable`:

- ReadOnly: An Immutable object that does not have any way to change it.
- Immutable: A fixed/frozen object that performs changes by creating new representations, leaving the original immutable object intact.

> There is no syntax for read-only!

```csharp
arr := (1, 2, 3, 4, 5)  // immutable
arr[0] = 42             // error: array is immutable

arr: Array<U8> = (1, 2, 3, 4, 5)   // immutable
arr2 := arr.SetAt(i, 42)    // returns a new array with changed value at index 'i'
```

### Indexing as a Function

From [Array](../types/array.md). Parked as is.

Creating data uses `()` (for arrays and lists), indexing and ranges use `[]`.

You could argue that indexing is a function that looks up the value at a specific position.

Would `[]` be an operator - with a backing function? Would it be overloadable. Would it apply to other Types?

What would the syntax look like if there were no special operators to work with an array?

```csharp
arr :=^ ( 1, 2, 3 )  // list construction syntax

i := 1               // index
x := arr.At(i)       // lookup value (U8)
p := arr.PtrTo(i)    // lookup pointer (Ptr<U8>)
s := arr.PtrTo(i, 2) // sub-array (Span<U8>)

arr: Array<U8> = ( 1, 2, 3 )     // mutable
arr.At(i) = 42      // At() used as getter and setter?

// or separate?
x := arr.GetAt(i)
arr.SetAt(i, 42)
```

> What type would the `At()` function return in order to read and write from it? (A reference as a transparent pointer?)

Are spans the single way to return references into an array (or list)? Overhead for single values, meant for sub-ranges...

### Range Syntax

From [Range](../types/range.md). Resolved: `[a..b]` is an index range (selects), `(a..b)` is a number sequence (makes data). The replaced text:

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

From [Symbol Charter](../lexical/symbols.md):

| `Pre` | `-a` negate, `-[0..5]` reversed range | ✅ |
| `D` | `[0..10 / 2]` range step | ✅ divide the range into steps |
`x in [0..9]`
| `D` | `(0..10)` range in list syntax | ✅ No collision now the cascade is gone: `..` always means range. |

From [Range](../types/range.md), Range Type (index ranges have no step):

```csharp
Range
    begin: U32?
    end: U32?
    step: U32 = 1
```

From [Flow](../lang/flow.md):

```csharp
// or using step?
loop n in (0..5:-1)
```

### Negative Steps

Dropped: a step is always positive, reverse a sequence with `-(…)` (see [Range](../types/range.md#step)).

From [types/range.md](../types/range.md):

```csharp
// forward
(0..5)
(0..5 / 1)      // same
(5..0 / 1)      // does not iterate.

// backward
(5..0 / -1)
```

If no step is specified it is always 1. This means that non-normalized ranges with start > end, will not iterate - a behavior that is most useful/common/expected I think.

From [lang/flow.md](../lang/flow.md):

// or using step
loop n in (5..0 / -1)
    ...

From [lexical/symbols.md](../lexical/symbols.md):

| ✅ divide the sequence into steps. Not on index ranges (for now). |

### Variable Number of Parameters

From [Functions](../lang/functions.md#variable-number-of-parameters). Resolved: `Params<T>` with separate arguments and `...` spread, emitted as `params ReadOnlySpan<T>`.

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

Resolved: `deconstruct` is self-bound and uses `Out<T>` parameters (see [Deconstructing a Structure](../lang/assignment.md#deconstructing-a-structure)).

From [lang/assignment.md](../lang/assignment.md):

```csharp
//  override the function name for deconstruct (overloads)
deconstruct: (fld1: Ref<U8>, fld2: Ref<Str>)
```

From [lang/assignment.md](../lang/assignment.md):

| TBD: A custom `deconstruct` becomes a `Deconstruct` method with `out` parameters for the `Ref<T>` parameters. Deconstructing by field name is resolved at compile time and has no .NET form. | TBD: .NET types with a `Deconstruct` method (records, tuples) deconstruct in order. Can they also deconstruct by name? |

From [lang/types.md](../lang/types.md):

| `Out<T>` | Out parameter (TBD) Use `Mut<T>` as out parameter? |

### Type and Variable Mutability

Replaced: the type decides field mutability (`Mut` marker), the variable decides reassignment (`=^`), parameters never copy (see [Structure Assignment](../lang/assignment.md#structure-assignment) and [Mutability](../lang/structures.md#mutability)).

From [lang/assignment.md](../lang/assignment.md):

### Structure Assignment

The mutability of structures and reference-structs is part of their type (see [Type Manipulation](../types.md#type-manipulation)): `MyStruct` is immutable, `Mut<MyStruct>` (`MyStruct^`) is its mutable counterpart. For scalar values, including custom data types, mutability is tracked on the variable.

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

For a reference-struct, mutable to immutable gives a read-only view on the same instance: the instance cannot be changed through the immutable variable, but changes made through the mutable variable are visible. Use `<=` for an immutable copy, or `Imm<T>` to enforce immutability (see [Immutable Types](../types.md#immutable-types)).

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

For more on the `<=` operator, see [Structure Transformation](../../structures.md#transformation-mapping).

| .NET emits | .NET imports |
| -- | -- |
| A structure assignment is a .NET `struct` copy, a reference-struct assignment a reference copy. `<=` on a structure is emitted as a plain .NET `struct` copy; on a reference-struct it creates a new instance (of the mutable type with `^`) with the fields copied. | A .NET `struct` is copied and a .NET class is assigned by reference, as with Z# structures and reference-structs. An imported .NET `struct` with fields that are not `readonly` is a mutable type. An immutable version of it is a new Z# type. |

From [lang/assignment.md](../lang/assignment.md):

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

From [lang/structures.md](../lang/structures.md):

`Ref<T>` makes a reference-struct with the fields of a structure. The reference-struct has no relation to the structure (see [Type Manipulation](../types.md#type-manipulation)). Fields can be added:

From [lang/types.md](../lang/types.md):

A wrapper type means something different depending on where it is used. In a type definition (`:`) it transforms the type. In a declaration it modifies how the value is used.

| Wrapper | In a type definition | In a declaration |
| -- | -- | -- |
| `Opt<T>` / `T?` | `MyOpt: MyStruct?`: every field is optional | `x: MyStruct?`: the struct may be missing |
| `Mut<T>` / `T^` | `MyMut: Mut<MyStruct>`: every field is mutable | `x: Mut<MyStruct>`: the variable is mutable |
| `Ref<T>` | `MyRef: Ref<MyStruct>`: a reference type with the fields of `MyStruct` | `p: Ref<MyStruct>`: the value is passed or held by reference |

From [lang/types.md](../lang/types.md):

> The same registry provides the mutable type that `:<=^` picks. Open: how a counterpart is registered, and what happens with several candidates.

From [lang/types.md](../lang/types.md):

TODO:
- How is `Mut<T>` placed on a struct to make its member mutable?
- Do you have to individually mark them as such?
- How to make an immutable var to a mutable struct?
- How to make a mutable var to an immutable struct?

From [lang/types.md](../lang/types.md):

| Erases `Mut<T>` and emit `T`: a `Mut` field becomes a plain field, an immutable field becomes `readonly`; nested positions (`List<Mut<T>>`, parameters, return types) get a `MutableAttribute` attribute. | A .NET field that is not `readonly` is `Mut`; a property is `Mut` when it has a setter. |

From [lexical/symbols.md](../lexical/symbols.md):

| Value/type modifier | `! ? ^` after `=` | Wrap the assigned value: `=?` Opt, `=!` Err, `=^` Mut |

From [lang/functions.md](../lang/functions.md):

### Mutable Parameters

Gives the caller an indication that the (out) parameter will be changed.

```csharp
immFn: (p: Mut<U8>)
// shorter using type operators
immFn: (p: ^U8)
```

### Mutability Sweep

Replaced by the type/variable mutability model (see [Structure Assignment](../lang/assignment.md#structure-assignment)).

From [lang/assignment.md](../lang/assignment.md):

```C#
MyStruct
    field1: U8

s: Mut<MyStruct>
s.field1 = 42
```

From [lang/assignment.md](../lang/assignment.md):

| TBD: A swap through temporaries, like C# `(x, y) = (y, x)`. Is an anonymous struct created, or is it optimized away? | n/a |

From [lang/structures.md](../lang/structures.md):

MutStruct: Mut<ImmStruct>       // mutable structure that embeds ImmStruct
MutRefStruct: Ref<ImmStruct>    // reference-struct that embeds ImmStruct
MyDerived: Mut<MyRefStruct>     // mutable reference-struct derived from MyRefStruct
```

Embedded fields take the mutability of the embedding type. A reference-struct derives only from a reference-struct with the same mutability (for now).

From [lang/structures.md](../lang/structures.md):

```csharp
MyStruct
    fld1: U8
    fld2: Str

s = Mut<MyStruct> =      // mutable
    fld1 = 42
    fld2 = "42"

From [lang/types.md](../lang/types.md):

> TBD: Can single fields be marked `Mut` in an immutable type (see below)?

```csharp
// mutable struct members
MyStruct
    fld1: Mut<U8>
    fld2: Mut<Str>
```

From [lang/types.md](../lang/types.md):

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

From [lang/types.md](../lang/types.md):

// an mutable version of MyStruct
MutStruct: Mut<MyStruct>
// MutStruct
//   fld1: Mut<U8>
//   fld2: Mut<Str>

From [lang/types.md](../lang/types.md):

// make type writable
MyReadOnlyStruct: Mut<MyStruct>
MyReadOnlyStruct: MyStruct^

From [lang/functions.md](../lang/functions.md):

s := Mut<MyStruct>
    ...

a := s.constFn(42)

From [lang/functions.md](../lang/functions.md):

There is no other way of passing parameters to functions than by value. That means, that the parameter value is _copied_ from the caller site into the context of the function.

From [lang/functions.md](../lang/functions.md):

That also means that if a parameter is to be passed by reference, an explicit pointer to that value has to be constructed and passed to the function.

> The compiler can still use an immutable reference for optimizations. The by-value model is how you should think about it.

From [lang/variables.md](../lang/variables.md):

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

Resolved: imported .NET types with writable members are `Mut` types with individual read-only members (see [Assignment](../lang/assignment.md)).

From [lang/assignment.md](../lang/assignment.md):

| TBD: A field store on the struct instance. | TBD: Assigning to a .NET property calls its setter (`set_` prefix, see [Z# to .NET](../../interop/dotnet.md)). Are imported .NET fields and properties always `Mut`, or only when they have a setter / are not `readonly`? |

From [lang/types.md](../lang/types.md):

| A .NET field that is not `readonly` is `Mut`; a property is `Mut` when it has a setter. |

From [lang/structures.md](../lang/structures.md):

| A .NET type with fields that are not `readonly` is a `Mut` type. |

### Spread Argument Count

From [Assignment](../lang/assignment.md#deconstructing-function-parameters). Resolved: more items than parameters is a compile error, unless the last parameter is a `Params<T>`.

```C#
// what if the param count does not match array item count?
```

### Structures Cleanup

From [structures.md](../lang/structures.md). Replaced by containment (structures are not substitutable), `...` deconstruction, `()` for lists and `{}` for structures, and the mutability model (`Mut` types, `=^` variables).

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

Replaced by [Field Lists](../lang/structures.md#field-lists): in order, by name or mixed; `{ }` takes the expected type; the block form only in declarations.

From [structures.md](../lang/structures.md), instances:

```csharp
// syntax?
fn({field1 = 42, field2 = "42"})
fn(MyStruct 
    field1 = 42
    field2 = "42")
```

From [structures.md](../lang/structures.md), Tables:

> Find a way to allow to easily define tables of data using struct types in an array.

If we allow this, then we can also move towards easy structure instantiation (ala JS/Json).

```csharp
// TODO: a different syntax is used here!
// or any combination of these??
```

From [structures.md](../lang/structures.md), Anonymous Structures:

> We want to line up the syntax (and semantics) with the parameters of a function call. Adopting a global rule that 'field-lists' (tuples, function params, deconstructs etc) can be build in-order or named or a combination (see function parameters). Array initialization too? `arr = (1, 2, 3, 4)` - has no field names!

From [functions.md](../lang/functions.md), Parameter Containers:

```csharp
a := { s := "42", p := 42 }
```

### Map Literals and .NET Construction

Replaced by indexer entries in a [field list](../lang/structures.md#field-lists) (`{ ["k"] = 1 }`) and .NET construction by name.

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

Replaced by [Embedding](../lang/structures.md#embedding): `_` copies the field definitions; the embedded type is gone after the definition. Name the field to refer to it as a whole. Unions (shared memory) in structures parked.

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

Replaced by the `Open` marker ([Inheritance](../lang/structures.md#inheritance)) and the `Id` marker ([Equality](../lang/structures.md#equality)).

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

Outdated: a structure is a .NET `struct`, a reference-struct a class (see [Reference-structs](../lang/structures.md#reference-structs)).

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

Replaced: a nested type is referenced as `Outer.Nested`. Brought back as a [member reference](../lang/types.md#member-references) in Field Indexing.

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

From [structures.md](../lang/structures.md#anonymous-structures). Resolved: emitted as `ValueTuple` (as C#), positional, names inferred from variables, always immutable.

> `.NET` makes a distinction between (two types of) tuples and anonymous types - Z# does not. We do need to choose how Z# is going to leverage these .NET Tuples in the code generation.

```csharp
// C# does this (not for ValueTuple though):
x.Item1 // Error: Item1 does not exist
```

| TBD: a `ValueTuple` (field names recorded by attribute, as C# does) or a generated `struct`? |

## Transformation (Mapping)

From [structures.md](../lang/structures.md#transformation-mapping). Replaced: `<=` maps by name for the easy cases; anything custom is a conversion function called by name. Kept here as a starting point for a mapping library.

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

If no mapping rule structure is defined the field names are matched on a 1:1 basis in both directions using [Identifier](../lexical/identifiers.md) name matching rules.

| .NET emits | .NET imports |
| -- | -- |
| TBD: mapping code generated at compile time, no runtime reflection. | TBD: mapping works on .NET types through their public fields and properties. |

## Dependent Field Validation

Replaced by [Field Validation](../lang/structures.md#field-validation): `#` rule lines, a generated static validation function called before any state change, failure is an `Error`; the same mechanism for data type constraints and parameters.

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

> TBD: the name and call syntax of the validation function (static type functions are TBD, see [Functions](../functions.md)).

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

Merged into the "Declarative code" TBD in [functions.md](../lang/functions.md#tbd).

From structures.md:

> TBD

- Allow YAML/JSON/XAML/XML to be used inline for declaring hierarchical data? Not sure how to separate the YAML/JSON/XAML/XML syntax from the Z# syntax.

This is different from literal `@Xml` compiler extension code. This is about writing it down in a structured way.

## Interfaces

Replaced by the rewrite of [interfaces.md](../lang/interfaces.md): always a .NET interface, implicit implementation, used as restriction or value (`<=` copy for structures), `match` for runtime tests, functions without `self` are type functions, fields allowed, default implementations. Behavior/contracts and traits parked here. The old text:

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
See also [Parameter Validation in Functions](../functions.md#parameter-validation).

It is much harder to define the behavior of a function it has on state or the logical relation of it's return values.

## Templates

From [templates.md](../lang/templates.md). Resolved: compile-time values in `( )` with `#`, types in `< >`; rule lines for metadata restrictions; CRTP on a reference-struct.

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

Resolved: own `Meta*` compile-time types (`MetaProperty<T, V>`, `MetaFn`), only for `#` parameters; runtime reflection through a library function. See [Compile-time Types](../lang/types.md#compile-time-types).

> TBD: A field as a template parameter (probably yes), a special case of a code template parameter: code written once that works on a field chosen by the caller, using a compile-time field reference (see [Field Indexing](../structures.md#field-indexing)).

> TBD: The compile-time form `s[MyStruct#fld2]` is for a field as a template parameter (see [Templates](../templates.md#code-template-parameters-inlining)).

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

Have a code block be substituted for a (non-type) template parameter: a [`MetaFn`](../types.md#compile-time-types). Depends on `Fn<>` (see [Functions](../functions.md)).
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

## Functions: Parameters, Returns and Overriding

From [functions.md](../lang/functions.md). Resolved: `#` overloads for literals; `Mut<T>` is the ref parameter (also for scalars), `Ref` only defines reference-structs; anonymous structures `{ }` for multiple return values; `_ := fn()` to ignore a result; functions are not virtual by default.

> TBD: What about dotnet _out_ and _ref_ parameters?

> `Ptr<T>` will probably be targeted toward representing an unsafe C# memory pointer. `Ref<T>` will be used to represent a managed reference (not the reference type).

> TBD: it would be nice to be able to see if a variable or parameter was an literal value. Then specific logic could be applied in these cases. For instance, when a parameter is a literal, the result of the function could be made immutable?
But that should probably be an overload of the function. And then we could use a specific type something like `Lit<T>` for the parameter type.

```csharp
// normal function
fn: (p: U8): U8
    ...

// overload for mutable (out) argument
fn: (p: Mut<U8>): U8
    ...

// overload for constant/literal argument
fn: (p: Lit<U8>): U8
    ...

u: U8 = 42
v := fn(u)   // calls normal function

w: Mut<U8> = 42
x := fn(w)   // calls mutable overload

z := fn(42)  // calls the constant overload
```

- Require specifying the parameter name when a literal is used?

> TBD: Does this also hold for scalar values (`p: Mut<U8>` changes the caller's variable)? Then `Mut<T>` and `Ref<T>` overlap for scalars (see below).

### Out and ByRef Parameters

There are several wrapper types that can be used for this.

```C#
// in parameter
fn: (p: U8)
    ...
// mutable parameter
fn: (p: Mut<U8>)
    ...
// out parameter
fn: (p: Out<U8>)
    ...
// in/out parameter
fn: (p: Ref<U8>)
    ...
```

> TBD: If we assume immutable types by default and have a `Mut<T>` for mutable data, then a `Mut<T>` would represent an out parameter, `Ref<T>` a ref parameter and a normal type as a constant parameter.

Alternative for out parameters is to return it as a return value.
If multiple out parameter and/or return values exist, the return type becomes a tuple.

```csharp
// import
// C# bool TryParse(string, out int)

result := TryParse("42")
b, i := result
// b = true
// i = 42

// - or ? -
option := TryParse("42")
// option.Value = 42
// otherwise 'nothing'
```

```csharp
// immutable / constant parameter
fn: (p: U8)
    ...
// out parameter
fn: (p: Mut<U8>)
    ...
// ref (in/out) parameter
fn: (p: Ref<U8>)
    ...
```

That would make `Ref<T>` be also a `Mut<T>`?
How does `ref` differ between Value and Reference types?

// use an explicit struct for retval
MyFunc(p: U8, p2: U16): MyStruct
    return Mystruct
        field1 = p
        field2 = p2

```csharp
// use a tuple/anonymous struct for retval
MyFunc(p: U8, p2: U16): (field1: U8, field2: U16)       // list notation
    field1 = p      // this suggests named return values are mutable :-(
    field2 = p2
    return field1, field2

MyFunc(p: U8, p2: U16): {field1: U8, field2: U16}       // object notation
    return {
        field1 = p
        field2 = p2
    }

// unnamed return fields?
MyFunc(p: U8, p2: U16): (U8, U16)
    return p, p2

// not a tuple?
MyFunc(p: U8, p2: U16): U8, U16
    return p, p2
```

> TBD: If can use `{}` for return value objects, can we also use them for function param objects? `fn: {p: U8, s: Str} -> {flag: Bool, length: U8}` - this would generate a params object and a return object for `fn`.

> TBD: The switch from `Imm<T>` to `Mut<T>` takes away a good way to express self-const-ness.
Is there another way to indication (non)const-ness?

constFn: (self: MyStruct, p: U8): Str       // Imm is default
constFn: (self: Imm<MyStruct>, p: U8): Str  // explicit (TBD)

> How does mutability of self relate to byValue parameter passing?

> `.NET`: When the type of the `self` parameter is being compiled, the function is generated as a class method. If the `self` type is external the function is generated as an extension method.

### Overriding Self Bound Functions

> TBD: How would that work?

Type resolution is based on the type of the instance (self). If there is no function available for the (more) specialized type, its parent (base) type is used. If no function is available at all it is an error. This is compile-time resolution of polymorphism.

We could also have a template that would select the correct type of function to be called at compile-time. Several options exist.

> To have 'real' polymorphism, overload resolution needs to take place at runtime. .NET uses method tables linked to the (type of) instance of the object. We lack that explicit relation and we would need a dispatch function that determines the instance type and knows what functions to call on it. We could compile these self-bound functions into an object member representation in .NET, though...

Manual polymorphism would make the call based on a specific list of functions.

> How would you reference functions with the same name but different `self` types...?

```csharp
fn: (self: Struct1)
    ...
fn: (self: Struct2)
    ...
fn: (self: Struct3)
    ...

s = Struct2
    ...

// invented syntax for
// - naming a function with different self types
// - a functional operator to choose 'fn' from the list
(fn:<Struct1>, fn:<Struct2>, fn:<Struct3>) >>? s.fn()
// would call: 'fn: (self: Struct2)'

// have a dedicated function for selecting the correct fn to call
Visit(s, (fn:<Struct1>, fn:<Struct2>, fn:<Struct3>))
```

If `fn: (Struct2)` was not in the list, resolution would proceed based on how these structs were derived.

This resolution takes place at run-time. That also allows the function list to be built up dynamically.

## Call-site Mutation Marker

Resolved: postfix `^` at the call site (`fn(x^)`, `s^.fn()`), required by default (compiler profile), also for `Out`, only on the root of a chain. The old prefix `fn(^a)` (wrap as mutable) is replaced.

From lang/functions.md:

> TBD

It would be nice to see a difference on the caller site if a function is mutating the self instance or not. This would make understanding code easier.
The idea is similar to that .NET requires out parameter using the `out` keyword on the caller site.

```csharp
constFn: (self: MyStruct, p: U8): Str
    ...
nonConstFn: (self: Mut<MyStruct>, p: U8): Str
    ...

s :=^ MyStruct
    ...

a := s.constFn(42)     // will not change s
b := s.nonConstFn(42)  // will change s

// syntax: to indicate the object is being changed?
b := s<.nonConstFn(42) // '<' also used in mapper and object concatenation
b := s*.nonConstFn(42) // '*' don't associate numeric operators? Pointer?
b := s!.nonConstFn(42) // '!' it's not an error, but it does draw attention
b := s&.nonConstFn(42) // '&' as a reference, or use the Ref<T> type?
b := Ref<s>.nonConstFn(42) // use the Ref<T> type?
```

From lexical/symbols.md:

| `Pre` | `fn(^a)` pass as mutable | ✅ |

From lexical/operators.md:

// as parameters inline
fnErr(!a)
fnOpt(?a)
fnImm(^a)

From lexical/operators.md:

fnImm(imm =^ a)

## Function Declaration Syntax

Replaced: functions follow the variable syntax `name: Signature = body`, `->` for the return type, captures after `=`, `= _` for no implementation, lambdas use `=>`. From functions.md (after the automatic migration of the examples):

Here is the full syntax of a function:

```txt
functionName: InterfaceName |captures|<template>(parameters): returnType
```

`functionName`: (optional) All functions except lambdas (anonymous -inline- functions) have a name. Standard [Identifier](../../lexical/identifiers.md) rules apply. Only lambdas do not need a name because they are declared inline at the location they're used.

`InterfaceName`: (optional) When basing the type of the function of off a function interface. In that case the declaration of the `types`, `parameters` and `returnType` may be repeated for readability. The function interface name is a type name so it starts with an upper case first letter.

`[captures]`: (optional) This captures variables external to the function for its execution. For 'normal' function these would be global variables. For lambda's these could be function-local variables that are used inside the lambda. Captures are only specified on function declarations (implementation), not on function (type) interfaces or at the call site. The name of the capture refers to a variable (or parameter) and that name is also used in the function's implementation. Comma separated.

`<template>`: (optional) Template or Generic Parameters that the function uses in its implementation. Type parameters must start with a upper case first letter. Template parameters are prefixed with a `#`. Comma separated.

`(parameters)`: (optional) By-value parameters the function acts on. Comma separated.

`returnType`: (optional) The Type of the function result. `Void` if not specified.

> TBD: we may be able to drop the '`:`' before the return type - or use `->`?.

```csharp
// not showing implementation
fn: ()
fn: () -> U8
fn: (p: U8)
fn: (p: U8) -> U8

fn: <#T>() -> T
fn: <#T>(p: T)
fn: <#T, #R>(p: T) -> R
fn: <G>() -> G
fn: <G>(p: G)
fn: <G, R>(p: G) -> R

// capture on fn impl
fn: <T>(p: T) -> Bool = |c|        // by val
fn: <T>(p: T) -> Bool = |c.Ref()|  // by ref

fn: InterfaceName
// interface impl with capture
fn: InterfaceName |c|
// repeated function type decl with capture
fn: InterfaceName |c.Ref()|<T>(p: T): Bool

// TBD
// function type from object interface
fn: InterfaceName.funcName
// function name and type from object interface
fn: InterfaceName&  // syntax?
```

> How to differentiate `fn: InterfaceName` from struct definition? => Has no field names.

> TBD: change the syntax to reflect how we use variables? `fn: (p: U8) -> U8 = ...`. That would mean only adding the `=`. If we have a constant/immutable assignment... Perhaps also change the location of the capture? capture is part of the code block?

```csharp
fn: () =    // like variable syntax?
    ...

x: U8 = 42
fn: () =
    |x|         // capture just like normal code?
        ...     // extra indent...

// infer function type?
// TBD: lambda like syntax (arrow function)
fn := (p) //: Bool -> inferred from return statement
    return (p = 42) // p: U8 -> inferred from '42'
```

> TBD: alternate syntax in line with variable declaration: `fn: <#T, G>(p: U8) -> Bool = |c| ...`

From functions.md (function types):

Function Pointer as function argument syntax:

```csharp
filter: (predicate: (p: U8): Bool) =
    ...
filter: (predicate: Fn<(p: U8) -> Bool>) =
    ...
filter: (predicate: Fn<U8, Bool>) =
    ...
```

## Function Type

A function type is a type that describes the signature of a function.

```csharp
fn: (p: U8) -> U8     // FunctionType = '(U8): U8'
fn: <G>(p: U8, s: G) -> Bool // FunctionType = '<G1>(U8, G): Bool'
fn: <G, #T>(p: T, s: G) -> Bool // FunctionType = '<G1T1>(T, G): Bool'
```

> TBD: Because we use `->` as an indication of the return of the match-expression, perhaps we should also use `->` as the return in a function type? `(p: U8) -> U8`

Generic and template types will be encoded into the function type.
Function types with Template type parameters are open types and cannot be instantiated.

Function types can be declared separately from the function implementation.

```csharp
// syntax?
ft := Fn<(U8) -> U8>
```

Function Types can be derived from and specialized.

```csharp
// syntax?
ft := Fn<(U8) -> U8>
ftd := Fn<(U8) -> U8> : ft        // no difference? What does this do!?
```

From functions.md (Lambdas, replaced by `(p) => body` with captures after `=>`):

## Lambdas

A lambda is a nameless function declared inline at the place where it is called, usually through a function pointer callback on another function.

It follows the same makeup as a normal function except that there is no function name.

```csharp
// typical lambda syntax
ForEach<T>(self: Array<T>, fn: Act<T, U8>)

// ptr to fn will work
arr.ForEach(myCallback)
// like match, but different (no capture)
arr.ForEach((v, i) -> log("At {i}: {v}"))
```

```csharp
CallBack: (p: U8) = _
Call: (fn: Ptr<Callback>) =   // without Ptr<T>?
    ...

sum: U16
// capture by-ref (ptr)
Call([sum.Ptr()](p) -> sum() = sum() + p)
// use indent to allow multiple lines
Call([sum.Ptr()](p)
    sum() = sum() + p
    ...
)
```

> Lambda's should use the same syntax (for Funtion Type) as used for normal functions.

Lambda could be a nameless (function type) definition that can have parameters being applied to it...

```csharp
// (p: U8): Str 
(p) -> Str(p)       // how to apply 42?
((Fn)(p) -> Str(p))(42)         // WTF!
Fn<(p) -> Str> -> Str(p)(42)      // ??
```

From lang/types.md:

### Function Type

The function type `Fn<T>` is used when the type of a function is used in code but no [Function Interface](../interfaces.md#Function-Interface) is available.

```csharp
// returns a void function (fn: ())
makeFn(p: U8): Fn
    ...

f := makeFn(42)
f()         // call returned function
```

Note that the type of a function has a specific syntax:

`<generic-types>(parameter-types): return-type`

> Templates? In order to incorporate Templates two flavors of FunctionTypes must exist: a compile-time and a run-time version. The compile-time version contains information about template-parameters (type parameters and normal parameters). The run-time version only contains information about generic type-parameters and normal parameters.

```csharp
// returns a function that takes one param (U8) and returns a Str
makeFn(p: U8): Fn<(U8) -> Str>
// returns a function that takes two params (Str and U8) and returns a Bool
makeFn(p: U8): Fn<(Str, U8) -> Bool>
// returns a function that takes one param (U8) and has no return
makeFn(p: U8): Fn<(U8)>
```

This type will map to the .NET `Func<T>` and `Action<T>` types depending on the return type.

From lang/capture.md:

> TBD: have the function capture syntax look exactly the same as the block-capture. `fn: (p: U8) -> U8 = |c| ...`

From lang/interfaces.md:

> TBD: The relation between a function interface and `Fn<...>` (see [Functions](../functions.md)).

From expressions/match.md:

> TBD: Because we use `->` as an indication of the return of the match-expression, perhaps we should also use `->` as the return in a function type? `(p: U8) -> U8`

## Return Values

From [functions.md](../lang/functions.md#return-values). Resolved: names through an anonymous structure only; `Void` is "no value" (.NET `void`); return-position rules dropped.

Named return values as implicit variables / return expression:

> TBD: A named return value (as in a tuple) where this name can be referenced from within the function implementation. Maybe even as a way to assign a value. It could exist as an implicit local variable in the function scope. How would this interact with the `return` keyword. Would this work better with a return expression - where the last expression/value determine the return value.

```csharp
fn: (p: U8) -> (retval: U8) =
    retval = p          // this would set the return value
fn: (p: U8) -> (retval: U8) =
    p           // return expression
fn: (p: U8) -> (retval: U8) =
    return p    // return statement

fn: (p: U8) -> (retval1: U8, retval2: Str) =
    retval1 = p
    retval2 = Str(p)
fn: (p: U8) -> (retval1: U8, retval2: Str) =
    (p, Str(p))             // return expression
fn: (p: U8) -> (retval1: U8, retval2: Str) =
    return (p, Str(p))      // return statement
```

`Void` as a functional `Unit` type:

> In light of .NET interop we need to rethink this.

Z# doesn't have a Void type in the typical conventional sense. It adopts the functional `Unit` type that can have only one value (itself). That way there need to be no difference between functions that return nothing and functions that do return something. If a function has nothing to return, its return-type is implicit `Unit`.

We call this Unit type `Void`.

```csharp
MyFn: (p: U8) = // return Void
    ...

v := MyFn(42)    // legal?: v => Void   => nah
// can't do anything with 'v'
```

Another scenario is with constrained union types.

```csharp
// this is actually an Opt<U8>
RetType: Void or U8
MyFn: (p: U8) -> RetType =    // return Void or U8
    ...

v := MyFn(42)    // v => Void or U8
x := match v
    Void => 0
    n: U8 => n
// x = 0 when return was Void
```

The example above should be handled the same as if the return type would be an `Opt<U8>`.

The true purpose is to not have to distinct between function with or without a return value, especially when taking pointers and/or lambda's (see below).

How to interop with actual dotnet void methods?

## Function Overloads

From [functions.md](../lang/functions.md#function-overloads). Replaced by a TBD: an overload set from aliases with the same name.

Compose overloads by combining existing functions.

```csharp
intToString: (i: I32) -> Str =
    ...
boolToString: (b: Bool) -> Str =
    ...

// a list of overloads (syntax?)
toString := (intToString, boolToString)

s := toString(42)        // intToString
s := toString(true)      // boolToString
```

From types.md, Type Constructor Overloading:

A Type Constructor function can be overloaded - normal functions can only be overloaded based on the self parameter.

## Recursive Functions

From [functions.md](../lang/functions.md#recursive-functions). Resolved: no marker by default, optional `[[Recursive]]` warning, self tail calls as loops.

A recursive function is a function that (eventually) calls itself.

> TBD: Allow to specify a maximum depth?
>
> Can the compiler analyze how deep the recursion will go?
>
> TBD: add explicit syntax to allow a function to be called recursively. Add syntax for marking `fn` as recursive to guard against accidental type or function name mismatches.

Is it a function Type annotation (no) or a function Name annotation (yes)?

```csharp
[<Recursive>]               // decorator
recurseFn: (p: U8) -> U8 =      // recursive marked fun
    // exit condition here...
    return recurseFn(p)     // no extra syntax on call?
```

> What if multiple functions are involved in the recursion? All should be marked?
>
> What happens to captures in a recursive function? The point of capture should not surprise with 'wrong' values.

## Function Parameters

From [functions.md](../lang/functions.md#parameters). The by-ref parameter is `Mut<T>`; every parameter has its own type (a shorthand collides with untyped lambda parameters).

```C#
byref: (ptr: Ptr<U8>) =     // pointer as by-ref parameter
    ...

v := 42
byref(v.Ptr())            // call with ptr to value
```

> TBD: Omit parameter type when they multiple parameters share the same type?

```csharp
// p1: U8, p2: U8, p3: Str
add: (p1, p2: U8, p3: Str) -> U16 =
    ...
```

## Function Type from an Object Interface

From [functions.md](../lang/functions.md). Resolved: a member reference `X#member` in the signature position.

> TBD: A function type from an object interface: `fn: InterfaceName.funcName`, `fn: InterfaceName&`?

## Optional Parameters

Resolved: `fn(?v)` / `?fn(v)` call only if present (result `R?`); a plain value passes to `T?` / `Err<T>` without a marker; prefix `?a` / `!a` wrapping dropped.

From functions.md, Optional Parameters:

### Optional Parameters

Optional function parameters can be specified using the optional symbol `?` or `Opt<T>`.

```C#
hasParam: (p: Opt<U8>) -> Bool
hasParam: (p: U8?) -> Bool =
    return p    // error! implicit cast not allowed
    return p?   // but there is a special syntax
```

> TBD: cancel calling a function when parameter is not available? (`Opt<T>` chaining)

```csharp
fn: (p: U8) =
    ...

v: Opt<U8>  // not set

// do not call function if v is not set.
fn(v?)  // conflicts with bool operator '?'
fn(?v)  // control on which param
?fn(v)  // any and all params

// shorthand for
if v?
    fn(v)
```

---

From operators.md, Data Type Wrapper Conversion Assignment Operators:

```csharp
// as parameters inline
fnErr(!a)
fnOpt(?a)

// or named parameters
fnErr(err =! a)
fnOpt(opt =? a)
```

## Default Parameter Values

From [functions.md](../lang/functions.md#default-parameter-values). Parked: a capture as a default value is a flawed concept.

```csharp
// reference capture as default value
fn: (p: U8 = 42, q: U8 = x) = |x|
    ...
```

## Out Parameter Call Styles

From [functions.md](../lang/functions.md#out-parameter-call-styles). Resolved: compiler-managed call styles for `out` parameters.

> TBD: How an imported .NET method with `out` parameters is called: as a return value (an anonymous structure, or `Opt<T>` for `TryParse`-style methods)?

```csharp
// import
// C# bool TryParse(string, out int)

result := TryParse("42")
b, i := ...result
// b = true
// i = 42

// - or -
option := TryParse("42")
// option.Value = 42
// otherwise 'nothing'
```

From [optional.md](../lang/optional.md). Replaced by the call styles:

All .NET Try-methods are to be wrapped in an extension method that returns an `Opt<T>`.

## Parameter Containers

From [functions.md](../lang/functions.md#parameter-containers). Resolved: spread of anonymous types and structures (by name, extra fields ignored), duck typing with a template, `fn#parameters` as a TBD. Parked: a map as a parameter container (a spread is expanded at compile time) and the original texts.

Use anonymous types or Tuples, Structs and Maps (Dictionaries) as a parameter container.

```csharp
// map (syntax undetermined)
m := { p := 42, s := "42" }
fn(...m)
```

Original template trick syntax:

```csharp
fn: <#A>(A args)
    x := args.param1
    y := args.param2

s = MyStruct
    ...

// Type A (MyStruct) must have param1 and param2 fields
fn(s)
```

> TBD

Interpret the function parameters `(param: U8)` as a tuple. That means that all functions have only one actual param, which is a single tuple and is passed by reference (as an optimization), but by value conceptually.

All the parameters need to be read-only. This does not mean you cannot pass a pointer and change the content that it points too - that still works.

We could auto-generate a struct for each function's parameters and allow that struct to be created, initialized and used as the function's only parameter. Although that would encourage functions with a large number of parameters - something we don't want...

Associate a parameters structure with a function.

```csharp
// function with parameters
fn: (p: u8, s: Str) =
    ...

// compiler based
p := fn#parameters
    p = 42
    s = "42"

// as real struct
// 'fn' is namespace?
p := fn.Parameters
    p = 42
    s = "42"

// call
fn(p)
fn(...p)    // spread?
// same as
fn(42, "42")
```

> Also support list (ordered), map (key-value) and stack as a parameters object - or easy conversions?

Will there be an automatic overload of `fn` (using an immutable ptr to the parameter structure instance) or does the compiler unpack the structure at the call site to call the original function?

> Will overloaded functions share one parameter structure with all the parameters - or - each have an individual parameter structure? (can we overload structs?) => No

> The compiler generated option should allow being mapped from a real object.

## Implicit Parameters

From [functions.md](../lang/functions.md). Parked: context parameters (filled in implicitly at the call site). The call-site idea continues in [Implicit Arguments](../lang/capture.md#implicit-arguments).

> TBD

- Implicit arguments at call site (context/capture)?
- Implicit parameters at declaration? - no, decl is always explicit; capture, or context params

- Related to context variables?
- What is the difference between Implicit/Context parameters and Captures?
- What syntax to use?

```csharp
// declarations
fn: (p: U8, c: Context) -> U8 // as last parameter
fn: (p: U8, _c: Context) -> U8 // '_' means hidden
fn: (p: U8)(c: Context) -> U8 // explicit syntax

// invocation
c: Context =
    ...
fn(42, c)   // explicit
fn(42)   // implicit
```

> TBD For implicit parameter on the call site we can use the `with` keyword or a capture to indicate what instances to use for the implicit parameters. See also [Implicit Arguments](../lang/capture.md#implicit-arguments).

## Parameter Inference

From [functions.md](../lang/functions.md). Parked. Options explored: (A) no parameter inference for named functions, only lambdas; (B) an untyped parameter `fn: (p) = ...` is shorthand for a template `fn: <#T>(p: T) = ...`; (C) infer one type from the body (unreliable). Note: `inferredFn :=` with a block body collides with `:=` (declares a variable).

> TBD Can the parameters (and return type) of a function be inferred from the function body and/or the specified arguments?

```csharp
//inferredFn: (p: U?): Bool
inferredFn :=
    return p = 42

inferredFn(4242)
```

> How will the size of `p` be determined?

> How will the parser know the difference between a variable and a function? (use val/var keyword)

## Overload Set from Repeated Aliases

From [functions.md](../lang/functions.md#function-overloads). Replaced: an overload set is an alias for a list of functions, `toString = (intToString, boolToString)`.

> TBD: Compose overloads from existing functions: several (module level) aliases with the same name form an overload set. A compiler trick; not emitted.

```csharp
toString = intToString
toString = boolToString
```

## Event Handlers: No Support

From [functions.md](../lang/functions.md#event-handlers). Obsolete: events will get support.

No specific support for events. Use Function Interfaces and callback function pointers.

## Recursion Depth and Tail Calls

From [functions.md](../lang/functions.md#recursive-functions). Parked: unmarked recursion is allowed, as in C#. Options explored for the depth: a depth counter, a stack check at entry (`RuntimeHelpers.TryEnsureSufficientExecutionStack()`) returning an `Error`, or nothing. For `tail.`: never, automatically within a recursion cycle (not with a `Mut` reference to a local or an active `defer`), or opt-in `[[TailCall]]`.

> TBD: A maximum recursion depth, for instance `[[Recursive(1000)]]`: a hidden depth counter that returns an `Error` when exceeded instead of overflowing the stack. The compiler cannot analyze the depth in general.

> TBD: Emit the IL `tail.` prefix for other tail calls?


## Recursive Functions Chapter

From [functions.md](../lang/functions.md). Parked: the whole chapter. Recursion is allowed without a marker, as in C#.

A recursive function is a function that (eventually) calls itself. Recursion, including mutual recursion, is allowed without a marker.

A compiler profile option can warn on recursion that is not marked with the `[[Recursive]]` decorator (guards against accidental recursion, for instance an overload call that resolves to the function itself). With that option on, every function in a recursion cycle is marked. The decorator marks the function name, not its type.

```csharp
[[Recursive]]
recurseFn: (p: U8) -> U8 =
    // exit condition here...
    return recurseFn(p)     // no extra syntax on call
```

A self tail call (the recursive call is the last thing the function does) is compiled as a loop, so it does not grow the stack. Other tail calls are not guaranteed.

Captures are made when the function value is created. A recursive call does not capture again: every level sees the same captured values (a mutable capture is shared by all levels).

A lambda cannot call itself: the variable it is assigned to does not exist yet when the lambda is created. Use a named (local) function instead.

```csharp
f := (n: U8) -> U8 => n * f(n - 1)      // error: f is not defined yet
```

| .NET emits | .NET imports |
| -- | -- |
| A normal method call. A self tail call becomes a loop. The `[[Recursive]]` decorator is not emitted. | n/a |

From [compiler/options.md](../compiler/options.md), Syntax Options:

- warn on recursion without the `[[Recursive]]` decorator. See [Recursive Functions](../../lang/functions.md#recursive-functions).

## Self Type Navigation and Conversion Table

From [functions.md](../lang/functions.md#self-type-conversion). Replaced: rules based on `Mut<T>`, the `^` marker, no implicit conversions and safe navigation.

#### Self Type Navigation

Safe navigation over multiple references.

Syntax to test for an Optional to have a value.

```csharp
boundFn: (self: MyStruct) -> Opt<MyStruct> =
    ...

s = MyStruct
    ...

_ := s?.boundFn()?.boundFn()
```

---

#### Self Type Conversion

When calling a bound function, the 'self' parameter can be used as an 'object' using a dot-notation or simply passed as a first parameter. Matching type-bound functions to their types is done as follows:

> TBD

| Var Type | Self Type | Note |
| --- | --- | --- |
| T | T | |
| T | Ptr\<T> | Function can write to var! |
| T? | T? | |
| T? | Ptr\<T?> | Function can write to var! |
| Ptr\<T> | T | |
| Ptr\<T> | Ptr\<T> | |
| Mut\<T> | Mut\<T> | |
| Mut\<T> | Ptr\<Mut\<T>> | |
| Ptr<Mut\<T>> | Ptr<Mut\<T>> | |

> This means implicit conversions => something we don't want?
We may want this conversion in order to reduce noise of transforming self parameter types.


## Bound Property

From [functions.md](../lang/functions.md). Parked. Options explored: (A) no leaving out `()`, properties only through `get_` / `set_` read as fields (`s.X`, `s.X = v`); (B) leaving out `()` for functions without parameters (collides with `f := fn` as a function value); (C) calls without parentheses with arguments (`fn 42`, parsing ambiguity). The function-and-variable-with-the-same-name example collides with the no-shadowing rule.

> TBD: Allow leaving of `()` when bound function has only one or no other parameters? This collides with taking a delegate: `f := fn` is a function value, not a call (see [Pre-Instantiation](../templates.md#pre-instantiation)).

```csharp
Struct
    ...
getX: (self: Struct) -> U8 =
    ...
setX: (self: Struct, p: U8) =
    ...

s: Struct
v := s.getX      // calls getX(s)
s.setX v        // calls setX(s, v)
```

We call this the poor-man's property syntax. Do we require the function name to begin with `get_`/`set_` to match .NET properties? Or can we infer them?

For non-bound functions:

```csharp
fn: () -> U8 =
    ...

// no param => no parens
a = fn
```

> How does this differ from taking a reference to a function (function pointer)? => it doesn't unless we change taking-a-function_reference syntax.

```csharp
fn: (p: U8) -> U8 =
    ...

// one param => no parens
a := fn 42
```

Functions and variables can have the same name. If there are no `()` for a function call, how to distinguish between the two?

```csharp
x: () -> U8 =
    return 42

x := 42

// x is function or variable?
q := x       // Error! x is ambiguous
// fix for function
q := x()
// fix for variable
q := x   // can't!
```

## Fluent Functions and Double Dispatch

From [functions.md](../lang/functions.md). Parked.

### Auto Fluent Functions (from Type Bound)

> TBD: Auto fluent-functions on self type with void return type.

```csharp
Struct
    ...
fn1: (self: Struct) =
    ...
fn2: (self: Struct) =
    ...
fn3: (self: Struct) =
    ...
fn4: (self: Struct) =
    ...

s: Struct
s.fn1()     // normal function call
    .fn2()  // continue with indent
    .fn3()
    .fn4()
```

If return type is not `Void`, the actual return type is used to determine if the next function call is valid (self type). See also Fluent Functions (below).

### Fluent Functions

Fluent functions are possible with type-bound functions that return self or another types where another set of bound function is available for.

```C#
FnState1
    ...
FnState2
    ...

add: (self: FnState1, v: U8) -> FnState2 =
    ...
build: (self: FnState2) -> Array<U8> =
    ...

s = FnState1        // instantiate root struct
    ...

arr := s.Add(42)     // chained calls can be spread over multiple lines
// split before . and use 2 indents (next indent + 1)
        .Build()
```

```C#
add(42).to(arr)
is(someVar).biggerThan(42)
does<SomeType>().implement<SomeInterface>()
does<SomeType>().implementMethod(MethodName)
can<SomeType>().BeCastedTo<DiffType>()
```

Allow by default using the 'fluent' self object if no return type

```csharp
add: (self: Calc, v: U8)
sub: (self: Calc, v: U8)

c = Calc
    ...

// only works with self-dot syntax
c.add(4).sub(2)
// with scope
c.add(4)
    .sub(2)

// capture?
|c|
    .add(4)
    .sub(2)

// with
with c
    .add(4)
    .sub(2)

```

### Double Dispatch / Visitor Pattern

A demonstration on function overloading and resolving them: does the visitor pattern work?

```C#
// declare data structure to visit
MyStruct1
    ...
MyStruct2
    ...
MyStruct
    field1: MyStruct1
    field2: MyStruct2

// instantiate data structure to visit
s = MyStruct
    ...

// declare visitor struct
Visitor
    ...

// instantiate visitor struct
v = Visitor
    ...

// 2 visit functions for different data structs
// these functions could also be on an interface
visit: (self: Visitor, p: MyStruct1) =
    ...
visit: (self: Visitor, p: MyStruct2) =
    ...

// accept a visitor
accept: (self: MyStruct, v: Visitor) =
    v.visit(field1)
    v.visit(field2)

```

### Fluent Remnants

From functions.md, Return values:

For fluent interfaces where the return value is the same as the `self` type, not handling the return value is not an error.

From functions.md, function traits list:

- Ignore unused retvals (for fluent functions)

## Overriding .NET Methods (old)

From [interop/zsharp.md](../interop/zsharp.md). Replaced by [Inheritance and Virtual Members](../interop/zsharp.md#inheritance-and-virtual-members) and [Overriding Self Bound Functions](../lang/functions.md#overriding-self-bound-functions).

> Overriding virtual / new Methods

A Z# function bound to the derived class `self`, with the exact same name (Identifier) and parameters will override the base implementation.

```csharp
import System

MyStruct: Object

ToString(self: MyStruct): Str
    // cast self to base type to call base fn
    return ToString(self.Object())

o: Object = MyStruct
    ...

s = o.ToString()    // calls ToString on MyStruct
```

- what if the overridden method is not virtual (error?)
- what if calling base method is not available or not the direct base class (but deeper)? => Error!

Implementing a (C#) `new` function to replace an old function on a class is not supported. Simply give the new function a (slightly) different name. Or allow it implicitly or give a warning or add keyword/decorator?

## Function Object

From [functions.md](../lang/functions.md). Parked: closures (lambdas with captures) cover the use case; `()` on an instance gets in the way of type constructors and conversions. Options explored: a call operator as an operator function (`[[CallOperator]]`, emitted as `Invoke`), or a structure that implements a function interface passed as `Fn<X>`. The `Ptr` note moved to [Pointers](pointers.md#pointer-as-self).

A function object is where an object can be called as a function with the `()` operator.

```csharp
Struct1
    fld1: U8
    fld2: Str

s = Struct1
    ....

s()     // how??

// normal function tagged as object function
[[#ObjectFunction]]
fn: (self: Struct1) =
    ...

FunctionCall: (self: Struct1) =   // or operator by name
    ...
```

> This is used for dereferencing a `Ptr`. The `Ptr` type has a special `()` operator that calls the `Deref` function.

## Passing Parameters to the Base Type

From [types.md](../lang/types.md#type-constructors). Replaced: base constructor parameters are part of the field list of the derived type.

Passing parameters to the base type.

```csharp
BaseType
    ...
BaseType: (p: Str) -> BaseType =
    ...

MyType: BaseType
    ...
MyType: (p: Str) -> MyType =
    BaseType(p)     // return value?
    ...
```

> TBD: do not allow this? There is always but one constructor function that create an instance of a type, even if that type has a base type.

## Illegal Parameter Types

From functions.md (replaced by the compiler profile setting for `Bool` parameters):

> TBD: playing with the idea of making `Bool` an illegal parameter type for an exported (public) function.

```csharp
illegalFn(b: Bool)
    ...

// use
illegalFn(true)     // doesn't say much on intent
illegalFn(false)
```

Perhaps allow it but demand naming the parameter?

```csharp
allowedFn(editable: Bool)
    ...

// use with named parameter
allowedFn(editable = true)
allowedFn(editable = false)
```

## Exporting Aliases

Replaced by the TBD in [Pub](../modules/pub.md#aliasing) (module-public and/or assembly-public aliases).

From templates.md:

Aliases can be exported from a module to be reused within the assembly.

From identifiers.md:

- Can aliases be exported from a module or are they always local to the module they're declared in?

From functions.md:

> TBD: A `#pub` overload set (and a `#pub` alias in general): emit forwarding methods with the alias name so C# can call it? Otherwise it is Z# only.

## Public Local Types

From functions.md (decided: a local type is never public):

> TBD: For public nested types, no special operator would be necessary. There is a question of how public nested (in a function) types would be represented in .NET...

## Value Based Equivalence

From functions.md, Operator Functions (answered by [Equality](../lang/structures.md#equality)):

> TBD: Value based equivalence out of the box for custom types?

## Async Function Coloring Syntax

From functions.md, Asynchronous Functions (the `Async<T>` wrapper type is preferred):

> TBD

If we change the function definition syntax we could make async functions without using a special return type.

```csharp
// new function syntax
syncFn: (p: U8) -> U8   // syncFn: (p: U8): U8
    ...
asyncFn: (p: U8) => U8  // asyncFn: (p: U8): Async<U8>
    ...

// we could even...
syncParallelFn: (p: U8) ->> U8  // some sort of sync/parallel function?
    ...
asyncParallelFn: (p: U8) =>> U8  // some sort of async/parallel function?
    ...
```

> TBD: to eleviate function coloring a different syntax may be preferable.

See also F# computation expressions.

```csharp
// function still looks like a normal function (new syntax)
// but <keyword> gives its impl. async characteristics
asyncFn: (param: U8) -> Str = <keyword>
    // for async an await syntax has to exist for the caller.
    // F# uses ! (but that means error in Z#): let! a = ...

// keyword: TBD and can be used for other color-variants too
//  - task
//  - async
//  - co
```

## Future, Promise and #async

From functions.md, Asynchronous Functions:

> Can we make a `Future<T>` type wrapper that is a bit like `Lazy<T>` where the result is awaited when retrieved?

```csharp
asyncFn: (p: U8) -> Async<U8> =
    ...
// called async and attached to Future<T>
f: Future<U8> = asyncFn(42)
// do other stuff
completed := f.HasCompleted  // Bool
v = f.Value                 // awaited here by future
```

The `Future<T>` here looks and behaves the same as a .NET `Task<T>`...

From the sync-to-async exploration (`#` is compile-time):

```csharp
    t: Task<U8> = #async syncFn(42)         // pragma?
```

### Promise & Future

A Promise is returned from a 'producer' function that will hold the result eventually.
A Future is used by the consuming call site to access the results inside the Promise.

> Do we need this?

See `Future<T>` example above.

## Sync() and Async() Conversions

From functions.md, Asynchronous Functions (they hide blocking and thread switching; use the .NET APIs explicitly when needed):

> Is there a way to wrap sync code into an async-await compatible pattern and to wrap the async-await sequence into a sync-call?

That way the call-site would determine how to execute the function.

```csharp
// sync function
syncFn: (p: U8) -> U8 =
    ...
// should work the same in an async-context
syncContext: () -> U8 =
    // call sync function as async task
    t: Task<U8> = InvokeAsync(() => syncFn(42))   // as a lambda
    || async    // async capture block
        v = syncFn()

    // syncFn is running on a different thread
    // do other stuff
    // await result (U8)
    return t
```
```csharp
syncContext: () -> U8 =
    // or explicit '.Sync()' conversion needed
    return asyncFn(42).Sync()
```

Using `Sync()` and `Async()` conversion functions mitigates the problem of function coloring (functions have to be called/handled different depending on their traits).

> Compiler should warn for sync/async call-chains that switch multiple times (very inefficient).

## Asynchronous Functions (before the rewrite)

From functions.md. Replaced by: implicit await unless the expected type is `Task<T>`, a conversion (`U8(t)`) or expected type (`x: U8 = t`) on a held task, a capture awaits on entry (`Task.WhenAll`).

> `.NET` compatibility for async/await.

Use `Async<T>` as return type to indicate an `async` function (state machine). Any call to a function with an `Async<T>` or `Task<T>` return value is awaited implicitly inside the async-context unless the receiving variable type is of type `Task<T>`. If the return value is Task -without a payload type- the call is awaited if no return value is captured in a variable.

Use a `Task<T>` or normal `T` return type to indicate a non-`async` (sync) context. Any call in this sync-context to a function with an `Async<T>` or `Task<T>` return value is NOT awaited.

`Async<T>` is syntactic sugar for using the (C#) `async` keyword and the `Task<T>` return type together with implicitly using `await`.

```csharp
// C#: async Task<Byte> fnAsync()
fnAsync: () -> Async<U8> =
    // don't need await (implicit)
    x := workAsync()
    return x + 42

// await is implicit by using Async
// not if Task<T> return type was used in fnAsync
fnAsync: () -> Async<U8> =
    x: U8 = workAsync()
    return x + 42

// wrapping an async function without async state machine
fnAsync: () -> Task<U8> =
    // no async, not awaited
    return workAsync(42)

// multiple tasks parallel
// Use explicit Task<T> for return values variables to NOT await
fnAsync: () -> Async<U8> =
    t1: Task<U8> = work1Async()
    t2: Task<U8> = work2Async()
    // C#: 'await t1 + await t2' (Task.WhenAll)
    return t1 + t2
```

`await` is implicit when 'casting' from `Task<T>` to `T`.
A capture on a task is implicit await on first use:

```csharp
t1: Task<U8> = workAsync()
|t1|
    x := 42 + t1     // await here
```

```csharp
t1: Task<U8> = work1Async()
t2: Task<U8> = work2Async()
|t1, t2|                // Task.WhenAll
    x := t1 + t2         // await twice
```

```csharp
// async functions
asyncFn1: (p: U8) -> Task<Str> =
    ...
asyncFn2: () -> Task =
    ...
asyncFn3: (s: Str) -> Task<Bool> =
    ...

// run in parallel (using lambda's)
result = InvokeAsync(() => asyncFn1(42), asyncFn2, () => asyncFn3("42"))
r1, _, r3 := ...result // deconstruct result

// parallel operator?
r1, _, r3 :=>> (asyncFn1(42), asyncFn2(), asyncFn3("42"))

// the results are of type Error<T> where T is the return type of the called function.
```

```csharp
// async function
asyncFn: (p: U8) -> Async<U8> =
    ...
// in an async-context normal async-await mechanism is used
syncContext: () -> U8 =
    // No implicit wrapping/conversion!
    return asyncFn(42)      // error
```

> `IAsyncEnumerable<T>` does not use a `Task<T>` as a return value: `public async IAsyncEnumerable<string> GetNamesAsync()`

From keywords.md (implicit await, conversions and captures cover it):

| `await` | awaiting async execution

## Combined Type Kinds

Parked from [Types](../lang/types.md): the idea of one type kind that combines structures, enums and custom data types. Decided: the three kinds stay separate. Rules on structures are covered by [Field Validation](../lang/structures.md#field-validation), an enum as a field type by [Nested Declaration](../lang/structures.md#nested-declaration), and options that carry their own fields by [Constrained Variant](../lang/types.md#constrained-variant) and [Unions](#unions). Named values on a custom data type are a TBD in [Custom Data Types](../lang/types.md#custom-data-types).

The general type syntax that showed all three kinds of body lines in one type (now split per kind):

```csharp
TypeName: BaseType
    #meta = value   // data type constraints (#)
    Enum = value    // enum named values
    Field: Type     // struct fields
```

> TBD: instead of making a distinction between structs and enums and custom types, have one type that can be a combination of any of these aspects - except custom data types are always a singular value, but can be combined with enum-values -or- can `#rules` also be applied to structs and enums?

```csharp
MyType
    Option1, Option2: U8
    fld1: U8
    fld2: Str
    #fld1 > 42  // -or-
    #fld1.value > 42
```

How to declare different Enum types?

```csharp
MyType
    Option1: U8, Option2: U8    // No, same syntax as field!
    Option10, Option11: Str     // diff syntax as field
    fld1: U8
    fld2: Str
    #fld1 > 42
```

How to apply an enum as data type for a field in the same type?

```csharp
MyType
    Option1, Option2
    fld1: ??

// use an alias?
MyType
    MyEnum = Option1, Option2
    fld1: MyEnum

// define enum inline?
MyType
    fld1: Option1, Option2
    fld2: ?? // will not work if references multiple times
```

## Signed and Unsigned Integers

Parked from [Types: Integers](../lang/types.md#integers).

> TODO: Research where signed and unsigned integers should be used.

Are sizes unsigned? Why is an index signed? Are there problems for signed integers?

What if we introduced unsigned integers that are guarenteed to convert to their signed counterpart?
For instance a U31 that can be (implicitly) converted to a I32.
Pro: be explicit about what parameters (variables) accept negative values and which don't.

## Mem<T>: Heap Allocated Values

Removed from [Types](../lang/types.md#built-in-wrapper-types), [.NET interop](../interop/dotnet.md) and the [Symbol Charter](../lexical/symbols.md). A wrapper type to put a value (a .NET `struct`) on the heap.

Wrapper table row in types.md:

| Type | Meaning |
| -- | -- |
| `Mem<T>` | Heap allocated (TBD) |

From interop/dotnet.md, under "How to indicate in the syntax an object is on the heap?":

```csharp
fn: () =
    // stack
    a = 42
    // heap
    b: Mem<U8> = 42     // wrapper type
    c = Mem(42)         // conversion with type infer
```

The original version also had `d @= 42  // Mem<T> operator`. Symbol Charter row: `T@` = `Atom<T>` / `Mem<T>`: ❌ Two meanings, neither an extension. Write `Atom<T>` / `Mem<T>`.

## Immutable Copy Constructor

Parked from [Types: Immutable Types](../lang/types.md#immutable-types), after the `<|` (with) operator.

A Custom Constructor Function for these immutable types has to take a partial type parameter. By default this constructor is generated by the compiler.

What about using tuples? What if we don't want an explicit optional type variance to exist?

```csharp
MyStruct
    fld1: U8
    fld2: Str

// normal constructor function
MyStruct: (p1: U8, p2: Str) -> MyStruct =
    ...

// all fields optional
MyStructOpt : Opt<MyStruct>

MyStruct: (MyStruct self, MyStructOpt change) -> MyStruct =
    ...
```

If no custom constructor is defined for these immutable object manipulations, the compiler will generate one that performs the merging of `self` and the `change`s into a new instance.

> TBD: is an explicit constructor function actually needed?

## Instance Conversions to Imm and Opt

Parked from [Types: Type Manipulation](../lang/types.md#type-manipulation).

Make an instance read-only:

```csharp
s: MyStruct = ...
// using a conversion to make immutable
r := s.Imm()
r.fld1 = 101        // error! field is read-only

//-or-  cast will convert
r: MyReadOnlyStruct = s
```

Make an instance optional:

```csharp
s: MyStruct
// using a conversion to make optional
o := s.Opt()
o.fld1 = _        // field is 'nulled'

//-or-  cast will convert
o: MyOptionalStruct = s
```

## Unions

Parked from [Types](../lang/types.md), after Empty Types.

> How are shared fields (locations) initialized when two structs have different default values? Or simply init to zero-always.

> What happens if -part of- a field is accessed through another -incompatible- type? For instance: `Str|U8` write `Str="42"` and read through `U8`. (also a problem in C).
COM-interop (.NET) disallows this. Ultimately we must comply with .NET.

> Implement this as discriminated union? Difference with constrained variant?

```C#
MyUnion1: Struct1 | Struct2
MyUnion2: Struct1 | Struct2 | Struct3

MyUnion             // all fields share the same memory
    fld1: U8 |
    fld2: U16 |
    fld3: Str |     // trailing | ok

// this syntax might be easier with parsing:
MyUnion
    | fld1: U8
    | fld2: U16
    | fld3: Str
```

> Because there is no `union` keyword, anonymous or inline unions are not possible.

A union can be used with any type or struct.

```csharp
Union1
    fld1: U8 |
    fld2: U16
Union2
    prop1: Str |
    prop2: Bool

// one big union
Union3
    un1: Union1 |
    un2: Union2

// struct with 2 unions
Struct1
    un1: Union1
    un2: Union2
```

## Physical Units

Parked from [Types: Custom Data Types](../lang/types.md#custom-data-types).

> Physical units problem. Can we use Custom Data Types to define a physical units library? Example: `acceleration = speed * time-squared` (composition?). Also `1000m = 1km` (prefixes on dimensions)
Units (m) with value(quantity)-scope (minutes), scaled units (km). Perhaps we call these Semantic Types and will have a value, a scale and a unit...?

```csharp
// these mappings could also be enums?
ScaleKilo:
    #1000 => kilo
    #100 => hecto
    #10 => deca
    #0 => _
    #0.1 => deci
    #0.001 => milli
    #0.000001 => micro
UnitMeter:
    #m => meter
MeterValue: SemanticType<ScaleKilo, UnitMeter>

scale: (val: MeterValue, scale: ScaleKilo) -> MeterValue =
    ...

// ??
```

## Enums

### Enums as Compile-time Lists

Parked from [Enums](../lang/enums.md).

Are enumerations nothing more than compile-time lists or dictionaries?

```csharp
// list-literal syntax with a compile-time token
myEnum := #(option1, option2, option3)
```

^^ Declaring a Type as if it was a var looks weird.

### Alternate Option and Flag Syntax

Parked from [Enums](../lang/enums.md). Problem: `&` goes against its family. On values `flag1 & flag2` is `0`, and flags combine with `|`. On types `&` means common fields (intersection), not "any subset".

Enum options and flags:

```csharp
// single
myEnum
    option1 | option2 | option3

// flags (multiple)
myEnum
    flag1 & flag2 & flag3
```

## Exit Keyword

From [Flow](../lang/flow.md):

> TBD: use `exit` as a keyword to replace `break`, `continue`, `yield` and `return` (and abort program)?

```csharp
exit()              // exits program
exit(fn)            // exits function (return)
exit(co)            // exits coroutine (yield)
exit(iter)          // exits current iteration (continue)
exit(loop)          // exits loop (break)
exit(scope)         // exits current scope (1 up)
exit(err)           // throw exception
```

`fn`, `co`, `iter` etc.. are enum values.

```csharp
fn: (p: U8) -> U8 =
    if p == 0 -> exit()     // abort program
    c: U8
    loop n in (0..p)
        if n = 42 -> exit(iter)    // continue
        if n = 101 -> exit(loop)   // break
        c += 1

    exit(fn) c  // return c
```

Downside is that this does not work with nested loops for instance.

> use `leave` instead of `exit`?
> break => escape? continue => skip?

## Optional Inference

Parked from [Optional](../lang/optional.md).

> TBD: changes if an error is reported.

```csharp
errIfNot42: (p: U8) -> Bool! =
    return p = 42 ? true ; Error('Not 42')

b := errIfNot42(42)      // true
b := errIfNot42(101)     // Error!

b: Opt<Bool> = errIfNot42(42)   // true
b: Opt<Bool> = errIfNot42(101)  // Nothing
```

This will wrap the call in a try-catch (and look for a logger in the context?) and return Nothing on an Error.

## Scoped Context (Context Variables)

Parked from [Variables](../lang/variables.md). A context object that is passed along the call stack implicitly, with data attached to it. Not the same as argument injection (see [Implicit Arguments](../lang/capture.md#implicit-arguments)), which fills in left-out arguments at the call site.

A context object instance passed to all functions implicitly that is cleared at a certain boundary / valid for a certain scope.

Can contain loggers, temp preallocated memory buffers and any application specific data.

```csharp
// some syntax for static bound functions (namespace or struct)
Context.LogInfo("Context demo.")

ctx := Context::Replace(Context
    Logger = MyLogger
)
// schedule pop context
defer Context::Replace(ctx)

// will use new context
fn(42)

// end of scope pops context (defer)
```

> Should the setup/structure of the context be compile-time code?
That way no funny runtime stuff is going on and it remains deterministic and verifyable.

```csharp
log1: Logger = ...
log2: Logger = ...

#Ctx.Log = log2

// no capture or params needed for context vars

fn1: () =
    Ctx.LogInfo("Hello from fn1")
    // but in the end it is a runtime operation...
    // compiler will manage context-scopes (restore on fn return)
    #Ctx.Log = log2
    fn2()

fn2: () =
    Ctx.LogInfo("Hello from fn2")
```

## ErrUse

Parked from [Scope](../lang/scope.md) (then `use`). Dropped: there is no on-error variant of `scope`. On-error cleanup is written out and calls `Dispose()` explicitly.

To only dispose a resource in case of an error, use the `erruse` keyword.

```csharp
createResourceFn: () -> Resource! =
    erruse a := AcquireResource(42) // name open
    a.b = AcquireResource(42)       // fails -> a disposed
    return a                        // success -> nothing happens
```

> `erruse` runs for both a propagating `Err` and a propagating exception.

## Implicit Arguments (before the rewrite)

Parked from [Variables](../lang/variables.md), the text before it was reworded and moved to [Implicit Arguments](../lang/capture.md#implicit-arguments). The syntax is decided as `|use x|` inside the capture fence; the other syntax options below are superseded.

> TBD

See this as local parameter dependency injection for functions.

This helps with passing necessary but non-informative parameters.

> Note: The function declares a regular parameter (for example `ct: CancellationToken`); the call site may leave it out and the value comes from the context.

The `with` keyword starts a scope that contain the specified type instances. A list of instances can be specified separated by a comma (default list separator).

```csharp
// syntax / keywords?
with x
    ...
```

- How does this differ from capture blocks?
- How to combine context vars and capture blocks?

Could be useful for passing async cancellation tokens etc.

> TBD: What if we could use a capture block and indicate/mark each variable that could be used as a context variable?

```csharp
x := 42
y := 101

// keyword
with |x, y|     // all or nothing (x and y are context vars)
|with x, y|     // capture var with marked 'with'
|use x, y|      // capture var with marked 'use'
|dep x, y|      // capture var with marked 'dep'endency
// operator
|&x, y|         // syntax for some sort of operator?
    ...         // x is a context variable, y is plain capture

// type
x : Ctx<U8> = 42
y := 101

|x, y|      // normal capture syntax
    ...     // x is ctx var based on type
```

> What happens when multiple of the same type are specified? Compile Error? Match Array\<T>? Keyed/Named?

> Can `self` parameters also come from context? Is there a reason to prohibit that?

```csharp
fn: (self: MyStruct, p: U8) =
    ...
pred: (p: U8) -> Bool =
    return p = 42

s := MyStruct
    ...
v := 42

with s, v
with (s, v)     // use '()' for lists? Or is (s, v) a tuple now?
    // matches parameters on type (U8)
    if pred()
        // specified U8 -> overrule context
        // allow self-params to be implicit?
        fn(101)
```

Nested `with` contexts are stacked with a reference to its parent. That means that existing types can be overridden with new values and type-lookup is done from most nested (or current) context up to the root context. The value of the first context that has the type registered, will be used.

---

---

## Type Test Operator and `is` Patterns

`:?` was the type test operator, replaced by the `is` / `as` keywords. From [Operators](../lexical/operators.md):

| `:?` | type test: has type? (`Bool`). Like `v?` tests for a value, `x :? T` tests for a type. |

```csharp
b := x :? OtherStruct       // false

y := match z                // optional cast
    s: MyStruct -> s
    _ -> _                  // y: Opt<MyStruct>
```

From [Keywords](../lexical/keywords.md):

> Use `is` to do type checking and for use in conditional expressions?

> Use `as` to cast (`Option<T>`) to a type?

> Note: `is` / `as` are explored ideas borrowed from C#. The current model uses the `:?` operator for type tests, conversion syntax `T(x)` for casts and `match` for optional casts (see [Operators](../operators.md)).

From [Match](../expressions/match.md):

```C#
    is Str ->   // use is? (alt) - note: `is` is an explored keyword (from C#), not decided
```

> TBD

Replace the `match` keyword with `is` to align other pattern matching constructions like: `c is >= 'a' and =< 'z' or >= 'A' and =< 'Z'`

```C#
a := s is
    n: U8 -> make42(n)
    x: MyStruct if x.field1 = 12 -> 42
    x: MyStruct -> 0

a := 42
s := a is
    < 10 -> "Smaller than 10"                   // `<` operator
    >= 10 and =< 100 -> "between 10 and 100"    // logical and
    > 100 -> "bigger than 100"                  // `>` operator

// boolean result
b := c is (>= 'a' and =< 'z') or (>= 'A' and =< 'Z')
```

? How to distinguish (parsing: both start with `var := var is ...` - only diff is the newline) between pattern matching conditional expressions (bool) and selecting a matching case (switch)?

---

## Type Cast Operators

Symbol operators for type comparison and casts, replaced by `is` / `as`, `T(x)` (down cast) and the implicit up cast. `:=` already means declare with inferred type, and `<` is the structural prefix. From [Operators](../lexical/operators.md#type-operator-symbols) (later summarized in a note there, now removed):

| Operator | Description |
| -- | -- |
| `:=` | equals type (bool/condition) (also assignment with type inference) |
| `:?` | type is (C# is keyword) |
| `<:?` | type as (optional cast) |
| `<:` | down cast type |
| `:>` | up cast type? (is implicit) |

Alternatives where the `:` is always last (more consistent?):

| Operator | Description |
| -- | -- |
| `=:` | equals type (no clash with assignment) |
| `?:` | type is (C# is keyword) |
| `<?:` | type as (optional cast) |
| `<:` | down cast type |
| `>:` | up cast type? (is implicit) |

```csharp
MyStruct : BaseStruct
    ...
x := MyStruct
y := x <? OtherStruct   // y: Opt<OtherStruct>(Nothing)
z := x <: BaseStruct    // z: BaseStruct
```

---

## Deconstruction Rest without Marker

From [Assignment](../lang/assignment.md#deconstructing-an-array), before the rest bucket got the `...` marker:

```C#
// spread the array. rest array is the left-over
a, b, rest := ...(1, 2, 3, 4, 5)
// a: U8 = 1
// b: U8 = 2
// rest: Array<U8> = (3, 4, 5)
```

---

## String Interpolation with `$`

From [Literals](../lexical/literals.md#string-formatting), before interpolation became `{a}` (as in C#, without the `$` prefix):

```C#
a := 42
s := "Answer to everything is '$a'"
// Answer to everything is '42'

s := "Answer to everything is '$a:x'"
// Answer to everything is '2a'
```

> This is not compatible with dotnet and requires parsing each literal string to convert it during the emit-phase of the compiler.

```csharp
s := "This is a $ConstantAsValue"
// s = 'This is a ConstantAsValue'
```

From [Literals](../lexical/literals.md#escaped-characters):

| `$ | String format parameter |

> What character to use to disable string features like formatting? `$`

Using the `$` character as is in a string literal, requires the escape sequence.

```C#
// escape $
s := "How much `$"
// How much $
```

---

## Multi Loop Combinators

From [Flow](../lang/flow.md#multi-loops), before `and` / `or` in a loop head became plain logic:

Multi-loops allow one loop to iterate over multiple sets.

```csharp
loop w in (-(0..5))[*], h in (0..10)[*]
    w_makes_two_rounds_and_h_one
    w_makes_one_round_and_h_half
```

You can control how the 'ranges' (sets) are repeated or if first one done also ends the loop, using the `and` and `or` keywords.

```csharp
loop w in (-(0..5))[*] and h in (0..10)[*]
    w_makes_two_rounds_and_h_one
```

```csharp
loop w in (-(0..5))[*] or h in (0..10)[*]
    w_makes_one_round_and_h_half
```

The `and` and `or` operands can also include conditions:

```csharp
ct: CancellationToken = ...

// cancellable loop
loop n in MyIter() or ct?
    work_with_n
```

> When a type has the `?` operator overloaded it can be used as a boolean expression by adding the `?` to the end.

---

## Inline Partial Application Syntax

From [Functional](../lang/functional.md#partial-application), replaced by a lambda:

How about (inline) partial application?

Partial application results in an anonymous function that may be compiled to an function impl.

```csharp
fn: (p: U8, s: Str) =
    ...

// what syntax to indicate partial application
// instead of trying to call a potential overload?
partialFn = fn(42,)
partialFn("42") // calls fn(42, "42")

// also good
partialFn = fn(,"42")
partialFn(42) // calls fn(42, "42")

// by name? (overloads: the expected type selects one, see Function Overloads)
partialFn = fn(s="42")
partialFn("42") // calls fn(42, "42")
```

## Run-time Canonical String Constant

Replaced by `#$Name` (always a `const`); `$name` is now the name of a symbol as a string. From [Literals](../lexical/literals.md#canonical-string-constants):

```csharp
$ConstantAsValue
// ConstantAsValue: Str = "ConstantAsValue"

s := "This is a {ConstantAsValue}"
// s = 'This is a ConstantAsValue'
```

```csharp
$ConstantAsValue    // readonly field (run time)
#$ConstantAsValue   // const value (compile time)
```

Former description of `$` in [Operators](../lexical/operators.md#reserved-operator-symbols): "to-string / auto-constant string checked by compiler / String formatting parameter".

## Checked Operator Functions

From [Arithmetic](../expressions/arithmetic.md#overflow--underflow) (replaced by [Overflow Behavior](../lexical/operators.md#overflow-behavior)):

> Checked functions can be used to implement the operators that check for overflow and underflow at runtime.

## Operator Functions (before the consolidation)

Replaced by [Operator Functions](../lang/functions.md#operator-functions) and [Operators](../lexical/operators.md#operator-functions): one `[[Operator]]` decorator, names are free (recommended names per operator).

From [Expressions](../expressions/expression.md#operator-overloads):

Every operator can be specialized (overloaded) for a specific type.
These functions are all [checked](../compiler/checked.md#Operator-Overloads) by the compiler if they confirm to the rules for that specific operator.

The name and prototype of the function that implements an operator overload is bound to specific rules, otherwise it cannot be resolved.

```csharp
[[Operator]]
name: (self, params) -> ret
```

- `[[Operator]]` decorator code attribute that indicates what operator is implemented by this function.
- `name` Each [operator](../lexical/operators.md#Operator-Symbols) has an associated recommended function name, but any name can be chosen.
- `self` The left-hand-side operand is defined as a self parameter. For unary operators only the right-hand-side parameter is defined as a self parameter.
- `params` The right-hand-side of the operator is the second parameter. Based on the type of this self parameter an initial match is made. A secondary match is made on the exact type of the second parameter - if available. If the type is an `Array<T>` it can be passed multiple values at once for syntax like `a += (1, 42, 101)`.
- `ret` The resulting type of the operator function. Usually this is the same type as the self parameter, but it can be different. The compiler will respect this type for further processing. For comparison and logical operators the return type is always `Bool`.

```csharp
Vector
    x: I32
    y: I32
    z: I32

// '-' operator
[[UnaryOperator("-")]]
NegateVector: (self: Vector) -> Vector =
    return { x = -self.x, y = -self.y, z = -self.z }
// '=' operator
[[BinaryOperator("=")]]
VectorIsEqual: (self: Vector, other: Vector) -> Bool =
    return self.x = other.x and
            self.y = other.y and
            self.z = other.z

v = Vector
    x = 42
    y = 68
    z = 101

notV := -v       // calls NegateVector operator overload function
areEq := (v = notV)  // calls VectorIsEqual operator overload function
```

See [Operator Functions](../lang/functions.md#Operator-Functions) for more info.

These operator overload functions can also be called directly if one prefers the explicit nature of them.

> Not sure if the bitwise operators overloading would not result in a totally different semantics. For now not supported.

From [Functions](../lang/functions.md#operator-functions):

All operators are implemented as functions. The operator is an (implicit) alias for the actual function.
The compiler supplies a set of standard implementations for common operators on common types.
All operator functions will be tested by the compiler if they confirm to the correct operator rules.

For more information refer to [Lexical Operators](../lexical/operators.md).

Any type can implement an operator-function.

Implement operators by tagging regular functions with the operator symbols.
(This seems to be the best way to also interop with normal .NET / C#.)

```csharp
// must follow the infix function rules.
[[BinaryOperator(">>|")]]
MyWeirdOperator: <T>(self: T, other: T) -> T =
    ...

a := 42
x := a >>| 101   // calls MyWeirdOperator

// How to do unary or ternary operators?
[[UnaryOperator("-")]]
MyUnaryOperator: <T>(other: T) -> T

[[TernaryOperator(">>|", "|<<")]]
MyTernaryOperator: <T>(self: T, other: T, third: T) -> T
```

The code decorators for operators also provide information on the operator laws. See [Operator overloads](../compiler/checked.md#operator-overloads).

Custom types compare by value out of the box: `=` compares the fields, unless the type is an identity object (see [Equality](../lang/structures.md#equality)).

From [Identifiers](../lexical/identifiers.md#prefixes) (name-based operator functions):

| Prefix | .NET | Description |
| -- | -- | -- |
| `opex_` | - | Z# operator checked implementation (exception). |
| `operr_` | - | Z# operator checked implementation (error). |
| `opwrap_` | - | Z# operator unchecked implementation (wrap). |
| `opsat_` | - | Z# operator unchecked implementation (saturate). |
| `opopt_` | - | Z# operator unchecked implementation (option). |
| `op_` | - | Z# operator implementation where return type indicates semantics (`Err<T>`/`Opt<T>`) |

From [Types](../lang/types.md#custom-data-types):

> New operator implementations have to be created using the dedicated function names mapped to each operator.

## Arithmetic Operator Table (before the operators rewrite)

From [Arithmetic](../expressions/arithmetic.md), replaced by [Arithmetic Operators](../lexical/operators.md#arithmetic-operators):

| Operator | Function |
| -- | -- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division* |
| `%` | Remainder (integer) |
| `**` | Power |
| `-` | Negation |

> *) Division for integer types are rounded towards zero.

## Arithmetic Result Type Promotion (before the target type rule)

From [Arithmetic](../expressions/arithmetic.md), replaced by [Result Type](../expressions/arithmetic.md#result-type):

> TBD: Do operands need to be of the same type?

Can you add an `U8` and an `U16`?

I think we could make 'overloads' operator functions that take all possible operand data types and have an optimized implementation for each one.
If an operator is 'Commutative', the operands can be swapped to match the data types. That way you do not have to implement a function for each variation.

The arithmetic operation result may be too large to fit into the same data type as its operands.

```csharp
a := 42      // U8
b := 101     // U8
// what is the data type of c?
c := a * b
```

Each arithmetic operator has its own result type promotion.

| Operator | Result Type | Description |
| -- | -- | -- |
| `+` | Type.#size * 2 | U8=>U16, U16=>U32 |
| `-` | Type => signed | U8=>I8, U16=>I16, etc |
| `*` | Type.#size * 2 | U8=>U16, U16=>U32 |
| `/` | Type | unchanged |
| `%` | Type.#size / 2 | U16=>U8, U32=>U16 |
| `**` | Type.#size * 2 | U8=>U16, U16=>U32 |
| `** x` | Float? | approx. |
| `-` | Type => signed | U8=>I8, U16=>I16, etc |

This all should play nice in [Custom Data Types](../lang/types.md#Custom-Data-Types) too, although they have their own operator implementations.

Note that numerical literals could also be thought of restricted custom data types (in a way). A constant value of 2 only has a small impact on the number of extra bytes needed for the result after an arithmetic operation.

From [Conversion](../lang/conversion.md#built-in-types):

> There is no implicit conversion on assignment anywhere, ever.

## Comparison Tables and Range Comparison (before the operators rewrite)

From [Comparison](../expressions/comparison.md), replaced by [Comparison Operators](../lexical/operators.md#comparison-operators):

| Operator | Function |
| -- | -- |
| `=` | Equal to |
| `<>` | Not Equal to |
| `>` | Greater than |
| `<` | Smaller than |
| `>=` | Greater or Equal |
| `=<` | Smaller or Equal |
| `? :` | Ternary Conditional Comparison |


> TBD: Chain the equals operator? `if a = b = c = d`? No.

From [Range](../types/range.md#comparison), replaced by the comparison of a value to a range:


- equals?
- in-range?

```csharp
r =: (42..101)
x =: 88

// equals between single value and range
if (x = r)      // syntax error
    ...

// in for single value in range?
if (x in r)
    ...
```


## Logical Operator Ideas (before the operators rewrite)

From [Operators](operators.md#operator-symbols), replaced by [Logical Operators](../lexical/operators.md#logical-operators):

| Operator | Fn Name | Description |
| -- | -- | -- |
| `nand` | LogicAnd | Logical Nand? |
| `nor` | LogicOr | Logical Nor? |
| `nxor` | LogicNxor | Logical Nxor? |

Allow logical `not` to be prefixed to other logical operators? `nand`, `nor`, `xnor` or use dedicated keywords?

> TBD: Can ternary be an l-value - that can be assigned to?

```csharp
x := 0
y := 1

// result is (a ref to) the var not the value of the var.
(x > y) ? x ; y = 42

// TBD: the ';' makes it read like 2 statements.
```

From [Comparison](../expressions/comparison.md) (postfix `?` on a `Bool`):

```C#
b := (a <> 42)?                 // :-)
```

## Pattern Test and Cascading Operators (before `is` patterns)

From [Match](../expressions/match.md#patterns), replaced by the Patterns section:

> Implicit is the use of the 'equals' operator on native value data types.
> What if we make that explicit and therefor also allow other operators too.

From [Expressions](../expressions/expression.md):

- Pattern Matching Expressions: `c is >= 'a' and =< 'z' or >= 'A' and =< 'Z'` (see also match)

From [Operators](operators.md#operator-symbols), replaced by `c is 42 or 101`:

Operator that cascades the left value? See C# pattern matching with `is`: `if c is 42 or 101`.
So instead of `if c = 42 or c = 101` you can write something like `if c = 42 || 101`. See also [match expression](../expressions/match.md). Would also work with `if c in (42, 101)`.

| Operator | Fn Name | Description |
| -- | -- | -- |
| `&&` | cascading l-value logical-and | |
| `\|\|` | cascading l-value logical-or | |

> TBD: The `is` expression is probably easier to read and understand. No extra operators needed.

From [Symbols](../lexical/symbols.md):

| Binary | `c = 42 \|\| 101` | cascading or | ⚠️ Needs grouping unlike any other binary operator; `c in (42, 101)` does the same. |
| Binary | `&&` | cascading and | ⚠️ With `=` always false; with comparisons it is a range: `c in ['a'..'z']`. |

## Bitwise Operator Table (before the operators rewrite)

From [Bitwise](../expressions/bitwise.md), replaced by [Bitwise Operators](../lexical/operators.md#bitwise-operators):

Bitwise operators result in a value of the same type as the left operand manipulated at the bit level.

| Operator | Function |
| -- | -- |
| `&` | And |
| `\|` | Or |
| `^` | Xor |
| `~` | Negate / Invert |
| `>>` | Shift Right* |
| `>>>` | Logical Shift Right (also for signed types) |
| `<<` | Shift Left |
| `>\|` | Rotate Right |
| `\|<` | Rotate Left |

> *) For signed data types an arithmetic shift is used. For unsigned data types a logical shift is used.

From [Enums](../lang/enums.md):

> Do we want additional validation on operators applied to enums and allow only Flags to use the bitwise operators?

## Structural Operator Notes (before the operators rewrite)

From [Types](../lang/types.md#structural-type-construction):

> TBD: Does `<-` need the field types (checked against the left side), or are field names enough?

From [Structures](../lang/structures.md#transformation-mapping), replaced by implicit widening:

- A type mismatch is a compile error (no implicit conversion).

From [Operators](operators.md#string-operator-symbols) (string concatenation):

| Operator | Description |
| -- | -- |
| `/<+` | Concat (join) a string with path separator. |
| `'x'<+` | Concat (join) a string with any (x) separator? |

*) Perhaps concatenation does not require an operator at all?
`"Hello " "World"`

From [Symbols](../lexical/symbols.md):

⚠️ [Operators](../operators.md#string-operator-symbols) lists `/<+` (join with path separator) and `'x'<+`: library candidates.

## Array Arithmetic Table and Select Examples (before the operators rewrite)

From [Array](../types/array.md#array-arithmetic):

| Operator | Description |
| -- | -- |
| `+` | apply `+` operator between all items of two arrays. |
| `-` | apply `-` operator between all items of two arrays. |
| `/` | apply `/` operator between all items of two arrays. |
| `*` | apply `*` operator between all items of two arrays. |
| `%` | apply `%` operator between all items of two arrays. |
| `//` | apply `//` operator between all items of two arrays. |
| `**` | apply `**` operator between all items of two arrays. |
| more...? | |

From [Operators](operators.md#array-and-list-operators) (the comment is wrong: the result is a structure of arrays):

```csharp
// Collect multiple properties?
people := arr.>Name, arr.>Age
people := { Name = arr.>Name, Age = arr.>Age }
// people: Array<{Str, U8}>
```

## Parallel Enumerator with `%`

From [Symbols](../lexical/symbols.md), replaced by `[**|n]` (see [Collection Operators](../lexical/operators.md#collection-operators)):

| Delimited | `[**%n]` | parallel enumerator, max n threads | ⚠️ Not modular. |

From [Flow](../lang/flow.md#for-loop): `loop <var> in <coll>.[**]` (with a dot).

## Range Notes (before the operators rewrite)

From [Range](../types/range.md):

> TBD

```csharp
(3..=9)     // inclusive end?
('a'..='z') // allow chars?
```

```csharp
r =: 10 ~ 2
// r = (8..12)
```

## Optional Operator Ideas (before the operators rewrite)

From [Operators](operators.md#other-symbols), replaced by `??` (see [Optional and Error Operators](../lexical/operators.md#optional-and-error-operators)):

In case of a fallback `?` we could use `or` perhaps?
`opt? or 42` Use the `?` as the boolean operator and `or` for chaining.
`opt1? or opt2? or 42`

> Are there others like conditional assignment `?=`? Can any (applicable) operator be made conditional by prefixing `?` to it?

| Symbol | Description |
| -- | -- |
| `?=` | conditional assignment |
| `?+` | conditional add |
| `?`-arithmetic | conditional any arithmetic operation |
| `?+=` | conditional read-add-write |

```csharp
a: U8 = 42
o: U8? = _

// on which side is the optional?
x := a ?+ o
// the optional is on the side of the '?'
x := o ?+ a
```

Parked: `?+` would be the only operator that uses an optional directly as an operand, and its `?` tests the right side where `?=` tests the left side. Use `a + (o ?? 0)` or `?(a + o)`.

> TBD: chaining bools with `?` => No, use `or`.

From [Operators](operators.md#reserved-operator-symbols), replaced by a fallback after safe navigation (`x?.Count ?? 0`):

TBD: syntax of specifying a default value.

```csharp
x: Opt<SomeType> = ...
// will the condition expression type be bool?
if x?.IsTrue
    ...
// we don't wanna write (works, but suboptimal)
if x?.IsTrue = true
    ...
// or (this is what we have now)
if x?.IsTrue ?? true
    ...

// allow a default value to be specified when it fails?
if x?false?.IsTrue
    ...

// v will be Opt<SomeIntegerType>
v := x?.Count
// v will be SomeIntegerType (based on Count)
v := x?0?.Count
```

```csharp
b := x?.IsTrue          // Opt<Bool>
b := x?<false>.IsTrue   // No, <> is for type parameters
b := x?(false).IsTrue   // No, () is for function parameters and lists
b := x?[false].IsTrue   // No, [] is for indexing arrays/lists
b := x?|false|.IsTrue   // No, || is alt for captures
b := x?false?.IsTrue    // could work
// other?
```

From [Symbols](../lexical/symbols.md): `| Statement | ?=, ?+= | assign if empty, conditional read-add-write |` and the Composition row `| Conditional prefix | ? | Perform only if the operand has a value: ?+, ?= |`.

## Wrapper Conversion Alternate Syntax

From [Operators](operators.md#data-type-wrapper-conversion-assignment-operators), parked (a plain value passes to an `Opt` / `Err` parameter without a marker; `.` is navigate into):

```csharp
a: U8 = 42
err := a.!    // err: Err<U8>
opt := a.?    // opt: Opt<U8>
```

From [Symbols](../lexical/symbols.md): ⚠️ Operators shows `a.!` / `a.?` as alternate syntax for `=!` / `=?`.

## Mutating Operator Oddities (before the operators rewrite)

From [Operators](operators.md#mutating-operators), parked in the Assignment step:

| Operator | Description |
| -- | -- |
| `xx` | x = Any arithmentic operator (prefix or postfix) |
| ?? | read - test - write (locking?) - what operator? |
| `!=` | read - error?? - write |
| `$=` | read - ?? - write |
| `^=` | read - 'immutable' ?? - write |

> These operators cannot be overloaded, they simply use the standard operators. (Replaced: an operator function for `op=` takes precedence.)

> TBD: Should we add a `:` to the syntax to indicate it is about types? `opt =:? x` (answered by `:=?`)

From [Assignment](../lang/assignment.md):

| Operator | Function |
| -- | -- |
| = | Assign value (right to left) |
| := | Assign value (right to left) with inferred type |

From [Symbols](../lexical/symbols.md): ⚠️ `^=` listed twice (xor and "immutable ??"); ⚠️ `$=` without a meaning; ⚠️ `!=` (read - error - write).

---

## Meta Programming (before the layer 1 rewrite)

The full text of `compiler/meta.md` before it was rewritten around compile-time evaluation (layer 1). Headings are demoted one level.


Allow to write Z# code that executes at compile time in order to shift the workload as much as possible to the compiler.

> `.NET` we can let the Z# compiler extract all the compile time code and generate an assembly behind the scenes during compilation. Then we can integrate calls to this assembly during further compilation.

---

### Intrinsic Attributes

The compiler will allow accessing intrinsic attributes of the compiled code. These attributes are constants whose value was determined by the compiler at compile time.

A special operator is used to access them: `#`

| Attribute | Description |
| -- | -- |
| `#type` | Full type info. |
| `#typeid` | A unique numerical type identifier. |
| `#name` | The identifier (name). |
| `#min` | The minimum value possible. |
| `#max` | The maximum value possible. |
| `#bits` | The number of bits for the type. |
| `#count` | The number of elements. |
| `#size` | The size in bytes the type takes up in memory. |
| `#default` | Default value for the type. |
| `#mask` | Mask for retrieving a bit field value. |
| `#bitOffset` | Position of the lowest bit of a bit field in the bit storage of a structure. |
| `#expr` | Expression that was passed as a parameter (tracing) |
| `#caller` | name of the caller of the function (tracing) |

- `#typeid` is a U16 hash value over (part of) the module name and type name (Not really needed for .NET).

Not all types support all attributes. The compiler will give an error when the code accesses an attribute that is not supported by the type in question.

```C#
a = 42      // U8
a#size      // 1
a#bits      // 8
a#min       // 0
a#max       // 255
a#name      // 'a'

U8#size     // 1
U8#bits     // 8
U8#min      // 0
U8#max      // 255
U8#name     // 'U8'

Bits(3)#size // 1
Bits(3)#bits // 3
Bits(3)#min  // 0
Bits(3)#max  // 7
Bits(3)#name // 'Bits3'
```

> Perhaps have a very short version of `#$name` (no space) for it will be used most often. (`#` = compile-time, `$` = string)

```csharp
a := 42
#$a              // 'a'
#$U8             // 'U8'
#$MyFunction     // 'MyFunction'
```

---

### Compiler Directives

> TBD: Difference between Compiler-Directives and -Functions? Directives have no return value? Directives have no `()` around their parameters?

- Are directives, Compile-time functions and compiler functions all the same?
Directives and compiler functions are the same and custom compile-time functions are simply a way to add 'directives'...?

| Directive | Description |
| -- | -- |
| module | Assigning code to a module |
| use | Importing code from a module |
| pub | Making code public |
| push | Pushing compiler configuration onto the (compile-time) stack |
| pop | Popping compiler configuration from the (compile-time) stack |
| enable | Enable a compiler feature (checks) |
| ignore | Disable a compiler warning |
| restore | re-enable previously disabled warnings |
| align | align structure |
| pack | pack structure |

```C#
#ignore("CW3091") // ignore this warning
code_that_causes_CW3091
more_code_that_causes_CW3091
#restore("CW3091")  // back to normal

well_behaved_code
```

---

Hints to the compiler how to compile code...

```csharp
[<inline>]  // extension/decorator
inlineFn: (p: U8) -> Bool = p = 42
```

> The expression body function syntax `=` could be used for inline functions...

| Attributes | Description |
| -- | -- |
| `inline` | duplicate function body at each call site (before optimization) |
| `align x` | line struct up at a memory address that is a multiple of specified value |

Use standard .NET code attributes for align? (I think those only work on .NET structs and not on classes)

> TBD: allow call-site inlineing? `b := #inline inlineFn(42)`

---

> TBD

Add a directive that provides the compilation context and the project settings (think Visual Studio macros).

| Project Setting | Description |
| -- | -- |
| `#project.targetPath` | Full path to the generated assembly. |
| `#project.configuration` | Debug or Release |

Compiler context are the current file, line, column, symbol etc functions/directives?

---

### Compiler Functions

A compilier-function call is prefixed with `#`.

A compiler function instructs the compiler to take some action. For instance turn off a compiler warning temporarily.

```C#
#ignore("CW3091")
code_that_causes_CW3091
more_code_that_causes_CW3091
#restore("CW3091")

well_behaved_code
```

The compiler supplies a set of functions that allows interaction with- and modification of the generated code. There is also contextual information available for formatting diagnostic messages.

| Function | Note |
| -- | -- |
| line() | the current source code line number |
| col() | the current source code column number |
| file() | the current source code file name |
| module() | the current module the source code is part of |
| name() | the name of current function or type being compiled |
| location() | Fully formatted file/name/line/col text. |

```csharp
msg := "Error in '{#file()}' at line {#line()}: {#name()} is invalid."
```

---

### Compile-Time Code

_Any_ Z# code can be executed at compile-time. By placing a `#` directly in front of the function name, the compiler knows it is not to be included in the binary.

```C#
m = MyStruct
    ...

// this code can only run at compile time and is not included in the binary
#compTimeFn: <T>(m: T) =
    t = m#type
    t.name                      // 'MyStruct'
    loop f in t.fields
        "field: {f.name} of type {f.type.name}"

#compTimeFn(m)   // ok, call at compile time

// normal runtime function included in the binary
runtimeFn: <T>(m: T) =
    ...

# runtimeFn(m) // call at compile time. Error if function body cannot be run at compile-time.
runtimeFn(m)      // call at runtime.

// alternate: use a #run directive to run any code at compile time.
#run
    runTimeFn(m)    // can give compile error
    compTimeFn(m)   // run after previous
```

---

### Type Information

The full Type information is available at compile-time and runtime as is provided by the dotnet metadata (reflection).

---

### Type Traits

> This needs to be redone.

> A Type-characteristic that defines a specific behavior.

- built-in traits
- custom traits

A lot of the `IsXxxx` properties on the .NET `Type` class are traits.

```csharp
fn: <T>() =
    // special syntax?
    T::IsIntegral
    T::IsImmutable
    // traits as common template functions
    IsIntegral<T>()
    IsImmutable<T>()

// custom trait
#IsTrait: <T>() -> Bool =
    ...
```

All traits are compile time functions. (You may want this at runtime?)

---

### Symbol Exists

> TBD: Test for field exists

```C#
MyStruct
    field1: U8

s := MyStruct
    ...

// does 'field1' exist at compile time?
if s?#field1
    ...

// does 'field1' exist at runtime (dynamic)?
if s?field1
    ...
```

---

> TBD: Transparently pass custom meta programs to roslyn source generators?

> TBD: Allow compile time code to build code using (perhaps) a builder pattern. TypeBuilder, FunctionBuilder and CodeBuilder.
> Building the structure is not the problem, but the function body is. How to add the actual code (CodeBuilder)?

> TBD: How could we expose the type information of the to-be-compiled code to meta/compile time code?

> TBD: Give compile time code access to the type info of source code and possibly extend the source code. The original code cannot be altered but it can be enhanced or extended. Pre and post processing of functions, wrapping of structs, implementing interfaces etc. See also [Extensions](extensions.md).
Also influencing type inferrence desicions the compiler makes for generic or template types.

> TBD: `#!` = compile error, `#?` compile warning, `#$` compile info.

```csharp
if (compile-time-condition)
    #! Hey, this is not suppose to happen.
```

### Conditional Compilation (before the layer 1 rewrite)


How?

Direct/steer compiler by calling functions?

Conditional code attribute?

Steering value can be specified on compiler command line.
Can make steering values in code but have to be known at compile time.

```C#
if comptimeValue
    code compiled if comptimeValue is true
else
    code eliminated - excluded by compiler
```

When condition of an `if` statement is known at compile time, the compiler knows which branch to keep and what to throw away.

> We could also introduce a `#` prefix to force compile-time execution. These could be placed on 'any' of the statements/keywords.

```C#
#if comptimeValue
    code compiled if comptimeValue is true
#else
    code eliminated - excluded by compiler

// or

if #comptimeValue
    code compiled if comptimeValue is true
else
    code eliminated - excluded by compiler
```

### Compile-time Variables (before the layer 1 rewrite)

From `lang/variables.md`:


These are variables that are processed at compile time to drive the result of compiled code.

```csharp
rtFn: (p: U8) =    // runtime function (in binary)
    ...

#code :=^ 0;    // compile-time mutable var

if (...)
    rtFn(code)
    code += 1

if (...)
    rtFn(code)
    code += 1
```

The compile-time variable `code` is processed as the code is compiled and generates calls to `rtFn` with values `0` and `1`.

> The compiler should detect a constant value like this and generate the same code. But it should be possible to be explicit about it.

Construct an compile-time error message using a mutable compile-time variable:

```csharp
#txt :=^ "Error: "     // compile-time mutable var

if (...)
    txt <+= "Error details "

if (...)
    txt <+= "Error context "

// not sure if we'll have a static_assert, but...
#assert(..., txt)
```


### Runtime `.#type` (before `#` became compile time only)

From `lang/types.md` (Type Comparison / Checking):

There are several ways to compare types.

```csharp
t1: Struct1
t2: Struct2

// exact match
if t1.#type = Struct2
if t1.#type = t2.#type

// match expression
match t1
    s1: Struct1 -> ...
    s2: Struct2 -> ...

// implements / castable
if t1 is Struct2
if t1 is t2.#type
```

| .NET emits | .NET imports |
| -- | -- |
| An exact match becomes `t1.GetType() == typeof(Struct2)`, `is` a C# `is` type test (or `IsAssignableFrom` for two runtime types), a `match` on types a C# `switch` with type patterns. A compile-time result emits a constant. | .NET types are compared the same way; `is` also matches base classes and implemented interfaces. |

From `lang/types.md` (Constrained Variant):

```csharp
// a property that matches T
if s.#type = Struct1
    ...
```

From `lexical/symbols.md`:

Row: | Binary | `x.#type` | type of an instance: the runtime type, a constant when the compiler knows it. ⚠️ The one `.#` that can be evaluated at run time | [Types](../lang/types.md#type-comparison--checking) |

- ⚠️ `#$` is also "compile info" (TBD in [meta](../compiler/meta.md)): `#$ message` and `#$Name` differ only in what follows. [Operators (old)](../_parked/operators.md#other-symbols) lists `#*` for compile info.
- ⚠️ An attached `X#y` is invalid; `Stub#T` / `fld#c` (name pasting) in [functions](../lang/functions.md#generator-functions) is an exploration. [Meta](../compiler/meta.md) still writes `a#size`, `m#type` (to be rewritten).
- ⚠️ `# runtimeFn(m)` (call at compile time, [meta](../compiler/meta.md#compile-time-code)) has the same shape as a rule line `# value > 0`.

From `lexical/operators.md`: "Type equality is `x.#type = T`." and the .NET cell "`x.#type` becomes `GetType()`, or a `typeof` constant when the type is known."

---

## Code Generation (before layer 2)

Ideas for producing code that were replaced by templates with compile-time control flow and metagen functions (see [Code Generation](../compiler/generation.md)).

### Generator Functions with `#<<`

From `lang/functions.md`:

> TBD: This entire section. A generator function needs a 'language' to direct the compiler what to emit: a sub-language in the programming language, possibly with a compiler object model (AST or similar) supplied to language macros.

A function that can be called to generate simple string based code at compile time. Use extensions to generate code using the compiler AST.

```csharp
#genFn: <#T>(c: U8) =    // as template
    // use '#' to indicate use of a template param
    // use a special '#<<' syntax?
    #<< Stub#T : #T
    #<$ Stub#T : #T
    loop c
        #<<     fld#c: Str
    // or a compiler pragma?
    #gen Stub#T : #T
    loop c
        #gen     fld#c: Str
    
    // implicit return value?

// function returns generated text?
txt := #genFn<MyStruct>(2)
// StubMyStruct : MyStruct
//     fld1: Str
//     fld2: Str
```

> Note: `Stub#T` and `fld#c` (an attached `#` that pastes a name together) are exploratory. Elsewhere an attached `X#y` is invalid: compile-time attributes are written `X.#y` (see [Symbols](../lexical/symbols.md#-compile-time)).

These functions only run during the build and therefor need some orchestration. Perhaps extend the syntax in the [assembly](../modules/assembly.md) file, although the generator functions should be run before build composition in order to include their output.

Some compiler functions to manipulate files would come in handy.

### Functions Implemented by a Generator

From `lang/functions.md`. This could come back in layer 3 as a decorator.

Allow functions that have no literal implementation but a generator is called during compilation to supply the implementation. Works with decorators and weak functions references? (Same as Roslyn Source Generators)

```csharp
[[MyFnGenerator]]
Fn: <T>() -> T = _
```

This could be how mapping gets implemented.

### `#Type` Construction

From `lang/types.md`:

> TBD

Use meta programming to create types.

```csharp
// special type assignment
MyType =: #Type("MyType", ...)
```

Meta programming needs more work.

### Builders

From `compiler/meta.md`:

> TBD: Allow compile time code to build code using (perhaps) a builder pattern. TypeBuilder, FunctionBuilder and CodeBuilder.
> Building the structure is not the problem, but the function body is. How to add the actual code (CodeBuilder)?

### AST Manipulation

From `compiler/extensions.md`:

Allow programmatic inline manipulation of Abstract Syntax Tree nodes (or some syntax model).

```csharp
// some syntax to denote ast code: <[...]>
// generates an Ast node for the code
ast := <[loop n in [0..42]]>
// alternate 'astof'
ast := astof(loop n in [0..42])
// alternate 'eval'
ast := eval(loop n in [0..42])
// add another ast node (as child?)
ast += <[    WriteLine(n)]>

// some way to add ast nodes to the program...
AstAdd(ast)
AstAddAt(ast, <ast-node-ref>)

// how to determine the location of the insertion point?
// get ast node for function 'fn1'
astFn1 := Ast.Get(fn1)
astFn1 += ast   // add ast node to function
```

### Template Groups (first sketch)

From `lang/templates.md`:

> TBD

A set of template types and functions that can be instantiated as a whole.
Could be used to implement patterns or mechanisms.

```csharp
// define a group
WithParent<T> {     // syntax?
    Parent: T
    hasParent: <T>(self: T) -> Bool =
        ...
    trySetParent: (self: T, parent: T) -> Bool =
        ...
}

// use with custom type
MyStruct : WithParent<MyStruct>
    fld1: U8

p := MyStruct
s := MyStruct

if not s.hasParent()
    s.trySetParent(p)

// access extra field
s.Parent        // set to p
```

> Collides with [Embedding](structures.md#embedding): embedding copies fields, not functions. Needs more work.

### Compile Time Text Generation (first version)

The full text of `compiler/generation.md` before the layer 2 rewrite:

Allow 'macros'? to generate text at compile time.

This text can be code or data or any other text.

You could even generate binary data.

- The target would be a string or a file.
- Multiple strings or files can be generated.
- Multiple strings or files can be consumed.
- Comparison if generated (file) content has changed.
- Extend generated code with custom file content (partial).

Use a special (compile-time) syntax to output strings? (think razor engine and T4 and the like)?

See also [Generator Functions](../lang/functions.md#Generator-Functions).

---

Embed any language inside the Z# code with some kind of marker that indicates the interpreter/compiler/source generator.

```csharp
[[CSharpCodeGenerator]]
#SomeName     // unique name passed to the generator
"""             // what code block delimiters to use?
    var i = 0;
    for (int i; i < 42; i++)
        ...
"""
```

Can we do this inline?

---

## Extensions (before layer 3)

Replaced by compile-time decorators `[#...]`, .NET attributes `[<...>]` and decorator functions with a `self: Meta*` parameter (see [Extensions](../compiler/extensions.md)).

### Decorator Bracket Forms

From `lexical/symbols.md` and `lexical/operators.md`:

| Brackets | Meaning | Example |
| -- | -- | -- |
| `[[ ]]` | decorator | `[[Attr]]`, `[[p: Attr]]`, `[[: Attr]]` |
| `[( )]` | function decorator: the decorator is a function (code injection) | `[(Trace)]` |

### Regex Literal Variants

From `lexical/literals.md`, replaced by the structured literal `@Rx"..."`:

> TBD: Regex literals `regEx = #"$[0-9]^"` (syntax?) `regEx = /$[0-9]^/`

```csharp
[[Literal("Rx")]]
RegEx: (r: Str) -> RegEx =
    ...

// 'Rx' literal => RegEx
regex := "$[a-z]*"Rx
// regex: RegEx
```

or

```csharp
[[LiteralString("!")]]
RegEx: (r: Str) -> RegEx =
    ...

// "!...!" => RegEx
regex := "!$[a-z]*!"
// regex: RegEx
```

or alias

```csharp
RegEx: (r: Str) -> RegEx =
    ...
Rx = RegEx

regex := Rx("$[a-z]*")
// regex: RegEx
```

Also look into the way Swift handles RegEx.
They seem to be using some sort of object model that is declarative in the code.
https://swiftregex.com/

### Extensions (first version)

The full text of `compiler/extensions.md` before the layer 3 rewrite:

> `.NET` Code Attributes are objects, decorators are functions. How to make these meet? Also we may need to rethink some of the extension points. (The decorator functions return the Code Attribute info to generate?)

> TBD: compiler extensions. plugins that supply code. Don't allow language extension, but do allow compile-time function extensions. (see also Roslyn source generators)

> A meta extension: implement a custom `#`-tag. Register code with the compiler to be called when the `#` tag is encountered. The extension either manipulates the (an) Abstract Syntax Tree or emits code as text.

> A 'code attribute' or 'decorator' extension. Annotated code that gets in the loop for generating the code for that scope. This, for instance, allows implementation of detailed entry and exit tracing and function interception etc.

> A literal extension (`@Json"""..."""`) declares how many `$` its holes need (see [Structured String](../lexical/literals.md#structured-string)). TBD: where and how it declares this.

> A compile-time attribute. Some tag that is visible at compile time to the compiler (or compiler extension) but does not appear in the binary. `#[MyCompilerTag]

```csharp
// Syntax??
[[Decorator]]
[<CodeAttribute()>]     // type
[(FunctionAttribute())] // function
decoratedFn: ()
```

```C#
// function code attributes
[[CodeAttr]]
myFunction: (p: U8) -> Bool

// multiple code attributes
[[CodeAttr1, CodeAttr2]]     // comma separated
myFunction: (p: U8) -> Bool

// parameter decorator
[[p: CodeAttr]]
myFunction: (p: U8) -> Bool

// : for retval
[[: CodeAttr]]
myFunction: (p: U8) -> Bool

// full set
[[p: CodeAttr]]               // order does not matter
[[: CodeAttr]]
[[CodeAttr1, CodeAttr2]]      // for function
myFunction: (p: U8) -> Bool

// full set on 1 line
[[p: CodeAttr, : CodeAttr, CodeAttr1, CodeAttr2]]
myFunction: (p: U8) -> Bool
```

Code attributes with parameters:

```C#
// func(param)
[[CodeAttr("Parameter")]]
// multiple params
[[CodeAttr(42, "42")]]
```

### Decorator Functions

> Are decorators only 'used' at compile time? => No

Decorators are functions. For each type of Decorator a specific function with the same (decorator) name is created. If a decorator function is not found, it cannot be applied for that scenario.

The following code constructs can be decorated:

- Enum
  - Type
  - Field
- Structure
  - Type
  - Field
- Function
  - Type
  - Parameters
  - Return value
- Module

For each of these cases a specific decorator function signature is defined.

```C#
Enum: (self: EnumInfo)
EnumOption: (self: EnumOptionInfo)

Structure: (self: StructureInfo)
StructureField: (self: StructureFieldInfo)

Function: (self: FunctionInfo)
FunctionParameter: (self: FunctionParameterInfo)
FunctionReturn: (self: FunctionReturnInfo)

Module: (self: ModuleInfo)
```

> Should these functions return a decorator object?

The decorator function parameters must start with the specific self type in order to be used for the specific code construct. Additionally any number of extra parameters may be added to the decorator function. Matching decorator functions to a code construct is done purely on the self parameter.

The `self` structures that are defined mainly provide type information of the decorated code construct. The Info types also contain an entry point into the compiler for the decorator function to be able to modify the code compiled for the code construct. They are sourced from the .NET reflection objects.

Decorator functions are run at compile time (_are they?_) and should therefor use the `#` at the implementation definition to make sure the code is compile-time execution ready and are not compiled into the binary.

```C#
#MyFnDecorator: (self: FunctionInfo, p: U8) =
    ...

// the self parameter is passed implicitly
[[MyFnDecorator(42)]]   // mark it here too?
SomeDecoratedFn: () =
    ...
```

---

### Remote Decoration

> TBD

To solve the issue of having to add dependencies of decorators needed for a framework or wanting to decorate a type you do not own.
A way to add decorators to a function or struct without needing to change that source code.

```csharp
// from a 3rd party lib
someFunction: (p: U8) -> U8

[[someFunction:FnDecorator]]
[[someFunction:p:ParamDecorator]]
```

If the sourceCode of `someFunction` is available then the attributes will be placed on the resulting code.
If no sourceCode is available the function/type has to be replaced (proxy).

### Later Layers Note

From `compiler/meta.md`:

> TBD: Give compile time code access to the type info of source code and possibly extend the source code. The original code cannot be altered but it can be enhanced or extended. Pre and post processing of functions, wrapping of structs, implementing interfaces etc. See also [Extensions](extensions.md).
> Also influencing type inference decisions the compiler makes for generic or template types.

---

## Wrap Decorators as Compile-time Functions (before `[( )]`)

Replaced by wrap decorators that are runtime functions, applied with `[( )]` (see [Extensions](../compiler/extensions.md#wrap)).

From `compiler/meta.md`:

#### `MetaCall`

A `MetaCall` is the call to a function that a [wrap decorator](extensions.md#wrap) wraps: the function together with the arguments it is called with. It is the `self` of a wrap decorator.

```csharp
#logged: (self: MetaCall) =
    log("enter {self.function.name}")
    r := self.invoke()                  // the original function, the original arguments
    log("exit {self.function.name}")
    return r
```

| Member | Value |
| -- | -- |
| `function` | The wrapped function, a `MetaFunction`. |
| `invoke()` | Calls the original function with the original arguments. The result has the return type of the function. |
| `invoke(args)` | Calls the original function with other arguments. |
| `args` | TBD: the arguments of the call. |

Unlike the other `Meta` types, a `MetaCall` is used in runtime code: the body of a wrap decorator becomes the body of the wrapped function, and `invoke` becomes a call to the original function.

From `compiler/extensions.md`:

#### Wrap

A decorator with `self: MetaCall` wraps the calls of the decorated function. Its body becomes the body of the function that callers call. `self.invoke()` calls the original function with the original arguments, `self.invoke(args)` with other arguments. The wrapper decides when to call the original, how often, and what happens with the result.

```csharp
#retry: (self: MetaCall, times: U8) =
    loop n in (0..times)
        r := self.invoke()
        if r is not Err                 // TBD: the exact test
            return r
    return self.invoke()

[#retry(3)]
fetch: (url: Str) -> Data! = ...
```

- The body of a wrap decorator is produced code, as a produced function body: plain statements are runtime code, `#if` / `#loop` / `#match` decide which code exists.
- The return type of the wrapper is the return type of the decorated function.
- The original function stays as it is: `invoke` calls it. This also works for a function without Z# source (see the proxy below).
- A wrap cannot change the signature of the function: other code does not see it.
- Several wrap decorators on one function nest in the order they are written: the first is the outermost.

A wrap decorator keeps state with a [function capture](../lang/capture.md#function-capture) of a module-level variable, as any function:

```csharp
callCounts :=^ Dictionary<Str, U32>()           // module-level state in the decorator's module

#counted: (self: MetaCall) = |callCounts|
    callCounts[self.function.name] += 1        // TBD: a missing key
    return self.invoke()
```

A function of another assembly is wrapped through a proxy: a function with the same signature that calls it.

```csharp
[#retry(3)]
fetch: (url: Str) -> Data! = ThirdParty.fetch(url)     // proxy: calls to fetch go through the wrap
```

- Only the calls that go through the proxy are wrapped: calls inside the other assembly are not.
- .NET attributes can only be put on the proxy.

> TBD: An expression body function is a composition template that is not compiled into code (see [Partial Application](../lang/functional.md#partial-application)): the wrapped body would then be inlined at each call. A proxy that keeps the original name relates to scope overridden functions in [Functions](../lang/functions.md) (an alias with a decorator, `[#override]`).
>
> TBD: State for each wrapped function (instead of a shared variable keyed by function name) and support code that a wrap decorator produces (a wrap decorator that is also a metagen function).

| .NET emits | .NET imports |
| -- | -- |
| The original body becomes a private method; the decorated function gets the wrapper as its body, with `invoke` as a call to that method. A proxy calls the imported function. A capture of a module-level variable reads the static field directly. | A .NET method is wrapped through a proxy. |

### Describe Example (duplicate)

From `compiler/generation.md`:

#### In a Function Body

```csharp
describe: <#T>(self: T) -> Str =
    txt :=^ "{T.#name}:"
    #loop f in #T.fields                    // unrolled: one line for each field
        txt <+= " {f.name} = {self[f]}"     // self[f]: the field access is substituted
    return txt

s.describe()                                // any structure, the template is inferred
// for MyStruct { fld1: U8, fld2: Str } the instantiation is:
//     txt :=^ "MyStruct:"
//     txt <+= " fld1 = {self.fld1}"
//     txt <+= " fld2 = {self.fld2}"
```

The same approach covers equality, hashing, mapping, serialization and validation over the fields of a type.
