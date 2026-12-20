# Interfaces

Interfaces are the means to polymorphism without using objects (in an OOP sense).

---

## Function Interface

Function interfaces are a prototype for a single function. Usually used as a callback or delegate.

A named function type.

A function interface declares only one function and does _not_ use the `self` keyword.

```C#
FunctionInterface: (p1: U16) -> U8 = _

callFn: (fn: Fn<FunctionInterface>) -> U8 =
    return fn(0x4242)

fnImpl: (p1: U16) -> U8 =
    return p1.U8([4..12])

// matches on fn signature
r := callFn(fnImpl)      // r = 0x24
```

The function interface is simply a function declaration. It ends with `= _` to indicate it is not a function definition and contains no implementation.

Function interfaces are syntactically different from Object interfaces - so an object interface with one function cannot be mixed up/interchanged with a function interface.

A function interface is a named function type; `Fn<...>` is the anonymous one (see [Function Type](functions.md#function-type)).

After the `:`, a bare function interface declares a function that implements it. A variable, field or parameter that holds a function uses `Fn<FunctionInterface>`.

| .NET emits | .NET imports |
| -- | -- |
| A .NET delegate type. | A .NET delegate type (`Func`, `Action`, custom delegates) is a function interface. |

---

## Object Interface

An object interface declares one or more functions (and optionally fields) that a type must have. It is the means to polymorphism. The interface block is the interface type; the functions in it are its members.

```csharp
Shape<#S>
    name: Str                               // field: a required, read-only property
    area: (self: S) -> F64 = _                  // self-bound: an instance member
    scale: (self: Mut<S>, factor: F64) = _    // mutable self
    describe: (self: S) -> Str = self.name   // with a body: a default implementation
    unit: () -> S = _                           // no self: a type function
```

`#S` is a template parameter for the type of `self`. It is used at compile time and does not appear in the .NET signature. A function without a body ends with `= _`.

- A **field** requires a property with the same name and type (read-only, unless the interface field is `Mut`).
- A function with **`self`** is an instance member. `Mut<S>` gives mutable access to the instance.
- A function with a **body** is a default implementation: a type that does not implement it gets this one.
- A function **without `self`** is a [type function](functions.md#type-functions) the type must have (a static interface member).

An interface can have more template parameters, and the normal template parameter restrictions can be applied:

```csharp
TemplateInterface<#S, #T>
    lowByte: (self: S, p1: U16) -> T = _
    hiByte: (self: S, p1: U16) -> T = _

// can only be implemented on MyStruct (if MyStruct is a reference-struct: also on derived reference-structs)
RestrictedInterface<#S: MyStruct>
    lowByte: (self: S, p1: U16) -> U8 = _

// can only be implemented on types that also implement TemplateInterface
CompanionInterface<#S: TemplateInterface>
    fn: (self: S, p1: U8) -> Str = _
```

| .NET emits | .NET imports |
| -- | -- |
| A .NET interface. Functions with `self` become instance methods (`this` for `self`); an immutable `self` on a structure becomes a `readonly` member. Fields become properties. Default implementations become default interface methods; for a structure the compiler copies the body into the structure (calling a default interface method on a struct boxes it). Functions without `self` go into a second, generic interface `Shape<TSelf> : Shape where TSelf : Shape<TSelf>` as `static abstract` members, because an interface with static abstract members cannot be used as a value type. | A .NET interface is an object interface: its methods are self-bound functions, its properties fields, its static abstract members type functions and its default methods default implementations. |

---

### Implement an interface

A type implements an interface implicitly: by having all its functions (and fields). The functions are matched on name, template parameters, parameter names, parameter types and return type. The `self` parameter type must match exactly. Default values do not have to match (see [Default Parameter Values](functions.md#default-parameter-values)). An imported .NET type implements the interface even when its parameter names differ.

```csharp
Circle: Mut
    name: Str
    radius: F64

area: (self: Circle) -> F64 = 3.14 * self.radius * self.radius
scale: (self: Mut<Circle>, factor: F64) =
    self.radius = self.radius * factor
Circle.unit: () -> Circle = { name = "unit", radius = 1.0 }
// no describe: the default implementation is used
```

A compile time error is generated when an interface is used for a type that does not fully implement it.

A type of another assembly implements an interface through self-bound functions that are extension methods. A .NET interface cannot be implemented by extension methods, so the compiler generates a wrapper type that implements the interface and calls the functions.

| .NET emits | .NET imports |
| -- | -- |
| A type compiled in the project gets every interface (visible in the project) it fully implements: `struct Circle : Shape<Circle>`. A type of another assembly is wrapped in a generated class that implements the interface. | A .NET type implements the interfaces it declares. |

---

### Using an interface

An interface is used as a template restriction or as a value.

As a restriction, the function works on the instance itself: no copy, and with `Mut` the instance can be changed. Type functions are called on the type parameter.

```csharp
grow: <T: Shape>(s: Mut<T>) =
    s^.scale(2.0)

makeUnit: <T: Shape>() -> T = T.unit()

c :=^ Circle { name = "c", radius = 2.0 }
grow(c^)                        // c.radius = 4.0
u := makeUnit<Circle>()
```

As a value, calls are dispatched at runtime. A structure is copied into the interface value, so that copy must be explicit with `<=`. A reference-struct is assigned with `=`.

```csharp
a: Shape <=^ c                  // structure: explicit copy into a mutable variable
r: Shape = sq                   // reference-struct: no copy (not mutable)

a^.scale(2.0)                   // changes the copy in a, not c
shapes: Array<Shape> = (a, r)
```

| .NET emits | .NET imports |
| -- | -- |
| A restriction becomes a generic constraint (`where T : Shape<T>`): a constrained call without boxing, `Mut<T>` a `ref` parameter. A value is an interface reference; a structure is boxed. | n/a |

---

### Test for Interface Implementation

At runtime, an interface is tested with `match`:

```csharp
check: (x: Any) -> Str =
    return match x
        s: Shape -> s.describe()
        _ -> "not a shape"
```

> TBD: A compile-time test (a `#` meta query) if a type implements an interface.

| .NET emits | .NET imports |
| -- | -- |
| A type pattern: `x switch { Shape s => ..., _ => ... }`. | n/a |
