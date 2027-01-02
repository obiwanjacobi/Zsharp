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

| Position | Where | Example |
| -- | -- | -- |
| Type | After `:` in a declaration, inside `< >` type arguments, in type declarations | `p: U8?` |
| Prefix | Directly before an operand (no space) | `-a`, `?fn(v)` |
| Binary | Between two operands, with a space on both sides | `a + b` |
| Postfix | Directly after an operand (no space) | `v?`, `s^` |
| Operand | Where a name or value stands | `_`, `_id`, `_.Name` |
| Pattern | A `match` arm or a `#` rule line: an operator may have no left operand | `# value > 0` |
| Statement | Assignments composed around `=`, declarations, directives | `a += b`, `o :=? v`, `#module` |

### Zones

| Zone | Where | Example |
| -- | -- | -- |
| Delimited | Inside paired brackets or fences | `( )`, `[ ]`, `\|x\|`, `[# ]` |
| Lexical | Inside literals, identifiers and comments | `0x_FF`, `"$a"` |

Whitespace separates several contexts: binary operators have a space on both sides, prefix and postfix operators attach to their operand, and `<` of type arguments attaches to the type name (`List<U8>` vs `a < b`). See [Whitespace](whitespace.md#significant-whitespace-or-lack-thereof).

---

## Single Symbols

### `?`: Maybe / test for presence

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Type | `T?` | `Opt<T>` | [Types](../lang/types.md#types-operators) |
| Postfix | `v?` | as `Bool`: each type decides (`Opt` has a value, a number is not zero, a `Dyn` member exists, ...) | [Optional](../lang/optional.md), [Logical](operators.md#logical-operators) |
| Postfix | `x?.y`, `x[?i]` | safe navigation, safe index | [Operators](operators.md#optional-and-error-operators), [Indexing](operators.md#indexing) |
| Prefix | `?root.a.b`, `?(a + b)` | skip the whole expression when an optional value is missing | [Operators](operators.md#optional-and-error-operators) |
| Prefix | `fn(?v)`, `?fn(v)` | call only if present; the result is `R?` | [Functions](../lang/functions.md#optional-parameters) |
| Statement | `?=` | assign if empty | [Assignment](../lang/assignment.md#conditional-assignment) |
| Statement | `=?`, `:=?` | wrap the value as `Opt<T>` | [Operators](operators.md#assignment-operators) |
| Binary (modifier) | `a +? b` | overflow results in Nothing | [Operators](operators.md#overflow-behavior) |
| Binary | `a ?? b` | fallback | [Operators](operators.md#optional-and-error-operators), [Optional](../lang/optional.md) |
| Binary | `c ? a ; b` | ternary | [Logical](../expressions/logical.md#conditional) |
| Prefix | `#?s.field`, `#?Type.fn` | member exists: an optional member reference over the whole path, on a type or an instance; `#?s.field?` is the `Bool` test. On a `Dyn` a compile error (the runtime test is `d.prop1?`). TBD: overloads (`#?Type.Func<Type1, Type2>`?) | [Types](../lang/types.md#member-references), [Meta](../compiler/meta.md#member-exists) |

### `!`: Error

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Type | `T!` | `Err<T>` | [Errors](../lang/errors.md) |
| Type | `T!!` | may throw an exception (one token, never `Err<Err<T>>`) | [Errors](../lang/errors.md) |
| Binary (modifier) | `a +! b`, `a +!! b` | overflow results in an error / throws an exception | [Operators](operators.md#overflow-behavior) |
| Binary | `a !! b` | error fallback (not for exceptions), twin of `??` | [Errors](../lang/errors.md#error-handling) |
| Statement | `=!`, `:=!` | wrap the value as `Err<T>` | [Operators](operators.md#assignment-operators) |
| Statement | `#!` | compile-time error | [Meta](../compiler/meta.md) (TBD) |
| Statement | `#!?` | compile-time warning: "maybe an error" (as `T!?`) | [Meta](../compiler/meta.md) (TBD) |

There is no factorial `!` and no `!=` (see [Arithmetic Operators](operators.md#arithmetic-operators), [Assignment Operators](operators.md#assignment-operators)).

### `:`: Is-a / has type

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Type | `name: Type` | declaration | [Variables](../lang/variables.md) |
| Type | `fn: (p: U8) -> U8 = body` | function declaration: the signature is the type | [Functions](../lang/functions.md) |
| Type | `MyType: Base` | based on | [Structures](../lang/structures.md#composition) |
| Statement | `:=` | declare with inferred type | [Variables](../lang/variables.md) |
| Statement | `#label:` | compile-time label | [Identifiers](identifiers.md#symbols-and-labels) |
| Statement | `#name: ...` | compile-time function | [Meta](../compiler/meta.md#compile-time-evaluation) |
| Delimited | `[<: Attr>]`, `[#p: deco]` | decorator on the return value, on a parameter | [Extensions](../compiler/extensions.md#targets) |
| Binary | `::` | traits (reserved) | [Operators](operators.md#tbd) |

### `=`: Equality / binding

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Statement | `a = b` | assignment (a statement, never an expression) | [Assignment](../lang/assignment.md) |
| Binary | `a = b` | equality (in an expression) | [Comparison](../expressions/comparison.md) |
| Type | `p: U8 = 42`, `<#T=U8>` | default value, template default | [Functions](../lang/functions.md), [Templates](../lang/templates.md#template-parameter-defaults) |
| Statement | `flag = 0x8000`, `MyAlias = Fn`, `Alias = U16` | enum value, alias, type alias: same shape as assignment | [Enums](../lang/enums.md), [Identifiers](identifiers.md#aliases), [Types](../lang/types.md#type-alias) |
| Delimited | `fn(p = 42)` | named argument | [Functions](../lang/functions.md) |
| Statement | `+=`, `=?`, ... | anchor of all composed assignment operators | see [Composition](#composition) |

### `~`: Approximately / cyclic

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `x ~ m` | range around a value, both ends inclusive: `((x - m)..=(x + m))` | [Operators](operators.md#ranges) |
| Binary | `f = (pi ~ 0.01)`, `f in (pi ~ 0.01)` | comparison with a margin | [Comparison](../expressions/comparison.md#range-comparison) |
| Binary | `=~ <>~ >~ <~ >=~ =<~` | approximate comparison (on `Str`: case-insensitive) | [Operators](operators.md#comparison-operators) |
| Binary (modifier) | `a +~ b` | overflow wraps around | [Operators](operators.md#overflow-behavior) |
| Prefix | `~a` | bitwise invert (accepted outlier: prefix is its own position) | [Bitwise](../expressions/bitwise.md) |

### `^`: Mutable (attached), xor (binary)

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Type | `T^` | `Mut<T>` | [Types](../lang/types.md#types-operators) |
| Statement | `:=^`, `=^`, `:<=^`, `<=^` | mutable binding / wrap | [Assignment](../lang/assignment.md#structure-assignment) |
| Postfix | `fn(a^)`, `s^.fn()` | call-site marker: the call can change `a` / `s` | [Functions](../lang/functions.md#immutable-self) |
| Binary | `a ^ b` | bitwise xor | [Bitwise](../expressions/bitwise.md) |
| Binary | `<^` | structural xor | see [Structural family](#structural-family--prefix) |
| Statement | `^=` | xor and write back | [Operators](operators.md#assignment-operators) |

### `|`: Union (binary), fence (delimiter)

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a \| b` | bitwise or | [Bitwise](../expressions/bitwise.md) |
| Binary | `<\|` | structural union / _with_ | see [Structural family](#structural-family--prefix) |
| Binary (modifier) | `a +\| b` | overflow saturates | [Operators](operators.md#overflow-behavior) |
| Delimited | `[**\|n]` | parallel enumerator, at most n threads: a cap (as saturate) | [Operators](operators.md#collection-operators) |
| Binary | `\|<`, `>\|` | rotate | [Bitwise](../expressions/bitwise.md) |
| Delimited | `\|x\|` | capture | [Capture](../lang/capture.md) |
| Delimited | `\|\|o\|\|` | capture context | [Capture](../lang/capture.md#capture-context-tbd) (TBD) |
| Statement | `\|+=\|` | interlocked operation | [Assignment](../lang/assignment.md#atomic-type) |

### `&`: Intersection / and

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a & b` | bitwise and | [Bitwise](../expressions/bitwise.md) |
| Binary | `<&` | structural intersection | see [Structural family](#structural-family--prefix) |

### `%`: Modular arithmetic

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a % b`, `a %% b`, `a /% b` | remainder, modulo, divide and remainder | [Operators](operators.md#arithmetic-operators) |

### `*`: Multiply (binary), all (pattern)

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a * b`, `a ** b` | multiply, power | [Operators](operators.md#arithmetic-operators) |
| Delimited | `[*]`, `[**]`, `[**/n]` | enumerator, parallel enumerator (`/n`: n items for each thread) | [Operators](operators.md#collection-operators) |
| Statement | `#use System.*` | all of the namespace | [Identifiers](identifiers.md#navigation) |

### `+` `-`: Add / join, subtract / remove

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a + b`, `a - b` | add, subtract (also element-wise on arrays) | [Operators](operators.md#arithmetic-operators) |
| Prefix | `-a`, `-(0..5)` | negate, reversed sequence | [Range](../types/range.md#step) |
| Postfix | `a++`, `a--` | increment, decrement (a statement) | [Operators](operators.md#assignment-operators) |
| Pattern | `# value += "Abc"`, `=+`, `+=+`, `-=`, `=-`, `-=-` | starts with, ends with, contains, and their negations | [Types](../lang/types.md#custom-data-constraints) |
| Prefix | `+a` | not an operator: absolute value is a library function | [Operators](operators.md#arithmetic-operators) |

### `/`: Divide / split

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a / b`, `a // b` | divide, root | [Operators](operators.md#arithmetic-operators) |
| Binary | `</` | split into chunks | see [Structural family](#structural-family--prefix) |
| Delimited | `(0..10 / 2)` | sequence step (always positive) | [Range](../types/range.md#step) |

### `<` `>`: Order / direction

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `<`, `>`, `>=`, `=<`, `<>` | comparison (also of a value to a range) | [Comparison](../expressions/comparison.md) |
| Binary | `<<`, `>>`, `>>>` | shift (`>>` arithmetic on signed types), logical shift right (as in C#) | [Bitwise](../expressions/bitwise.md) |
| Delimited | `List<U8>` | type parameters and arguments | [Templates](../lang/templates.md) |
| Binary | `<+`, `<-`, ... | structural prefix | see [Structural family](#structural-family--prefix) |
| Binary | `a <=> b` | swap | [Assignment](../lang/assignment.md#swap-scalar-variables) |
| Type | `(p: U8) -> U8` | return type of a signature | [Functions](../lang/functions.md) |
| Binary | `->` | match arm result, `if c -> a else b`, line continuation | [Match](../expressions/match.md), [Flow](../lang/flow.md#if-expressions), [Whitespace](whitespace.md#merging-lines) |
| Binary | `(p) => body` | lambda | [Functions](../lang/functions.md#lambdas). |
| Binary | `->>` | parallel short loop (TBD, with `loop c -> fn`) | [Operators](operators.md#parallel-operators), [Flow](../lang/flow.md#parallel-loop-execution) |
| Statement | `:=>>`, `=>>` | run a list of async functions in parallel and assign the results (value modifier `>>`, see [Composition](#composition)) | [Functions](../lang/functions.md#asynchronous-functions) |
| Postfix | `arr.>Name`, `arr.>Address.City`, `arr.>fn(42)` | apply the rest of the path to every item (select) | [Operators](operators.md#collection-operators), [Array](../types/array.md#select) |

### `.`: Navigate into

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Binary | `a.b`, `A.B.C` | member access, qualified name; a chain may continue with `.fn()` on the next line ([Breaking up lines](whitespace.md#breaking-up-lines), TBD) | [Identifiers](identifiers.md#fully-qualified-names) |
| Prefix | `.opt2` | enum member, type inferred | [Enums](../lang/enums.md) |
| Binary | `a..b`, `a..=b` | range: exclusive end, inclusive end | [Operators](operators.md#ranges), [Range](../types/range.md) |
| Prefix | `...x`, `(x, ...lst) ->` | spread, rest in a pattern | [Assignment](../lang/assignment.md#deconstructing-function-parameters) |
| Lexical | `1.0` | decimal point (always digits on both sides) | [Literals](literals.md#floating-point) |
| Statement | `a, b, c := ...x`, `a, ...rest := x` | deconstruction: exact fit, rest bucket (array or anonymous type) | [Assignment](../lang/assignment.md#deconstruction) |
| Binary | `a.#size`, `U8.#max`, `fn.#parameters` | intrinsic attributes (compile time) | [Meta](../compiler/meta.md#intrinsic-attributes) |
| Binary | `x.#type` | the declared type of an instance (a `MetaType`, compile time); the runtime type is tested with `is` | [Types](../lang/types.md#type-comparison--checking) |

### `,` `;`: Separators

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Delimited | `(a, b)` | list item separator (a newline also separates) | |
| Binary | `c ? a ; b` | ternary else-branch | [Logical](../expressions/logical.md#conditional) |

### `_`: Nothing / don't care

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Operand | `_ := fn()`, `(_: U8)` | discard | [Identifiers](identifiers.md#discard) |
| Operand | `return _`, `v: U8? = _` | Nothing | [Optional](../lang/optional.md) |
| Statement | `Age: U8 _`, `fn: () = _` | nothing follows | [Types](../lang/types.md#custom-data-types), [Functions](../lang/functions.md) |
| Type | `fn<_, Str>` | infer this one | [Templates](../lang/templates.md#template-parameters) |
| Operand | `_.Name` | implicit parameter | [Functions](../lang/functions.md) |
| Operand | `_id` | private to the module (not a different name: `_id` and `id` clash) | [Identifiers](identifiers.md#private) |
| Lexical | `0xFF_FF`, `My_Fn` | digit / identifier separator (ignored) | [Literals](literals.md#numbers), [Identifiers](identifiers.md) |

### `#`: Compile time

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Statement | `#module`, `#use`, `#pub`, ... | directives | [Modules](../modules/module.md), [Meta](../compiler/meta.md#directives) |
| Statement | `#assert(...)`, `#error(...)`, `#ignore(...)`, ... | compiler functions | [Meta](../compiler/meta.md#compiler-functions) |
| Statement | `#_`, `##` | comment, temporary comment (warning) | [Comments](comments.md) |
| Statement | `#!`, `#!?` | compile-time error, warning: short forms of `#error(...)`, `#warning(...)` | [Meta](../compiler/meta.md#compiler-functions) (TBD) |
| Statement | `#label:` | compile-time label | [Identifiers](identifiers.md#symbols-and-labels) |
| Statement | `#name: ...`, `#name(m)`, `#if`, `#run` | compile-time function, compile-time call (also of a runtime function), condition, code (`#run` TBD) | [Meta](../compiler/meta.md#compile-time-evaluation), [Conditional](../compiler/conditional.md) |
| Statement | `#loop`, `#match`, `#else`, `#continue`, `#break`, `#return` | compile-time control flow: decides which code exists (`#loop` is unrolled) | [Generation](../compiler/generation.md#compile-time-control-flow) |
| Operand | `#("has" <+ f.name): ...` | computed name (in a declaration) | [Generation](../compiler/generation.md#computed-names) |
| Operand | `#src.line`, `#project.configuration`, `#compiler.version` | context data | [Meta](../compiler/meta.md#context-data) |
| Type | `line: U32 = #caller.line`, `#caller.expr(p)` | call-site values (default parameter value only) | [Meta](../compiler/meta.md#call-site-values) |
| Delimited | `<#T>`, `(#count: U16)` | template parameter, template value parameter | [Templates](../lang/templates.md#non-type-template-parameters) |
| Binary | `a.#size`, `x.#type` | intrinsic attributes, declared type of an instance | see [`.`](#-navigate-into) |
| Prefix | `#Order.amount`, `#Shape<Circle>.area`, `#MyStruct` | member reference: `#` covers the whole path (like `$`); with `( )` it is a compile-time call; a type alone is a `MetaType` | [Types](../lang/types.md#member-references) |
| Prefix | `#?s.field` | member exists (optional member reference) | see [`?`](#-maybe--test-for-presence) |
| Pattern | `# value > 0` | type and parameter rules | [Types](../lang/types.md#custom-data-constraints) |
| Statement | `#$Name` | canonical string constant: declares `#Name := "Name"` (a C# `const`) | [Literals](literals.md#canonical-string-constants) |

- An attached `#` (no space) is compile time: `#max := 42`, `#fn(...)`. A `#` followed by a space starts a rule line: `# value > 0`.
- `#$` is not the short form of compile info (`#info(...)`): it is the canonical string constant. [Operators (old)](../_parked/operators.md#other-symbols) lists `#*` for compile info.
- An attached `X#y` is invalid. Name pasting (`Stub#T`, `fld#c`) was replaced by computed names `#(expr)` (see [parked](../_parked/parked.md#generator-functions-with-)).

### `$`: String

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Prefix | `$name` | the name of a symbol as a string (short for `name.#name`), as C# `nameof`: `$Order.amount` is `'amount'` | [Meta](../compiler/meta.md) |
| Prefix | `$"..."` | resource string | [Assembly](../modules/assembly.md) |

### `@`: Compiler extension

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Prefix | `@Xml"""..."""`, `@Rx"..."` | structured literal: calls the literal function `Xml`, which declares its hole `$` count with `[#literal(holes = n)]` | [Literals](literals.md#structured-string), [Extensions](../compiler/extensions.md#structured-literals) (TBD) |
| Lexical | `package@v1.2.3`, `System.Console@>=5.0.*` | version in a package / assembly reference (part of the token) | [Use](../modules/use.md), [Assembly](../modules/assembly.md#project-attributes) |

[Match](../expressions/match.md) has a `` `@` `` pattern in the regex exploration (TBD).

### `'` `"` `` ` ``: Quoting

| Context | Syntax | Meaning | Spec |
| -- | -- | -- | -- |
| Lexical | `'X'`, `'ABCD'` | character, multi-character | [Literals](literals.md#character) |
| Lexical | `''.>>.''`, `''if''` | quoted name, keyword escape | [Functions](../lang/functions.md) |
| Lexical | `"..."`, `"""..."""` | string, raw / multi-line string | [Literals](literals.md#strings) |
| Lexical | `` `n `` | escape character | [Literals](literals.md#escaped-characters) |

### Brackets

| Symbol | Core | Uses | Spec |
| -- | -- | -- | -- |
| `( )` | list | parameters, arguments, tuples, list / array literals, grouping (a one-element list is its element), call | [Functions](../lang/functions.md), [Literals](literals.md#arrays) |
| `[ ]` | select from | index, range, slice, `[?i]`, `[*]` | [Array](../types/array.md), [Range](../types/range.md) |
| `{ }` | structure | anonymous structs, object construction, field lists, map literals `{ ["k"] = 1 }`; inside a string: interpolation `"{a}"`, `"{a:x}"` (C# syntax without the `$` prefix), `{{` `}}` for literal braces | [Structures](../lang/structures.md), [Map](../_parked/map.md), [Literals](literals.md#string-formatting) |
| `[# ]` | compile-time decorator: compiler-provided or a decorator function | `[#inline]`, `[#metagen]`, `[#deprecated("2.0")]`, `[#p: notEmpty]` | [Extensions](../compiler/extensions.md#decorators) |
| `[( )]` | wrap decorator: a runtime function that wraps the calls of a function | `[(retry(3))]` | [Extensions](../compiler/extensions.md#wrap) |
| `[< >]` | .NET attribute: a type, emitted | `[<Serializable>]`, `[<: NotNull>]` | [Extensions](../compiler/extensions.md#decorators) |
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
| `and` `or` `not` `xor` | logic (no `nand`, `nor`, `nxor`) | [Logical](../expressions/logical.md) |
| `or` | constrained variant: `Struct1 or Struct2` | [Types](../lang/types.md#constrained-variant) |
| `is` | pattern test: `x is 42 or 101`, `x is >= 0`; type test `x is T` (`Bool`), narrows an immutable `x` | [Operators](operators.md#comparison-operators), [Patterns](../expressions/match.md#patterns) |
| `as` | optional cast: `x as T` (`Opt<T>`) | [Operators](operators.md#type-operators) |
| `in`, `not in` | membership (one item): `x in arr`, `x in (0..9)`, `x in (pi ~ m)`; in a loop head: take the next item (`Bool`), see [multi loops](../lang/flow.md#multi-loops) | [Flow](../lang/flow.md), [Operators](operators.md#collection-operators) |

---

## Composition

Compound operators are built from parts in a fixed order:

```txt
[?]   [<]          <base>         [modifier]      [=]    [modifier]
cond  structural   + - * / % ...  overflow        assign value / type
```

| Part | Symbols | Meaning |
| -- | -- | -- |
| Conditional prefix | `?` | Only with `=`: `?=` assigns only if the left operand is empty |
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
