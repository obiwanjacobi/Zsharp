# Variables

Variables store values of a specific type by name. The name is the [Identifier](../lexical/identifiers.md) of the variable.

- Immutable by default.
- Never uninitialized.
- Type can be inferred.
- No shadowing allowed.

Here is an example of a literal value being used to initialize the variable `a`:

```C#
a := 42
```

A variable is never uninitialized, even if no explicit value is assigned:

```C#
a               // error! a variable must have type
a: U8           // a is of type U8 and has value 0 (default)
a: U8 = 42      // a is of type U8 and has value 42
a := 42         // a is of type U8 (inferred) and has value 42
a := 0x4242     // a is of type U16 (inferred) and has value 0x4242 (hex)
a := -12345     // a is of type I16 (inferred) and has value -12345 (dec)
s := "zlang"    // s is of type Str and has value 'zlang'
b := true       // b is of type Bool and has value true
```

If no explicit type is given the initialization value is used to infer the smallest type from it. The `Bits(n)` type is never considered.

These are not valid:

```C#
a: U8 = true    // error! Bool cannot be 'converted' to U8
a: U8 = "zlang" // error! Str cannot be 'converted' to U8
```

The names of a variable must be unique inside the root scope they're used in:

```C#
myFunc: () =        // root scope
    a: U8           // ok, a
    if true
        a: U8       // error! a is shadowed
```

Root scopes are usually function-scope or for 'global' variables it is file-scope.

| Variable | .NET emits | .NET imports |
| -- | -- | -- |
| Local | A local variable; without a value it is initialized with `default(T)`. Immutability is checked by the compiler (.NET has no readonly locals). | n/a |
| Global (module) | A static field of the module's static class, initialized in its static constructor. An immutable variable is a `static readonly` field; an exported one is `public`. | n/a |
| Compile-time (`#`) | An immutable compile-time variable (`#max := 42`) is always a C# `const`, also when it is private (an exported one is `public`); inside a function it is a local `const`. The C# rules for `const` apply (for now). A mutable compile-time variable (`#code :=^ 0`) emits nothing: only its effect on the generated code is emitted. | TBD: a .NET `const` is a compile-time value (like a `#` variable)? |

---

## Declare in a Call

A variable for an `Out` argument can be declared in the call with `:=^`: a mutable variable that takes the type of the parameter (see [Out Parameter Call Styles](functions.md#out-parameter-call-styles)). It is in scope after the call, like a variable declared on its own line.

```C#
ok := Int32.TryParse("42", i:=^)    // declares i: I32
// i = 42
```

| .NET emits | .NET imports |
| -- | -- |
| The variable becomes a local passed as `out` (C# `out var`). | n/a |

---

## Immutable Variables

Constant Values.

When variables are immutable they cannot be changed during their lifetime - their value is constant.

An immutable variable is initialized when declared (not assigned to later).

```C#
c: U8 = 10      // c has value 10 and cannot be changed

c = 42          // error! cannot change value
b: Mut<U8> = c  // now b is mutable

a: U8 = b       // ok, immutable copy of b
```

See also [Immutable Types](types.md#Immutable-Types).

---

## Global Variables

Because only immutable variables can be exported, only immutable variables can be thought of as being accessible globally.

The lifetime of any variable can be global, in the sense that the variable maintains its state, but always within the scope of the module (file) it is defined in.

```csharp
// global var
global: Mut<U8> = 42

// use capture to reference
fn: () -> U8 = |global|
    global += 1
    return global
```

> Introducing a local variable with the same name as a global variable is a shadowing compiler error (within the same module).

---

## Compile Time Variables

These are variables that are processed at compile time to drive the result of compiled code (see [Compile-time Evaluation](../compiler/meta.md#compile-time-evaluation)).

An immutable compile-time variable (`#max := 42`) can be declared anywhere. A mutable compile-time variable is only allowed inside one function body (runtime or compile-time): it changes while the compiler goes through the statements, in the order they are written.

```csharp
rtFn: (p: U8) =    // runtime function (in binary)
    ...

fn: () =
    #code :=^ 0     // compile-time mutable var

    if (...)
        rtFn(code)
        code += 1

    if (...)
        rtFn(code)
        code += 1
```

The compile-time variable `code` is processed as the code is compiled and generates calls to `rtFn` with values `0` and `1`.

> The compiler should detect a constant value like this and generate the same code. But it should be possible to be explicit about it.

Construct a compile-time error message using a mutable compile-time variable:

```csharp
#check: () =
    txt :=^ "Error: "       // mutable: runs at compile time (inside a compile-time function)

    if (...)
        txt <+= "Error details "

    if (...)
        txt <+= "Error context "

    #assert(..., txt)
```

A mutable compile-time variable at module level is a compile error: its value would depend on the order in which the compiler processes the code.

---

> Use Lazy\<T> .NET type as is?
> Use Nullable\<T> as is?
