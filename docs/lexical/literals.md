# Literals

## Types

The type of a literal is a range of possible candidate types by default.
Only when it is assigned to a variable or parameter is the type fixed.
No type conversion or coercial ever takes place.

```csharp
42              // Types I/U8-128 are possible
v := 42         // Inferred used compiler default (I64?)
x : U8 = 42     // fixed to var type
x : Str = 42    // error: Str is not in candidate list (no conversions!).
```

> TBD I am thinking of defaulting to I64 for all literal numbers.
Or should it be a compiler option to have the smallest, biggest or specific default type?
How would this affect source code compilation when setting is changed?

Literal Type Ranges:

| Literal | Types | Description |
| -- | -- | -- |
| Integer (pos) | I8-128/U8-128 | Type-size is matched to literal value |
| Integer (neg) | I8-128 | A negative literal will always use I8-128 |
| Float | F16-96 | When a decimal point is used in literal |
| String | Str | Double quoted values |
| | | |

## Numbers

Literal numeric values can be specified in the code using prefixes as follows.

- 0b - binary
- 0c - Octal
- 0d - Decimal (default, optional)
- 0x - Hexadecimal

Examples of this would be:

```C#
b := 0b01110011      // binary
o := 0c154           // octal
d := 42              // decimal is default
d := 0d42            // decimal (explicit)
h := 0x8F            // hexadecimal
```

The `_` character may be used to separate parts for readability. They have no meaning for the value. It can be used for any of the prefixes, so if used on a decimal, the prefix `0d` has to be present.

```C#
b := 0b1010_01010    // still a 8-bit binary number
d := 0d7_654_321     // 7,654,321
h := 0xFF_FF
```

The data type size of a literal is inferred from it's use.

```csharp
a : U8 = 42
b : I32 = 1024
```

---

### Floating Point

Floating point literals are specified as a `<i>.<d>` value, with explicit integer and decimal parts.

```C#
1.0  0.42       // ok
1. .42          // error
```

> Use of exponents (like `1.42e-3`) is currently not defined. We probably will use the syntax that works directly in C#.

---

## Strings

A string literal is enclosed with double quotes. Here are some examples:

```C#
s := ""                          // empty string
s := "Hello World!"
s := "I say 'Hello'"             // use of single quotes is ok
s := "C:\Windows\Path\File.Ext"  // no need to escape '\'
```

To use special characters in a literal string, you have to use the escape sequence: `\`` (backtick).

```C#
s := "Some text `n with newlines `n and `"quotes`"."
```

### Escaped Characters

| Char | Note |
| -- | -- |
| `` `n `` | NewLine |
| `` `r `` | Carriage Return |
| `` `t `` | Tab |
| `` `f `` | Line Feed |
| `` `b `` | Bell |
| ```` `` ```` | `` ` `` (backtick) |

When the string is emitted, the compiler translates these escapes to C# (`` `n `` becomes `\n`, `\` becomes `\\`). The rest of the content is the same as a C# string.

Multiple `"` charactes can be used to define a literal string that escapes the `"` character.

```csharp
s := """This is a multi-line "string" 
    that allows "embedded" "quotes"
    """
    // indent position of closing quotes determine the leading whitespace to ignore
```

A `"""` string is emitted as a C# raw interpolated string (`$"""`): it has holes `{a}`, and (as in C#) it cannot contain a literal `{` or `}`.

---

### String Concatenation

For longer strings you may want to spread them out over multiple lines.
Using indents the compiler can see that the string is spread out.

> Use one indent extra for spreading out strings.

There are two indents for the extra lines of the spread out string:

```C#
// new line right after the opening quote
s := "
    Some text
    spread over
    multiple lines
    "
```

These indents on the beginning of the new lines do not become part of the resulting string: `"Some text spread over multiple lines"`
The closing `"` indentation (level) determines how the extra white-space inside the string is interpretted.

> Or surround each line of string-part with double quotes?

Adjacent literal string will be concatenated. There is no uncertainty how the preceding whitespace is handled - it is not part of the string.

```C#
s := "Some text"
    "spread over"
    "multiple lines"
```

> TBD: This is string-concatenation without any operator. Do we require the operator `<+`?

---

### String formatting

Basic formatting of dynamic values into a string is done in the following way:

```C#
a := 42
s := "Answer to everything is '{a}'"
// Answer to everything is '42'

s := "Answer to everything is '{a:x}'"
// Answer to everything is '2a'
```

The syntax inside the string is the same as a C# interpolated string, but without the `$` prefix: every string literal can contain `{expression}` and `{expression:format}`.

> More on formatting floats, dates, etc.

Use `{{` and `}}` for a literal `{` and `}` (as in C#).

```C#
s := "Braces: {{a}}"
// Braces: {a}
```

> TBD: Should it be possible for custom types to implement custom formatting? Not sure how to intercept that when compiling to dotnet interpolated string.

---

### Canonical String Constants

Where the name of the constant is the same as the value of the constant.

`#$Name` declares a compile-time string constant: like any immutable compile-time variable it is a C# `const` (see [Variables](../lang/variables.md)).

```csharp
#$ConstantAsValue
// #ConstantAsValue := "ConstantAsValue"

s := "This is a {ConstantAsValue}"
// s = 'This is a ConstantAsValue'
```

Not to be confused with `$name` (no `#`): an expression that results in the name of an existing symbol as a string, as C# `nameof` (`$Order.amount` is `'amount'`) (see [Meta](../compiler/meta.md)).

---

## Character

Related to strings are character literals. A single character can be specified using single quotes:

```C#
c := 'X'                 // C16
```

Multi-byte character literals (max 4 chars)

```csharp
c: U64 := 'ABCD'    // 0x41424344
```

---

## Arrays

This is the syntax for specifying literal arrays of basic types:

```C#
// default to an array
arr := (1, 2, 3, 4, 5)           // array of 5 elements of U8

// unless variable is typed
list: List<U8> = (1, 2, 3, 4, 5)
```

---

## Regex

> TBD: The regex literal as a structured literal: the whole `@` family is open (see [Structured String](#structured-string)).

A regex literal is a [structured literal](#structured-string) handled by the `Rx` literal function (see [Structured Literals](../compiler/extensions.md#structured-literals)).

```csharp
[#literal(holes = 2)]
Rx: (pattern: Str) -> RegEx = ...

regex := @Rx"$[a-z]*"           // at run time
// regex: RegEx
```

> TBD: The library that supplies `Rx`. Also look into the way Swift handles RegEx. The first variants (a suffix `"..."Rx`, custom delimiters) are in [parked](../_parked/parked.md#regex-literal-variants).

---

## Structured String

> TBD: The whole structured literal (`@`) family is open: everything in this section is an exploration.

- Literal embedded Xml, Json, Yaml etc.

`@Name` calls the literal function `Name` (see [Structured Literals](../compiler/extensions.md#structured-literals)).

```csharp
x := @Xml"""
<?xml version="1.0"?>
<document xmlns="example">
    <line attr="42" />
</document>
"""

j := @Json"""
{
    "property": "value",
    "array": [
        "item1", "item2"
    ]
}
"""
```

The `@Xml` and `@Json` refer to the object (type) name that handles the content inside the `"""` block.

Holes in the content are defined at language level. The extension declares how many `$` it needs (as in a C# raw string, `$$` means holes are `{{a}}` and single braces are content). The content is a C# interpolated string: C# fills the holes, and the literal function receives a string, a `FormattableString` or a .NET interpolated string handler (see [Structured Literals](../compiler/extensions.md#structured-literals)).

```csharp
// the Json extension declares $$
name := "zsharp"
tags := ("a", "b")
j := @Json"""
    { "name": {{name}}, "tags": [ {{tags}} ] }
    """
```

The literal function declares its `$` count with the `[#literal(holes = n)]` decorator (see [Structured Literals](../compiler/extensions.md#structured-literals)).

> TBD: overriding the `$` count for a single literal at the call site.

Assign to vars and work with implicit object model (XDocument/JsonObject)?

Most useful when allowing to inject programmatic constructs like loops and value (interpolated strings). See Generator Functions.

This idea can be extended to created embedded (declarative) DSLs.

```csharp
h := @Html"""
html
    header
        style
    body
        h1: 'Page Title'
        p:
            Loris ipsum
"""
```

```csharp
x := @Wpf"""
// xaml like wpf dsl?        
"""
```

The more this can look like normal code the better.
Is there a way to do this with normal function syntax?

---

> TBD

- Literal syntax for custom data types and units?
- Data Structure literals `{}` and lists `()`.
- literals as objects: `parts = "literal string".split(' ')`
- literals bound to custom types?
