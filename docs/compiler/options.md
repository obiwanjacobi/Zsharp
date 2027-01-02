# Compiler Options

> Compiler profile: a configuration of what (language) features are on/off. Separate file. All options can also be supplied on the command line.

Think of it as an `.editorconfig` for the compiler.

- safety checks
- user signal values (defines) (allow to be specified in file also)

## Syntax Options

- no inferred var types / always typed vars
- explicit operator precedence: turn off the [precedence tiers](../lexical/operators.md#precedence), every mix of binary operators requires `()`.
- no bool literal comparisons: `if myBoolVar = true` will not be allowed, `if myBoolVar` or `if not myBoolVar` is ok.
- specify param names for boolean parameters.
- default overflow behavior for arithmetic operators without a modifier: saturate, wrap-around or exception (see [Overflow Behavior](../lexical/operators.md#overflow-behavior)). Error and Nothing are not available as default: they change the result type.
- string comparison of the approximate comparison operators (`=~`, `<~`, ...) on `Str`: ordinal ignoring case (default) or current culture ignoring case (see [Comparison Operators](../lexical/operators.md#comparison-operators)).
- explicit return value assignment. `_ := func()` to ignore retval and exceptions to this rule.
- require the `^` call-site marker for `Mut` / `Out` arguments (default: required; also applies to imported .NET `ref` / `out` parameters). See [Immutable Self](../lang/functions.md#immutable-self).
- choose the default type for number literals (I/U8-64)
- choose the default type for real number literals (F16-96)
- max number of fields in an anonymous type (max 3 fields)
- Turn warning comment `##` on or off.
- Allow the use of type reflection.
- Allow dynamic assembly loading (`use` without the `#`)
- List (dotnet) Exceptions to automatically convert into `Err<T>`'s.
- Treat .NET nullable attributes as runtime validation (adds code).

- have each language feature assigned to a category and allow the compiler profile to select which categories are on by default and which ones need an extra switch in the code. The aim is to allow only those features that are considered safe and applicable to the project. Some exceptions can be made by adding special permissions (pragmas?) in the source code.
- some options may be mutually exclusive. This allows new features to be introduced that are conflicting with existing ones.

## Analyzers

The compiler profile turns [analyzers](extensions.md#analyzers) on or off, or raises their reports to an error, by id.

> TBD: Some of the syntax options above look more like analyzer rules: they could be analyzers supplied with the compiler.
