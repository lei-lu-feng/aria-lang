# Aria

[English](./README.en.md) | 中文

> 一门以散文之形、事务之骨、效应之言语立身的语言。

> [!WARNING]
> **状态：仅有规范（specification），尚无实现。** 目前没有编译器或解释器，本仓库是语言设计作品，欢迎对规范本身提出反馈。

- **当前版本**：v1.03（正交风格轴正式化）
- **开发状态**：规范设计阶段，尚未实现编译器 / 解释器。

## 这是什么

Aria 是一门正在设计中的编程语言。它的规矩由三条律立起：

- **一律**：同一件事只有一种写法，语言不提供同义构造，不设"另一条路"。
- **显律**：一切代价写在字面上——时间、事务、效应、资源、锁，皆不隐于幕后；算术的溢出与除零是否可能，写在签名上。
- **诚律**：语言不假装能管世界。世界的事，Aria 明说管不住，也不假装管得住。

三律之下，立三条信念：

- **名字即时间**：名非盒，乃线。`become` 续写，`past` 回忆。
- **段落即事务**：段若成，全成；段若败，全败。`fail` 不是跳转，是回滚。
- **效应即言语**：函数所说所做，写在签名上。说 `does io` 才能说话；说 `does fail` 才能失败。不说不做。

## 为什么做 Aria

Aria 想验证一个想法：把"代价写在明面上""段落像事务一样回滚""函数行为写进签名"这些规则拧成一门完整语言，写起来会是什么感觉。目前它是纸面设计，实现留待后续。

## 示例：同一程序，两种风格

风格只改词汇与符号，不改语义；不同风格产生完全相同的中间表示。下面是同一个词频统计程序的两种方言。更多风格见 [全风格示例](./examples/count_words.md)。

**Standard（自然如散文）**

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

**Terse（简练如电报）**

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

更多风格（Grand、Divine、Theatrical、Statutory、Formal）与完整对照见宪法附录丁、附录丙。

## 文档

完整语言规范（宪法 v1.03）提供中英双语：

- 中文：[docs/aria-constitution-v1.03.zh.md](./docs/aria-constitution-v1.03.zh.md)
- English：[docs/aria-constitution-v1.03.en.md](./docs/aria-constitution-v1.03.en.md)

内容涵盖：风格系统（内置 Terse / Standard / Grand，及实现提供的 Statutory / Formal 等正交轴风格）、字与词、句式、类型系统、时间线、事务语义、效应、并发通道、内存模型、标准库，以及槽位表、同例对照、事务交互表等附录。

## 目录结构

```
aria-lang/
├── README.md                        # 项目简介（中文）
├── README.en.md                    # Project intro (English)
├── CONTRIBUTING.md                 # 贡献指南与反馈方式
├── LICENSE                          # MIT License
├── examples/
│   └── count_words.md               # 同一程序的全部风格示例
└── docs/
    ├── aria-constitution-v1.03.zh.md  # 完整宪法 v1.03（中文）
    └── aria-constitution-v1.03.en.md    # Constitution v1.03 (English)
```

## 版本说明

- **v1.03**：正交风格轴正式化。Statutory（语气轴）与 Formal（数学符号轴）成为实现提供的正式风格；Plain 被否决（易违反一律）；Formal 符号 bug 修复；生态边界明确。
- **小修订**：0.01 步进（v1.04、…），不动语义骨架。
- **大修订**：1.0 步进（v2.0、…），可改语义骨架。
- **实验性**：以 `a` 后缀标记，不承诺向后兼容。

## License

Released under the [MIT License](./LICENSE).
