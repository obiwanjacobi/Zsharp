# Symbol Charter

An overview of every symbol in Z#: its core concept and where it is used. The details live in the linked docs.

Two rules govern the symbols:

- **One core concept per symbol.** Every use of a symbol is a recognizable application of that concept.
- **One meaning per syntactic context.** A symbol can have several meanings only when they live in different contexts.

⚠️ marks an issue: an inconsistency between docs, or a use that does not fit the rules.

---

## Syntactic Contexts

The parser determines the context from syntax alone, not from types.

- **Positions** decide how a symbol _parses_: its arity, precedence and associativity.
- **Zones** are areas where the lexer works differently. A zone can give a symbol its own meaning.
- **Operand categories** (arithmetic, string, structural, type, ...) decide which _implementation_ of an operator is used. That is overloading, resolved after parsing: same concept, arity and precedence in every category. See [Operators](operators.md).

### Positions

| Position | Code | Where | Example |
| -- | -- | -- | -- |
| Type | `T` | After `:` in a declaration, inside `< >` type arguments, in type declarations | `p: U8?` |
| Prefix | `Pre` | Directly before an operand (no space) | `-a`, `?fn(v)` |
| Binary | `B` | Between two operands, with a space on both sides | `a + b` |
| Postfix | `Post` | Directly after an operand (no space) | `v?`, `s^` |
| Operand | `Op` | Where a name or value stands | `_`, `_id`, `_.Name` |
| Pattern | `Pat` | A `match` arm or a `#` rule line: an operator may have no left operand | `# value > 0` |
| Statement | `St` | Assignments composed around `=`, declarations, directives | `a += b`, `o :=? v`, `#module` |

### Zones

| Zone | Code | Where | Example |
| -- | -- | -- | -- |
| Delimited | `D` | Inside paired brackets or fences | `( )`, `[ ]`, `\|x\|`, `[[ ]]` |
| Lexical | `L` | Inside literals, identifiers and comments | `0x_FF`, `"$a"` |

Whitespace separates several contexts: binary operators have a space on both sides, prefix and postfix operators attach to their operand, and `<` of type arguments attaches to the type name (`List<U8>` vs `a < b`). See [Whitespace](whitespace.md#significant-whitespace-or-lack-thereof).

---

## Single Symbols

### `?`: Maybe / test for presence

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `T` | `T?` | `Opt<T>` | [Types](../lang/types.md#types-operators) |
| `Post` | `v?` | has a value (`Bool`) | [Optional](../lang/optional.md) |
| `Post` | `x?.y`, `x[?i]` | safe navigation, safe index | [Operators](operators.md#reserved-operator-symbols) |
| `Pre` | `?root.a.b` | safe navigation over the whole path | [Operators](operators.md#reserved-operator-symbols) |
| `Pre` | `fn(?v)`, `?fn(v)` | call only if present; the result is `R?` | [Functions](../lang/functions.md#optional-parameters) |
| `St` | `?=`, `?+=` | assign if empty, conditional read-add-write | [Assignment](../lang/assignment.md#conditional-assignment) |
| `St` | `=?`, `:=?` | wrap the value as `Opt<T>` | [Operators](operators.md#data-type-wrapper-conversion-assignment-operators) |
| `B` mod | `a +? b` | overflow results in Nothing | [Operators](operators.md#arithmetic-operators) |
| `B` | `a ?? b` | fallback | [Optional](../lang/optional.md) |
| `B` | `c ? a ; b` | ternary | [Operators](operators.md#operator-symbols). ⚠️ The nested ternary example there still uses `:`. |
| `Pre` | `#?s.field`, `#?Type.fn` | member exists: an optional member reference over the whole path, on a type or an instance; `#?s.field?` is the `Bool` test. On a `Dyn` a compile error (the runtime test is `d.prop1?`). TBD: overloads (`#?Type.Func<Type1, Type2>`?) | [Types](../lang/types.md#member-references), [Meta](../compiler/meta.md#symbol-exists) |

### `!`: Error

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `T` | `T!` | `Err<T>` | [Errors](../lang/errors.md) |
| `T` | `T!!` | may throw an exception (one token, never `Err<Err<T>>`) | [Errors](../lang/errors.md) |
| `B` mod | `a +! b`, `a +!! b` | overflow results in an error / throws an exception | [Operators](operators.md#arithmetic-operators) |
| `B` | `a !! b` | error fallback (not for exceptions), twin of `??` | [Errors](../lang/errors.md#error-handling) |
| `St` | `=!`, `:=!` | wrap the value as `Err<T>` | [Operators](operators.md#data-type-wrapper-conversion-assignment-operators) |
| `St` | `#!` | compile-time error | [Meta](../compiler/meta.md) (TBD) |
| `St` | `#!?` | compile-time warning: "maybe an error" (as `T!?`) | [Meta](../compiler/meta.md) (TBD) |

⚠️ [Operators](operators.md) still lists `!` as reserved (factorial?) and `!=` (read - error - write) in the mutating operators.

### `:`: Is-a / has type

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `T` | `name: Type` | declaration | [Variables](../lang/variables.md) |
| `T` | `fn: (p: U8) -> U8 = body` | function declaration: the signature is the type | [Functions](../lang/functions.md) |
| `T` | `MyType: Base` | based on | [Structures](../lang/structures.md#composition) |
| `St` | `:=` | declare with inferred type | [Variables](../lang/variables.md) |
| `St` | `#label:` | compile-time label | [Identifiers](identifiers.md#symbols-and-labels) |
| `St` | `#name: ...` | compile-time function | [Meta](../compiler/meta.md#compile-time-code) |
| `D` | `[[: Attr]]` | decorator on the return value | [Extensions](../compiler/extensions.md) |
| `B` | `::` | traits (reserved) | [Operators](operators.md#reserved-operator-symbols) |

### `=`: Equality / binding

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `St` | `a = b` | assignment (a statement, never an expression) | [Assignment](../lang/assignment.md) |
| `B` | `a = b` | equality (in an expression) | [Comparison](../expressions/comparison.md) |
| `T` | `p: U8 = 42`, `<#T=U8>` | default value, template default | [Functions](../lang/functions.md), [Templates](../lang/templates.md#template-parameter-defaults) |
| `St` | `flag = 0x8000`, `MyAlias = Fn`, `Alias = U16` | enum value, alias, type alias: same shape as assignment | [Enums](../lang/enums.md), [Identifiers](identifiers.md#aliases), [Types](../lang/types.md#type-alias) |
| `D` | `fn(p = 42)` | named argument | [Functions](../lang/functions.md) |
| `St` | `+=`, `=?`, ... | anchor of all composed assignment operators | see [Composition](#composition) |

### `~`: Approximately / cyclic

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `x ~ m` | range around a value: `[x-m, x+m]` | [Operators](operators.md#other-symbols) |
| `B` | `f in pi ~ 0.01` | comparison with a margin | [Operators](operators.md#comparison-operator-with-margin-symbols) |
| `B` | `=~ <>~ >~ <~ >=~ =<~` | case / culture insensitive comparison | [Operators](operators.md#string-operator-symbols) |
| `B` mod | `a +~ b` | overflow wraps around | [Operators](operators.md#arithmetic-operators) |
| `Pre` | `~a` | bitwise invert (accepted outlier: prefix is its own position) | [Bitwise](../expressions/bitwise.md) |

⚠️ [Operators](operators.md#comparison-operator-with-margin-symbols) still presents the margin comparison as six 3-operand operators (`= ~`); the `in` form makes them unnecessary.

### `^`: Mutable (attached), xor (binary)

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `T` | `T^` | `Mut<T>` | [Types](../lang/types.md#types-operators) |
| `St` | `:=^`, `=^`, `:<=^`, `<=^` | mutable binding / wrap | [Assignment](../lang/assignment.md#structure-assignment) |
| `Post` | `fn(a^)`, `s^.fn()` | call-site marker: the call can change `a` / `s` | [Functions](../lang/functions.md#immutable-self) |
| `B` | `a ^ b` | bitwise xor | [Bitwise](../expressions/bitwise.md) |
| `B` | `<^` | structural xor | see [Structural family](#structural-family--prefix) |
| `St` | `^=` | xor and write back | [Operators](operators.md#mutating-operators) |

⚠️ [Operators](operators.md#mutating-operators) lists `^=` twice: xor and "immutable ??".

### `|`: Union (binary), fence (delimiter)

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a \| b` | bitwise or | [Bitwise](../expressions/bitwise.md) |
| `B` | `<\|` | structural union / _with_ | see [Structural family](#structural-family--prefix) |
| `B` mod | `a +\| b` | overflow saturates | [Operators](operators.md#arithmetic-operators) |
| `B` | `\|<`, `>\|` | rotate | [Bitwise](../expressions/bitwise.md) |
| `D` | `\|x\|` | capture | [Capture](../lang/capture.md) |
| `D` | `\|\|o\|\|` | capture context | [Capture](../lang/capture.md#capture-context-tbd) (TBD) |
| `St` | `\|+=\|` | interlocked operation | [Assignment](../lang/assignment.md#atomic-type) |
| `B` | `c = 42 \|\| 101` | cascading or | [Operators](operators.md#operator-symbols) (TBD). ⚠️ Needs grouping unlike any other binary operator; `c in (42, 101)` does the same. |

### `&`: Intersection / and

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a & b` | bitwise and | [Bitwise](../expressions/bitwise.md) |
| `B` | `<&` | structural intersection | see [Structural family](#structural-family--prefix) |
| `B` | `&&` | cascading and | [Operators](operators.md#operator-symbols) (TBD). ⚠️ With `=` always false; with comparisons it is a range: `c in ['a'..'z']`. |

### `%`: Modular arithmetic

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a % b`, `a %% b`, `a /% b` | remainder, modulo, divide and remainder | [Operators](operators.md#operator-symbols) |
| `D` | `[**%n]` | parallel enumerator, max n threads | [Operators](operators.md#array-and-list-operators). ⚠️ Not modular. |

### `*`: Multiply (binary), all (pattern)

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a * b`, `a ** b` | multiply, power | [Operators](operators.md#operator-symbols) |
| `D` | `[*]`, `[**]`, `[**/n]` | enumerator, parallel enumerator | [Operators](operators.md#array-and-list-operators). |
| `St` | `#use System.*` | all of the namespace | [Identifiers](identifiers.md#navigation) |

### `+` `-`: Add / join, subtract / remove

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a + b`, `a - b` | add, subtract (also element-wise on arrays) | [Operators](operators.md#operator-symbols) |
| `Pre` | `-a`, `-(0..5)` | negate, reversed sequence | [Range](../types/range.md#step) |
| `Pre`, `Post` | `++`, `--` | increment, decrement | [Operators](operators.md#mutating-operators) |
| `Pat` | `# value += "Abc"`, `=+`, `+=+`, `-=`, `=-`, `-=-` | starts with, ends with, contains, and their negations | [Types](../lang/types.md#custom-data-constraints) |
| `Pre` | `+a` | | ⚠️ Undefined ("Absolute?" in [operators](operators.md#operator-symbols)). |

### `/`: Divide / split

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a / b`, `a // b` | divide, root | [Operators](operators.md#operator-symbols) |
| `B` | `</` | split into chunks | see [Structural family](#structural-family--prefix) |
| `D` | `(0..10 / 2)` | sequence step (always positive) | [Range](../types/range.md#step) |

⚠️ [Operators](operators.md#string-operator-symbols) lists `/<+` (join with path separator) and `'x'<+`: library candidates.

### `<` `>`: Order / direction

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `<`, `>`, `>=`, `=<`, `<>` | comparison | [Comparison](../expressions/comparison.md) |
| `B` | `<<`, `>>`, `>>>` | shift (`>>` arithmetic on signed types), logical shift right (as in C#) | [Bitwise](../expressions/bitwise.md) |
| `D` | `List<U8>` | type parameters and arguments | [Templates](../lang/templates.md) |
| `B` | `<+`, `<-`, ... | structural prefix | see [Structural family](#structural-family--prefix) |
| `B` | `a <=> b` | swap | [Assignment](../lang/assignment.md#swap-scalar-variables) |
| `T` | `(p: U8) -> U8` | return type of a signature | [Functions](../lang/functions.md) |
| `B` | `->` | match arm result, `if c -> a else b`, line continuation | [Match](../expressions/match.md), [Flow](../lang/flow.md#if-expressions), [Whitespace](whitespace.md#merging-lines) |
| `B` | `(p) => body` | lambda | [Functions](../lang/functions.md#lambdas). |
| `B` | `->>` | parallel execution | [Flow](../lang/flow.md) |
| `St` | `:=>>`, `=>>` | run a list of async functions in parallel and assign the results (value modifier `>>`, see [Composition](#composition)) | [Functions](../lang/functions.md#asynchronous-functions) |
| `B` | `arr.>Name`, `arr.>fn(42)` | aggregate over all elements | [Operators](operators.md#array-and-list-operators) |

### `.`: Navigate into

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `B` | `a.b`, `A.B.C` | member access, qualified name; a chain may continue with `.fn()` on the next line ([Breaking up lines](whitespace.md#breaking-up-lines), TBD) | [Identifiers](identifiers.md#fully-qualified-names) |
| `Pre` | `.opt2` | enum member, type inferred | [Enums](../lang/enums.md) |
| `B` | `a..b` | range | [Range](../types/range.md) |
| `Pre` | `...x`, `(x, ...lst) ->` | spread, rest in a pattern | [Assignment](../lang/assignment.md#deconstructing-function-parameters) |
| `L` | `1.0` | decimal point (always digits on both sides) | [Literals](literals.md#floating-point) |
| `St` | `a, b, c := ...x`, `a, ...rest := x` | deconstruction: exact fit, rest bucket (array or anonymous type) | [Assignment](../lang/assignment.md#deconstruction) |
| `B` | `a.#size`, `U8.#max`, `fn.#parameters` | intrinsic attributes (compile time) | [Meta](../compiler/meta.md#intrinsic-attributes) |
| `B` | `x.#type` | type of an instance: the runtime type, a constant when the compiler knows it. ⚠️ The one `.#` that can be evaluated at run time | [Types](../lang/types.md#type-comparison--checking) |

- ⚠️ [Operators](operators.md#data-type-wrapper-conversion-assignment-operators) shows `a.!` / `a.?` as alternate syntax for `=!` / `=?`.

### `,` `;`: Separators

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `D` | `(a, b)` | list item separator (a newline also separates) | |
| `B` | `c ? a ; b` | ternary else-branch | [Operators](operators.md#operator-symbols) |

### `_`: Nothing / don't care

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `Op` | `_ := fn()`, `(_: U8)` | discard | [Identifiers](identifiers.md#discard) |
| `Op` | `return _`, `v: U8? = _` | Nothing | [Optional](../lang/optional.md) |
| `St` | `Age: U8 _`, `fn: () = _` | nothing follows | [Types](../lang/types.md#custom-data-types), [Functions](../lang/functions.md) |
| `T` | `fn<_, Str>` | infer this one | [Templates](../lang/templates.md#template-parameters) |
| `Op` | `_.Name` | implicit parameter | [Functions](../lang/functions.md) |
| `Op` | `_id` | private to the module (not a different name: `_id` and `id` clash) | [Identifiers](identifiers.md#private) |
| `L` | `0xFF_FF`, `My_Fn` | digit / identifier separator (ignored) | [Literals](literals.md#numbers), [Identifiers](identifiers.md) |

### `#`: Compile time

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `St` | `#module`, `#use`, `#pub`, `#ignore(...)`, ... | directives | [Modules](../modules/module.md), [Meta](../compiler/meta.md#compiler-directives) |
| `St` | `#_`, `##` | comment, temporary comment (warning) | [Comments](comments.md) |
| `St` | `#!`, `#!?` | compile-time error, warning | [Meta](../compiler/meta.md) (TBD) |
| `St` | `#label:` | compile-time label | [Identifiers](identifiers.md#symbols-and-labels) |
| `St` | `#name: ...`, `#name(m)`, `#if`, `#run` | compile-time function, call, condition, code | [Meta](../compiler/meta.md#compile-time-code), [Conditional](../compiler/conditional.md) |
| `D` | `<#T>`, `(#count: U16)` | template parameter, template value parameter | [Templates](../lang/templates.md#non-type-template-parameters) |
| `B` | `a.#size`, `x.#type` | intrinsic attributes, type of an instance | see [`.`](#-navigate-into) |
| `Pre` | `#Order.amount`, `#Shape<Circle>.area` | member reference: `#` covers the whole path (like `$`); with `( )` it is a compile-time call | [Types](../lang/types.md#member-references) |
| `Pre` | `#?s.field` | member exists (optional member reference) | see [`?`](#-maybe--test-for-presence) |
| `Pat` | `# value > 0` | type and parameter rules | [Types](../lang/types.md#custom-data-constraints) |
| `St` | `#$Name` | canonical string constant: declares `#Name := "Name"` (a C# `const`) | [Literals](literals.md#canonical-string-constants) |

- ⚠️ `#$` is also "compile info" (TBD in [meta](../compiler/meta.md)): `#$ message` and `#$Name` differ only in what follows. [Operators](operators.md#other-symbols) lists `#*` for compile info.
- ⚠️ An attached `X#y` is invalid; `Stub#T` / `fld#c` (name pasting) in [functions](../lang/functions.md#generator-functions) is an exploration. [Meta](../compiler/meta.md) still writes `a#size`, `m#type` (to be rewritten).
- ⚠️ `# runtimeFn(m)` (call at compile time, [meta](../compiler/meta.md#compile-time-code)) has the same shape as a rule line `# value > 0`.

### `$`: String

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `Pre` | `$name` | the name of a symbol as a string (short for `name.#name`), as C# `nameof`: `$Order.amount` is `'amount'` | [Meta](../compiler/meta.md) |
| `Pre` | `$"..."` | resource string | [Assembly](../modules/assembly.md) |

⚠️ [Operators](operators.md#mutating-operators) lists `$=` without a meaning.

### `@`: Compiler extension

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `Pre` | `@Xml"""..."""` | structured literal handled by an extension; the extension declares its hole `$` count | [Literals](literals.md#structured-string) (syntax may change) |
| `L` | `package@v1.2.3`, `System.Console@>=5.0.*` | version in a package / assembly reference (part of the token) | [Use](../modules/use.md), [Assembly](../modules/assembly.md#project-attributes) |

[Match](../expressions/match.md) has a `` `@` `` pattern in the regex exploration (TBD).

### `'` `"` `` ` ``: Quoting

| Ctx | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| `L` | `'X'`, `'ABCD'` | character, multi-character | [Literals](literals.md#character) |
| `L` | `''.>>.''`, `''if''` | quoted name, keyword escape | [Operators](operators.md#other-symbols), [Functions](../lang/functions.md) |
| `L` | `"..."`, `"""..."""` | string, raw / multi-line string | [Literals](literals.md#strings) |
| `L` | `` `n `` | escape character | [Literals](literals.md#escaped-characters) |

### Brackets

| Symbol | Core | Uses | Spec |
| -- | -- | -- | -- |
| `( )` | list | parameters, arguments, tuples, list / array literals, grouping (a one-element list is its element), call | [Functions](../lang/functions.md), [Literals](literals.md#arrays) |
| `[ ]` | select from | index, range, slice, `[?i]`, `[*]` | [Array](../types/array.md), [Range](../types/range.md) |
| `{ }` | structure | anonymous structs, object construction, field lists, map literals `{ ["k"] = 1 }`; inside a string: interpolation `"{a}"`, `"{a:x}"` (C# syntax without the `$` prefix), `{{` `}}` for literal braces | [Structures](../lang/structures.md), [Map](../types/map.md), [Literals](literals.md#string-formatting) |
| `[[ ]]` | decorator | `[[Attr]]`, `[[p: Attr]]`, `[[: Attr]]` | [Extensions](../compiler/extensions.md) |
| `[< >]` | .NET code attribute | `[<Serializable>]`: the decorator is a type | [Operators](operators.md#reserved-operator-symbols) (reserved) |
| `[( )]` | function decorator | `[(Trace)]`: the decorator is a function (code injection) | [Operators](operators.md#reserved-operator-symbols) (reserved) |
| `\| \|` | fence | captures | see `\|` |

Decorators stand on their own line before a declaration; an index (`arr[(1, 2)]`) is always attached to an operand.

- ⚠️ `{ }` as an escape from indentation is explored in [whitespace](whitespace.md) (TBD).
- ⚠️ Template Groups in [templates](../lang/templates.md#template-groups) (syntax?).

---

## Type Operators

A type gets a postfix symbol only when the symbol's family _is_ that concept. The same symbol works as value modifier after `=` (`=?`). A plain value passes to a parameter of that type without a marker. See [Types](../lang/types.md#types-operators).

| Symbol | Type | Family |
| -- | -- | -- |
| `?` | `Opt<T>` | maybe |
| `!` | `Err<T>` | error |
| `!!` | may throw (return type only) | error, escalated |
| `^` | `Mut<T>` | mutable |

All other wrapper types are written by name: `Ref<T>`, `Atom<T>`, `Ptr<T>`, `Async<T>`, ...

---

## Keyword Operators

| Keyword | Meaning | Spec |
| -- | -- | -- |
| `and` `or` `not` `xor` | logic | [Logical](../expressions/logical.md). ⚠️ `nand` `nor` `nxor` are open questions in [operators](operators.md#operator-symbols). |
| `or` | constrained variant: `Struct1 or Struct2` | [Types](../lang/types.md#constrained-variant) |
| `is` | type test: `x is T` (`Bool`), narrows an immutable `x` | [Operators](operators.md#type-operator-symbols) |
| `as` | optional cast: `x as T` (`Opt<T>`) | [Operators](operators.md#type-operator-symbols) |
| `in`, `not in` | membership: `x in arr`, `x in (0..9)`, `x in pi ~ m`; in a loop head: take the next item (`Bool`), see [multi loops](../lang/flow.md#multi-loops) | [Flow](../lang/flow.md), [Operators](operators.md#array-and-list-operators) |


---

## Composition

Compound operators are built from parts in a fixed order:

```txt
[?]   [<]          <base>         [modifier]      [=]    [modifier]
cond  structural   + - * / % ...  overflow        assign value / type
```

| Part | Symbols | Meaning |
| -- | -- | -- |
| Conditional prefix | `?` | Perform only if the operand has a value: `?+`, `?=` |
| Structural prefix | `<` | Operate on the structure (items, fields) of the left operand, not on its value |
| Base operator | `+ - * / % ** // << >> ...` | The operation |
| Overflow modifier | `\|` saturate, `~` wrap, `!` error, `!!` exception, `?` nothing | What happens on overflow (none = compiler profile). Never an arithmetic symbol. |
| `=` | `=` | Write the result back (read - operate - write) |
| Value / type modifier | `! ? ^ >>` after `=` | Change the assigned value: `=?` Opt, `=!` Err, `=^` Mut, `=>>` run in parallel and collect the results |

Rule: **a modifier before `=` changes the operation, a modifier after `=` changes the value.**
So `?=` = assign if empty, `=?` = assign wrapped as optional.

### Structural family (`<` prefix)

The structure is the items of an array / list / set, or the fields (by name) of an object, including anonymous objects. The plain form produces a new instance; the mutating form (`<+=`, `<-=`, ...) writes back. At type level the operators build a new type from fields. See [Operators](operators.md#structural-operators), [Structural Type Construction](../lang/types.md#structural-type-construction) and [Set](../types/set.md).

| Operator | Items | Fields |
| -- | -- | -- |
| `<+` | append / concatenate (also strings) | add field(s) |
| `<-` | remove item(s) | remove field(s) |
| `<\|` | union | _with_: union, right side wins |
| `<&` | intersection | common fields only |
| `<^` | symmetric difference | fields in exactly one side |
| `</` | split into chunks | - |
| `<=` | copy / map into left | map by name into the left's shape |

`<|` results in the union of both shapes (a named type keeps its type: the right side must be a subset). `<=` always keeps the left's shape and type, and only works on structured types: on primitives it is a compile error (`=<` is _less or equal_).
