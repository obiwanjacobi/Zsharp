# Libraries

A library (meta) format for including reusable code in program.
Source code only inclusion. Everything is compiled (and optimized) at the same time.

> ⚠️ Conflicts with [Build](build.md): libraries are referenced as .NET assemblies and NuGet packages, and extensions are packaged, compiled and loaded (see [Extensions](extensions.md)).

## Dependencies

Need to publish required dependencies of the library itself. Libraries can depend on libraries.

## Versioning

Libraries have a specific version. Use semantic versioning (semver) and a naming mechanism to find correct files.

---

Standard Library

- Zsharp Runtime Library

Build Library

- Integrated build system.

Units Library

UnitTest Library

- Integrated unit test plumbing
