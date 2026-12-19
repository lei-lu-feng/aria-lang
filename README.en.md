# Aria

[中文](./README.md) | English

> A language built on prose as its form, transactions as its bones, and effects as its speech.

> [!WARNING]
> **Status: specification only — no implementation yet.** There is no compiler or interpreter at this point. This repository is a language-design work; feedback on the specification itself is welcome.

- **Current version**: v1.03 (orthogonal style axes formalized)
- **Development stage**: Design specification; no compiler / interpreter implemented yet.

## What is this

Aria is a programming language under design. Its rules rest on three laws:

- **The One Law**: There is exactly one way to write something. The language provides no synonymous constructs and no "alternative route".
- **The Explicit Law**: Every cost is written literally — time, transactions, effects, resources, and locks stay hidden behind nothing; whether arithmetic can overflow or divide by zero lives in the signature.
- **The Honest Law**: The language does not pretend to control the world. Matters beyond Aria's reach are declared out of reach, not faked.

Under the three laws stand three beliefs:

- **Names as time**: A name is a line, not a box. `become` continues the line; `past` recalls its history.
- **Paragraphs as transactions**: If a paragraph succeeds, all commits; if it fails, all rolls back. `fail` is a rollback, not a jump.
- **Effects as speech**: What a function says and does is written in its signature. Say `does io` to speak; say `does fail` to fail. Otherwise it does nothing.

## Why Aria

Aria tests an idea: what it feels like to write a complete language woven from rules like "costs stay on the surface", "paragraphs roll back like transactions", and "function behavior lives in the signature". For now it is a paper design; implementation comes later.

## Example: one program, two styles

A style changes vocabulary and symbols only, never semantics; every style compiles to the same intermediate representation. Below are two dialects of the same word-frequency program. All styles are shown in the [full-style example](./examples/count_words.md).

**Standard (natural as prose)**

```
Style Standard

use std.text
use std.map
use std.option

Let count_words be a function of (block: text), yielding Map<text, i32>, does fail:
    Let words be split(block)
    Let counts be Map()
    For each w in words:
        Let prev be (counts at w) or 0
        Let counts become counts with (w -> wrapping (prev + 1))
    counts

Let main be a function yielding unit, does io, does fail:
    Let block be "the quick brown fox the fox"
    Let counts be count_words(block)?
    For each (w, c) in counts:
        Say w and ": " and c
```

**Terse (terse as a telegram)**

```
Style Terse

import std.text
import std.map
import std.option

fn count_words(block: text) -> Map<text, i32>, does fail:
    words := split(block)
    counts := Map()
    for w in words:
        prev := (counts at w) or 0
        counts = counts with (w -> ⌀(prev + 1))
    counts

fn main() -> unit, does io, does fail:
    block := "the quick brown fox the fox"
    counts := count_words(block)?
    for (w, c) in counts:
        say w ∧ ": " ∧ c
```

Other styles (Grand, Divine, Theatrical, Statutory, Formal) and the full side-by-side comparison are in Appendix D and Appendix C of the constitution.

## Documentation

The full language specification (constitution v1.03) is available in both languages:

- Chinese: [docs/aria-constitution-v1.03.zh.md](./docs/aria-constitution-v1.03.zh.md)
- English: [docs/aria-constitution-v1.03.en.md](./docs/aria-constitution-v1.03.en.md)

It covers the style system (built-in Terse / Standard / Grand, plus implementation-provided orthogonal-axis styles such as Statutory and Formal), tokens and words, sentence forms, the type system, timelines, transaction semantics, effects, concurrency channels, the memory model, the standard library, and appendices including the slot table, parallel examples, and the transaction interaction table.

## Repository layout

```
aria-lang/
├── README.md                        # Project intro (Chinese)
├── README.en.md                    # Project intro (English)
├── CONTRIBUTING.md                 # Contributing guide and feedback channels
├── LICENSE                          # MIT License
├── examples/
│   └── count_words.md               # The same program in every style
└── docs/
    ├── aria-constitution-v1.03.zh.md  # Constitution v1.03 (Chinese)
    └── aria-constitution-v1.03.en.md  # Constitution v1.03 (English)
```

## Versioning

- **v1.03**: Orthogonal style axes formalized. Statutory (mood axis) and Formal (math-symbol axis) become official implementation-provided styles; Plain is rejected (it violates the One Law easily); Formal symbol bugs fixed; ecosystem boundaries made explicit.
- **Patch revisions**: 0.01 increments (v1.04, …); the semantic skeleton is untouched.
- **Major revisions**: 1.0 increments (v2.0, …); the semantic skeleton may change.
- **Experimental**: marked with an `a` suffix; no backward compatibility promised.

## License

Released under the [MIT License](./LICENSE).
