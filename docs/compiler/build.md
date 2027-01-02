# Build

How Z# source becomes a .NET assembly: the compiler emits C#, and the build runs on the `dotnet` CLI (MSBuild).

- The Z# compiler emits C#. Z# gets new C# language features and the Roslyn optimizations for free.
- The build is compatible with the `dotnet` CLI. NuGet packages can inject build properties and targets (`build/*.props`, `build/*.targets`); these have to keep working.

---

## Build Pipeline

> TBD: The names `Zsharp.Sdk` and `.zsproj` are placeholders.

A Z# project uses an MSBuild project SDK, `Zsharp.Sdk`, in the way a C# project uses `Microsoft.NET.Sdk`.

1. `dotnet restore` restores the NuGet packages, as for any .NET project. The packages' props and targets are imported.
2. A Z# build task runs before `CoreCompile`: it compiles the `.zs` files and writes the emitted `.cs` files to `obj/`.
3. The standard C# compiler (`Csc`) compiles the emitted C#. Source generators and analyzers from packages run on it as usual.

The language server (LSP) and the REPL run the same Z# front end in-process. They evaluate the MSBuild project once to learn the references and properties, not on every keystroke.

---

## Project File

The [assembly file](../modules/assembly.md) is the source of truth for the project: references (`#ref`), SDK (`#sdk`), properties (`#prop`), includes and excludes.

MSBuild needs the package references before any Z# code runs (restore happens before the build). The SDK translates the assembly file into MSBuild items and properties, for example with a pre-step that generates a props file.

> If this turns out to be too fragile, the alternative is a minimal MSBuild project file (`<Project Sdk="Zsharp.Sdk">` with the package references). The assembly file then keeps only the language-level parts: assembly attributes, `#execute` and compile-time code.

### Project Properties

The MSBuild properties are available to compile-time code as `#project` (for example `#project.configuration`, see [Meta Programming](meta.md)).

> TBD: Which properties: all of them, or a selection?

---

## Compile-time Code

Compile-time code is emitted as C#, compiled in memory with Roslyn and loaded into a collectible `AssemblyLoadContext`, where the compiler calls it. Compile-time code and runtime code share one code generator, so they behave the same. Calls to .NET work as in runtime code.

- Trivial expressions (literals, arithmetic, intrinsic attributes) are folded by the compiler itself, without Roslyn.
- The compiled code is cached by a hash of the emitted C#.
- The LSP unloads the load context and compiles again after an edit.
- The REPL uses the same mechanism for each submission.

### Compile-time Dependencies

A dependency that is only needed by compile-time code must not end up in the runtime output. It is registered in the assembly file, as are the files (assets) that compile-time code reads (see [Compile-time Dependencies and Assets](../modules/assembly.md#compile-time-dependencies-and-assets)).

The compiler reads the metadata of the target's references, but those may be reference assemblies (no implementation) for another framework than the one the compiler runs on. Compile-time code executes against implementation assemblies on the compiler's runtime. This is an implementation detail of the compiler; it has no syntax.

---

## Mapping C# Back to Z#

### Line Mapping

The emitted C# contains span `#line` directives (C# 10) that point to the Z# source:

```csharp
#line (12, 5) - (12, 31) "math.zs"
var total = Sum(items);
#line default
```

- Roslyn diagnostics report the Z# file and position.
- The PDB sequence points point to the Z# source: the .NET debugger steps through the Z# code.

### Names

Functions and types get a .NET code attribute with their Z# name. A C# name that differs from the Z# name (a field that becomes a property, for example) can be mapped back with it.

> TBD: A source map next to the output for what `#line` and the name attribute do not cover: translating C# type names in diagnostic messages back to Z# (`byte` to `U8`, a `ValueTuple` to an anonymous structure).

### C# Errors

The Z# front end should catch all errors. A C# error in the emitted code is ultimately a compiler bug. It is reported as such, with the mapped Z# location.

Exceptions are the cases that are knowingly left to C# (for now the C# rules for `const`, see [Variables](../lang/variables.md)) and diagnostics of third party analyzers.

### During Compiler Development

- An option to keep the emitted `.cs` files, readable, with a `// zs: file:line` comment on each statement.
- Compile-time code that is compiled in memory goes through the same mapping.

> TBD: Golden-file tests of the emitted C#. They may turn into a lot of work when the emitted code changes.
