---
title: Introducing Ahm
tags:
  - design
---

Ahm is a new programming language that I'm going to create. Currently just an idea, but I want to note down my thoughts about it. As they say, _Writing is Thinking_, and maybe this will help me flesh out my half-baked thoughts.

## Motivation / Why

Why am I creating another programming language when there are already so many? For one, I've not created most of them. I want to write one from scratch to learn more about Programming Language theory, design, and implementation. I also want Ahm to be my playground to try out new ideas, theoretical and practical.

## Design / What

Ahm will be a [statically typed] [Lisp]. It will have these features:

- S-expression based syntax.
- Strong static typing.
- Strict evaluation.
- Immutable by default.
- Expression-oriented.
- Boolean, character, string, integer, long, float, and double literals, types, and values.
- Usual arithmetic operations.
- Usual bitwise and logical operations.
- Usual comparison operations.
- Variable bindings and assignments.
- Conditional and looping expressions.
- Function declarations and calls, with support for recursion.
- First class functions and anonymous functions.
- Multi arity functions.
- Mutable closures.
- Arrays, structs (product types) and variants (sum types).
- Parametric polymorphism with Generics.
- Protocol / interface based subtyping.
- Generic arrays and data types.
- Exhaustive pattern matching on variants, and destructuring on structs.
- File based namespacing and imports.
- Type checking and inferencing.
- Garbage collection.

Ahm code will be compiled to native executables, and will support most popular architectures. It may have multiple codegen backends. It may also have an interpreter.

## Principles / How

Here are the principles and guidelines I'll follow while writing Ahm:

- No AI will be used for writing or testing Ahm.
- The bootstrapping compiler will be written in Haskell. A compiler may be written later in Ahm to self-host it.
- The Haskell compiler will try to be as simple as possible, while also trying to be performant. Tradeoffs between simplicity and performance will be made on case-by-case basis.
- Ahm will be developed in public. The source code will be open. There will be regular blogposts on this blog updating about the development.
- Ahm may never be useful for real-world programs, and that's okay.
- I'm writing Ahm for teaching myself and for having fun. This may result in unusual designs and implementations, and that's okay.

## Influences / Where

The programming languages that are the major influences on Ahm are:

- [Clojure]
- [Haskell]
- [Carp]
- [Typed Racket]

The books I'm using as references:

- [Essentials of Compilation, An Incremental Approach in Racket]
- [Engineering a Compiler, 3rd Edition]
- [Crafting Interpreters]
- [Lisp in Small Pieces]

The name "Ahm" comes from [The Books of Earthsea] series by [Ursula K. Le Guin], where it means ["The beginning"]. In Sanskrit, Ahm sounds like [अहम्], which has same roots as English's "I am". This is a delightful coincidence, Lisp being popular for its [meta-circular evaluator].

---

This post is my declaration of bringing Ahm to this world. Now, onward!

[Lisp]: https://en.wikipedia.org/wiki/Lisp_(programming_language)
[statically typed]:  https://en.wikipedia.org/wiki/statically-typed
[Clojure]: https://clojure.org
[Haskell]: https://www.haskell.org/
[Carp]: https://github.com/carp-lang/Carp
[Typed Racket]: https://docs.racket-lang.org/ts-guide/
[Essentials of Compilation, An Incremental Approach in Racket]: https://mitpress.mit.edu/9780262047760/essentials-of-compilation/
[Engineering a Compiler, 3rd Edition]: https://shop.elsevier.com/books/engineering-a-compiler/cooper/978-0-12-815412-0
[Crafting Interpreters]: https://craftinginterpreters.com/
[Lisp in Small Pieces]: https://christian.queinnec.org/WWW/LiSP.html
[The Books of Earthsea]: https://www.ursulakleguin.com/the-books-of-earthsea
[Ursula K. Le Guin]: https://www.ursulakleguin.com
["The beginning"]: https://earthsea.fandom.com/wiki/Old_Speech#:~:text=ahm
[अहम्]: https://en.wiktionary.org/wiki/%E0%A4%85%E0%A4%B9%E0%A4%AE%E0%A5%8D
[meta-circular evaluator]: https://en.wikipedia.org/wiki/Meta-circular_evaluator
