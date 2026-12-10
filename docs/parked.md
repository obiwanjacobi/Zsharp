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
