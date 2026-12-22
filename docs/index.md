# Z\#

Z# (Zee-Sharp) is a simple language with modern features initially envisioned for restricted instruction sets,
like the old 8-bit CPUs (Z80) or small micro controllers. But now I am trying to get it to target .NET.

It is also an opportunity to do better what I think lacks in other languages.
A goal that seemed simple when I started this project. Lets just say it has been a learning experience.

More on the Design goals of Z# [here](design.md)

Take a look at some samples [here](samples.md)

> Note that the code examples use `//` as comment instead of `#_`. This is done for syntax coloring and readability.

## Work In Progress

I am still playing with the syntax, concepts and constructs of the language. Things will change!

> `TBD` 'To Be Determined' notes can be found in places where I consider alternatives and still have not decided.

## Community

You can [join the Z# Discord server](https://discord.gg/5r9YMXHrYU).

---

## TODO

- [ ] [FSM syntax? (will match do?)](fsm.md)
- [ ] RingBuffer type?
- [ ] Set type (set-theory)?
- [x] All files included in assembly by default.
- [x] Folders are namespaces (structure is 1:1)
- [x] No struct inheritance, only containment: `_: BaseStruct`
- [ ] Add some sort of customization (lambda) to object mapping
- [x] Bring back open/closed struct hierarchy from parked.
- [ ] Fix struct var initialization: `s := Struct` or variants of this.
- [x] Change fun type signature to use `->` for return.
- [ ] Explore meta-programming / generation more
- [ ] use `*` as pointer? (and what is deref?)
