# Whitespace

Unlike most languages, whitespace matters in Z#. Similar to Python and F#.

---

## Spaces and Tabs

Spaces are used to separate code elements in order to make them distinct.

`iftrue` is interpreted as a symbol, while `if true` represents an `if` statement with a condition (`true`).
The space separates the parts and makes them meaningful.

---

## Indentation

Z# uses whitespace -indents- to signal scope.
Where a lot of languages use `{}` to declare a scope, Z# attempts to minimize noise and do away with those characters.

**An _`indent`_ is represented by a sequence of spaces.**
Typically 4 spaces are used. The number of spaces must be consistent throughout a single file but can differ between files. The first indent that is encountered is taken as the template for all others to follow.

The start of the line represents the root scope. An `indent` is always placed below a statement or instruction that belongs to a higher scope (one up).

A simple example of a function and its implementation:

```C#
MyFuncion: () =
    implementation_here
    more_code_here
```

The function is at root scope and all of its implementation is one indent removed from that origin.

These scopes can of course be nested.

Here is an example of a function with nested scopes.

```C#
MyFuncion: () =
    if true
        conditional_code_here
    implementation_here
```

The 'conditional code' is only executed if the `if` branch is taken. The 'implementation' is always executed.

---

## Significant Whitespace (or lack thereof)

Multi-character operators as well as pre- and postfix operators **must** be written as one 'word', no whitespace allowed.

Conversely, binary operators **must** have whitespace arround the operator on both sides.

Also type-brackets `<` **must** be adjecent the type name (`List<U8>`), no whitespace allowed.

---

## Scope Names

Names for the indentation levels that create scopes:

```C#
global-scope        // exports
<File>
    top-level (file-scope)

    <Function>
        function-scope
            capture-scope

    <Type>
        type-scope
```

---

## Breaking up lines

> TBD: Do broken up lines continue on the next line one indent further than a new (child) scope would be (a double indent), or is a single indent enough? Depends on what the parser needs.

---

### Functions

The function name cannot be split. Parameters can be spread out over multiple lines.
The opening parenthesis is always next to the function name.
The closing parenthesis can either be directly after the last parameter or at the beginning (same indent/scope as the function name) of a new line.
Commas that separate the parameters go directly after its previous parameter and cannot be on the start of a new line (after a double indent).

```C#
my_very_long_function_name_with_lots_of_parameters: (
        p1: U8, p2: U16, p3: U32, p4: U64,
        p5: Str
)
    ...
```

Use new-lines instead of commas.

```C#
function_with_params_but_no_commas: (
        p1: U8
        p2: U16
        p3: U32
        p4: U64
        p5: Str
)
    ...
```

> TBD: The `()` are becoming the list delimiters. Does not using commas also apply to general lists?

```csharp
lst := (
        1
        2
        3
        4
        5
        6
)

// would be the same as
lst := (1, 2, 3, 4, 5, 6)
```

---

## Merging lines

Use the `->` operator to continue a line of code.

TBD: The `->` is considered for the return type of a function declaration.

```csharp
fn: () =
    // you cannot write this
    if true doStuff() -> else doNothing()
    // use this instead
    true ? doStuff() ; doNothing()

    a := 42
    // useful for match case continuation
    x := match a
        Error -> "This is an error"
        U8 -> "This is an unsigned 8-bit.
        _ -> "I don't know what this is"

    // also used for lambda's
    spaces := x.Where((c) => c = ' ')
```

---

## Comments

Comments can really throw of the flow of a block. Therefor comments must start at the same indentation as the block.

Example of hard to read code:

```csharp
// indentation block
fn: () =
    a := 42
    x := 101
// comment
    y := 2112    // unclear if this belongs to the block above the comment
```

Corrected example:

```csharp
// indentation block
fn: () =
    a := 42
    x := 101
    // comment
    y := 2112
```

> TBD: Ignore comments in determining indentation.

---

> TBD

Allow `{}` as an escape of indent based parsing.
When after certain keywords an opening `{` is detected, the indentation rules are dropped and the closing `}` ends the code block.
This could be a nice balance between both types of block detection mechanisms.

> Conflicts with `{ }` as a structure (object construction, anonymous structure, see [Structures](../lang/structures.md)). In a value position a block and a structure cannot be told apart, for example a one-line function body that returns an anonymous structure:
>
> ```csharp
> fn: () -> { a: U8 } = { a = 42 }    // structure value, or a code block?
> ```
>
> Directly after a keyword (`loop`, `if`) the conflict is smaller.

`{}` could also be used as an inline code block.
