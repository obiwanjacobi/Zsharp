# Agents

Instructions for AI agents (and anyone else) working on the Z# docs.

## Status of the docs

- The docs in this folder are becoming the language spec.
- The compiler code and grammar (`src`, `src2`) are experiments. They are not spec.
- Text marked TBD, ideas with a `?` and lists of alternative syntaxes are open explorations. They are not decided. Only text that is stated plainly count as decided.
- Code examples use `//` for comments for syntax coloring. The Z# comment is `#_` (see [index](index.md)).
- Terminology: a Z# value type with fields is a *structure* (struct), a Z# reference type (`: Ref`) is a *reference-struct*. Use *class* only in a .NET context.
- Tables always start and end each row with `|`, with a space on both sides of every cell. The separator row is written `| -- | -- |`.

## Working rules

- **Do not decide anything.** Propose, explain the trade-offs and give a recommendation, then let the user decide. This includes small additions that seem to follow logically: point them out as your own addition.
- **Give the complete picture before a decision.** When the user has to decide, present all consequences, collisions and follow-up questions the decision raises, including those in other docs and related features (for example: variables, parameters, fields, interop). Open questions must not surface later, after the decision was made.
- When an idea only appears in a TBD, say so. Do not treat it as an established feature, and do not propose removing it as if it were spec. When reporting a collision, say whether it collides with a decided feature or with an open idea.
- Prefer adding a note over removing an explored idea, unless the user asks for removal.
- The user edits the docs in parallel. Read a file again before quoting line numbers or editing it.

## Design approach

- Argue from Z#'s own consistency: symbol families, one meaning per syntactic context, and the composition rules in the [Symbol Charter](lexical/symbols.md). Do not argue from what C# or other established languages do; familiarity is at most a secondary point.
- A symbol may have several meanings when they are similar, or when they live in different syntactic contexts.
- When removing text from a doc, copy it to [parked.md](_parked/parked.md) first, under a fitting heading. Nothing is deleted without a copy there.

## .NET interop notes

Each language feature gets a `.NET` table directly below the construct it is about. The table has two fixed columns, one for each direction of interop, and one row:

- *.NET emits:* what the Z# construct compiles to in .NET (Z# → .NET).
- *.NET imports:* how the matching .NET construct shows up in Z# (.NET → Z#).

```markdown
| .NET emits | .NET imports |
| -- | -- |
| A Z# `Str` compiles to `System.String`. | `System.String` is used as `Str`; a nullable string arrives as `Opt<Str>`. |
```

- A section that covers several constructs at once (an overview, such as a list of wrapper types) may add a first column that names the construct, with one row per construct.
- Always fill both cells. Write `none` when there is nothing to say (for example, compile-time only) and `n/a` when the direction does not apply. A missing table or empty cell means the feature has not been covered yet.
- Describe what Z# emits in C# terms (C# constructs, keywords and .NET types), never in IL.
- Keep each cell short (a few sentences). Longer explanations, and anything that does not fit in a table (such as overviews), go in the [interop](interop/interop.md) pages; link to them from the cell.
- An open interop question starts its cell with `TBD:`. The TBD rules above apply to it.
