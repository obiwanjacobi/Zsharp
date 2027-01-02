# Conditional Compilation

Code can be left out of the compiled output based on a compile-time value: a compile-time variable, a [context data](meta.md#context-data) value such as `#project.configuration`, or the result of a compile-time function.

Steering values can be specified in the build (as project properties, see [Build](build.md#project-properties)) and in code, as long as they are known at compile time.

There are two forms. They differ in whether the code that is left out must compile.

## `if` on a Compile-time Value

When the condition of an `if` is known at compile time, the compiler keeps one branch and removes the other. Both branches must compile: they are bound and checked, only the emitted code of the dead branch is removed.

```C#
#verbose := false

if verbose
    log("details")      // checked, but not emitted
else
    other_code
```

## `#if`

The branch of a `#if` that is not taken does not have to compile: it is not bound. Use it for code that only compiles in some builds, for example code that uses an API that only exists on one target framework.

```C#
#if #project.targetFramework = "net10.0"
    useNewApi()         // not bound when the condition is false
#else
    useOldApi()
```

- The condition of a `#if` is a compile-time context (see [Compile-time Evaluation](meta.md#compile-time-evaluation)).
- `#if` is also allowed around [directives](meta.md#directives), when the condition only depends on `#project` values.

`#if` continues with `#else if` and `#else`, as `if` does (see [Compile-time Control Flow](generation.md#compile-time-control-flow)).

> TBD: Whether the `#` in the condition is needed (the condition is already a compile-time context).

| .NET emits | .NET imports |
| -- | -- |
| Only the code of the branch that is taken. | n/a |
