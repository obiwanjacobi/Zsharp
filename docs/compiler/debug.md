# Debug

Debugging is totally based on the .NET debuggers.

> look into presenting the correct Z# source code and symbols while debugging.

The emitted C# contains `#line` directives that point to the Z# source, so the .NET debugger steps through the Z# code (see [Line Mapping](build.md#line-mapping)). Functions and types carry their Z# name in a .NET code attribute (see [Names](build.md#names)).
