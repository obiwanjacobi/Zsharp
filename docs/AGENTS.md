# Agents

Instructions for AI agents (and anyone else) working on the Z# docs.

## Status of the docs

- The docs in this folder are becoming the language spec.
- The compiler code and grammar (`src`, `src2`) are experiments. They are not spec.
- Text marked TBD, ideas with a `?` and lists of alternative syntaxes are open explorations. They are not decided. Only text that is stated plainly, and the ✅ rows in the [Symbol Charter](lexical/symbols.md), count as decided.
- Code examples use `//` for comments for syntax coloring. The Z# comment is `#_` (see [index](index.md)).

## Working rules

- **Do not decide anything.** Propose, explain the trade-offs and give a recommendation, then let the user decide. This includes small additions that seem to follow logically: point them out as your own addition.
- When an idea only appears in a TBD, say so. Do not treat it as an established feature, and do not propose removing it as if it were spec. When reporting a collision, say whether it collides with a decided feature or with an open idea.
- Prefer adding a note over removing an explored idea, unless the user asks for removal.
- The user edits the docs in parallel. Read a file again before quoting line numbers or editing it.

## Design approach

- Argue from Z#'s own consistency: symbol families, one meaning per syntactic context, and the composition rules in the [Symbol Charter](lexical/symbols.md). Do not argue from what C# or other established languages do; familiarity is at most a secondary point.
- A symbol may have several meanings when they are similar, or when they live in different syntactic contexts.
- When removing text from a doc, copy it to [parked.md](parked.md) first, under a fitting heading. Nothing is deleted without a copy there.
