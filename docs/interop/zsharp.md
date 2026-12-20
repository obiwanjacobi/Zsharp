# .NET to Z\#

How are referenced (imported) .NET code constructs translated to the Z# language constructs.

## Identifiers

> How are Identifier in .NET represented in Z#?

We only need to make certain that types start with an upper case letter and functions with a lower case letter. We may have to keep track of this mapping during compilation.

Matching Identities follows the Z# rules.

> How are .NET namespaces represented?

Each namespace in .NET is a namespace in Z#: the .NET namespace `System.IO` is used like a Z# folder path (see [Namespaces](../modules/module.md#namespaces)). A .NET (static) class is used like a Z# module.

```csharp
#use System.IO        // namespace
#use System.Console   // class (module)
```

> Type Identification

Z# has a simplified type identification system that needs to be mapped from .NET.

.NET | Z# | Notes
--|--|--
`typeof()` | `#typeinfo` |
`TypeCode` | `#typeid` | Higher values are custom types.

At runtime Z# code can always use the `Object.GetType()` method to gain access to type info.

## Types

How to map the primitive .NET type to Z# types?

.NET | Z# | Notes
--|--|--
Boolean | Bool |
Byte | U8 |
SByte | I8 |
Char | U16 |
Decimal | ?? | 96 bits!
Double | F64 |
Single | F32 |
Int32 | I32 |
UInt32 | U32 |
Int64 | I64 |
UInt64 | U64 |
Int16 | I16 |
UInt16 | U16 |
Object | ?? | `Any` type?
String | Str | StrUtf16?
DateTime | ?? |
DbNull | ?? |
dynamic/Object | Dyn |
void | Void | ?

> TBD: Convert classes to structs with the properties of the classes as -potentially readonly- fields? class methods will be exposed as self-bound (to the struct) functions.
We currently have no readonly fields for structs.

> Casting and Conversion

The standard Z# cast functions (use the Type name as cast function name) will map nicely.

> The C# `is` and `as` keywords

The `is` keyword is a type test. In Z# the `#typeid` can be used to test for type equality. However this does not include interfaces.

The `as` keyword is a dynamic type cast (at runtime).

There are several options in Z# to do this.
See [Test for Interface Implementation](./lang/interfaces.md#Test-for-Interface-Implementation) for more details.

## Null vs Optional

The `null` keyword is not be available in Z#. Using the nullable reference attributes types will be represented as `Opt<T>` as indicated by the attributes. .NET methods that do not have these attributes are assumed to be nullable and always translate to `Opt<T>`.

Nullable value types will also be represented with `Opt<T>`.

## Loops and Enumerators

The .NET `IEnumerable<T>` interface is mapped to one of the `GetIter` functions.

The .NET `IEnumerator<T>` interface is mapped to the `Iter<T>` type, which basically performs the same function and has the same semantics.

How the loops are generated in IL does not really matter.

## IDisposable

.NET Types that implement IDisposable can be used as is. Z# can call the Dispose method - no problem.

The C# `using` construct (which is a try-finally block) has to be build with `defer` to 'schedule' the Dispose being called when the scope is exited. This would do: `defer myobj.Dispose()`.

Note: `defer` has not received a whole lot of thought yet, so things may change.

## Exceptions vs Errors

> I think the mismatch between .NET Exceptions and our initial Error and Error handling ideas is too big to try to adapt one to the other. Perhaps the correct thing to do here is to drop the Z# Error handling and adopt exceptions...

In principle all .NET Exceptions are to be translated to `Error` object representations.

All .NET constructors, methods, properties and events will be marked as `!!`, identifying that a potential exception could be thrown there. Exception will bubble up and can be handled locally as needed.

Having a less strict error handling policy may help here.

Z# does not have any constructs for catching exceptions specifically - based on type - but it does have a `catch` keyword that will work.

We could translate a `match` on an `Err<T>` return into a typed catch clause.

The `try` keyword is on a per function-call basis. That is not optimal for working with exceptions.

The `defer` keyword can be used as a finally handler, although this also is on a per call basis. Also deferred calls are determined at runtime. So the finally implementation needs to work down a list. The `errdefer` keyword registers (also at runtime) the calls to execute on any exception.

> Perhaps we could introduce syntax that allows these keywords (`try`, `catch`, `defer`) to be used on a scope?

Throwing an exception from Z# code is passing an instance in the `Error` functions which will see its an `Exception` and throw it. The code _should_ be generated in such a way that the stack trace represent the position where the exception was passed into Error - not Error itself.

## Classes and Structs

> How to deal with Classes/Objects and inheritance?
(calling and implementing)

> How do you deal with a Reference-Type when Z# is mainly Value-Type focussed?

Classes are represented as structures with functions.

Public fields are represented as a struct with the same name as the class (with a capital first letter).

Public instance methods are represented as (`self`) bound-functions.

Public static methods are normal functions with the name of the class prefixed to the method name. The import statement can contain the static class name and will expose all its static members (`import System.Console` allows `WriteLine("")`). Using an import alias is also generated on a per function (method) basis, as if: (`import ConsoleWriteLine = System.Console.WriteLine`).

Public extension methods are represented as self-bound (this) functions (if we can detect those).

A .NET class is created with a [field list](../lang/structures.md#field-lists) (constructor parameters and members by name) or a type constructor function: `Map<Str, U8>(42)`.

Call the Constructor function: `o: MyObj = MyObj(42)`.

> We need some distinction between the reference types of .NET and the 'structs' of Z#. (`ref` keyword or `Ref<T>` type?) Or do we make them the same thing: Z# structs are C# classes?

```csharp
import System
...
o = ref Object()  // call parameter-less ctor
o: Ref<Object> = Object()
```

We probably don't need a `Ref<T>` if we handle Reference Types and Value Types the same based on the presence of a `Ptr<T>` or not.

`Ptr<T>` may be removed...

```csharp
o = Object()    // ref type
i = Unit32(42)  // (native) value type

fnByVal: (o: Object, i: Uint32) =
    ...
fnByRef: (o: Ptr<Object>, i: Ptr<Uint32>) =
    ...

// will make copies of both o and i
fnByVal(o, i)

// will pass reference to both o and i
fnByRef(o.Ptr(), i.Ptr())
// in .NET/C# 'i.Ptr()' will translate to the 'ref' keyword
```

> Do we make shallow/deep copies of Reference Objects?

> Do we need a mechanism to revert to standard .NET behavior?

---

> How do you derive from a .NET (abstract) base class?

Define a new type that derives from the .NET base class

```csharp
import System

MyType: Object
    MyExtraField: U8

MyType: (self: MyType, p: U8) =
    Object(self)        // call base class constructor
    ...
```

Refer to [Type Constructors](/lang/types.md#Type-Constructors) to see how to call base class constructors. Calling base class constructors must be the first line. Base-class constructors without extra parameters can be called automatically. Perhaps even when the parameter name/types line up? You cannot skip base-classes like in C++.

> Polymorphic Class

For each .NET class that has public (protected) members an implicit interface is available. This allows the Z# code to approach the class in a polymorphic manner. If the class has a base class its interface is also 'derived' from the base class' interface.

- There is one issue of what to name that interface not to cause name clashes with other interfaces the class may implement. Perhaps prefix it with a specific symbol?

.NET class properties are represented as `get` and `set` functions on the class interfaces.

- Z# does not allow fields on interfaces.

> Overriding virtual / new Methods: see [Inheritance and Virtual Members](#inheritance-and-virtual-members).

> .NET class method overloads.

- what type of method resolving is required?
- can it all be done at compile time?
- should we give overloaded methods a special name to differentiate between them (method, method1, method2)?

### Inheritance and Virtual Members

How the C# inheritance variations show up in Z# (see [Overriding Self Bound Functions](../lang/functions.md#overriding-self-bound-functions)).

| C# | Z# |
| -- | -- |
| `class C` (not sealed) | An open reference-struct (`Open<Ref>`): C# classes are open by default. |
| `sealed class C` | A closed reference-struct (`Ref`). |
| `abstract class C` | An abstract reference-struct: can be derived from, cannot be created. TBD: see `Abstract<T>` in [Structures](../lang/structures.md#inheritance). |
| `static class C` | A module: only type functions, no instances. |
| `virtual M()` | `self: Open<C>` |
| `abstract M()` | `self: Open<C>` without a body (`= _`). |
| `override M()` | An override with `self: Open<C>` (stays open). |
| `sealed override M()` | An override with `self: C` (closed). |
| `abstract override M()` (abstract again) | An override with `self: Open<C>` without a body. |
| Non-virtual `M()` | `self: C` |
| `new M()` (hiding) | TBD: hiding is a compile error in Z# code. Which member does a Z# call use: the one of the static type, as in C#? |
| Covariant return (`override Derived M()`) | An override can return a more derived type. |
| `virtual` / `abstract` properties and indexers | The accessors as functions with an `Open` self. |
| Explicit interface implementation (`void IFoo.M()`) | TBD: only callable through the interface. How does Z# implement two interfaces with the same member? |
| Default interface method | A default implementation (see [Interfaces](../lang/interfaces.md)). |
| `static abstract` / `static virtual` interface members | Type functions in an interface (see [Interfaces](../lang/interfaces.md)). |
| `virtual` / `abstract event` | TBD: with the events TBD (see [Event Handlers](../lang/functions.md#event-handlers)). |

## Accessibility

How the C# accessibility levels show up in Z#. Z# has `#pub` (public) and a leading `_` (private to the module), see [Pub](../modules/pub.md).

| C# | Z# |
| -- | -- |
| `public` | Visible. |
| `internal` | Not visible. TBD: visible with `InternalsVisibleTo` for the Z# assembly? |
| `protected` | TBD: Z# has no `protected`. Visible to the self-bound functions of a Z# reference-struct that derives from the type (to override and to call the base implementation)? |
| `protected internal` | As `protected` (from another assembly). |
| `private protected` | Not visible (from another assembly). |
| `private` | Not visible. |
| `file` | Not visible. |

## Interfaces

Interfaces (querying, calling and implementing)

Interface methods are translated to self-bound template interface functions sharing the name of the .NET interface.

## Generics

Using .NET generics uses the same syntax as Z# templates.
This may cause confusion an we may want to change the syntax for generics or templates. Perhaps use a `#` in template syntax to indicate the compile-time nature of that mechanism?

## Delegates and Events

A delegate is a wrapper around an instance pointer and a function pointer. It is also linked to other delegates which all can be invoked.

A `Delegate` type will be introduced to represent the C# delegate constructs. This `Delegate` type contains a function pointer for a specific (`self`-bound) function prototype and an optional instance/self pointer.

Multi-cast delegates are a linked list of delegates that will all fire when the delegate is invoked.

Events are a standardized delegate signature (sender, args) and a 'property' mechanism for adding and removing delegates. Similar to Properties, Events will be exposed as `add` and `remove` functions.

## Lambdas

TODO ...

---

- Linq / Expressions
- Threading/Tasks/async/await
- Arrays (build a custom stack array? do the array IL instructions still work?)
- Pointers (normal Ptr, strong/weak, ref-counted, garbage collected...)
