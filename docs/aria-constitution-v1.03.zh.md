# Aria 宪法

*一门以散文之形、事务之骨、效应之言语立身的语言*

**v1.03 —— 正交风格轴正式化**

---

## 版本

- **v1.0** —— 规范冻结版。
- **v1.01** —— Terse 采纳 `∧∨¬`、`⌀Ω`、`∅`、`←⇐`；符号选择原则；`?` 跨风格一致。
- **v1.02a** —— 实验性分支：引入正交风格轴（Statutory / Formal / Plain）。
- **v1.03** —— **正式版**：正交轴正式化。**Statutory（语气轴）与 Formal（数学符号轴）成为实现提供的正式风格**；**Plain 被删除**（易违反一律，实验期否决）；Formal 三个符号 bug 修复；生态边界明确。**无 `a` 后缀，语义承诺稳定**。
- **小修订** —— 0.01 步进（v1.04、…）；不动语义骨架。
- **大修订** —— 1.0 步进（v2.0、…）；可改语义骨架。
- **实验性** —— 以 `a` 后缀标记；**不承诺向后兼容**。

---

## 序 · 三律

Aria 的一切规矩，皆出于三条律。

**一律**——同一件事只有一种写法。语言不提供同义构造，不设"另一条路"。

**显律**——一切代价写在字面上：时间、事务、效应、资源、锁，皆不隐于幕后。算术的代价亦然——溢出与除零是否可能，写在签名上。

**诚律**——语言不假装能管世界。世界的事，Aria 明说管不住，也不假装管得住。

三律之下，立三条信念：

- **名字即时间**：名非盒，乃线。`become` 续写，`past` 回忆。
- **段落即事务**：段若成，全成；段若败，全败。`fail` 不是跳转，是回滚。
- **效应即言语**：函数所说所做，写在签名上。说 `does io` 才能说话；说 `does fail` 才能失败。不说不做。

---

## 一 · 风格

Aria 的书写方言称为**风格**。风格只改词汇与符号，不改语义；风格只改书写，不改骨架。

**风格的来源只有两个**：**宪法**（内置三风格）与**实现**（编译器提供）。**用户不可定义风格**。

### 1.1 风格是文件级声明

文件第一行非注释行，以 `Style` 声明本文件风格：

```
Style Standard

# 本文件以 Standard 书写
```

不写 `Style` 者，默认为 `Standard`。**风格只可声明于文件头**——一个文件，一种方言；中途不可换。

### 1.2 内置三风格（宪法规定）

| 风格 | 性格 | 符号 | 文字 | 轴 |
|---|---|---|---|---|
| **Terse** | 简练如电报 | 多 | 少 | 书面典雅度 |
| **Standard** | 自然如散文 | 适中 | 适中 | 书面典雅度 |
| **Grand** | 典雅如宣言 | 近乎无 | 尽用文字 | 书面典雅度 |

`Style Terse` / `Style Standard` / `Style Grand` —— 无 `of`，因为宪法直接赋予。

**内置三风格沿书面典雅度轴分布**——更简、更中、更雅。**它是一条轴，不是一个空间**。

### 1.3 实现提供的风格

宪法规定三风格为**最小集**；实现**可以**提供更多风格。实现提供的风格**必须注册于编译器的风格表**，使用者以 `Style <Name>` 声明：

```
Style Statutory

# Statutory 为实现提供的正式风格；编译器必须识别该名字
```

- 若 `<Name>` 未注册，**编译错误**。
- 实现提供的风格**语义与内置风格完全等价**——同一 IR，同一行为，同一类型系统，同一回滚语义。
- 实现**不得**提供与内置风格同名的风格；实现提供风格名不得以 `Terse` / `Standard` / `Grand` 为前缀或以宪法保留名命名。
- 实现**不得**提供具有"用户可扩展"性质的风格机制——风格表在编译开始前固定，用户不可注册、不可修改、不可覆盖。
- **Aria 不提供"用户定义风格"的语法**。没有 `Let X be a style:`，没有 `style` 关键字，没有风格模块导出。

**正交轴原则**：内置三风格是**一条轴**（书面典雅度）。**实现可以提供正交轴上的风格**——例如**语气轴**（Statutory，义务 vs 描述）、**数学符号轴**（Formal，数学记号）。**同轴风格不加**（更简 / 更雅的冗余）；**正交轴风格可加**（填补空缺）。

**实现提供风格与轴的关系**：

| 示例风格 | 轴 | 补充什么 | 地位 |
|---|---|---|---|
| **Divine** | 书面典雅度（同轴） | 神谕 / 祷文——同轴更雅 | 实现可选 |
| **Theatrical** | 书面典雅度（同轴） | 戏剧 / 舞台——同轴更戏 | 实现可选 |
| **Statutory** | **语气轴**（正交） | 义务 / 禁止 / 许可——**代价从描述变成约束** | **正式推荐** |
| **Formal** | **符号轴**（正交） | 数学记号——**给 `promise` / `Assert` 之家** | **正式推荐** |

**Statutory 与 Formal 是本规范附录丙给出的两个正式正交轴风格**——它们**不是宪法内置**，但**宪法以附录形式给出规范定义**（槽位表、示例、语义约定）。实现**可以提供**它们；实现若提供，**必须完整按附录丙实现**。

**Plain 风格被否决**：口语体（`set x to` / `change x to`）在 v1.02a 中作为实验性候选被否决——**理由**：它与 Standard 的 `Let x be` / `Let x become` 只有词汇差异，没有增加新维度；且口语词汇容易生同义词，违反"一律"。**Plain 不进入任何版本的 Aria**。

### 1.4 一律在语义层，不在语法层

- **风格之内一律**：每个风格内部，同一概念只有一种写法。
- **风格之间统一**：所有风格产生**完全相同的中间表示**（IR）；后端只认 IR，不认方言。
- **跨文件互操作**：Terse 文件可调用 Grand 文件的函数；Divine 文件可调用 Theatrical 文件的函数；**Statutory 文件可调用 Formal 文件的函数**。**类型、模块、承诺皆跨风格一致**。

**跨编译器互操作的边界**：**跨文件互操作仅保证内置三风格（Terse / Standard / Grand）**——它们跨任何符合本宪法的编译器均可互操作。**实现提供的风格（Divine、Theatrical、Statutory、Formal 等）跨编译器互操作不保证**——只有当两个编译器都注册了同名同定义的风格时，跨风格调用才成立。**此边界是显律的延伸**：代价（跨编译器可能不互操作）写在字面上。

**Statutory 与 Formal 的互操作承诺**：由于附录丙给出了 Statutory 与 Formal 的**规范定义**，**任何声明支持这两个风格的编译器必须完整实现它们**——因此**Statutory 与 Formal 之间的跨编译器互操作成立**（前提是双方都声明支持）。Divine / Theatrical 等无规范定义的风格，跨编译器不保证。

风格不是"自由选择用哪种写法"——而是**整份文件选择一种书写方言**。这叫"可声明的多样"。

### 1.5 槽位与结构参数

风格由两部分组成——这是**实现内部**的构造，不是用户接口。

**槽位名的规范最小集**：宪法规定**存在哪些槽位名**以及每个槽位名的**默认语义**（见附录甲）。槽位名是**规范的**——实现必须全部实现，不得删除。槽位**取值**是**Standard 参考**——实现为自己的风格可以定义不同词组。实现**可以增补**槽位名，但增补的槽位名不是宪法的一部分。

**结构参数**（六个 boolean，宪法规范，实现不可改变其语义）：

| 参数 | 意 | Terse | Standard | Grand |
|---|---|---|---|---|
| `colons_for_block` | 冒号标记块 | yes | yes | no |
| `parens_for_call` | 括号调用 | yes | yes | no |
| `brackets_for_list` | 方括号列表 | yes | yes | no |
| `bar_for_closure` | 竖线闭包 | yes | yes | no |
| `symbols_for_operators` | 符号运算 | yes | yes | no |
| `braces_for_shape` | 大括号形状 | yes | yes | no |

**Standard 的 `symbols_for_operators` 为 `yes`**——Standard 使用符号 `+` `-` `*` `/` `%` `==` `!=` `<` `<=` `>` `>=`。文字形式（`plus` `minus` 等）只在 `symbols_for_operators = no` 的风格中出现（Grand、Divine、Statutory）。

**逻辑词**是风格例外，不属 `symbols_for_operators`：**Terse / Formal 用 `∧ ∨ ¬`**；Standard / Grand / Statutory 用 `and / or / not`。

**`⌀(...)` / `Ω(...)` 的括号是语法要求**（Terse / Formal）；`wrapping (...)` / `saturating (...)` 的括号是语法要求（Standard / Grand / Statutory）——**不受 `parens_for_call` 影响**。

### 1.6 符号选择原则

风格中的**符号槽位**（尤其是 Terse、Formal 与实现提供的符号化风格），符号选择以**通用联想**为准。此原则是**对宪法（Terse）与实现提供风格的规范**——不是新特性，而是风格词汇选择的准绳。

**优先的标准符号**：

- **数学标准**：`∧ ∨ ¬`（逻辑）、`∅`（空集）、`∀`（全称）、`∈`（属于）、`⌀`（直径 / 环绕——表 wrapping）、`Ω`（终点——表 saturating）、`←` / `⇐`（指向过去——表 before / past）、`→`（指向将来——表返回 / 后继）、`≡`（恒等——表常量 / Assert）、`⊢`（断言——表 Assert）、`≜`（定义为——表造名）、`≔`（设置为——表续写）、`λ`（抽象）、`▷`（输出——表打印）。
- **象形联想**：`:=`（定义）、`->`（连接——表模式分支）。

**禁止**：

- **emoji** 与 **无联想的生造符号**不进入宪法，实现提供风格也不应采用。例：`⚡` 表 fail、`🔒` 表 lock、`⇉` 表 thread、`⇄` 表 channel、`⑂` 表 choose、`▸` 表 pattern、`:≡` 表常量、`⊢` 表打印（联想错位）。
- **跨风格符号冲突**。**同一符号在不同风格中不得有不同语义**：
  - `?` 在所有风格中**只表传播**（`propagate`）；条件用 `if`（Terse / Formal）或 `When`（Standard）/ `Should`（Grand）/ `Where`（Statutory）。
  - `|` 在 Standard / Terse / Formal 中**只表闭包**；Grand / Divine / Statutory 的闭包用 `given ...` / `a function that, given ...`。
  - `:` 在所有风格中**只表类型标注、块引导、映射键值**。
  - `←` 在 Terse 与 Formal 中**只表 `before`（后缀，读前一段值）**；`⇐` **只表 `past`**。**Formal 的造名与续写分别用 `≜` 与 `≔`，不用 `←`**——`←` 与 `⇐` 在 Terse 与 Formal 中语义完全一致。
  - `≡` 在 Formal 中**只表常量定义与 Assert**；`≜` **只表造名**；`≔` **只表续写**。
  - `⊢` 在 Formal 中**只表 `Assert`**；打印用 `▷`。

**Terse 保留短词者**：`fn`、`if`、`elif`、`else`、`while`、`for`、`match`、`say`、`fail`、`chan`、`thread`、`send`、`recv`、`await`、`import`、`pub`、`struct`、`enum`、`class`、`trait`、`impl`。

**Formal 保留短词者**：`case ... of`、`try`、`catch`、`thread`、`channel`、`choose` 等——Formal 是**符号轴**，不是"全符号轴"；符号选择遵循"数学标准 + 象形联想"原则。

### 1.7 工具承诺

- 编译器必须支持**内置三风格**。
- 编译器**可以**提供更多风格；若提供，必须完整实现槽位与结构参数。
- 编译器**声明支持 Statutory 或 Formal 时**，必须按附录丙**完整实现**——槽位名、结构参数、语义约定，一字不差。
- 编译器必须**拒绝**任何用户定义风格的尝试——不存在这样的语法。
- 格式化器按本文件风格保持书写。
- 错误提示使用本文件风格的关键词。
- 跨风格引用、类型检查、回滚语义完全一致。

---

## 二 · 字与词

### 2.1 句读

Aria 无分号。一行一意，一意一行。缩进四空格，即为段落。风格不改此律。

**Grand / Divine / Statutory**：不用冒号标记块开始——**缩进即是标记**。句号可作句子收尾，但非必需。

### 2.2 名

| 类别 | 规矩 | 例 |
|---|---|---|
| 值 | `snake_case`，全称，不缩写 | `max_value`, `total_count` |
| 类型 | `UpperCamelCase` | `Point`, `Counter` |
| 常量 | `UPPER_SNAKE_CASE` | `MAX_LEN` |
| 模块 | `snake_case` | `std.io` |
| 风格 | `UpperCamelCase` | `Terse`, `Divine`, `Statutory`, `Formal` |

**命名即内容**：不用 `x1`、`temp`、`foo`。命名应能让句子读通。风格不改此律。

### 2.3 字面量

```
42        1_000_000     0xFF      0b1010
3.14      1e-3
"text"    'a'
true      false
nil
(1, 2)    [1, 2, 3]
```

文本转义：`\n \t \r \" \\ \u{...}`。文本是 **UTF-8**。

**空值三分**：`nil` 是空引用 / 空句柄之值；`()` 是单位值（`unit` 类型）；`None` 是无值的 `Option` 构造。**三者互不代用**。Grand / Divine 的 `nothing` / `the void` 是对 `nil` 的风格化；**Terse / Formal 的 `∅`** 是对 `nil` 的风格化——不是新构造。

**Standard 的零返回类型是 `unit`**——`yielding unit`，不写 `yielding nothing`。

### 2.4 运算符与算术的效应语义

```
算术  +  -  *  /  %
比较  == != <  <= >  >=
位    &  |  ^  ~  <<  >>
赋值  =  += -= *= /= %=
其余  : . , ( ) [ ] { } | ? @
```

**Standard、Terse、Formal 使用符号**；**Grand、Divine、Statutory 使用文字**（`plus`, `minus`, `times`, `divided by`, `modulo`, `equals`, `differs from`, `is less than`, `is greater than`, `is no greater than`, `is no less than`）。

**算术的效应语义**（显律在此落地）：

- `a + b`、`a - b`、`a * b` 在**有界整数**（`i8..i64`、`u8..u64`）上是 **checked**：溢出即 `fail`。**使用它们的函数必须声明 `does fail`**。
- `a / b`、`a % b` 在任何整数类型上是 **checked**：`b == 0` 即 `fail`。**使用它们的函数必须声明 `does fail`**。
- **纯算术**用前缀 `wrapping` 或 `saturating`（Terse / Formal 中为 `⌀(...)` / `Ω(...)`），**其后必须跟括号表达式**——`wrapping (a + b)`、`⌀(a + b)`。**不带括号是语法错误**。前缀内所有算术都不 `fail`。**纯函数只能使用纯算术**。
- 浮点算术 `f32` / `f64` 遵循 IEEE 754，**不 `fail`**——浮点的溢出 / 除零有定义良好结果（`Inf` / `NaN`），不是代价。

---

## 三 · 句式（Standard）

### 3.1 造物句（名字）

```
Let x be 42                  # 造一个名字；可续写
Keep N as 100                # 编译期常量；不可续写
Let xs be [1, 2, 3]
```

### 3.2 造物句（函数）— 规范产生式

```
Let <name> be a function
    [of some <T> [where <T> is <Promise>],]
    [of (<param> : <Type>, ...)]
    yielding <Type>
    [, does <Effect> [, does <Effect>]*]:
    <sentence>+
```

**`of (...)` 规则**：有参数时**必须**写 `of (...)`；**零参数时省略 `of (...)` 整体**。写 `function (...)` 不带 `of`、或零参数写 `of ()`，都是**语法错误**。

**零参数泛型**：`Let foo be a function of some T, yielding T:` —— `of some T` 与 `of (...)` 分开可选；零参数泛型只写 `of some T`，不写 `of ()`。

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

### 3.3 造物句（类型）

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

`Counter` 是**普通类**——值语义，可复制。`inc` 用 `on mutable self`（因为修改字段）与 `wrapping`（纯方法）。`value` 用 `on self`（只读）。

**普通类无析构钩子**——纯值类不需要清理，自动回收。**`resource` 类无显式 drop**——作用域退出自动关闭。**普通类不可写 `copy be absent`**——禁用复制须用 `resource`。

### 3.4 造物句（泛型）

```
Let identity be a function of some T, of (x: T), yielding T:
    x

Let max be a function of some T where T is Orderable,
    of (a: T, b: T), yielding T:
    When a > b: a Otherwise: b
```

### 3.5 叙事句（控制流）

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

**区间**：`For each i from a to b:` 是**半开区间** `[a, b)`——`i` 从 `a` 到 `b - 1`。`For each (x, y) in pairs:` 是**元组解构**——`pairs` 每项是元组，`x`、`y` 为分量。

### 3.6 处置句（数据操作）

**`become` 的唯一产生式**：

```
Let <place> become <value>
```

`<place>` 是名字、索引或字段：

```
Let x become 5                       # 名字
Let xs at i become 0                 # 索引（checked，见下）
Let p's x become 1.0                 # 字段
Let self's count become 0            # 自身字段
```

**`<place> become <value>` 不带 `Let` 是语法错误**。

**索引语义**：

- `xs at i`（`xs: [T]`）——**checked**：越界即 `fail`。使用它的函数必须 `does fail`。
- `Let xs at i become v`——**checked**：越界即 `fail`。对持久 `List`，等价于 `Let xs become xs with (i -> v)`。
- `m at k`（`m: Map<K, V>`）——**不 `fail`**，返回 `Option<V>`；键不存在时返回 `None`。

**字段 `become` 语义**：

- 对值语义的 `shape` / `class`：`Let p's x become 1.0` 等价于 `Let p become Point { x: 1.0, y: p's y }`。
- 对 `resource` 借用（函数参数）：`Let self's count become 0` 修改借用资源的字段。

其他处置：

```
p's x                # 字段读取（唯一形式；无 `x of p` 同义）
self's count         # 自身字段
xs at i              # 索引读取（checked）
f(a, b)              # 调用
|x| x + 1            # 闭包；定义时快照
```

### 3.7 边际句（模块与可见性）

```
use std.io
use std.map
use std.list
use std.thread

public Let api be a function yielding unit:
    pass
```

### 3.8 块表达式

`Let x be:` 后跟缩进块，是**块表达式**：

```
Let result be:
    Let a be 10
    Let b be 20
    a + b                # 块之值：30
```

块表达式是 `Paragraph` 的语法糖——块是一个段落（事务边界）；块之值即末句之值。块内 `become` 在块退出时提交；`fail` 回滚块并向外传播。

**块表达式内不得调用 `does io` / `does foreign` / `does wait` / `does lock` 函数**——需要 io 时显式写 `Compensate Paragraph`。块内 checked 算术允许——`fail` 回滚本块并向外传播。

---

## 四 · 类型

### 4.1 基本类型

```
i8 i16 i32 i64   u8 u16 u32 u64   f32 f64
bool  char  text  unit  never
```

### 4.2 复合类型

```
(A, B)                 元组
[T]                    列表（持久、不可变）
Map<K, V>              映射（持久、不可变）
Option<T>              选项
shape { ... }          形状（结构类型）
kind { ... }           种类（标签联合）
class { ... }          类（标称类型）
promise { ... }        承诺（约束）
function (A) yielding R does E   函数
Result<T, E>           失败值
HearResult<T>          通道读取结果（Got(T) / End / Timeout）
Conversation<T>        通道
Broadcast<T>           广播
Pool<T>                工作池
SharedBox<T>           共享可变盒
Atomic<T>              原子值
```

### 4.3 四种类型构造，各司其职

| 构造 | 本质 | 兼容规则 |
|---|---|---|
| `shape` | 结构类型 | 字段一致即兼容 |
| `class` | 标称类型 | 名字即身份；不隐式转 `shape` |
| `kind` | 标签联合 | 变体编译期已知；`Consider` 穷尽检查 |
| `promise` | 约束 | 用于泛型；可被多个类实现 |

**显式转换**：`class` 转 `shape` 必须 `as shape`。**不隐式转换**，一律 `as`。

### 4.4 承诺（promise）

```
promise Orderable:
    Let compare be a function on self, of (other: Self), yielding i32
```

- `on self` = 只读观察
- `on mutable self` = 可写观察
- 实现必须显式：`Implement Orderable for Point: ...`

### 4.5 资源类型

```
Let File be a resource class:
    Let new be a function of (path: text), yielding File, does io, does fail
    Let close be a function on mutable self, yielding unit, does io
```

- `resource` 类型**不可复制**，只能转移；`copy be absent` 是 `resource` 的**隐式规则**，不需显式写。普通类不可写 `copy be absent`（编译错误）。
- `become` 对资源是**移动**，不是复制。
- **函数签名中的 `resource` 参数按可写借用传递**——函数可修改借用资源的字段；函数返回时借用结束。
- 作用域退出时**自动关闭**。
- 关闭后使用 → 编译错误或运行时 `fail`。
- **`resource` 不参与事务回滚**（见附录戊）。

### 4.6 类型别名

```
Let IntMap be Map<text, i32>
```

---

## 五 · 名字即时间

### 5.1 续写与回看

```
Let x be 10
Let f be a function yielding i32: x          # f 记得 10
Let x become 20                              # x 此刻 20
# f() 仍返回 10；读 x，读的是 20

x before          # 前一段：10
x's past          # 整条线：[10, 20]
```

**Terse**：`x ←`（`before`）、`x ⇐`（`past`）——箭头指向过去，时间感直白。**Formal**：同 Terse——`←` / `⇐`——**与 Terse 语义一致**（见 §1.6 跨风格符号一致）。

### 5.2 `before` 与 `past` 的类型与逃逸

| 表达式 | 类型 | 条件 |
|---|---|---|
| `x before`（Terse / Formal `x ←`） | `T`（`x` 的类型） | `x` 在**当前函数内**至少 `become` 过一次；否则**编译错误** |
| `x's past`（Terse / Formal `x ⇐`） | `[T]` | 同上；返回从 `x` 声明到此刻的全部历史 |

**逃逸边界**：`past` / `before` 的结果若被传出当前**函数**，则整条线保留至调用结束；否则随段落回收。

### 5.3 零成本承诺

- **无 `past` / `before` 使用** → `Let x become y` **原地覆盖**。
- **有 `past` / `before` 使用** → **写时复制**；旧值仅在引用存在时保留。
- **逃逸分析**：见 5.2。

### 5.4 闭包在定义时快照

```
Let x be 10
Let f be | | x + 1           # f 记得 10
Let x become 20              # f() 仍 11
```

### 5.5 `become` 永不逃逸

`become` **只对当前作用域声明的名字有效**。线程内的 `become` 只影响线程本地名字。跨线程唯一通信手段是 `Conversation<T>`。

**推论**：段落回滚可用**栈式实现**，无需 MVCC。

---

## 六 · 段落即事务

### 6.1 段落三种形态

| 形态 | 允许内容 | 失败时 |
|---|---|---|
| `Paragraph:` | 纯操作（含 checked 算术） | 名字线回滚；`fail` 向外传播 |
| `Defer Paragraph:` | 纯操作 + 延迟 io | 名字线回滚，延迟 io 不执行；`fail` 向外传播 |
| `Compensate Paragraph:` | 任意 io | 名字线回滚；`Upon fail:` 手工补偿；`fail` 向外传播 |

**`Paragraph` / `Defer Paragraph` 内**：

- 出现 `does io` 调用 → **编译错误**（除非 `Compensate`）。
- 出现 `does foreign` 调用 → **编译错误**（除非 `Compensate`）。
- 出现 `does wait` 调用 → **编译错误**（除非 `Compensate`）。
- 出现 `does lock` 调用 → **编译错误**（除非 `Compensate`）。
- **checked 算术（`+`、`-`、`*`、`/`、`%`）允许**——`fail` 回滚本段并向外传播。
- **移动 `resource` → 编译错误**（`resource` 移动只能在 `Compensate` 段落或段落外，见附录戊）。

### 6.2 事务栈

每个 `Paragraph` 压栈；每个 `become` 记录在栈顶；退出时：

- **正常退出** → 栈顶事务**合并**到父事务（仍**未最终提交**）。
- **`fail`** → 栈顶事务回滚，`fail` 信号向父事务传播。

**规则**：**内层段落已合并的 `become`，外层 `fail` 仍会回滚**。

### 6.3 `Attempt` 是边界，`Consider` 不是

- **`Attempt`**：吸收 `fail`；内部 `become` 在 `fail` 时回滚，成功时保留。
- **`Consider`**：纯值匹配；**不是事务边界**；内部 `become` 归属当前段落。
- **`?`**：`fail` 的缩写，回滚当前段落并向外传。**`?` 只用于 `Result<T, E>`**。
- **函数边界**：函数**不是**自动事务边界；调用者的 `Paragraph` 覆盖被调用者（除非被调用者显式开 `Paragraph`）。

### 6.4 `Commit` 显式提交

```
Paragraph:
    Let x become 1
    Commit Paragraph:
        Let y become 2     # 立即提交，脱离父事务
    fail "oops"
# x 回滚，y 保留
```

### 6.5 段落本身有值

见 §3.8 块表达式。

---

## 七 · 世界与事务

**原则**：段落事务**只回滚名字线**。`io`、`foreign`、`time`、`random` 一律**不回滚**。

### 7.1 `Defer`

**产生式**：

```
Defer <sentence>
```

`sentence` 在段落**正常退出**时执行；`fail` 时不执行。

```
Defer Paragraph:
    Let balance become wrapping (balance - amount)
    Defer Say "transferred"      # 提交后才说
    When amount < 0: fail "negative"
```

### 7.2 `Compensate`

```
Compensate Paragraph:
    Let file be File.new("log.txt")
    Let content be read_file(file)          # io 立即发生
    When bad(content): fail "bad"
    Upon fail:
        write_file("err.log", "bad content")   # 手工弥补
```

### 7.3 `foreign` 不参与回滚

调用点自动标记 `does foreign`；不参与段落回滚；调用者若需回滚，必须用 `Compensate`。

### 7.4 资源类型不参与时间线

`resource` 类型：**不可复制，只能转移**；`become` 对资源是**移动**；作用域退出时**自动关闭**。

---

## 八 · 效应即言语

### 8.1 效应清单

| 效应 | 含义 | 相关类型 |
|---|---|---|
| `io` | 终端、文件、网络 | `File`, `Socket` |
| `fail` | 可失败 | `Result` |
| `wait` | 阻塞 | `Conversation`, `Sleep` |
| `random` | 非确定 | |
| `time` | 时钟 | `Instant`, `Duration` |
| `foreign` | 外部代码 | `Foreign` |
| `lock` | 加锁 | `SharedBox` |

### 8.2 效应向上传染

纯函数不得调 `does io` 函数；`does io` 可调纯函数。`Attempt` 与 `?` 吸收 `fail`。

**`foreign` 传播**：调用 `does foreign` 的函数，其签名**必须**含 `does foreign`。`foreign` 独立于 `io`，不包含于 `io`；**`foreign` 与 `io` 同规则：向上传染，写在签名上**。

### 8.3 未写即不许

想说话，先声明 `does io`；想失败，先声明 `does fail`；想调用外部，先声明 `does foreign`；想算术，先声明 `does fail`（或写 `wrapping` / `saturating`；Terse / Formal `⌀` / `Ω`）。

---

## 九 · 值即文档

### 9.1 一切皆值

- 一切传参、返回、赋值，皆是**值的复制**（纯值）。
- 因值不可变，复制**免费**——底层共享，语义独立。
- 共享可变状态？Aria 不默认提供；需要时用 `SharedBox`。

### 9.2 持久结构

`List`、`Map` 都是**持久结构**——修改一个位置，返回新版本，旧版本保留。`Let xs at i become v` 是语法糖（见 §3.6）。

### 9.3 内存自动管理

引用计数为主，周期回收兜底。没有 `free`，没有显式释放。

### 9.4 数值与文本

- **整数算术**：见 §2.4。`+`、`-`、`*`、`/`、`%` 是 checked；纯算术用 `wrapping (...)` / `saturating (...)`（Terse / Formal `⌀(...)` / `Ω(...)`）。
- **浮点算术**：IEEE 754，不 `fail`。
- **索引**：`xs at i`（`[T]`）checked，越界 `fail`；`m at k`（`Map`）不 `fail`，返回 `Option<V>`。
- `text` 是 **UTF-8**；`at` 索引按**字节**，`codepoints` 按**码点**。

---

## 十 · 失败即价值与 `does fail`

### 10.1 两种失败，两种签名

**`does fail` 函数**——返回成功值 `T`；`fail` 时传播：

```
Let safe_add be a function of (a: i32, b: i32), yielding i32, does fail:
    a + b
```

`safe_add` 返回 `i32`（成功）；溢出时 `fail` 传播。调用者必须 `does fail` 或 `Attempt`。

**`Result<T, E>` 返回值**——失败是**值**，不是 `fail`：

```
Let parse be a function of (s: text), yielding Result<i32, text>:
    Consider s:
        When "zero": Ok(0)
        When "one":  Ok(1)
        When _:      Err("unknown")
```

`parse` **不** `does fail`。它返回 `Ok` 或 `Err`。没有回滚。

**禁止混用**：

- `does fail` 函数的返回类型可以是任意 `T`（包括 `Result<T, E>`），但函数体内**不得**用 `fail` 替代 `Err`。
- `Result<T, E>` 返回值函数体内**不得**使用 `fail`——失败必须用 `Err(e)`。

### 10.2 `?` 的作用

`?` 将 `Result<T, E>` 解包：`Ok(v)` → `v`；`Err(e)` → **`fail`**。

`?` 要求调用者 `does fail` 或位于 `Attempt` 内。**`?` 只用于 `Result<T, E>`**——`Option` 用 `or` / `Consider`。

**跨风格一致**：`?` 在**所有风格**中**只表传播**（`propagate`）——Terse / Formal 条件用 `if`，不用 `?`（见 §1.6）。

### 10.3 `Consider` 匹配 `Result`

```
Consider parse(input):
    When Ok(n):  Say n
    When Err(e): Say "bad input: " and e
```

### 10.4 `Attempt` 捕获 `fail`

**产生式**：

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

`Attempt` 是事务边界（回滚内部 `become`），也是效应吸收器。**`Attempt` 内的 `?` 不需要外层 `does fail`**。

`fail` 触发**最近事务边界**回滚，然后向外传：

- 若在 `Attempt` 中——捕获，执行 `Upon failure`。
- 若无 `Attempt`——`fail` 传播到函数边界：若函数 `does fail`，继续传播给调用者；若函数不 `does fail`，**编译错误**。

---

## 十一 · 并发即对话

### 11.1 通道产生式

```
Conversation of <Type>                    # 默认 bounded(DEFAULT_CHANNEL_CAPACITY)
Conversation of <Type> bounded(<n>)       # 显式有界
Conversation of <Type> unbounded          # 无界

Choose:
    On Hear from <c1>: <sentence>+
    On Hear from <c2>: <sentence>+
```

### 11.2 基本句式

```
Let c be a Conversation of i32

Let worker be a thread doing:
    Say to c: 42

Let answer be Hear from c
Await worker
```

**`Say to` / `Hear from` 属 `std.thread`**；`Say` / `Hear`（打印 / 输入）属 `std.io`。**是不同槽位**。

### 11.3 `Hear from` 的返回类型

**`Hear from c` 返回 `HearResult<T>`**——`Got(T)` 或 `End`；`within` 变体加 `Timeout`：

```
Consider Hear from c:
    When Got(v): Say v
    When End:    Say "closed"

Consider Hear from c within 1000ms:
    When Got(v):  Say v
    When Timeout: Say "too slow"
    When End:     Say "closed"
```

### 11.4 通道语义

| 方面 | 规则 |
|---|---|
| 容量 | 默认 `bounded(DEFAULT_CHANNEL_CAPACITY)`；显式 `bounded(n)`；`unbounded` 无界 |
| 阻塞 | `Say` 满则阻塞（`does wait`）；`Hear` 空则阻塞 |
| 关闭 | `Close(c)`；之后 `Say` 失败，`Hear` 返回 `End` |
| 错误 | 通道传递的值可为 `Result<T, E>` |
| 消费者 | **点对点** |
| 广播 | `Broadcast<T>` |
| 工作池 | `Pool<T>` |
| 大值 | 纯值：复制；`resource` 类型：转移 |
| 选择 | `Choose: On Hear from c1: ... On Hear from c2: ...` |
| 遍历 | `For each v in c:` 阻塞读取，直到 `Close(c)` |

**默认容量**：`DEFAULT_CHANNEL_CAPACITY` 属 `std.thread`，值为 `64`。

### 11.5 取消

```
Cancel(t)
Await t
```

**"无锁"的诚实说明**：`Conversation` 编程模型不暴露锁；实现内部可以有同步原语。

---

## 十二 · 内存模型

- 无 `past` 使用则原地覆盖；有 `past` 使用则写时复制。
- `become` 永不逃逸——只对当前作用域名字有效。
- `resource` 类型不可复制，只能转移；作用域退出即关闭；不参与事务回滚；函数参数按可写借用传递。
- 持久结构修改返回新版本；旧版本按引用计数回收。

---

## 十三 · 模块、可见性与标准库

### 模块

- 一文件一模块；文件名即模块名。
- `use a.b.{c, d}` 多引入。
- **循环依赖 → 编译错误**。
- **模块级无可变状态**；`Keep` 是编译期常量。
- **风格不是模块的导出物**——模块只导出值、函数、类型、承诺、常量。

### 可见性

`public` 修饰对外可见；无 `public` 者仅本模块可见。

### 标准库

| 模块 | 内容 |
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
| `std.foreign` | `foreign` 声明 |

**标准库不提供风格**。

### 包管理

留给规范外——**Aria 只管语言，不管包**。

---

## 十四 · 共享可变的逃生舱

**产生式**：

```
Lock <expr> as <name>:
    <sentence>+
```

```
Let shared be SharedBox(0)
Lock shared as v:
    Let v become wrapping (v + 1)
```

- `SharedBox<T>` 是 `resource`；内部加锁。
- `Lock` 块是**事务边界**，但**内部锁保证互斥**。
- `Lock` 块内的 `become` **不参与外层事务回滚**——这是**显式代价**。
- `Atomic<T>` 提供原子操作；`does lock` 效应。

**Terse**：`lock` 保持短词（不采用 emoji）。

---

## 十五 · 编译期与断言

```
Let factorial be a compile-time function of (n: i32), yielding i32:
    When n <= 1: 1 Otherwise: wrapping (n * factorial(wrapping (n - 1)))

Assert factorial(5) is 120
```

`compile-time` 函数必须为纯——不得 `does io`、不得 `does fail`，不得使用 checked 算术（必须用 `wrapping (...)` / `saturating (...)`）。

---

## 十六 · 运行时承诺

1. **默认无 GC**：引用计数 + **逃逸分析栈分配**。
2. **周期回收**：**仅当堆上有引用环**；用**增量标记**，不阻塞主流程。
3. **实时场景**：`no_gc` 编译标志；届时**强制无环结构**。
4. **明确**：Aria **不承诺硬实时**；承诺 **"常见路径无 GC"**。

---

## 十七 · 语法消歧与工具承诺

- `When` 在 Standard / Grand 中有两种用法：**条件**（叙事句）与**模式**（`Consider` / `Behold` 内）。`Consider` 直接子缩进内的 `When` → **模式**；其他位置 → **条件**。
- **Terse / Formal 无歧义**：`if` 是条件，`match` / `case ... of` 下 `->` / `↦` 是模式。**`?` 在所有风格中只表传播**。
- `Otherwise` / 对应槽位只配对**最近的未闭合条件**。
- 复合句必须缩进，**单行简写仅限最简形式**。
- **风格名解析**：`Style <Name>` 中的 `<Name>` 必须是编译器风格表中的已知名。未知风格名 → **编译错误**。
- **用户定义风格**：不存在这样的语法，任何形如 `Let X be a style:` 的尝试 → **语法错误**。
- **`become` 产生式**：必须是 `Let <place> become <value>`（Standard / Grand）或 `<place> = <value>`（Terse）或 `<place> ≔ <value>`（Formal）或 `The name <place> SHALL henceforth denote <value>`（Statutory）；不符合本风格产生式 → **语法错误**。
- **函数参数**：有参数必须写 `of (...)`（Standard / Grand）；Terse 用 `fn f(...)`；Formal 用 `f : (...) → ...`；Statutory 用 `There SHALL be a function f taking (...) and returning ...`。
- **`x of p` 不存在**——字段读取唯一形式是 `p's x`（Standard）/ `p.x`（Terse / Formal / Grand）。
- **`copy be absent` 只对 `resource` 有效**——普通类写 `copy be absent` → **编译错误**。
- **`wrapping` / `saturating` 后必须跟括号表达式**——不带括号是**语法错误**。Terse / Formal 中为 `⌀(...)` / `Ω(...)`，括号仍必需。
- **`?` 只用于 `Result<T, E>`**——`?` 作用于 `Option` → **编译错误**。**`?` 跨风格只表传播**。
- **`←` 在 Terse / Formal 中只表 `before`（后缀）**——Formal 的造名与续写分别用 `≜` 与 `≔`；`←` 不带后续值是 **before**，带后续值是**语法错误**（Formal 中）。
- **`≡` 在 Formal 中只表常量定义与 Assert**——不得表其他。
- **`⊢` 在 Formal 中只表 `Assert`**——打印用 `▷`，不得用 `⊢` 表打印。

**工具承诺**：错误提示必须指出"这是条件还是模式"，并使用本文件风格的关键词。

---

## 附录甲 · 槽位表（槽位名规范，取值 Standard 参考）

> **规范**：槽位名是宪法规定的最小集——实现必须全部实现，不得删除。**非规范**：取值为 Standard 的参考值；实现为自己的风格可以定义不同词组，但**不得改变槽位语义**。实现可以增补槽位名。**未覆盖的槽位继承 Standard**。

| 槽位名 | Standard 语义 |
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
| `map_at` | `... at ...`（返回 `Option`） |
| `map_with` | `... with (... -> ...)` |
| `option_or` | `... or ...` |

**结构参数**（规范）：`colons_for_block`, `parens_for_call`, `brackets_for_list`, `bar_for_closure`, `symbols_for_operators`, `braces_for_shape`。

---

## 附录乙 · 内置三风格概要

### Terse

**结构**：六参数皆 `yes`。

**词汇**（节选）：`x := 42`（造名）、`x = 20`（续写）、`fn f(...) -> T:`（函数）、`if`（条件）、`for x in xs:`（循环）、`match x:`（匹配）、`p.x`（字段）、`xs[i]`（索引）、`say x`（打印）、`fail "m"`（失败）、`?`（传播）、`⌀(...)` / `Ω(...)`（纯算术）、`∧ ∨ ¬`（逻辑）、`∅`（空）、`x ←` / `x ⇐`（时间回看）、`import ...`（引入）、`struct` / `enum` / `class` / `trait`（类型）。

**效应**：`does io` / `does fail` / `does wait` / `does foreign` / `does lock`——与 Standard 同词（效应词不风格化）。

### Standard

**结构**：六参数皆 `yes`。**词汇**：见宪法正文。**效应**：见 §8。

### Grand

**结构**：六参数皆 `no`。

**词汇**（节选）：`Let ... be ...`（造名）、`Let ... henceforth be ...`（续写）、`Declare ... as a function, receiving ... bestowing ...`（函数）、`Should`（条件）、`Whilst`（循环）、`Behold`（匹配）、`the ... of ...`（字段）、`f given ...`（调用）、`Proclaim ...`（打印）、`Fail with ...`（失败）、`, or fail`（传播）、`wrapping (...)` / `saturating (...)`（纯算术）、`and or not`（逻辑）、`nothing`（空）、`form` / `kind` / `class` / `Vow`（类型）。

---

## 附录丙 · 实现提供风格（正式推荐）

> **本附录给出的 Statutory 与 Formal 是实现提供的正式风格**——宪法不强制实现提供它们，但**实现若声明支持，必须按本附录完整实现**（槽位名、结构参数、语义约定，一字不差）。**Divine 与 Theatrical 是无规范定义的可选风格**——实现可自行定义，宪法不约束。

### Statutory（语气轴 · 正式推荐）

**使用**：`Style Statutory`；**结构同 Grand**（`colons_for_block = no`、`parens_for_call = no`、`brackets_for_list = no`、`bar_for_closure = no`、`symbols_for_operators = no`、`braces_for_shape = no`）；**未列槽位继承 Standard**。

**性格**：法规体。把"描述"变成"义务"——`SHALL` / `SHALL NOT` / `MAY`。**和显律同源**：`does io` 的"描述"变成 `SHALL perform io` 的"约束"——**代价从描述变成义务**。

**槽位表**：

| 槽位 | Statutory 值 |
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
| `checked_plus` | `plus`（checked） |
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

**效应槽位——显律的约束化**：Statutory 中 `does io` 写作 `SHALL perform io`；`does fail` 写作 `SHALL fail`；纯函数写作 `SHALL NOT perform io` / `SHALL NOT fail`。**代价从描述变成约束**。

**示例**：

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

### Formal（数学符号轴 · 正式推荐）

**使用**：`Style Formal`；**结构同 Terse**（六参数皆 `yes`）；**未列槽位继承 Standard**。

**性格**：数学体。`≜`、`≔`、`≡`、`⊢`、`←`、`⇐`、`λ`、`∀`、`∈`、`▷`——**给 `promise` / `Assert` / 类型论之家**。**Terse 是编程符号（`:=`、`->`），Formal 是数学符号（`≜`、`≔`、`≡`、`⊢`、`←`、`⇐`）**——两条符号轴，不冲突。

**槽位表**：

| 槽位 | Formal 值 |
|---|---|
| `create_name` | `x ≜ 42` |
| `create_const` | `N ≡ 100` |
| `become` | `x ≔ 20` |
| `define_function` | `f : (a: i32, b: i32) → i32` 然后 `f(a, b) ≡ ...` |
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
| `paragraph` | `{ ... }`（或缩进） |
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
| `map_at` | `m at k`（返回 `Option`） |
| `map_with` | `m with (k ↦ v)` |
| `option_or` | `... or ...` |

**Formal 的符号纪律**：

- **`≜`**（定义为）——**只表造名**（`create_name`）。联想："定义为" = 创造新名字。
- **`≔`**（设置为）——**只表续写**（`become`）。联想："设置为" = 更新当前名字。
- **`≡`**（恒等）——**只表常量定义**（`create_const`）**与 `Assert`**。联想："恒等于" = 永远等于此值 / 断言恒等。
- **`⊢`**（断言）——**只表 `Assert`**。联想："从前提推出" = 断言。
- **`▷`**（输出）——**只表 `print`**。联想："方向指向外" = 输出。
- **`⊥`**——**双用**：`fail`（后跟字符串）与 `false`（单独出现）。按上下文消歧。
- **`⊤`**——**双用**：`ok`（后跟值）与 `true`（单独出现）。按上下文消歧。
- **`←` / `⇐`**——**与 Terse 语义完全一致**（`before` / `past`）。**Formal 的造名与续写不用 `←`**——`←` 在 Formal 中**只表 `before`**。
- **Formal 不用 emoji，不用无联想的生造符号**——`thread`、`channel`、`choose`、`case ... of` 等保留短词（继承 Standard）——**Formal 是符号轴，不是 emoji 轴**。

**示例**：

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

**读数**：`≜` 造名；`≔` 续写；`≡` 常量 / 定义体；`∀ ... ∈ ...` 遍历；`λx.` 闭包；`▷` 打印；`⊤` / `⊥` 真假；`⌀` wrapping；`←` / `⇐` 时间回看（与 Terse 一致）。

### 无规范定义的可选风格（示例）

#### Divine（同轴 · 实现可选）

**使用**：`Style Divine`；**结构同 Grand**；**未列槽位继承 Grand**。

**槽位节选**：`Anoint ... as ...`、`Ordain ... as ...`、`... transfigure into ...`、`Let ... be a sacred rite`、`receiving ...`、`bestowing ...`、`Should the heavens decree ...`、`Until the stars turn ...`、`Pilgrimage from ... unto ...`、`For every ... within ...`、`Contemplate ...`、`Should it be ...`、`In all other fates`、`the ... of ...`、`... given ...`、`Proclaim to the heavens ...`、`Abandon hope, crying ...`、`Blessed ...` / `Cursed ...`、`Sanctum`、`summoned spirit which does ...`、`Vessel of ...`、`Offer to ... with ...`、`Await word from ...`、`the void`、`vessel` / `order` / `covenant`、`... with ... mapped to ...`。

#### Theatrical（同轴 · 实现可选）

**使用**：`Style Theatrical`；**结构同 Standard**；**未列槽位继承 Standard**。

**槽位节选**：`Cast ... as ...`、`Declare forever ... as ...`、`... recast as ...`、`Let ... be a scene`、`playing ...`、`delivering ...`、`Exit with ...`、`When the scene calls for ...:`、`Elsewhere:`、`So long as ...:`、`From ... to ...:`、`For every ... in ...:`、`Behold ...:`、`Upon ...:`、`In any other scene:`、`Declare ...`、`Exit stage left, crying ...`、`Curtain(...)` / `Flop(...)`、`Act:`、`player which does:`、`Cue line of ...`、`Cue ... with ...`、`Wait for cue from ...`、`empty stage`、`staging` / `role` / `company` / `contract`。

---

## 附录丁 · 五风格同例（内置 + 同轴）

同一段程序，五种方言。**语义完全相同**。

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

### Divine（同轴 · 实现可选）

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

### Theatrical（同轴 · 实现可选）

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

**正交轴风格（Statutory / Formal）的示例见附录丙**。

---

## 附录戊 · 事务 × 函数 × 资源交互表

| 场景 | 是否回滚 | 编译规则 |
|---|---|---|
| `Paragraph` 内 `Let x become v` | 是 | 纯操作 |
| `Paragraph` 内调用 `does io` 函数 | — | **编译错误**；须 `Compensate` |
| `Paragraph` 内调用 `does foreign` 函数 | — | **编译错误**；须 `Compensate` |
| `Paragraph` 内调用 `does wait` 函数 | — | **编译错误**；须 `Compensate` |
| `Paragraph` 内调用 `does lock` 函数 | — | **编译错误**；须 `Compensate` |
| `Paragraph` 内使用 checked 算术（`+`、`-`、`*`、`/`、`%`） | 该 `fail` 回滚当前段落并向外传播 | 允许；调用函数须 `does fail` |
| `Paragraph` 内使用 `xs at i`（checked） | 越界 `fail` 回滚当前段落并向外传播 | 同上；须 `does fail` |
| `Paragraph` 内移动 `resource` | **不回滚** | **编译错误**；`resource` 移动只能在 `Compensate` 段落或段落外 |
| `Defer Paragraph` 内 `Defer Say` | 提交后才说 | 失败时不执行 |
| `Compensate Paragraph` 内 `resource` 移动 | 不回滚 | 须 `Upon fail:` 手工补偿 |
| `Attempt` 内 `fail` | 回滚至 `Attempt` 起点 | 捕获后执行 `Upon failure` |
| `Attempt` 内 `?` | 回滚至 `Attempt` 起点 | **不需要外层 `does fail`** |
| `Attempt` 内 `resource` 移动 | 不回滚 | 须 `Upon failure` 手工补偿 |
| `Consider` 内 `Let x become` | 归属当前段落 | 非事务边界 |
| 函数调用 | 函数不是事务边界 | 调用者的 `Paragraph` 覆盖被调用者 |
| `Lock` 块内 `Let v become` | **不回滚** | 显式代价；`does lock` |
| `?` 传播 | 回滚当前段落 | 调用者须 `does fail`，除非在 `Attempt` 内 |
| `Commit Paragraph` | 脱离父事务 | 立即提交；须文档说明 |
| 块表达式（`Let x be:` 后跟块） | 是（同 `Paragraph`） | 不得 `does io` / `does foreign` / `does wait` / `does lock` |

---

## 附录己 · 标准库构造清单（最小集）

| 模块 | 构造 |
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
| `std.foreign` | `foreign` 声明 |

**语义约定**：

- `m at k` 返回 `Option<V>`；`k` 不存在时返回 `None`。
- `xs at i`（`xs: [T]`）——checked：越界 `fail`。
- `option or default`：`Some(v) or d` 返回 `v`；`None or d` 返回 `d`。
- `m with (k -> v)`：返回新映射，键 `k` 映到 `v`。
- `For each v in c:`（`c: Conversation<T>`）阻塞读取，直到 `Close(c)`。
- `Conversation of T` 默认 `bounded(DEFAULT_CHANNEL_CAPACITY)`；`DEFAULT_CHANNEL_CAPACITY = 64`。
- `Hear from c` 返回 `HearResult<T>`——`Got(T)` / `End` / `Timeout`（`within` 变体）。
- `Say to` / `Hear from` 属 `std.thread`；`Say` / `Hear` 属 `std.io`——**不同槽位**。
- `File.new(path)` 构造 `File`；`File.close(file)` 关闭。

**Terse / Formal 的对译**：`∧ ∨ ¬` → `and or not`；`⌀(...)` → `wrapping (...)`；`Ω(...)` → `saturating (...)`；`∅` → `nil`；`←` → `before`；`⇐` → `past`；`▷` → `Say`（Formal）；`⊥` → `fail`（Formal，后跟字符串时）；`≜` → `Let ... be`（Formal）；`≔` → `become`（Formal）；`≡` → `Keep ... as`（Formal 常量）/ `Assert`（Formal）。

---

## 附录庚 · 一例：安全转账（Standard）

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

**Terse 版**：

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

**Statutory 版（法规体——把代价变成约束）**：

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

**Formal 版**：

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

## 附录辛 · 一例：对话式并发（Standard）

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

## 尾声

Aria 的规矩到此为止。

- **名字即时间**：不改值，续写名字；`past` 能回看；`become` 永不逃逸。
- **段落即事务**：不跳到某处，整段回滚；`fail` 是回卷；世界的事明说管不住。
- **效应即言语**：不说不做；代价写在字面上——包括算术的溢出与除零。
- **失败两分**：`does fail` 传播失败，`Result<T, E>` 把失败当值；不混用。
- **风格即可声明的多样**：三风格**内置**（宪法，书面典雅度轴），更多风格**由实现提供**——**用户不可定义、不可修改、不可覆盖**。
- **正交轴正式化**：内置三风格是书面典雅度一条轴；**实现可以提供正交轴**——**Statutory**（语气轴，把代价从描述变义务）、**Formal**（数学符号轴，给 `promise` / `Assert` 之家）——**宪法附录丙给出正式定义**；实现若声明支持，必须完整实现。**Plain 被否决**（易违反一律）。
- **符号有联想**：Terse / Formal 的符号必须**数学标准或有象形联想**；emoji 与生造符号不进宪法；**同一符号跨风格语义一致**（`?` 只表传播；`←` / `⇐` 只表 before / past；`≡` / `≜` / `≔` / `⊢` / `▷` 各司其职）。
- **生态边界明确**：**跨编译器互操作仅保证内置三风格 + Statutory / Formal**（后者有规范定义）；无规范定义的风格（Divine / Theatrical）跨编译器不保证。
- **一律不破**：风格之内一律，风格之间统一；一份 IR，一个语义。

Aria 说的是散文——或简练如电报（Terse），或自然如散文（Standard），或高贵如宣言（Grand），或向众神祈祷（Divine），或如戏剧登台（Theatrical），或如法规立约（Statutory），或如数学证明（Formal）。**声音可以多，轴可以多；立法者只能一个，语义只能一套**。

**风格是 Aria 的语域，不是它的权柄；算术的代价是显律的门面，不是它的例外；`does fail` 与 `Result` 各司其职，不得混淆；正交轴上可以有新声音，但声音不改变语法——只有词汇改变，骨架不变；符号有联想，跨风格无冲突；`≜` 是造名，`≔` 是续写，`←` 是回看，`▷` 是输出，`⊢` 是断言——各归其位。**