# Aria Constitution

*A language built on prose as its form, transactions as its bones, and effects as its speech.*

**v1.03 — Orthogonal style axes formalized**

---

## Version

- **v1.0** — Specification frozen.
- **v1.01** — Terse adopts `∧∨¬`, `⌀Ω`, `∅`, `←⇐`; symbol-selection principle; `?` consistent across styles.
- **v1.02a** — Experimental branch: introduces orthogonal style axes (Statutory / Formal / Plain).
- **v1.03** — **Stable release**: orthogonal axes formalized. **Statutory (mood axis) and Formal (math-symbol axis) become official implementation-provided styles**; **Plain is removed** (it violated the One Law and was rejected during experimentation); three Formal symbol bugs fixed; ecosystem boundaries made explicit. **No `a` suffix; semantic commitments are stable.**
- **Patch revision** — 0.01 increments (v1.04, …); the semantic skeleton is untouched.
- **Major revision** — 1.0 increments (v2.0, …); the semantic skeleton may change.
- **Experimental** — marked with an `a` suffix; **no backward compatibility promised**.

---

## Prologue · The Three Laws

Every rule of Aria follows from three laws.

**The One Law** — There is exactly one way to write something. The language provides no synonymous constructs and no "alternative route".

**The Explicit Law** — Every cost is written literally: time, transactions, effects, resources, and locks stay hidden behind nothing. The same holds for arithmetic — whether overflow or divide-by-zero is possible lives in the signature.

**The Honest Law** — The language does not pretend to control the world. Matters beyond Aria's reach are declared out of reach, not faked.

Under the three laws stand three beliefs:

- **Names as time**: A name is a line, not a box. `become` continues the line; `past` recalls its history.
- **Paragraphs as transactions**: If a paragraph succeeds, all commits; if it fails, all rolls back. `fail` is a rollback, not a jump.
- **Effects as speech**: What a function says and does is written in its signature. Say `does io` to speak; say `does fail` to fail. Otherwise it does nothing.

---

## 1 · Styles

Aria's written dialects are called **styles**. A style changes vocabulary and symbols only, never semantics; it changes the writing, not the skeleton.

**There are only two sources of styles**: the **constitution** (the built-in three) and the **implementation** (provided by the compiler). **Users cannot define styles.**

### 1.1 A style is a file-level declaration

The first non-comment line of a file declares its style with `Style`:

```
Style Standard

# This file is written in Standard
```

A file without `Style` defaults to `Standard`. **A style may only be declared at the file header** — one file, one dialect; it cannot be switched mid-file.

### 1.2 The built-in three styles (fixed by the constitution)

| Style | Character | Symbols | Words | Axis |
|---|---|---|---|---|
| **Terse** | Terse as a telegram | Many | Few | Formality register |
| **Standard** | Natural as prose | Moderate | Moderate | Formality register |
| **Grand** | Elevated as a manifesto | Almost none | Words throughout | Formality register |

`Style Terse` / `Style Standard` / `Style Grand` — no `of`, because the constitution grants them directly.

**The built-in three sit along the formality register axis** — terser, middle, more elevated. **It is one axis, not a space.**

### 1.3 Implementation-provided styles

The constitution fixes the three styles as the **minimum set**; an implementation **may** provide more. An implementation-provided style **must be registered in the compiler's style table**, and users declare it with `Style <Name>`:

```
Style Statutory

# Statutory is an official implementation-provided style; the compiler must recognize the name
```

- If `<Name>` is not registered, it is a **compile error**.
- Implementation-provided styles are **semantically equivalent to built-in styles** — same IR, same behavior, same type system, same rollback semantics.
- An implementation **must not** provide a style sharing a name with a built-in style; implementation-provided names must not be prefixed with `Terse` / `Standard` / `Grand` or use constitution reserved names.
- An implementation **must not** provide a "user-extensible" style mechanism — the style table is fixed before compilation starts; users cannot register, modify, or override styles.
- **Aria provides no syntax for "user-defined styles".** There is no `Let X be a style:`, no `style` keyword, no style module export.

**Orthogonal-axis principle**: the built-in three are **one axis** (formality register). **An implementation may provide styles on orthogonal axes** — for example the **mood axis** (Statutory, obligation vs. description) and the **math-symbol axis** (Formal, mathematical notation). **Same-axis styles are not added** (redundant terser / more-elevated options); **orthogonal-axis styles may be added** (filling gaps).

**Relationship between implementation-provided styles and axes**:

| Example style | Axis | What it adds | Status |
|---|---|---|---|
| **Divine** | Formality register (same axis) | Oracle / prayer — more elevated on the same axis | Optional implementation |
| **Theatrical** | Formality register (same axis) | Drama / stage — more theatrical on the same axis | Optional implementation |
| **Statutory** | **Mood axis** (orthogonal) | Obligation / prohibition / permission — **costs turn from description into constraint** | **Officially recommended** |
| **Formal** | **Symbol axis** (orthogonal) | Mathematical notation — **a home for `promise` / `Assert`** | **Officially recommended** |

**Statutory and Formal are the two official orthogonal-axis styles given in Appendix C** of this specification — they are **not built into the constitution**, but the constitution gives their normative definition in appendix form (slot table, examples, semantic conventions). An implementation **may provide** them; if it does, it **must implement them fully according to Appendix C**.

**The Plain style is rejected**: the colloquial variant (`set x to` / `change x to`) was rejected as an experimental candidate in v1.02a — **reason**: it differs from Standard's `Let x be` / `Let x become` only in vocabulary, adding no new dimension; and colloquial words tend to spawn synonyms, violating the One Law. **Plain does not enter any version of Aria.**

### 1.4 The One Law lives at the semantic layer, not the syntax layer

- **One law within a style**: inside each style, a single concept has exactly one writing.
- **Unified across styles**: all styles produce the **exact same intermediate representation** (IR); backends recognize only the IR, not the dialect.
- **Cross-file interoperation**: a Terse file may call functions in a Grand file; a Divine file may call functions in a Theatrical file; **a Statutory file may call functions in a Formal file**. **Types, modules, and promises are consistent across styles.**

**Boundary of cross-compiler interoperation**: **cross-file interoperation is guaranteed only for the built-in three styles (Terse / Standard / Grand)** — they interoperate across any compiler conforming to this constitution. **Implementation-provided styles (Divine, Theatrical, Statutory, Formal, etc.) are not guaranteed to interoperate across compilers** — a cross-style call holds only when both compilers register a same-named, same-defined style. **This boundary is an extension of the Explicit Law**: the cost (possible non-interoperation across compilers) is written literally.

**Interoperation promise for Statutory and Formal**: because Appendix C gives the **normative definition** of Statutory and Formal, **any compiler declaring support for these two styles must implement them fully** — therefore **cross-compiler interoperation holds between Statutory and Formal** (provided both sides declare support). Styles without a normative definition, such as Divine / Theatrical, are not guaranteed across compilers.

A style is not "free choice of which writing to use" — it is **the whole file choosing one written dialect**. This is "declarable variety".

### 1.5 Slots and structural parameters

A style consists of two parts — this is an **internal implementation** construct, not a user interface.

**Normative minimum set of slot names**: the constitution fixes **which slot names exist** and the **default semantics** of each (see Appendix A). Slot names are **normative** — an implementation must implement all of them and must not remove any. Slot **values** are a **Standard reference** — an implementation may define different phrases for its own styles. An implementation **may add** slot names, but added slot names are not part of the constitution.

**Structural parameters** (six booleans, fixed by the constitution; an implementation cannot change their semantics):

| Parameter | Meaning | Terse | Standard | Grand |
|---|---|---|---|---|
| `colons_for_block` | Colon marks a block | yes | yes | no |
| `parens_for_call` | Parentheses for calls | yes | yes | no |
| `brackets_for_list` | Square brackets for lists | yes | yes | no |
| `bar_for_closure` | Vertical bar for closures | yes | yes | no |
| `symbols_for_operators` | Symbol operators | yes | yes | no |
| `braces_for_shape` | Braces for shapes | yes | yes | no |

**Standard's `symbols_for_operators` is `yes`** — Standard uses the symbols `+` `-` `*` `/` `%` `==` `!=` `<` `<=` `>` `>=`. Word forms (`plus`, `minus`, etc.) appear only in styles with `symbols_for_operators = no` (Grand, Divine, Statutory).

**Logical words** are a style exception and do not belong to `symbols_for_operators`: **Terse / Formal use `∧ ∨ ¬`**; Standard / Grand / Statutory use `and / or / not`.

**The parentheses of `⌀(...)` / `Ω(...)` are syntactically required** (Terse / Formal); the parentheses of `wrapping (...)` / `saturating (...)` are syntactically required (Standard / Grand / Statutory) — **not affected by `parens_for_call`**.

### 1.6 Symbol-selection principle

The **symbol slots** in a style (especially Terse, Formal, and implementation-provided symbolic styles) choose symbols by **common association**. This principle **governs the constitution (Terse) and implementation-provided styles** — it is not a new feature, but the yardstick for choosing style vocabulary.

**Preferred standard symbols**:

- **Mathematical standard**: `∧ ∨ ¬` (logic), `∅` (empty set), `∀` (universal quantifier), `∈` (membership), `⌀` (diameter / enclosing — wrapping), `Ω` (endpoint — saturating), `←` / `⇐` (pointing to the past — before / past), `→` (pointing to the future — return / successor), `≡` (identity — constant / Assert), `⊢` (turnstile — Assert), `≜` (defined as — naming), `≔` (set to — continuation), `λ` (abstraction), `▷` (output — print).
- **Pictographic association**: `:=` (definition), `->` (connection — pattern branch).

**Prohibited**:

- **Emoji** and **association-free invented symbols** do not enter the constitution, and implementation-provided styles should not adopt them. Examples: `⚡` for fail, `🔒` for lock, `⇉` for thread, `⇄` for channel, `⑂` for choose, `▸` for pattern, `:≡` for constant, `⊢` for print (misassociated).
- **Cross-style symbol conflicts**. **The same symbol must not carry different semantics in different styles**:
  - `?` in all styles **means propagation only** (`propagate`); conditionals use `if` (Terse / Formal) or `When` (Standard) / `Should` (Grand) / `Where` (Statutory).
  - `|` in Standard / Terse / Formal **means closure only**; closures in Grand / Divine / Statutory use `given ...` / `a function that, given ...`.
  - `:` in all styles **means type annotation, block introducer, or map key-value only**.
  - `←` in Terse and Formal **means `before` only (suffix, reads the previous paragraph's value)**; `⇐` **means `past` only**. **Formal's naming and continuation use `≜` and `≔` respectively, not `←`** — `←` and `⇐` have identical semantics in Terse and Formal.
  - `≡` in Formal **means constant definition and Assert only**; `≜` **means naming only**; `≔` **means continuation only**.
  - `⊢` in Formal **means `Assert` only**; printing uses `▷`.

**Short words retained by Terse**: `fn`, `if`, `elif`, `else`, `while`, `for`, `match`, `say`, `fail`, `chan`, `thread`, `send`, `recv`, `await`, `import`, `pub`, `struct`, `enum`, `class`, `trait`, `impl`.

**Short words retained by Formal**: `case ... of`, `try`, `catch`, `thread`, `channel`, `choose`, etc. — Formal is a **symbol axis**, not an "all-symbol axis"; symbol selection follows the "mathematical standard + pictographic association" principle.

### 1.7 Tool commitments

- The compiler must support the **built-in three styles**.
- The compiler **may** provide more styles; if it does, it must fully implement the slots and structural parameters.
- When the compiler **declares support for Statutory or Formal**, it must **implement them fully according to Appendix C** — slot names, structural parameters, semantic conventions, word for word.
- The compiler must **reject** any attempt at a user-defined style — no such syntax exists.
- The formatter keeps writing in the style of this document.
- Error messages use the keywords of this document's styles.
- Cross-style references, type checking, and rollback semantics are fully consistent.

---

## 2 · Tokens and words

### 2.1 Punctuation

Aria has no semicolons. One line, one idea; one idea, one line. Four-space indentation marks a paragraph. Styles do not change this law.

**Grand / Divine / Statutory**: no colon marks the start of a block — **indentation is the marker**. A period may end a sentence but is not required.

### 2.2 Names

| Category | Rule | Examples |
|---|---|---|
| Value | `snake_case`, full words, no abbreviation | `max_value`, `total_count` |
| Type | `UpperCamelCase` | `Point`, `Counter` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_LEN` |
| Module | `snake_case` | `std.io` |
| Style | `UpperCamelCase` | `Terse`, `Divine`, `Statutory`, `Formal` |

**Naming is content**: do not use `x1`, `temp`, `foo`. A name should let the sentence read naturally. Styles do not change this law.

### 2.3 Literals

```
42        1_000_000     0xFF      0b1010
3.14      1e-3
"text"    'a'
true      false
nil
(1, 2)    [1, 2, 3]
```

String escapes: `\n \t \r \" \\ \u{...}`. Text is **UTF-8**.

**Three null-ish values**: `nil` is the value of an empty reference / empty handle; `()` is the unit value (type `unit`); `None` is the `Option` constructor for absence of a value. **The three are never substituted for one another.** Grand / Divine's `nothing` / `the void` are stylizations of `nil`; **Terse / Formal's `∅`** is a stylization of `nil` — not a new construct.

**Standard's zero-return type is `unit`** — `yielding unit`, not `yielding nothing`.

### 2.4 Operators and the effect semantics of arithmetic

```
Arithmetic  +  -  *  /  %
Compare     == != <  <= >  >=
Bitwise     &  |  ^  ~  <<  >>
Assignment  =  += -= *= /= %=
Other       : . , ( ) [ ] { } | ? @
```

**Standard, Terse, Formal use symbols**; **Grand, Divine, Statutory use words** (`plus`, `minus`, `times`, `divided by`, `modulo`, `equals`, `differs from`, `is less than`, `is greater than`, `is no greater than`, `is no less than`).

**Effect semantics of arithmetic** (the Explicit Law applied here):

- `a + b`, `a - b`, `a * b` on **bounded integers** (`i8..i64`, `u8..u64`) are **checked**: overflow fails with `fail`. **Functions using them must declare `does fail`**.
- `a / b`, `a % b` on any integer type are **checked**: `b == 0` fails with `fail`. **Functions using them must declare `does fail`**.
- **Pure arithmetic** uses the prefix `wrapping` or `saturating` (`⌀(...)` / `Ω(...)` in Terse / Formal), **which must be followed by a parenthesized expression** — `wrapping (a + b)`, `⌀(a + b)`. **Omitting the parentheses is a syntax error.** All arithmetic inside the prefix does not `fail`. **Pure functions may use pure arithmetic only.**
- Floating-point arithmetic `f32` / `f64` follows IEEE 754 and **does not `fail`** — floating-point overflow / divide-by-zero have well-defined results (`Inf` / `NaN`) and are not a cost.

---

## 3 · Sentence forms (Standard)

### 3.1 Creating sentences (names)

```
Let x be 42                  # introduce a name; it can be continued
Keep N as 100                # compile-time constant; cannot be continued
Let xs be [1, 2, 3]
```

### 3.2 Creating sentences (functions) — normative production

```
Let <name> be a function
    [of some <T> [where <T> is <Promise>],]
    [of (<param> : <Type>, ...)]
    yielding <Type>
    [, does <Effect> [, does <Effect>]*]:
    <sentence>+
```

**Rule for `of (...)`**: when there are parameters, `of (...)` **must** be written; **with zero parameters, omit `of (...)` entirely**. Writing `function (...)` without `of`, or writing `of ()` for zero parameters, is a **syntax error**.

**Zero-parameter generics**: `Let foo be a function of some T, yielding T:` — `of some T` and `of (...)` are separately optional; a zero-parameter generic writes only `of some T`, not `of ()`.

```
Let add be a function of (a: i32, b: i32), yielding i32:
    wrapping (a + b)

Let safe_add be a function of (a: i32, b: i32), yielding i32, does fail:
    a + b

Let greet be a function of (name: text), yielding unit, does io:
    Say "Hello, " and name

Let zero be a function yielding i32:
    0

Let identity be a function of some T, of (x: T), yielding T:
    x

Let empty_vec be a function of some T, yielding [T]:
    []
```

### 3.3 Creating sentences (types)

```
Let Point be a shape of { x: f64, y: f64 }

Let Color be a kind, one of Red, Green, Blue

Let Shape be a kind, one of:
    Circle(f64)
    Rect(f64, f64)

Let Counter be a class, having:
    Let count be 0

    Let new be a function yielding Self:
        Counter { count: 0 }

    Let inc be a function on mutable self, yielding unit:
        Let self's count become wrapping (self's count + 1)

    Let value be a function on self, yielding i32:
        self's count
```

`Counter` is an **ordinary class** — value semantics, copyable. `inc` uses `on mutable self` (it modifies a field) and `wrapping` (a pure method). `value` uses `on self` (read-only).

**Ordinary classes have no destructor hook** — pure value classes need no cleanup and are reclaimed automatically. **A `resource` class has no explicit drop** — it closes automatically when the scope exits. **An ordinary class cannot write `copy be absent`** — to disable copying you must use `resource`.

### 3.4 Creating sentences (generics)

```
Let identity be a function of some T, of (x: T), yielding T:
    x

Let max be a function of some T where T is Orderable,
    of (a: T, b: T), yielding T:
    When a > b: a Otherwise: b
```

### 3.5 Narrative sentences (control flow)

```
When x > 0:
    Say "positive"
Otherwise when x < 0:
    Say "negative"
Otherwise:
    Say "zero"

While x < 10:
    Let x become wrapping (x + 1)

For each i from 0 to 10:
    Say i

For each item in items:
    Say item

Consider x:
    When 0: Say "zero"
    When 1: Say "one"
    When _: Say "many"
```

**Ranges**: `For each i from a to b:` is a **half-open range** `[a, b)` — `i` runs from `a` to `b - 1`. `For each (x, y) in pairs:` is **tuple destructuring** — each item of `pairs` is a tuple, with `x`, `y` as its components.

### 3.6 Handling sentences (data operations)

**The sole production of `become`**:

```
Let <place> become <value>
```

`<place>` is a name, an index, or a field:

```
Let x become 5                       # name
Let xs at i become 0                 # index (checked, see below)
Let p's x become 1.0                 # field
Let self's count become 0            # own field
```

**`<place> become <value>` without `Let` is a syntax error.**

**Index semantics**:

- `xs at i` (`xs: [T]`) — **checked**: out of bounds fails with `fail`. The function using it must `does fail`.
- `Let xs at i become v` — **checked**: out of bounds fails with `fail`. For a persistent `List`, equivalent to `Let xs become xs with (i -> v)`.
- `m at k` (`m: Map<K, V>`) — **does not `fail`**, returns `Option<V>`; returns `None` when the key is absent.

**Field `become` semantics**:

- For a value-semantic `shape` / `class`: `Let p's x become 1.0` is equivalent to `Let p become Point { x: 1.0, y: p's y }`.
- For a `resource` borrow (function parameter): `Let self's count become 0` modifies the borrowed resource's field.

Other operations:

```
p's x                # field read (only form; no synonymous x of p)
self's count         # own field
xs at i              # index read (checked)
f(a, b)              # call
|x| x + 1            # closure; snapshotted at definition
```

### 3.7 Boundary sentences (modules and visibility)

```
use std.io
use std.map
use std.list
use std.thread

public Let api be a function yielding unit:
    pass
```

### 3.8 Block expressions

`Let x be:` followed by an indented block is a **block expression**:

```
Let result be:
    Let a be 10
    Let b be 20
    a + b                # block value: 30
```

A block expression is syntactic sugar for a `Paragraph` — a block is a paragraph (transaction boundary); the block's value is the value of its last sentence. A `become` inside the block commits when the block exits; `fail` rolls back the block and propagates outward.

**Inside a block expression you may not call `does io` / `does foreign` / `does wait` / `does lock` functions** — when io is needed, write an explicit `Compensate Paragraph`. Checked arithmetic is allowed inside the block — `fail` rolls back this block and propagates outward.

---

## 4 · Types

### 4.1 Basic types

```
i8 i16 i32 i64   u8 u16 u32 u64   f32 f64
bool  char  text  unit  never
```

### 4.2 Composite types

```
(A, B)                 Tuple
[T]                    List (persistent, immutable)
Map<K, V>              Map (persistent, immutable)
Option<T>              Option
shape { ... }          Shape (structural type)
kind { ... }           Kind (tagged union)
class { ... }          Class (nominal type)
promise { ... }        Promise (constraint)
function (A) yielding R does E   Function
Result<T, E>           Failure value
HearResult<T>          Channel read result (Got(T) / End / Timeout)
Conversation<T>         Channel
Broadcast<T>           Broadcast
Pool<T>                Worker pool
SharedBox<T>           Shared mutable box
Atomic<T>              Atomic value
```

### 4.3 Four type constructors, each with its own role

| Constructor | Essence | Compatibility rule |
|---|---|---|
| `shape` | Structural type | Compatible when fields match |
| `class` | Nominal type | The name is the identity; no implicit conversion to `shape` |
| `kind` | Tagged union | Variants known at compile time; `Consider` exhaustiveness check |
| `promise` | Constraint | Used for generics; may be implemented by multiple classes |

**Explicit conversion**: a `class` to a `shape` must use `as shape`. **No implicit conversion** — always `as`.

### 4.4 Promises

```
promise Orderable:
    Let compare be a function on self, of (other: Self), yielding i32
```

- `on self` = read-only observation
- `on mutable self` = writable observation
- Implementation must be explicit: `Implement Orderable for Point: ...`

### 4.5 Resource types

```
Let File be a resource class:
    Let new be a function of (path: text), yielding File, does io, does fail
    Let close be a function on mutable self, yielding unit, does io
```

- A `resource` type **is not copyable**, only movable; `copy be absent` is an **implicit rule** of `resource` and need not be written explicitly. An ordinary class cannot write `copy be absent` (compile error).
- `become` on a resource is a **move**, not a copy.
- **A `resource` parameter in a function signature is passed by writable borrow** — the function may modify the borrowed resource's fields; the borrow ends when the function returns.
- Closes **automatically** when the scope exits.
- Use after close → compile error or runtime `fail`.
- **`resource` does not participate in transaction rollback** (see Appendix E).

### 4.6 Type aliases

```
Let IntMap be Map<text, i32>
```

---

## 5 · Names as time

### 5.1 Continuation and recall

```
Let x be 10
Let f be a function yielding i32: x          # f remembers 10
Let x become 20                              # x is 20 now
# f() still returns 10; reading x reads 20

x before          # previous paragraph: 10
x's past          # whole line: [10, 20]
```

**Terse**: `x ←` (`before`), `x ⇐` (`past`) — arrows point to the past, making the time sense direct. **Formal**: same as Terse — `←` / `⇐` — **semantically identical to Terse** (see §1.6 cross-style symbol consistency).

### 5.2 Types and escape of `before` and `past`

| Expression | Type | Condition |
|---|---|---|
| `x before` (Terse / Formal `x ←`) | `T` (the type of `x`) | `x` has been `become`d at least once **inside the current function**; otherwise **compile error** |
| `x's past` (Terse / Formal `x ⇐`) | `[T]` | Same as above; returns the whole history from `x`'s declaration to now |

**Escape boundary**: if the result of `past` / `before` is passed out of the current **function**, the whole line is retained until the call ends; otherwise it is reclaimed with the paragraph.

### 5.3 Zero-cost promise

- **No `past` / `before` use** → `Let x become y` **overwrites in place**.
- **With `past` / `before` use** → **copy-on-write**; old values are retained only while references exist.
- **Escape analysis**: see 5.2.

### 5.4 Closures snapshot at definition

```
Let x be 10
Let f be | | x + 1           # f remembers 10
Let x become 20              # f() is still 11
```

### 5.5 `become` never escapes

`become` **applies only to names declared in the current scope**. A `become` inside a thread affects only thread-local names. The sole means of cross-thread communication is `Conversation<T>`.

**Corollary**: paragraph rollback can be implemented **with a stack**, without MVCC.

---

## 6 · Paragraphs as transactions

### 6.1 Three paragraph forms

| Form | Allowed content | On failure |
|---|---|---|
| `Paragraph:` | Pure operations (including checked arithmetic) | Name line rolls back; `fail` propagates outward |
| `Defer Paragraph:` | Pure operations + deferred io | Name line rolls back; deferred io does not run; `fail` propagates outward |
| `Compensate Paragraph:` | Any io | Name line rolls back; `Upon fail:` manual compensation; `fail` propagates outward |

**Inside `Paragraph` / `Defer Paragraph`**:

- A `does io` call appears → **compile error** (unless `Compensate`).
- A `does foreign` call appears → **compile error** (unless `Compensate`).
- A `does wait` call appears → **compile error** (unless `Compensate`).
- A `does lock` call appears → **compile error** (unless `Compensate`).
- **Checked arithmetic (`+`, `-`, `*`, `/`, `%`) is allowed** — `fail` rolls back this paragraph and propagates outward.
- **Moving a `resource` → compile error** (a `resource` may be moved only in a `Compensate` paragraph or outside paragraphs, see Appendix E).

### 6.2 Transaction stack

Each `Paragraph` is pushed onto the stack; each `become` is recorded at the stack top; on exit:

- **Normal exit** → the top transaction **merges** into the parent transaction (still **not finally committed**).
- **`fail`** → the top transaction rolls back, and the `fail` signal propagates to the parent transaction.

**Rule**: a `become` already merged by an inner paragraph is still rolled back by an outer `fail`.

### 6.3 `Attempt` is a boundary; `Consider` is not

- **`Attempt`**: absorbs `fail`; inner `become` rolls back on `fail` and stays on success.
- **`Consider`**: pure value matching; **not a transaction boundary**; inner `become` belongs to the current paragraph.
- **`?`**: shorthand for `fail`; rolls back the current paragraph and propagates outward. **`?` is for `Result<T, E>` only**.
- **Function boundary**: a function is **not** an automatic transaction boundary; the caller's `Paragraph` overrides the callee (unless the callee explicitly opens a `Paragraph`).

### 6.4 `Commit` explicit commit

```
Paragraph:
    Let x become 1
    Commit Paragraph:
        Let y become 2     # commits immediately, detached from the parent transaction
    fail "oops"
# x rolls back, y stays
```

### 6.5 A paragraph itself has a value

See §3.8 block expressions.

---

## 7 · The world and transactions

**Principle**: paragraph transactions **roll back name lines only**. `io`, `foreign`, `time`, and `random` are never rolled back.

### 7.1 `Defer`

**Production**:

```
Defer <sentence>
```

The `sentence` runs on a **normal exit** of the paragraph; it does not run on `fail`.

```
Defer Paragraph:
    Let balance become wrapping (balance - amount)
    Defer Say "transferred"      # speaks only after commit
    When amount < 0: fail "negative"
```

### 7.2 `Compensate`

```
Compensate Paragraph:
    Let file be File.new("log.txt")
    Let content be read_file(file)          # io happens immediately
    When bad(content): fail "bad"
    Upon fail:
        write_file("err.log", "bad content")   # manual compensation
```

### 7.3 `foreign` does not participate in rollback

The call site is automatically marked `does foreign`; it does not participate in paragraph rollback. If the caller needs rollback, it must use `Compensate`.

### 7.4 Resource types do not participate in the timeline

A `resource` type: **not copyable, only movable**; `become` on a resource is a **move**; closes **automatically** when the scope exits.

---

## 8 · Effects as speech

### 8.1 Effect list

| Effect | Meaning | Related types |
|---|---|---|
| `io` | Terminal, files, network | `File`, `Socket` |
| `fail` | May fail | `Result` |
| `wait` | Blocking | `Conversation`, `Sleep` |
| `random` | Nondeterministic | |
| `time` | Clock | `Instant`, `Duration` |
| `foreign` | External code | `Foreign` |
| `lock` | Locking | `SharedBox` |

### 8.2 Effects propagate upward

A pure function may not call a `does io` function; a `does io` function may call pure functions. `Attempt` and `?` absorb `fail`.

**`foreign` propagation**: a function calling `does foreign` must include `does foreign` in its signature. `foreign` is independent of `io` and not contained in `io`; **`foreign` follows the same rule as `io`: it propagates upward and is written in the signature**.

### 8.3 What is not written is not allowed

To speak, declare `does io` first; to fail, declare `does fail` first; to call external code, declare `does foreign` first; to do arithmetic, declare `does fail` first (or write `wrapping` / `saturating`; Terse / Formal `⌀` / `Ω`).

---

## 9 · Values as documentation

### 9.1 Everything is a value

- Every argument, return, and assignment is a **copy of a value** (pure value).
- Because values are immutable, copying is **free** — shared underneath, independent in semantics.
- Shared mutable state? Aria does not provide it by default; use `SharedBox` when needed.

### 9.2 Persistent structures

`List` and `Map` are both **persistent structures** — modifying one position returns a new version, and the old version is retained. `Let xs at i become v` is syntactic sugar (see §3.6).

### 9.3 Automatic memory management

Reference counting is primary, cycle collection as a fallback. There is no `free` and no explicit release.

### 9.4 Numbers and text

- **Integer arithmetic**: see §2.4. `+`, `-`, `*`, `/`, `%` are checked; pure arithmetic uses `wrapping (...)` / `saturating (...)` (Terse / Formal `⌀(...)` / `Ω(...)`).
- **Floating-point arithmetic**: IEEE 754, does not `fail`.
- **Indexing**: `xs at i` (`[T]`) checked, out of bounds `fail`; `m at k` (`Map`) does not `fail`, returns `Option<V>`.
- `text` is **UTF-8**; `at` indexes by **byte**, `codepoints` by **code point**.

---

## 10 · Failure as a value and `does fail`

### 10.1 Two kinds of failure, two signatures

**`does fail` function** — returns the success value `T`; propagates on `fail`:

```
Let safe_add be a function of (a: i32, b: i32), yielding i32, does fail:
    a + b
```

`safe_add` returns `i32` (success); on overflow `fail` propagates. The caller must `does fail` or use `Attempt`.

**`Result<T, E>` return value** — failure is a **value**, not `fail`:

```
Let parse be a function of (s: text), yielding Result<i32, text>:
    Consider s:
        When "zero": Ok(0)
        When "one":  Ok(1)
        When _:      Err("unknown")
```

`parse` does **not** `does fail`. It returns `Ok` or `Err`. There is no rollback.

**Mixing is prohibited**:

- The return type of a `does fail` function may be any `T` (including `Result<T, E>`), but the function body **must not** use `fail` in place of `Err`.
- Inside a function returning `Result<T, E>`, **`fail` must not be used** — failure must use `Err(e)`.

### 10.2 The role of `?`

`?` unwraps a `Result<T, E>`: `Ok(v)` → `v`; `Err(e)` → **`fail`**.

`?` requires the caller to `does fail` or be inside an `Attempt`. **`?` is for `Result<T, E>` only** — `Option` uses `or` / `Consider`.

**Cross-style consistency**: `?` in **all styles** **means propagation only** (`propagate`) — Terse / Formal conditionals use `if`, not `?` (see §1.6).

### 10.3 `Consider` matching a `Result`

```
Consider parse(input):
    When Ok(n):  Say n
    When Err(e): Say "bad input: " and e
```

### 10.4 `Attempt` catching `fail`

**Production**:

```
Attempt:
    <sentence>+
Upon failure <name>:
    <sentence>+
```

```
Attempt:
    Let n be parse(input)?
    Say n
Upon failure e:
    Say "failed: " and e
```

`Attempt` is a transaction boundary (rolls back inner `become`) and an effect absorber. **A `?` inside an `Attempt` does not need an outer `does fail`**.

`fail` triggers rollback of the **nearest transaction boundary**, then propagates outward:

- If inside an `Attempt` — caught, and `Upon failure` runs.
- If there is no `Attempt` — `fail` propagates to the function boundary: if the function `does fail`, it continues propagating to the caller; if the function does not `does fail`, it is a **compile error**.

---

## 11 · Concurrency as conversation

### 11.1 Channel productions

```
Conversation of <Type>                    # default bounded(DEFAULT_CHANNEL_CAPACITY)
Conversation of <Type> bounded(<n>)       # explicit bounded
Conversation of <Type> unbounded          # unbounded

Choose:
    On Hear from <c1>: <sentence>+
    On Hear from <c2>: <sentence>+
```

### 11.2 Basic sentence forms

```
Let c be a Conversation of i32

Let worker be a thread doing:
    Say to c: 42

Let answer be Hear from c
Await worker
```

**`Say to` / `Hear from` belong to `std.thread`**; `Say` / `Hear` (print / input) belong to `std.io`. **They are different slots**.

### 11.3 Return type of `Hear from`

**`Hear from c` returns `HearResult<T>`** — `Got(T)` or `End`; the `within` variant adds `Timeout`:

```
Consider Hear from c:
    When Got(v): Say v
    When End:    Say "closed"

Consider Hear from c within 1000ms:
    When Got(v):  Say v
    When Timeout: Say "too slow"
    When End:     Say "closed"
```

### 11.4 Channel semantics

| Aspect | Rule |
|---|---|
| Capacity | Default `bounded(DEFAULT_CHANNEL_CAPACITY)`; explicit `bounded(n)`; `unbounded` |
| Blocking | `Say` blocks when full (`does wait`); `Hear` blocks when empty |
| Closing | `Close(c)`; afterwards `Say` fails, `Hear` returns `End` |
| Errors | Values passed through the channel may be `Result<T, E>` |
| Consumers | **Point-to-point** |
| Broadcast | `Broadcast<T>` |
| Worker pool | `Pool<T>` |
| Large values | Pure value: copied; `resource` type: moved |
| Selection | `Choose: On Hear from c1: ... On Hear from c2: ...` |
| Iteration | `For each v in c:` reads blocks until `Close(c)` |

**Default capacity**: `DEFAULT_CHANNEL_CAPACITY` belongs to `std.thread`, value `64`.

### 11.5 Cancellation

```
Cancel(t)
Await t
```

**Honest note on "lock-free"**: the `Conversation` programming model does not expose locks; the implementation may have synchronization primitives internally.

---

## 12 · Memory model

- No `past` use → overwrite in place; with `past` use → copy-on-write.
- `become` never escapes — applies only to names in the current scope.
- A `resource` type is not copyable, only movable; closes when the scope exits; does not participate in transaction rollback; function parameters are passed by writable borrow.
- Persistent structure modification returns a new version; old versions are reclaimed by reference counting.

---

## 13 · Modules, visibility, and the standard library

### Modules

- One file, one module; the file name is the module name.
- `use a.b.{c, d}` multi-import.
- **Circular dependency → compile error**.
- **No module-level mutable state**; `Keep` is a compile-time constant.
- **A style is not a module export** — a module exports only values, functions, types, promises, and constants.

### Visibility

`public` marks external visibility; without `public`, an item is visible to the current module only.

### Standard library

| Module | Contents |
|---|---|
| `std.io` | `Say`, `Hear`, `read_file`, `write_file` |
| `std.text` | `split`, `join`, `trim`, `format` |
| `std.list` | `List`, `map`, `filter`, `reduce` |
| `std.map` | `Map`, `Map()`, `m at k`, `m with (k -> v)`, `m has k` |
| `std.result` | `Result`, `Ok`, `Err` |
| `std.option` | `Option`, `Some`, `None`, `option or default` |
| `std.thread` | `thread`, `Conversation`, `Broadcast`, `Pool`, `Await`, `Detach`, `Cancel`, `Close`, `Say to`, `Hear from`, `HearResult`, `Got`, `End`, `Timeout`, `DEFAULT_CHANNEL_CAPACITY` |
| `std.time` | `Instant`, `Duration`, `Sleep` |
| `std.random` | `random` |
| `std.shared` | `SharedBox`, `Atomic` |
| `std.foreign` | `foreign` declaration |

**The standard library provides no styles.**

### Package management

Left outside the specification — **Aria manages the language, not packages**.

---

## 14 · Shared-mutability escape hatch

**Production**:

```
Lock <expr> as <name>:
    <sentence>+
```

```
Let shared be SharedBox(0)
Lock shared as v:
    Let v become wrapping (v + 1)
```

- `SharedBox<T>` is a `resource`; it locks internally.
- A `Lock` block is a **transaction boundary**, but the **internal lock guarantees mutual exclusion**.
- A `become` inside a `Lock` block **does not participate in outer transaction rollback** — this is an **explicit cost**.
- `Atomic<T>` provides atomic operations; `does lock` effect.

**Terse**: `lock` keeps a short word (no emoji).

---

## 15 · Compile time and assertions

```
Let factorial be a compile-time function of (n: i32), yielding i32:
    When n <= 1: 1 Otherwise: wrapping (n * factorial(wrapping (n - 1)))

Assert factorial(5) is 120
```

A `compile-time` function must be pure — no `does io`, no `does fail`, no checked arithmetic (must use `wrapping (...)` / `saturating (...)`).

---

## 16 · Runtime promises

1. **No GC by default**: reference counting + **escape-analysis stack allocation**.
2. **Cycle collection**: **only when there is a reference cycle on the heap**; uses **incremental marking**, non-blocking for the main flow.
3. **Real-time scenarios**: the `no_gc` compile flag; in that case **acyclic structures are forced**.
4. **Explicit**: Aria makes **no hard real-time promise**; it promises **"no GC on the common path"**.

---

## 17 · Grammar disambiguation and tool promises

- `When` has two uses in Standard / Grand: **conditional** (narrative sentence) and **pattern** (inside `Consider` / `Behold`). A `When` in the direct child indentation of `Consider` → **pattern**; elsewhere → **conditional**.
- **Terse / Formal are unambiguous**: `if` is a conditional; under `match` / `case ... of`, `->` / `↦` is a pattern. **`?` means propagation only in all styles**.
- `Otherwise` / its counterpart slot pairs with the **nearest unclosed conditional** only.
- Compound sentences must be indented; **one-line shorthand is allowed only for the simplest form**.
- **Style name resolution**: the `<Name>` in `Style <Name>` must be a known name in the compiler's style table. An unknown style name → **compile error**.
- **User-defined styles**: no such grammar exists; any attempt of the form `Let X be a style:` → **syntax error**.
- **`become` production**: must be `Let <place> become <value>` (Standard / Grand) or `<place> = <value>` (Terse) or `<place> ≔ <value>` (Formal) or `The name <place> SHALL henceforth denote <value>` (Statutory); anything not matching this style's production → **syntax error**.
- **Function parameters**: with parameters, `of (...)` must be written (Standard / Grand); Terse uses `fn f(...)`; Formal uses `f : (...) → ...`; Statutory uses `There SHALL be a function f taking (...) and returning ...`.
- **`x of p` does not exist** — the sole field-read form is `p's x` (Standard) / `p.x` (Terse / Formal / Grand).
- **`copy be absent` applies to `resource` only** — writing `copy be absent` in an ordinary class → **compile error**.
- **`wrapping` / `saturating` must be followed by a parenthesized expression** — without parentheses it is a **syntax error**. In Terse / Formal they are `⌀(...)` / `Ω(...)`, parentheses still required.
- **`?` is for `Result<T, E>` only** — applying `?` to an `Option` → **compile error**. **`?` means propagation only across styles**.
- **`←` in Terse / Formal means `before` (postfix) only** — Formal's name creation and continuation use `≜` and `≔` respectively; `←` with no following value is **before**, with a following value is a **syntax error** (in Formal).
- **`≡` in Formal means constant definition and Assert only** — it must not mean anything else.
- **`⊢` in Formal means `Assert` only** — printing uses `▷`; `⊢` must not be used for printing.

**Tool promise**: error messages must indicate "whether this is a conditional or a pattern" and use keywords in this file's style.

---

## Appendix A · Slot table (slot-name specification, values reference Standard)

> **Specified**: slot names are the minimal set prescribed by the constitution — the implementation must implement them all and may not delete them. **Non-specified**: values are Standard's reference values; an implementation may define different phrases for its own style, but **must not change slot semantics**. An implementation may add slot names. **Uncovered slots inherit Standard**.

| Slot name | Standard semantics |
|---|---|
| `create_name` | `Let ... be ...` |
| `create_const` | `Keep ... as ...` |
| `become` | `Let ... become ...` |
| `define_function` | `Let ... be a function` |
| `receive` | `of (...)` |
| `bestow` | `yielding ...` |
| `return_early` | `Yield ...` |
| `when` | `When ...:` |
| `otherwise` | `Otherwise:` |
| `otherwise_when` | `Otherwise when ...:` |
| `while` | `While ...:` |
| `for_range` | `For each ... from ... to ...:` |
| `for_each` | `For each ... in ...:` |
| `consider` | `Consider ...:` |
| `pattern_when` | `When ...:` |
| `pattern_default` | `When _:` |
| `field_of` | `...'s ...` |
| `index_at` | `... at ...` |
| `call` | `f(...)` |
| `closure` | `\|...\| ...` |
| `print` | `Say ...` |
| `fail` | `fail ...` |
| `ok` | `Ok(...)` |
| `err` | `Err(...)` |
| `propagate` | `?` |
| `attempt` | `Attempt: ... Upon failure ...:` |
| `paragraph` | `Paragraph:` |
| `defer_paragraph` | `Defer Paragraph:` |
| `compensate_paragraph` | `Compensate Paragraph:` |
| `commit_paragraph` | `Commit Paragraph:` |
| `upon_fail` | `Upon fail:` |
| `defer` | `Defer <sentence>` |
| `thread` | `thread doing:` |
| `channel` | `Conversation of ...` |
| `send` | `Say to ...: ...` |
| `hear_from` | `Hear from ...` |
| `await` | `Await ...` |
| `detach` | `Detach ...` |
| `cancel` | `Cancel ...` |
| `close` | `Close ...` |
| `choose` | `Choose:` |
| `on_branch` | `On ...:` |
| `use` | `use ...` |
| `public` | `public` |
| `shape` | `shape` |
| `kind` | `kind` |
| `class` | `class` |
| `promise` | `promise` |
| `resource` | `resource` |
| `some` | `some ...` |
| `where` | `where ...` |
| `implement` | `Implement ... for ...:` |
| `be_default` | `be default` |
| `nil` | `nil` |
| `true` | `true` |
| `false` | `false` |
| `and` | `and` |
| `or` | `or` |
| `not` | `not` |
| `checked_plus` | `+` |
| `wrapping_prefix` | `wrapping (...)` |
| `saturating_prefix` | `saturating (...)` |
| `before` | `... before` |
| `past` | `...'s past` |
| `pass` | `pass` |
| `assert` | `Assert ... is ...` |
| `lock` | `Lock ... as ...:` |
| `shared_box` | `SharedBox(...)` |
| `atomic` | `Atomic(...)` |
| `empty_map` | `Map()` |
| `map_at` | `... at ...` (returns `Option`) |
| `map_with` | `... with (... -> ...)` |
| `option_or` | `... or ...` |

**Structural parameters** (specified): `colons_for_block`, `parens_for_call`, `brackets_for_list`, `bar_for_closure`, `symbols_for_operators`, `braces_for_shape`.

---

## Appendix B · Overview of the three built-in styles

### Terse

**Structure**: all six parameters are `yes`.

**Vocabulary** (excerpt): `x := 42` (name creation), `x = 20` (continuation), `fn f(...) -> T:` (function), `if` (conditional), `for x in xs:` (loop), `match x:` (match), `p.x` (field), `xs[i]` (index), `say x` (print), `fail "m"` (failure), `?` (propagation), `⌀(...)` / `Ω(...)` (pure arithmetic), `∧ ∨ ¬` (logic), `∅` (empty), `x ←` / `x ⇐` (time recall), `import ...` (import), `struct` / `enum` / `class` / `trait` (types).

**Effects**: `does io` / `does fail` / `does wait` / `does foreign` / `does lock` — same words as Standard (effect words are not stylized).

### Standard

**Structure**: all six parameters are `yes`. **Vocabulary**: see the constitution body. **Effects**: see §8.

### Grand

**Structure**: all six parameters are `no`.


**Vocabulary** (excerpt): `Let ... be ...` (name creation), `Let ... henceforth be ...` (continuation), `Declare ... as a function, receiving ... bestowing ...` (function), `Should` (conditional), `Whilst` (loop), `Behold` (match), `the ... of ...` (field), `f given ...` (call), `Proclaim ...` (print), `Fail with ...` (failure), `, or fail` (propagation), `wrapping (...)` / `saturating (...)` (pure arithmetic), `and or not` (logic), `nothing` (empty), `form` / `kind` / `class` / `Vow` (types).

---

## Appendix C · Implementation-provided styles (formally recommended)

> **The Statutory and Formal styles in this appendix are formally recommended implementation-provided styles** — the constitution does not require an implementation to provide them, but **if an implementation declares support, it must implement them exactly as in this appendix** (slot names, structural parameters, semantic conventions, word for word). **Divine and Theatrical are optional styles with no specification definition** — an implementation may define them itself; the constitution does not constrain them.

### Statutory (mood axis · formally recommended)

**Usage**: `Style Statutory`; **structure same as Grand** (`colons_for_block = no`, `parens_for_call = no`, `brackets_for_list = no`, `bar_for_closure = no`, `symbols_for_operators = no`, `braces_for_shape = no`); **unlisted slots inherit Standard**.

**Character**: a legal-code register. It turns "description" into "obligation" — `SHALL` / `SHALL NOT` / `MAY`. **Cognate with the Explicit Law**: the "description" of `does io` becomes the "constraint" of `SHALL perform io` — **cost changes from description to obligation**.

**Slot table**:

| Slot | Statutory value |
|---|---|
| `create_name` | `There SHALL be a name ... whose value is ...` |
| `create_const` | `There SHALL forever be ... which is ...` |
| `become` | `The name ... SHALL henceforth denote ...` |
| `define_function` | `There SHALL be a function ... that ...` |
| `receive` | `taking ...` |
| `bestow` | `returning ...` |
| `return_early` | `The function SHALL return ...` |
| `when` | `Where ...` |
| `otherwise` | `Otherwise` |
| `otherwise_when` | `Where else ...` |
| `while` | `So long as ...` |
| `for_range` | `For every ... from ... unto ...` |
| `for_each` | `For every ... in ...` |
| `consider` | `In consideration of ...` |
| `pattern_when` | `Where it is ...` |
| `pattern_default` | `In every other case` |
| `field_of` | `the ... of ...` |
| `index_at` | `the ... at index ...` |
| `call` | `... invoked with ...` |
| `closure` | `a function that, given ..., does ...` |
| `print` | `The program SHALL display ...` |
| `fail` | `The function SHALL fail with ...` |
| `ok` | `There SHALL be ...` |
| `err` | `There SHALL be no ...` |
| `propagate` | `... SHALL propagate the failure thereof` |
| `attempt` | `Where an attempt is made: ... Upon failure ..., the following SHALL hold:` |
| `paragraph` | `The following SHALL be atomic` |
| `defer_paragraph` | `The following SHALL be atomic, and its delayed effects SHALL occur only upon success` |
| `compensate_paragraph` | `The following SHALL be atomic, and its effects SHALL be compensated upon failure` |
| `commit_paragraph` | `The following SHALL be committed immediately, with documented justification` |
| `upon_fail` | `Upon failure` |
| `defer` | `Deferred: ...` |
| `thread` | `There SHALL be a thread that does ...` |
| `channel` | `a channel of ...` |
| `send` | `The channel SHALL receive ...` |
| `hear_from` | `The channel SHALL yield ...` |
| `await` | `The program SHALL await ...` |
| `detach` | `The program SHALL release ...` |
| `cancel` | `The program SHALL revoke ...` |
| `close` | `The channel SHALL be sealed ...` |
| `choose` | `Where a choice is made:` |
| `on_branch` | `Upon ...:` |
| `use` | `The program SHALL use ...` |
| `public` | `The public interface SHALL include ...` |
| `shape` | `a form ... comprising ...` |
| `kind` | `a kind ... which is one of ...` |
| `class` | `a class ... having ...` |
| `promise` | `a covenant ... requiring ...` |
| `resource` | `a resource class ... having ...` |
| `some` | `some ...` |
| `where` | `where ...` |
| `implement` | `The covenant ... SHALL be fulfilled for ...:` |
| `be_default` | `SHALL be default` |
| `nil` | `no value` |
| `true` | `true` |
| `false` | `false` |
| `and` | `and` |
| `or` | `or` |
| `not` | `not` |
| `checked_plus` | `plus` (checked) |
| `wrapping_prefix` | `wrapping (...)` |
| `saturating_prefix` | `saturating (...)` |
| `before` | `the prior value of ...` |
| `past` | `the full chronicle of ...` |
| `pass` | `pass` |
| `assert` | `It SHALL hold that ...` |
| `lock` | `The following SHALL be performed under lock, as ...` |
| `shared_box` | `SharedBox carrying ...` |
| `atomic` | `Atomic carrying ...` |
| `empty_map` | `an empty Map` |
| `map_at` | `the ... at ...` |
| `map_with` | `... with ... mapped to ...` |
| `option_or` | `... or ...` |

**Effect slots — constraining the Explicit Law**: in Statutory, `does io` is written `SHALL perform io`; `does fail` is written `SHALL fail`; a pure function is written `SHALL NOT perform io` / `SHALL NOT fail`. **Cost changes from description to constraint**.

**Example**:

```
Style Statutory

The program SHALL use std.text.
The program SHALL use std.map.
The program SHALL use std.option.

There SHALL be a function count_words that, taking (block: text), returning Map<text, i32>, SHALL fail.
    There SHALL be a name words whose value is split invoked with block.
    There SHALL be a name counts whose value is an empty Map.
    For every w in words:
        There SHALL be a name prev whose value is (the counts at w) or 0.
        The name counts SHALL henceforth denote counts with w mapped to wrapping (prev plus 1).
    The function SHALL return counts.

There SHALL be a function main that, returning unit, SHALL perform io and SHALL fail.
    There SHALL be a name block whose value is "the quick brown fox the fox".
    There SHALL be a name counts whose value is count_words invoked with block SHALL propagate the failure thereof.
    For every pair of w and c in counts:
        The program SHALL display w and ": " and c.
```

### Formal (mathematical-symbol axis · formally recommended)

**Usage**: `Style Formal`; **structure same as Terse** (all six parameters `yes`); **unlisted slots inherit Standard**.

**Character**: a mathematical register. `≜`, `≔`, `≡`, `⊢`, `←`, `⇐`, `λ`, `∀`, `∈`, `▷` — **a home for `promise` / `Assert` / type theory**. **Terse uses programming symbols (`:=`, `->`), Formal uses mathematical symbols (`≜`, `≔`, `≡`, `⊢`, `←`, `⇐`)** — two symbol axes, no conflict.

**Slot table**:

| Slot | Formal value |
|---|---|
| `create_name` | `x ≜ 42` |
| `create_const` | `N ≡ 100` |
| `become` | `x ≔ 20` |
| `define_function` | `f : (a: i32, b: i32) → i32` then `f(a, b) ≡ ...` |
| `receive` | `(...)` |
| `bestow` | `→ ...` |
| `return_early` | `⇥ ...` |
| `when` | `if ...:` |
| `otherwise` | `else:` |
| `otherwise_when` | `elif ...:` |
| `while` | `while ...:` |
| `for_range` | `∀ i ∈ [a, b) : ...` |
| `for_each` | `∀ x ∈ xs : ...` |
| `consider` | `case x of` |
| `pattern_when` | `... ↦ ...` |
| `pattern_default` | `_ ↦ ...` |
| `field_of` | `p.x` |
| `index_at` | `xs[i]` |
| `call` | `f(a, b)` |
| `closure` | `λx. x + 1` |
| `print` | `▷ ...` |
| `fail` | `⊥ "m"` |
| `ok` | `⊤ ...` |
| `err` | `⊥ ...` |
| `propagate` | `?` |
| `attempt` | `try: ... catch e:` |
| `paragraph` | `{ ... }` (or indentation) |
| `defer_paragraph` | `defer: ...` |
| `compensate_paragraph` | `compensate: ...` |
| `commit_paragraph` | `commit: ...` |
| `upon_fail` | `on fail ...:` |
| `defer` | `defer <sentence>` |
| `thread` | `thread: ...` |
| `channel` | `chan T` |
| `send` | `send c v` |
| `hear_from` | `recv c` |
| `await` | `await t` |
| `detach` | `detach t` |
| `cancel` | `cancel t` |
| `close` | `close c` |
| `choose` | `choose:` |
| `on_branch` | `on ...:` |
| `use` | `import ...` |
| `public` | `pub` |
| `shape` | `struct` |
| `kind` | `enum` |
| `class` | `class` |
| `promise` | `trait` |
| `resource` | `resource class` |
| `some` | `λ f<T>(x: T) → T:` |
| `where` | `λ f<T : O>(a: T) → T:` |
| `implement` | `impl T for C:` |
| `be_default` | `= default` |
| `nil` | `∅` |
| `true` | `⊤` |
| `false` | `⊥` |
| `and` | `∧` |
| `or` | `∨` |
| `not` | `¬` |
| `wrapping_prefix` | `⌀(...)` |
| `saturating_prefix` | `Ω(...)` |
| `before` | `x ←` |
| `past` | `x ⇐` |
| `pass` | `pass` |
| `assert` | `⊢ ... ≡ ...` |
| `lock` | `lock s as v:` |
| `shared_box` | `SharedBox(...)` |
| `atomic` | `Atomic(...)` |
| `empty_map` | `Map()` |
| `map_at` | `m at k` (returns `Option`) |
| `map_with` | `m with (k ↦ v)` |
| `option_or` | `... or ...` |

**Formal's symbol discipline**:

- **`≜`** (defined as) — **name creation only** (`create_name`). Association: "defined as" = creating a new name.
- **`≔`** (set to) — **continuation only** (`become`). Association: "set to" = updating the current name.
- **`≡`** (identity) — **constant definition** (`create_const`) **and `Assert` only**. Association: "identical to" = forever equal to this value / asserting identity.
- **`⊢`** (assertion) — **`Assert` only**. Association: "derived from premises" = assertion.
- **`▷`** (output) — **`print` only**. Association: "direction points outward" = output.
- **`⊥`** — **dual use**: `fail` (followed by a string) and `false` (standalone). Disambiguated by context.
- **`⊤`** — **dual use**: `ok` (followed by a value) and `true` (standalone). Disambiguated by context.
- **`←` / `⇐`** — **semantically identical to Terse** (`before` / `past`). **Formal's name creation and continuation do not use `←`** — in Formal, `←` means **`before` only**.
- **Formal uses no emoji and no invented symbols without association** — `thread`, `channel`, `choose`, `case ... of`, etc. keep short words (inherited from Standard) — **Formal is a symbol axis, not an emoji axis**.

**Example**:

```
Style Formal

import std.text
import std.map
import std.option

count_words : (block: text) → Map<text, i32> does fail
count_words(block) ≡
    words ≜ split(block)
    counts ≜ Map()
    ∀ w ∈ words :
        prev ≜ (counts at w) or 0
        counts ≔ counts with (w ↦ ⌀(prev + 1))
    counts

main : () → unit does io, does fail
main() ≡
    block ≜ "the quick brown fox the fox"
    counts ≜ count_words(block)?
    ∀ (w, c) ∈ counts :
        ▷ w ∧ ": " ∧ c
```

**Reading**: `≜` creates a name; `≔` continues; `≡` constant / definition body; `∀ ... ∈ ...` iteration; `λx.` closure; `▷` print; `⊤` / `⊥` true / false; `⌀` wrapping; `←` / `⇐` time recall (same as Terse).

### Optional styles without specification definition (examples)

#### Divine (same axis · implementation optional)

**Usage**: `Style Divine`; **structure same as Grand**; **unlisted slots inherit Grand**.

**Slot excerpt**: `Anoint ... as ...`, `Ordain ... as ...`, `... transfigure into ...`, `Let ... be a sacred rite`, `receiving ...`, `bestowing ...`, `Should the heavens decree ...`, `Until the stars turn ...`, `Pilgrimage from ... unto ...`, `For every ... within ...`, `Contemplate ...`, `Should it be ...`, `In all other fates`, `the ... of ...`, `... given ...`, `Proclaim to the heavens ...`, `Abandon hope, crying ...`, `Blessed ...` / `Cursed ...`, `Sanctum`, `summoned spirit which does ...`, `Vessel of ...`, `Offer to ... with ...`, `Await word from ...`, `the void`, `vessel` / `order` / `covenant`, `... with ... mapped to ...`.

#### Theatrical (same axis · implementation optional)

**Usage**: `Style Theatrical`; **structure same as Standard**; **unlisted slots inherit Standard**.

**Slot excerpt**: `Cast ... as ...`, `Declare forever ... as ...`, `... recast as ...`, `Let ... be a scene`, `playing ...`, `delivering ...`, `Exit with ...`, `When the scene calls for ...:`, `Elsewhere:`, `So long as ...:`, `From ... to ...:`, `For every ... in ...:`, `Behold ...:`, `Upon ...:`, `In any other scene:`, `Declare ...`, `Exit stage left, crying ...`, `Curtain(...)` / `Flop(...)`, `Act:`, `player which does:`, `Cue line of ...`, `Cue ... with ...`, `Wait for cue from ...`, `empty stage`, `staging` / `role` / `company` / `contract`.

---

## Appendix D · Same example in five styles (built-in + same axis)

The same program, five dialects. **Semantics are identical**.

### Terse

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

### Standard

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

### Grand

```
Style Grand

use std.text
use std.map
use std.option

Let count_words be a function receiving block of kind text, bestowing Map of text and i32, does fail
    Let words be split given block
    Let counts be Map
    For every w within words
        Let prev be (counts at w) or 0
        Let counts henceforth be counts with w mapped to wrapping (prev plus 1)
    counts

Let main be a function bestowing nothing, does io and does fail
    Let block be "the quick brown fox the fox"
    Let counts be count_words given block, or fail
    For every pair of w and c within counts
        Proclaim w and ": " and c
```

### Divine (same axis · implementation optional)

```
Style Divine

use std.text
use std.map
use std.option

Let count_words be a sacred rite receiving block of kind text, bestowing Map of text and i32, does fail
    Anoint words as split given block
    Anoint counts as Map
    For every w within words
        Anoint prev as (counts at w) or 0
        Let counts transfigure into counts with w mapped to wrapping (prev plus 1)
    counts

Let main be a sacred rite bestowing nothing, does io and does fail
    Anoint block as "the quick brown fox the fox"
    Anoint counts as count_words given block, or fail
    For every pair of w and c within counts
        Proclaim to the heavens w and ": " and c
```

### Theatrical (same axis · implementation optional)

```
Style Theatrical

use std.text
use std.map
use std.option

Let count_words be a scene playing (block: text), delivering Map<text, i32>, does fail:
    Cast words as split(block)
    Cast counts as Map()
    For every w in words:
        Cast prev as (counts at w) or 0
        Let counts recast as counts with (w -> wrapping (prev + 1))
    counts

Let main be a scene delivering nothing, does io, does fail:
    Cast block as "the quick brown fox the fox"
    Cast counts as count_words(block)?
    For every (w, c) in counts:
        Declare w and ": " and c
```

**Examples for the orthogonal-axis styles (Statutory / Formal) are in Appendix C**.

---

## Appendix E · Transaction × function × resource interaction table

| Scenario | Rollback? | Compile rule |
|---|---|---|
| `Let x become v` inside a `Paragraph` | Yes | Pure operation |
| Calling a `does io` function inside a `Paragraph` | — | **Compile error**; must use `Compensate` |
| Calling a `does foreign` function inside a `Paragraph` | — | **Compile error**; must use `Compensate` |
| Calling a `does wait` function inside a `Paragraph` | — | **Compile error**; must use `Compensate` |
| Calling a `does lock` function inside a `Paragraph` | — | **Compile error**; must use `Compensate` |
| Checked arithmetic (`+`, `-`, `*`, `/`, `%`) inside a `Paragraph` | That `fail` rolls back the current paragraph and propagates outward | Allowed; the calling function must `does fail` |
| `xs at i` (checked) inside a `Paragraph` | Out-of-bounds `fail` rolls back the current paragraph and propagates outward | Same as above; must `does fail` |
| Moving a `resource` inside a `Paragraph` | **No rollback** | **Compile error**; a `resource` may be moved only in a `Compensate` paragraph or outside paragraphs |
| `Defer Say` inside a `Defer Paragraph` | Speaks only after commit | Does not run on failure |
| `resource` move inside a `Compensate Paragraph` | No rollback | Must use `Upon fail:` manual compensation |
| `fail` inside an `Attempt` | Rolls back to the `Attempt` entry point | Caught, then `Upon failure` runs |
| `?` inside an `Attempt` | Rolls back to the `Attempt` entry point | **No outer `does fail` needed** |
| `resource` move inside an `Attempt` | No rollback | Must use `Upon failure` manual compensation |
| `Let x become` inside a `Consider` | Belongs to the current paragraph | Not a transaction boundary |
| Function call | A function is not a transaction boundary | The caller's `Paragraph` overrides the callee |
| `Let v become` inside a `Lock` block | **No rollback** | Explicit cost; `does lock` |
| `?` propagation | Rolls back the current paragraph | The caller must `does fail`, unless inside an `Attempt` |
| `Commit Paragraph` | Detached from the parent transaction | Committed immediately; must be documented |
| Block expression (`Let x be:` followed by a block) | Yes (same as `Paragraph`) | Must not `does io` / `does foreign` / `does wait` / `does lock` |

---

## Appendix F · Standard library construction list (minimal set)

| Module | Constructions |
|---|---|
| `std.io` | `Say`, `Hear`, `read_file`, `write_file` |
| `std.text` | `split`, `join`, `trim`, `format` |
| `std.list` | `List`, `map`, `filter`, `reduce` |
| `std.map` | `Map`, `Map()`, `m at k`, `m with (k -> v)`, `m has k` |
| `std.result` | `Result`, `Ok`, `Err` |
| `std.option` | `Option`, `Some`, `None`, `option or default` |
| `std.thread` | `thread`, `Conversation`, `Broadcast`, `Pool`, `Await`, `Detach`, `Cancel`, `Close`, `Say to`, `Hear from`, `HearResult`, `Got`, `End`, `Timeout`, `DEFAULT_CHANNEL_CAPACITY` |
| `std.time` | `Instant`, `Duration`, `Sleep` |
| `std.random` | `random` |
| `std.shared` | `SharedBox`, `Atomic` |
| `std.foreign` | `foreign` declaration |

**Semantic conventions**:

- `m at k` returns `Option<V>`; returns `None` when `k` is absent.
- `xs at i` (`xs: [T]`) — checked: out of bounds `fail`.
- `option or default`: `Some(v) or d` returns `v`; `None or d` returns `d`.
- `m with (k -> v)`: returns a new map, with key `k` mapped to `v`.
- `For each v in c:` (`c: Conversation<T>`) reads blocks until `Close(c)`.
- `Conversation of T` defaults to `bounded(DEFAULT_CHANNEL_CAPACITY)`; `DEFAULT_CHANNEL_CAPACITY = 64`.
- `Hear from c` returns `HearResult<T>` — `Got(T)` / `End` / `Timeout` (the `within` variant).
- `Say to` / `Hear from` belong to `std.thread`; `Say` / `Hear` belong to `std.io` — **different slots**.
- `File.new(path)` constructs a `File`; `File.close(file)` closes it.

**Terse / Formal cross-mapping**: `∧ ∨ ¬` → `and or not`; `⌀(...)` → `wrapping (...)`; `Ω(...)` → `saturating (...)`; `∅` → `nil`; `←` → `before`; `⇐` → `past`; `▷` → `Say` (Formal); `⊥` → `fail` (Formal, when followed by a string); `≜` → `Let ... be` (Formal); `≔` → `become` (Formal); `≡` → `Keep ... as` (Formal constant) / `Assert` (Formal).

---

## Appendix G · One example: a safe transfer (Standard)

```
Let Bank be a resource class, having:
    Let balance be 0
    Let new be a function of (initial: i32), yielding Bank:
        Bank { balance: initial }

Let transfer be a function of (from: Bank, to: Bank, amount: i32),
    yielding unit, does fail:
    Defer Paragraph:
        When amount < 0:
            fail "negative amount"
        Let from's balance become wrapping (from's balance - amount)
        Let to's balance become wrapping (to's balance + amount)
        Defer Say "transferred " and amount
```

**Terse version**:

```
Style Terse

resource class Bank:
    balance := 0
    fn new(initial: i32) -> Bank:
        Bank { balance: initial }

fn transfer(from: Bank, to: Bank, amount: i32) -> unit, does fail:
    defer:
        if amount < 0:
            fail "negative amount"
        from.balance = ⌀(from.balance - amount)
        to.balance = ⌀(to.balance + amount)
        defer say "transferred " ∧ amount
```

**Statutory version (legal register — turning cost into constraint)**:

```
Style Statutory

There SHALL be a resource class Bank having:
    There SHALL be a name balance whose value is 0.
    There SHALL be a function new taking (initial: i32) returning Bank:
        Bank whose balance is initial.

There SHALL be a function transfer taking (from: Bank, to: Bank, amount: i32) returning unit that SHALL fail.
    The following SHALL be atomic, and its delayed effects SHALL occur only upon success:
        Where amount is less than 0:
            The function SHALL fail with "negative amount".
        The name balance of from SHALL henceforth denote wrapping (the balance of from minus amount).
        The name balance of to SHALL henceforth denote wrapping (the balance of to plus amount).
        The program SHALL display "transferred " and amount only upon success.
```

**Formal version**:

```
Style Formal

resource class Bank:
    balance ≡ 0
    new : (initial: i32) → Bank
    new(initial) ≡ Bank { balance: initial }

transfer : (from: Bank, to: Bank, amount: i32) → unit does fail
transfer(from, to, amount) ≡
    defer:
        if amount < 0:
            ⊥ "negative amount"
        from.balance ≔ ⌀(from.balance - amount)
        to.balance ≔ ⌀(to.balance + amount)
        defer ▷ "transferred " ∧ amount
```

---

## Appendix H · One example: conversational concurrency (Standard)

```
use std.thread

Let main be a function yielding unit, does io, does wait:
    Let c be a Conversation of i32

    Let producer be a thread doing:
        For each i from 0 to 5:
            Say to c: i
        Close c

    For each v in c:
        Say "got " and v

    Await producer
```

---

## Epilogue

The rules of Aria end here.

- **Names as time**: do not change a value; continue the name; `past` can look back; `become` never escapes.
- **Paragraphs as transactions**: do not jump somewhere; the whole paragraph rolls back; `fail` is a rewind; world affairs are honestly declared to be out of control.
- **Effects as speech**: what is not said is not done; the cost is written on the surface — including arithmetic overflow and divide-by-zero.
- **Failure in two parts**: `does fail` propagates failure; `Result<T, E>` treats failure as a value; the two are not mixed.
- **Styling as declarable variety**: three styles are **built-in** (the constitution, the written-elegance axis); more styles are **provided by the implementation** — **users cannot define, modify, or override them**.
- **Orthogonal axes formalized**: the three built-in styles are one written-elegance axis; **an implementation may provide orthogonal axes** — **Statutory** (mood axis, turning cost from description into obligation), **Formal** (mathematical-symbol axis, a home for `promise` / `Assert`) — **Appendix C of the constitution gives the formal definitions**; if an implementation declares support, it must implement them fully. **Plain was rejected** (it easily violates The One Law).
- **Symbols have association**: Terse / Formal symbols must be **mathematical-standard or have pictographic association**; emoji and invented symbols do not enter the constitution; **the same symbol has consistent semantics across styles** (`?` means propagation only; `←` / `⇐` mean before / past only; `≡` / `≜` / `≔` / `⊢` / `▷` each play their own role).
- **Ecological boundaries are clear**: **cross-compiler interoperation is guaranteed only for the three built-in styles + Statutory / Formal** (the latter have specification definitions); styles without specification definitions (Divine / Theatrical) are not guaranteed cross-compiler.
- **The One Law is not broken**: within a style there is The One Law; between styles there is unity; one IR, one semantics.

Aria speaks prose — as terse as a telegram (Terse), as natural as prose (Standard), as noble as a declaration (Grand), as a prayer to the gods (Divine), as a stage performance (Theatrical), as a legal covenant (Statutory), or as a mathematical proof (Formal). **The voices may be many, the axes may be many; there can be only one lawgiver, and one set of semantics**.
