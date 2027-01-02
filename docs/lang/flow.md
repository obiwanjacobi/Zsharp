# Flow Control

Constructs to direct the flow of program execution.

---

## Conditional branching

> The compile-time form `#if` / `#else if` / `#else` decides which code exists (see [Compile-time Control Flow](../compiler/generation.md#compile-time-control-flow) and [Conditional Compilation](../compiler/conditional.md)).

The basic if statement works as expected, but the condition is not enclosed in `()`. There can only be a conditional expression following the `if`, so parsing of the condition stops when a newline is encountered or a comment.

All the `if` options in one example.

```csharp
if true               // is it true?
    conditional_code
else if false         // or is it false?
    never_get_here
else                  // or is it neither?
    other_code
```

> No assignment is permitted inside the `if` conditional expression.

Alternate / inline `if`:

```csharp
if true     // conventional if statement
    ...
else
    ...

true ? ... ; ...    // ternary operator

true ? ...          // ternary without 'else'
```

The `in` keyword (contains) is allowed in an `if` statement condition.

```csharp
arr := (1, 2, 3, 4, 5)
x := 2
if x in arr // can x be found in arr?
    ...     // true
```

| .NET emits | .NET imports |
| -- | -- |
| A C# `if` / `else`. The ternary `c ? a ; b` becomes the conditional operator `c ? a : b`. `x in arr` becomes a `Contains` call (`MemoryExtensions.Contains` for arrays, `ICollection<T>.Contains` for lists)? | n/a |

---

### Parenthesis

When parenthesis are used they are always part of the expression, not of the `if` statement. There is always a space after the `if` statement - this is what sets it apart from a function call.

```csharp
if (42 = 42)    // if statement (+ space)
   ...

if(42)          // function call (no space)
```

Note that `if` is a reserved keyword and no named language element can have the same name as a reserved keyword.

---

### Range Conditions

```csharp
a := 42
if a in (0..100)        // true
    ...
```

```csharp
a := 42
if a not in (0..100)    // false
    ...
```

| .NET emits | .NET imports |
| -- | -- |
| Two comparisons: `a >= 0 && a < 100` (`not in` negates). The sequence is not allocated. | n/a |

---

### If Expressions

>TBD

Use the `if` keyword inside an expression.

```csharp
a := 42
// newline/indent syntax does not work for expressions
v := if a > 42 -> 101 else a
v := a > 42 ? 101 ; a            // same

// more complex expressions?
v := if a > 42 -> 101 else if a < 10 -> 0 else a * a
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: the conditional operator `c ? a : b`, nested for `else if`. | n/a |

---

## Return

> The compile-time form `#return` ends the production of code in a metagen function (see [Compile-time Control Flow](../compiler/generation.md#compile-time-control-flow)).

To return one or more values, from a function.

```csharp
fn: () -> U8
    return 42
fn: () {U8, Str}
    return {42, "42"}
```

| .NET emits | .NET imports |
| -- | -- |
| A C# `return`. Multiple values are an anonymous structure, a `ValueTuple` (see [Return Values](functions.md#return-values)). | n/a |

---

### Return Expressions

> TBD

The idea here is that the last expression value in the function body is automatically the return (type and) value.
See this used in functional languages, but also Rust.

```csharp
fn1: () -> Bool =
    true

fn2: (p: U8) -> Bool =
    p = 42

fn3: () -> Bool =
    fn1()
```

| .NET emits | .NET imports |
| -- | -- |
| TBD: an implicit `return` of the last expression. | n/a |

---

## Yield

Yields execution of a function.

See also [Functions - coroutines](./functions.md#coroutines)

| .NET emits | .NET imports |
| -- | -- |
| In a function that returns `IEnumerable<T>` or `IAsyncEnumerable<T>`: a C# iterator (`yield return`). TBD: the other coroutine variants (state kept at the call site) have no .NET equivalent. | A .NET iterator method is a function that returns `IEnumerable<T>` or `IAsyncEnumerable<T>`. |

---

## Loops

> The compile-time form `#loop` is unrolled: its body is produced once for each item (see [Compile-time Control Flow](../compiler/generation.md#compile-time-control-flow)).

A loop is an essential control mechanism in directing the execution flow of the code. There is only one keyword for making a loop: `loop`.

The simplest form is an endless loop:

```csharp
loop
    endless_loop
```

### 'While' Loop

A 'while loop' just adds a condition to the statement:

```csharp
loop false
    never_get_here

loop true
    endless_loop
```

A do-until loop is not supported but can be easily constructed. A do-while loop has to be converted to a do-until loop (invert the condition).

```csharp
a :=^ 42    // mutable
loop
    // a = 42, 41, 40, 39 ... 3, 2, 1
    a -= 1
    // until condition
    if a =< 0 -> break
```

### Loop 'n'

Loop a certain number of times:

```csharp
loop (0..10)
    loop_10_times
```

### For Loop

A 'for' or 'for-each' loop is constructed using a `Range`.

```csharp
// n is immutable - each loop defines a new 'n'
loop n in (0..10)
    for_n_is_0_to_9
```

> Separate the number of times to loop from the variable value used in the code?

`loop` cannot be used with a range condition (as used in if). There is no way to tell the difference. So we need a different syntax for iteration:

```csharp
// explicit syntax to differ from range-condition
loop n in (0..10)[*]   // [*] => iterator
    foreach_n_0_to_9
```

Loop a number of times

```csharp
loop 42
    do_this_42_times

c := 42
loop c
    do_this_42_times    // c is available (value=42)
```

Var `c` is not used to 'count' the loops and will remain constant. If `c` were mutable, it could be changed inside the loop.

Custom Iterator/Enumerator function (.NET Enumerable/Enumerator):

```csharp
// iterator function
loop n in MyIter()
    work_with_n
```

```csharp
arr := (1, 2, 3, 4, 5)
loop n in arr[*] // array iterator
    work_with_n
```

> TBD implicit casting?

```csharp
// iterator function
loop n: OtherType in MyIter()
    work_with_n_of_OtherType
```

Alternative using .NET `Enumerable` functions:

```csharp
arr := (1, 2, 3, 4, 5)
loop n in arr.AsEnumerable()    // or .AsAsyncEnumerable()
    work_with_n
```

### Loop or Else

```csharp
x := 0
loop n in (0..x)
    ...     // empty loop
else
    log("Nothing to see here...")
```

### Reverse Loop

```csharp
loop n in -(0..5)
    n_from_4_to_0
```

### Multi Loops

Multi-loops allow one loop to iterate over multiple sets.

In a loop head, `x in A` takes the next item of `A` and is `true` when there was one. The loop runs while the head is `true`, so `and` and `or` are plain logic.

```csharp
// runs while both have items: stops at the shorter one
loop w in (-(0..5))[*] and h in (0..10)[*]
    w_makes_one_round_and_h_half
```

```csharp
// runs while either has items
loop w in (-(0..5))[*] or h in (0..10)[*]
    h_makes_one_round
```

> TBD: with `or`, what the finished set gives: Nothing (its name is `Opt<T>`), or it starts over.

> TBD: the `,` form (`loop w in A, h in B`): the same as `and`, or remove it.

Conditions combine the same way:

```csharp
ct: CancellationToken = ...

// cancellable loop
loop n in MyIter() and not ct?
    work_with_n
```

> When a type has the `?` operator overloaded it can be used as a boolean expression by adding the `?` to the end.

### Loop Expressions

Overview:

```csharp
loop                        // endless loop
loop <integer>              // loop count
loop <var> in [-]<range>    // (reverse) for-loop
loop <var> in <iter>        // for-each loop with iterator
loop <var> in <coll>[*]    // for-each loop (also async)
loop <var> in <coll>[**]    // parallel for-each loop
```

Expressions can be combined using the `and` and `or` keywords.

| Loop | .NET emits | .NET imports |
| -- | -- | -- |
| `loop`, `loop <condition>` | A `while` loop. | n/a |
| `loop <integer>`, `loop <range>` | A `for` loop with a hidden counter. The sequence is not allocated. | n/a |
| `loop <var> in [-]<range>` | A `for` loop (counting down when reversed). | n/a |
| `loop <var> in <iter>`, `<coll>[*]` | A `foreach` (C# enumerator pattern). In an async context, over an `IAsyncEnumerable<T>`: an `await foreach`. | An `IEnumerable<T>` or `IAsyncEnumerable<T>` can be looped over, with `[*]` or as a function result. TBD: is the C# duck-typed `GetEnumerator()` pattern also accepted? |
| `<coll>[**]` | `Parallel.ForEach` or PLINQ (`AsParallel()`)? | `Parallel` and PLINQ are used as normal library calls. |
| `loop (n, i) in ...` | a hidden index counter next to the loop variable. | n/a |
| `and` / `or` (multi loops) | the enumerators are driven by hand (`MoveNext()` / `Current`), with restart or stop logic. | n/a |
| `or ct?` (condition) | the condition is tested before each iteration (`ct.IsCancellationRequested`). For an `IAsyncEnumerable<T>` also `WithCancellation(ct)`? | n/a |
| `loop ... else` | A flag that is set in the loop body, tested after the loop. | n/a |

### Loop Index

Access index during in-loop.

```csharp
// n = value
// i = index
loop (n, i) in (0..5)
    // n = i
```

### Nested Loops

Typical, what you'd expect:

```csharp
loop h in (0..10)
    loop w in (0..5)
        w_times_h
```

### Loop Body

Use a lambda for a loop body:

```csharp
loop i in (0..10)
    (i) => log("Now at {i}.`n")

// short syntax?
loop (0..10) (i) => log("Now at {i}.`n")
```

Use a function for a loop body:

```csharp
loop i in (0..10)
    LogInt(i)

// short syntax?
loop (0..10) -> LogInt
```

### Async Loops

```csharp
// async context - auto-awaited
lst := GetAsyncList()
loop n in lst[*]       // async-iterator uses the same operator
    work_with_n_awaited
```

```csharp
// async context - auto-awaited
loop n in MyIterAsync()       // custom async iterator function
    work_with_n_awaited
```

You can use the cancellation token as an additional loop expression.

### Parallel Loop Execution

The looped range/set can be executed in parallel against the loop body.

```csharp
// parallel form of the short loop `loop (0..10) -> LogInt` (TBD), the same as `loop n in (0..10)[**]`
loop (0..10) ->> LogInt

// (static) partition function
loop (0..10).Partition(3) -> LogInt
loop (0..10).Partition(3) ->> LogInt

// AsParallel function (.NET)
loop (0..10).AsParallel() -> LogInt
```

A parallel enumerator controls how the work is divided (see [Collection Operators](../lexical/operators.md#collection-operators)):

```csharp
arr := (1, 2, 3, 4, 5, 6, 7, 8)
loop n in arr[**]           // parallel, the library decides
    work_with_n
loop n in arr[**|4]         // at most 4 threads
    work_with_n
loop n in arr[**/2]         // 2 items for each thread
    work_with_n
```

Cancelling parallel processing (CancellationToken)?

```csharp
c = CancellationTokenSource
loop IterObjects().WithCancellation(c.Token) ->> LogInt
loop IterObjects() and c.Token? ->> LogInt
```

### Cycle\<T> Type

An array of values that are cycled through each time it is read.
`Cycle<T>` is a self-restarting iterator (enumerator).

```csharp
l := (1, 2, 3, 4, 5)
c := Cycle(l)
c := Cycle(l, 3)     // max 3 cycles (?)

m := c   // 1
n := c   // 2
o := c   // 3
p := c   // 4
q := c   // 5
r := c   // 1
s := c   // 2
t := c   // 3
```

For use in loops typically.

```csharp
l := (1, 2, 3, 4, 5)
c := Cycle(l)

loop i in (0..10) or n in c
    // i = 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
    // n = 1, 2, 3, 4, 5, 1, 2, 3, 4, 5
```

Of course a `Cycle` can be constructed with a range.

| .NET emits | .NET imports |
| -- | -- |
| a library type that implements `IEnumerator<T>` / `IEnumerable<T>`. | n/a |

---

## Break

> The compile-time form `#break` stops the unrolling of a `#loop` (see [Compile-time Control Flow](../compiler/generation.md#compile-time-control-flow)).

It is possible to break out of the execution of a loop at any time with the `break` keyword.

Here's an example of an endless loop that uses a conditional branch `if` to break out of the loop:

```csharp
loop
    do_stuff_here
    if true
        break     // this will exit the loop
```

The `break` keyword only works on its immediate parent loop. In the case of nested loops, you can use a code label to indicate the loop to break out of:

```csharp
#lp1: loop            // loop #1
    do_stuff_here
    loop              // loop #2
        do_other_stuff_here
        if true
            break     // this will exit loop #2
        break lp1     // this will exit loop #1
```

| .NET emits | .NET imports |
| -- | -- |
| A C# `break` or labeled `break`. | n/a |

> TBD: Let `break` break out of a scope in general - not a loop specifically. This would require `if` statement scopes to be ignored?

```csharp
c :=^ 0
|c|     // capture scope
    x := c * 42
    if x = 0
        break
    // not executed when x = 0

// back to root scope
c = 42
```

---

## Continue

> The compile-time form `#continue` skips the current item of a `#loop` (see [Compile-time Control Flow](../compiler/generation.md#compile-time-control-flow)).

The opposite of `break`, the `continue` keyword will allow you to skip one iteration of the loop:

```csharp
loop
    if true
        continue    // this will skip 'do_stuff_here'
    do_stuff_here
```

As with `break`, `continue` can be given a code label to indicate what loop iteration to skip.


| .NET emits | .NET imports |
| -- | -- |
| A C# `continue`or labeled `continue`. | n/a |

---

> TBD: some sort of syntax (operators?) that would allow for 'conditional arithmetic' in order to reduce branches as an optimization.

Does the .NET compiler (or runtime) already do branchless optimization?

```csharp
// instead of
greater: (a: I8, b: I8) -> I8 =
    if a > b
        return a;
    else
        return b;

// branchless (plain syntax)
greater: (a: I8, b: I8) -> I8 =
    return a * I8(a > b) + b * I8(b >= a)

// what syntax?
// or let our compiler do an auto tranform?
greater: (a: I8, b: I8) -> I8 =
    return (a > b) -> a, (b >= a) -> b

// match?
greater: (a: I8, b: I8) -> I8 =
    return match (a, b)
        (a > b) -> a
        (b >= a) -> b
        _ -> 0      // default case if needed
```
