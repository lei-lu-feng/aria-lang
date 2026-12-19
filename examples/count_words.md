# 全风格示例 · Count Words

> 同一个词频统计程序，七种风格。风格只改词汇与符号，**语义完全相同**，最终编译为同一份中间表示（IR）。
>
> The same word-frequency program in seven styles. A style changes only vocabulary and symbols; **the semantics are identical**, and all compile to the same intermediate representation (IR).

程序行为：读取一段文本，按空白切分成词，统计每个词出现的次数，最后逐行打印 `词: 次数`。

Program behavior: take a block of text, split it into words, count how often each word appears, and print each `word: count` on its own line.

输入固定为：`the quick brown fox the fox`

The fixed input is: `the quick brown fox the fox`

---

## 1. Terse（简练如电报 / Terse, as a telegram）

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

## 2. Standard（自然如散文 / Standard, as prose）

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

## 3. Grand（高贵如宣言 / Grand, as a declaration）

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

## 4. Divine（向众神祈祷 / Divine, as a prayer to the gods）

> 可选风格，无规范定义。以下写法参照宪法附录丙的槽位节选推导；未覆盖的槽位继承 Grand。
> Optional style with no specification definition. The writing below follows the slot excerpt in Appendix C; uncovered slots inherit Grand.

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

## 5. Theatrical（如戏剧登台 / Theatrical, as a stage play）

> 可选风格，无规范定义。以下写法参照宪法附录丙的槽位节选推导；未覆盖的槽位继承 Standard。
> Optional style with no specification definition. The writing below follows the slot excerpt in Appendix C; uncovered slots inherit Standard.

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

## 6. Statutory（如法规立约 / Statutory, as a legal covenant）

> 实现提供的正式风格（语气轴）。宪法附录丙给出完整槽位定义；实现若声明支持，必须完整实现。
> Formally recommended implementation-provided style (mood axis). Appendix C gives the full slot definition; if an implementation declares support, it must implement it fully.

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

## 7. Formal（如数学证明 / Formal, as a mathematical proof）

> 实现提供的正式风格（数学符号轴）。宪法附录丙给出完整槽位定义与符号纪律。
> Formally recommended implementation-provided style (mathematical-symbol axis). Appendix C gives the full slot definition and symbol discipline.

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

---

## 风格分类 / Style classification

| 风格 Style | 类别 Category | 规范出处 Specification |
|---|---|---|
| Terse | 内置风格 Built-in | 宪法正文 Constitution body |
| Standard | 内置风格 Built-in | 宪法正文 Constitution body |
| Grand | 内置风格 Built-in | 宪法正文 Constitution body |
| Statutory | 正交轴（语气）正交 axis (mood) | 附录丙 Appendix C |
| Formal | 正交轴（数学符号）orthogonal axis (math symbols) | 附录丙 Appendix C |
| Divine | 可选，无规范定义 Optional, unspecified | 附录丙 Appendix C |
| Theatrical | 可选，无规范定义 Optional, unspecified | 附录丙 Appendix C |

## 备注 / Notes

- 各风格的**语义、类型、事务与效应规则完全一致**；差异只在词汇、符号与句式。
- 效应词（`does io` / `does fail` / `does wait` / `does foreign` / `does lock`）在所有风格中保持一致，不被风格化。
- 若某条 Divine / Theatrical 写法在规范中未完全规定，以宪法附录丙的槽位表与继承规则为准。
- The **semantics, types, transaction and effect rules are identical** across styles; differences lie only in vocabulary, symbols, and sentence form.
- Effect words (`does io` / `does fail` / `does wait` / `does foreign` / `does lock`) stay consistent across all styles and are not stylized.
- Where a Divine / Theatrical writing is not fully specified, the slot table and inheritance rules in Appendix C take precedence.
