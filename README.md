# ASON Query

本项目提供了一个 CLI 工具 `aq` (ASON Query) 以及一个 Rust 库 `ason_query`，用于操作和查询 ASON 数据。同时还提供 CLI 工具 `aqlfmt` 用于校验、格式化和高亮 _ASON Query Language_ （以下简称 "AQL"）表达式。

`aq` 使用 AQL 作为查询语言。AQL 是一种专门设计用于对 ASON 数据进行查询、过滤、影射和聚合等操作的语言。AQL 提供了类似函数式编程的语法，有严格的一致性，能够准确表达查询意图，易于修改、维护和阅读理解，是一门对人类和 AI agent 都友好的语言。

`aqlfmt` 除了格式化和高亮 AQL 表达式，还有一个重要的用途 —— 用于验证 AQL 表达式，通过 `aqlfmt` 可以找出表达式当中错误，并显示准确位置以及友好的详细的错误原因。对于 Agent，通过 `aqlfmt` 可以快速排查错误并生成符合语法规范的 AQL 表达式。

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [ASON Query](#ason-query)
  - [1 Using The Command `aq` (注：命令行工具尚未开发，仅设计文档)](#1-using-the-command-aq-注命令行工具尚未开发仅设计文档)
    - [1.1 安装 aq](#11-安装-aq)
    - [1.2 使用 aq](#12-使用-aq)
  - [2 Using The Command `aqlfmt` (注：命令行工具尚未开发，仅设计文档)](#2-using-the-command-aqlfmt-注命令行工具尚未开发仅设计文档)
    - [2.1 安装 aqlfmt](#21-安装-aqlfmt)
    - [2.2 使用 aqlfmt](#22-使用-aqlfmt)
  - [3 Using The Rust Library (注：library 尚未开发，仅设计文档)](#3-using-the-rust-library-注library-尚未开发仅设计文档)
      - [3.1 The `query` function](#31-the-query-function)
      - [3.2 Validation, formatting and highlighting](#32-validation-formatting-and-highlighting)
  - [4 The ASON Query Language Reference](#4-the-ason-query-language-reference)
    - [4.1 程序结构](#41-程序结构)
    - [4.2 The `this` keyword、上下文对象以及变量](#42-the-this-keyword-上下文对象以及变量)
    - [4.3 Expressions](#43-expressions)
      - [4.3.1 字面量](#431-字面量)
        - [4.3.1.1 连续整数的 List](#4311-连续整数的-list)
        - [4.3.1.2 嵌入 Expression 到字面量](#4312-嵌入-expression-到字面量)
    - [4.3.2 索引访问](#432-索引访问)
      - [4.3.2.1 范围索引访问](#4321-范围索引访问)
    - [4.3.x 匿名函数](#43x-匿名函数)
    - [4.3.4 变量](#434-变量)
    - [解构(Destructuring)](#解构destructuring)
      - [解构当中的剩余(Rest)运算符](#解构当中的剩余rest运算符)
    - [展开(Spread)运算](#展开spread运算)
    - [类型提升](#类型提升)
    - [内置函数](#内置函数)
  - [文本型 ASON 的类型推断](#文本型-ason-的类型推断)

<!-- /code_chunk_output -->

## 1 Using The Command `aq` (注：命令行工具尚未开发，仅设计文档)

命令行工具 `aq` 类似于 [jq](https://jqlang.org/) 的数据处理工具，区别在于 jq 用于处理 JSON 数据，而 aq 用于处理 ASON 数据。

### 1.1 安装 aq

使用 Rust 的包管理工具 cargo 安装：

```sh
cargo install aq
```

你可能会使用其他工具搭配 aq 一起使用，包括：

- [ASON Conveter](https://github.com/hemashushu/ason-converter) 用于在 ASON, ASONB 和 JSON 之间进行转换。
- [ASON Formatter](https://github.com/hemashushu/ason-formatter) 用于格式化、高亮 ASON 文档。
- [jq](https://jqlang.org/) 用于处理 JSON 数据。

### 1.2 使用 aq

aq 命令的基本用法如下：

```sh
aq [OPTIONS] <EXPRESSION> [ASON_FILE]
```

aq 命令会读取 ASON_FILE 中的 ASON 数据（如果没有指定 ASON_FILE，则从标准输入读取），然后执行 EXPRESSION（即 ASON Query 表达式） 对 ASON 数据进行处理，最后将结果输出到标准输出。

例如：

```sh
# 从标准输入读取一个 List 并原样输出
echo '[1, 2, 3]' | aq 'this'

# 读取一个 List 并计算其元素的和，结果为 `6`
echo '[1, 2, 3]' | aq 'sum(this)'

# 读取一个 List 并将每个元素乘以 2 后输出，结果为 `[2, 4, 6]`
echo '[1, 2, 3]' | aq 'this | map(|x| x * 2)'

# 读取一个 Object 并输出其 name 属性，结果为 `"Apple"`
echo '{id: 1, name: "Apple", price: 3.5}' | aq 'this.name'  # 输出 `"Apple"`

# 读取一个 Object 并使用 id 和 name 属性值构建一个新的对象，结果为 `{id: 1001, name: "Apple"}`
echo '{id: 1, name: "Apple", price: 3.5}' | \
    aq 'this | map({id: this.id + 1000, name: this.name})'  # 输出 `{id: 1001, name: "Apple"}`

```

假设有一个 ASON 文档 `products.ason` 内容如下：

```json5
[
    {id: 1, name: "Apple", price: 3.5, category: "Fruit"},
    {id: 2, name: "Banana", price: 2.0, category: "Fruit"},
    {id: 3, name: "Carrot", price: 1.5, category: "Vegetable"}
]
```

则下面的命令及输出结果如下：

```sh
# 读取 products.ason 并输出其所有 name 属性，结果为 `["Apple", "Banana", "Carrot"]`
aq 'this | map(this.name)' products.ason

# 读取 products.ason 并输出 price 大于 2.0 的产品的 name 属性，结果为 `["Apple"]`
aq 'this | filter(|x| x.price > 2.0) | map(this.name)' products.ason

# 读取 products.ason 并计算所有产品的平均价格，结果为 `2.3333333`
aq 'this | map(this.price) | average()' products.ason  # 输出 `2.3333333`
```

`aq` 命令可以使用重定向操作符或 `-o OUTPUT` 选项将输出结果写入到文件中，例如：

```sh
# 读取 products.ason 并输出其所有 name 属性到 names.ason 文件中
aq 'this | map(this.name)' products.ason > names.ason
aq 'this | map(this.name)' products.ason -o names.ason
```

也可以将标准输出通过管道传递给 `asonfmt` 命令进行格式化输出，例如：

```sh
# 读取 products.ason 并输出 price 大于 2.0 的产品到标准输出，
# 并通过管道传递给 asonfmt 命令进行格式化和高亮输出
aq 'this | filter(this.price > 2.0)' products.ason | asonfmt
```

如果 EXPRESSION 比较长，可以添加 `-f` 参数，这样程序就会将 EXPRESSION 解析为文件，并从中读取 AQL 表达式，例如：

```sh
# 读取 products.ason 并执行 high_price_products.aql 文件中的 AQL 表达式
aq high_price_products.aql products.ason -f
```

更多的使用方法请参考 `aq --help`。

## 2 Using The Command `aqlfmt` (注：命令行工具尚未开发，仅设计文档)

命令行工具 `aqlfmt` 用于校验、格式化和高亮 AQL 表达式。它可以帮助用户快速找出 AQL 表达式当中的语法错误，并显示详细的错误信息和位置；它还能在保持注释和字面量书写格式不变的情况下对 AQL 表达式进行格式化，包括对长表达式转换成多行格式并进行缩进；另外，它也能对 AQL 表达式进行高亮输出，支持 ANSI 终端高亮和 HTML 高亮。

### 2.1 安装 aqlfmt

使用 Rust 的包管理工具 cargo 安装：

```sh
cargo install aqlfmt
```

### 2.2 使用 aqlfmt

aqlfmt 命令的基本用法如下：

```sh
aqlfmt [OPTIONS]
```

默认情况下，aqlfmt 会从标准输入读取 AQL 表达式，并将格式化后的结果输出到标准输出。你也可以通过 `-i INPUT` 选项指定输入文件，通过 `-o OUTPUT` 选项指定输出文件。例如：

```sh
# 从标准输入读取 AQL 表达式并格式化输出到标准输出
echo 'map(|x| x * 2)' | aqlfmt

# 从 input.aql 文件读取 AQL 表达式并格式化输出到标准输出
aqlfmt -i input.aql

# 从 input.aql 文件读取 AQL 表达式并格式化输出到 formatted.aql 文件
aqlfmt -i input.aql -o formatted.aql
```

使用 `-v` 选项可以让 aqlfmt 只验证 AQL 表达式，而不格式化或输出。当表达式无误时，aqlfmt 无输出并以 status code 0 退出，如果表达式有错误，则从标准输出打印具体的错误信息（错误的位置、原因、建议等）。例如：

```sh
# 从标准输入读取 AQL 表达式并验证，程序无输出，并以状态码 0 退出
echo 'sum(this)' | aqlfmt -v

# 从标准输入读取 AQL 表达式并验证，程序输出错误信息，并以状态码 2 退出
echo 'foo(this)' | aqlfmt -v
```

## 3 Using The Rust Library (注：library 尚未开发，仅设计文档)

使用 Cargo 添加依赖到你的项目中：

```sh
cargo add ason_query
```

或者手动在 `Cargo.toml` 文件中添加如下内容：

```toml
[dependencies]
ason_query = "0.1"
```

#### 3.1 The `query` function

ason_query 库提供了 `query` 函数，用于对 ASON 数据进行处理并返回新的 ASON 值（或者一个错误对象，如果 Expression 执行失败的话）。函数的签名如下：

```rust
fn query<R: Read, W: Write>(expression: &str, input: R, output: W) -> Result<(), QueryError>
```

`query` 函数有三个参数：`expression` 是一个 AQL 表达式，`input` 是输入流，`output` 是输出流。函数根据 expression 对 ASON 文档进行处理然后输出。其中输入流的文本格式（ASON）和二进制格式（ASONB）会自动识别，并以相同的格式输出（即，如果是 ASONB 输入，则输出也是 ASONB 格式）。

`query` 还支持流式处理，不过仅限输入文档是 `List` 或者 `Result<List>`，这个跟 ASON 和 ASONB 库的"流式处理"的支持是一致的，详细参考 ASON 和 ASONB 库的文档相关章节 [4.2](https://github.com/hemashushu/ason#42-streaming-deserialization-and-serialization) 和 [3.2](https://github.com/hemashushu/asonb#32-streaming-deserialization-and-serialization)。

ason_query 库还提供了一个 `query_value` 函数，用于对已解析的 ASON 值进行处理并返回新的 ASON 值。函数的签名如下：

```rust
fn query_value(expression: &str, input: AsonValue) -> Result<AsonValue, QueryError>
```

该函数是对 `query` 函数的封装，它不支持流式处理，一般用于测试或者简单的查询操作。

#### 3.2 Validation, formatting and highlighting

ason_query 库还提供了 `validate`, `format...` 和 `highlight...` 等函数，用于对 AQL 表达式进行验证、格式化和语法高亮。函数的签名如下：

```rust
fn validate(expression: &str) -> Result<(), QueryError>

fn format(expression: &str) -> Result<String, QueryError>
fn format_with_options(expression: &str, options: &FormatOptions) -> Result<String, QueryError>

fn highlight_ansi(expression: &str) -> Result<String, AsonError>
fn highlight_html(expression: &str) -> Result<String, AsonError>
fn highlight_spans(expression: &str) -> Result<Vec<HighlightSpan>, AsonError>
```

使用示例：

TODO

## 4 The ASON Query Language Reference

这一节介绍 AQL 的简单语法和基本用法，详细的语法请参考 [ASON Query Language Specification](https://github.com/hemashushu/ason-query/blob/main/docs/specification.md)。 (注：该文档尚未编写)

### 4.1 程序结构

AQL 不存在语句（statement），只由 Expression 组成。Expression 通常是一个函数调用，也可以是对象的属性访问、List的索引访问，甚至可以是一个标识符或者一个字面量。

所有 Expression 都会返回一个 ASON 值（字面量返回自己本身），而这个返回值又可以作为下一个 Expression 的输入，因此通过 Expression 的嵌套和函数链式调用，可以实现复杂的数据处理逻辑。

> AQL 允许多行书写，也允许行注释和块注释。

每执行一次 `aq` 命令，其实就是调用上一节介绍的 `query` 函数，命令行的参数 `EXPRESSION` 将以字符串的形式作为 `expression` 参数的值传入 `query` 函数，连同从标准输入或者文件中读取的数据，函数执行时，产生的值写到标准输出或者文件中。

### 4.2 The `this` keyword、上下文对象以及变量

在 Expression 里，使用 `this` 关键字可以访问 `query` 函数输入的 ASON 值，比如传入对象 `{id: 100, name: "Alice"}`，则 `this` 的值为对象 `{id: 100, name: "Alice"}` 。我们还可以通过"点号操作符"进一步访问输入对象的各个属性值，比如，`this.id` 的值为 `100`，`this.name` 的值为 `"Alice"`。

要注意 `this` 并不总是指向最初的传入 `query` 函数的输入 ASON 值。因为 Expression 可以包含嵌套的匿名函数，`this` 的值会根据当前所在的函数而变化，准确来说，`this` 指向当前函数的输入 ASON 值，这个值也叫 "上下文对象"。

其次，上下文对象也不一定要以 `this` 关键字来引用，例如在嵌套的匿名函数中，我们可以定义任意标识符作为匿名函数的参数，然后通过该标识符来引用当前的上下文对象（这些标识符也称作“变量”，后面会详细介绍）。只是当我们没有显式定义任何标识符来引用当前的上下文对象时（这是一种语法糖），`this` 关键字可以作为默认的上下文对象。

> 在 AQL 中，变量只能通过匿名函数的参数来创建，并且变量是 “只读，不可变”的，一旦创建了就不能被修改。

### 4.3 Expressions

Expression 是 AQL 的基本组成单位。基本的 Expression 类型包括:

- 条件表达式：`if CONDITION { expr } else { expr }`
- 条件表达式变体（条件模式匹配表达式）：`if let PATTERN = EXPRESSION { expr } else { expr } `
- 模式匹配表达式：通过模式匹配对数据进行解构、提取以及返回新的值。例如 `match value { Pattern => expr, _ => expr }`。
- 管道操作：将一个 Expression 的结果传递给下一个函数调用 Expression。例如 `this | map(|x| x * 2) | sum()`。
- 二元操作：对两个操作数进行算术计算、比较、逻辑运算、位运算等。例如 `x + y`, `count >= 5`, `is_enabled && is_active`。
- 一元操作：对单个操作数进行计算。例如 `-x`, `!is_valid`。
- 展开运算：对 Tuple，List 或者 Object 进行展开。例如 `[0, ...list]`，`{id, ...product}`。
- 函数调用：对函数进行调用，传入参数并返回运行的结果。例如 `sum(x)`, `x.sum()`。
- 属性访问：访问对象的属性。例如 `this.name`, `this.address.city`。
- 索引访问：访问数组的元素。例如 `this[0]`, `this[3..10]`, `this[..]`。
- 标识符：引用变量（匿名函数的参数）。例如 `x`, `y`。
- 字面量：表示一个 ASON 值。例如 `42`、`"hello"`、`[11, 13]`, `{id: 100, name: "Alice"}`。
- 括号：用于改变表达式的计算顺序。例如 `(x + y) * z`。(注意空括号是不允许的)

#### 4.3.1 字面量

字面量即直接在书写在程序源代码里的 ASON 值，ASON 值在 AQL 里的书写格式跟在 ASON 文档里的格式相同。ASON 文档里所有类型的 ASON 值都能够在 AQL 中直接使用，例如：

- 数字：例如 `42`, `3.14`。
- 字符：例如 `'a'`, `'文'`, `'😊'`。
- 字符串：例如 `"hello"`。
- 布尔值：例如 `true`, `false`。
- DateTime：例如 `d"2026-11-18T12:34:56Z"`。
- Hexadecimal Byte Data：例如 `h"11 13 17 19"`。
- List：例如 `[1, 2, 3]`。
- Tuple：例如 `(1 true "Alice")`。
- Map：例如 `["red": "#ff0000", "green": "#00ff00"]`。
- Object：例如 `{id: 100, name: "Alice"}`
- Enumeration：例如 `Option::Some(42)`, `Option::None`。

详细的 ASON 值字面量的语法请参考 [ASON 文档的格式说明](https://github.com/hemashushu/ason/blob/main/README.md)。

此外，AQL 还支持以下两种 ASON 值构造方式。

##### 4.3.1.1 连续整数的 List

在 AQL 里，List 能通过“整数范围运算符”来创建。

“整数范围运算符” 的格式为：

- `start..end`
- `start..=end`

其中 `start` 和 `end` 是值为非负整数的表达式。第一种格式表示从 `start` 到 `end-1` 的连续整数，第二种格式表示从 `start` 到 `end` 的连续整数。

当把整数范围运算符放在方括号中时，就会创建一个连续整数的 List。例如：

- `[0..10]` 会创建一个包含从 0 到 9 （不包括 10）的整数 `i32` 的 List。
- `[0..=10]` 会创建一个包含从 0 到 10 （包括 10）的整数的 `i32` 的List。
- `[0_u8..=255_u8]` 会创建一个包含从 0 到 255 的 `u8` 的 List。

在语法里，`start`、整数范围运算符和 `end` 前后允许任意数量的空白符，但整数范围运算符只能在方括号中使用，不能单独使用。例如：`[0 .. 10]` 和 `[ 0 .. 10 ]` 是有效的，而 `0 .. 10`是无效的，因为缺少了方括号。

当整数范围运算符用于构建 List 时，其中的 `start` 和 `end` 不能省略，同时 `start` 必须小于等于 `end`。如果缺少任意一个，或者 `start` 大于 `end`，或者任意一个不是非负整数，都会返回一个运行时错误 "Invalid range"。

`start` 和 `end` 不一定要数字字面量，它们可以是任意值为非负整数的 Expression。例如，假设有一个变量 `length`，其值为 `10`，则：

`[0..length]` 会创建一个包含从 0 到 9 的整数的 List。

又例如有一个 List `x`，其值为 `[10, 20, 30, 40]`，则：

`[0..length(x)]` 会创建一个包含从 0 到 3 的整数的 List。

##### 4.3.1.2 嵌入 Expression 到字面量

在 AQL 中，我们可以将 Expression 嵌入到字面量之中，只要这些 Expression 的返回值为 ASON 值，且符合目标字面量的规范，则可以创建新的字面量。

例如，假设有一个变量 `x`，其值为 `42`，则：

- `[1, 2, x]` 会将变量 `x` 的值与字面量 `1` 和 `2` 组合成一个新的 List，即 `[1, 2, 42]`。
- `[2*x, 3*x]` 会创建一个新的 List `[84, 126]`。
- `{id: x, name: "Alice"}` 会将变量 `x` 的值与字面量 `"Alice"` 组合成一个新的 Object，即 `{id: 42, name: "Alice"}`。

在构建 Object 时，如果变量名刚好跟 Object 的某个 key （即属性名）相同，则可以简写该属性，这是 AQL 的语法特性。

例如：假设有一个变量 `id`, 则 `{id: id, name: "Alice"}` 可以简写为 `{id, name: "Alice"}`。

### 4.3.2 索引访问

索引访问用于获取 List 中的指定位置的元素，格式为 `list[index]`。其中 `list` 是一个值为 List 的 Expression，`index` 是一个值为非负整数的 Expression，表示要访问的元素的索引位置（注意在 AQL 中索引是 0-based）。符号 `[` 必须紧跟在 `list` 的后面，它的前面不能有任意空白符。

索引访问返回 List 中指定位置的元素的值。比如有一个变量 x，其值为 List `[10, 20, 30, 40]`，则：

- `x[0]` 会返回数组的第一个元素 `10`。
- `x[2]` 会返回数组的第三个元素 `30`。
- `x[1+2]` 会返回数组的第四个元素 `40`。

如果索引值超出了 List 的范围，则会返回一个运行时错误 "Out of bounds"。如果索引值为负数，则会返回一个运行时错误 "Negative index"。如果索引值不是整数，则会返回一个运行时错误 "Invalid index"。

在语法里，索引访问当中的 `index` 前后则允许任意数量的空白符，例如： `x[ 3 ]` 和 `x[ 1 + 2 ]` 是有效的索引访问。但 `x [3]` 和 `x [ 1 + 2 ]` 不是有效的索引访问，因为 `[` 和 `x` 之间存在空白符。

#### 4.3.2.1 范围索引访问

除了单独获取一个元素，索引访问还支持通过范围索引获取多个元素，格式为：

- `list[start..end]`
- `list[start..=end]`

其中 `start` 和 `end` 是值为非负整数的 Expression，表示要访问的元素的起始位置和结束位置。跟单独索引访问一样，符号 `[` 必须紧跟在 `list` 的后面，它的前面不能有任意空白符，同时必须保证 `start` 小于等于 `end`。如果 `start` 大于 `end`，或者任意一个不是非负整数，都会返回一个运行时错误 "Invalid range"。如果 `start` 或者 `end` 超出了 List 的范围，则会返回一个运行时错误 "Out of bounds"。

另外，`start` 或者 `end` 是可以省略的，甚至两者都省略也是允许的：

- `list[start..]` 表示从索引 `start` 到 List 的最后一个元素。
- `list[..end]` 表示从索引 0 到 `end-1` 共 `end` 个元素。
- `list[..]` 表示 List 中的所有元素。

注意，上面三种形式都不能使用 `..=` 运算符。

下面是范围索引访问的示例，假设有一个变量 x，其值为 List `[10, 20, 30, 40]`，则：

- `x[1..3]` 会返回 List `[20, 30]`。
- `x[1..=3]` 会返回 List `[20, 30, 40]`。
- `x[..2]` 会返回 List `[10, 20]`。
- `x[2..]` 会返回 List `[30, 40]`。
- `x[..]` 会返回 List `[10, 20, 30, 40]`。


### 4.3.3 属性访问



### 4.3.x 匿名函数


### 4.3.4 变量

在 ASON AQL 中，我们只能通过这种方式来创建 “变量”。
ASON AQL 中的变量是 “只读”，“不可变”的，一旦创建了就不能被修改。




### 解构(Destructuring)

TODO

```js
const user = { id: 1, name: "Alice", age: 25 };

// 1. 基本解构（直接提取同名属性）
let { id, name } = user;

// 2. 重命名
let { id as userId, name } = user;
```

#### 解构当中的剩余(Rest)运算符

剩余运算符用于在解构 Tuple、List 或 Object 时，收集或丢弃剩余的元素或属性。常见的用法包括：

- 对 List 进行解构并收集剩余元素：`if let [head, ... as tail] = list ...` 会将 `list` 的第一个元素赋值给 `head`，其余元素组成的 List 赋值给 `tail`。(还有 `if let [first, ..., last] = list ...` 的用法)，因为 List 的元素数量是可变的，所以只能用条件模式匹配来解构。
- 对 Object 进行解构并收集剩余属性：`|{id, ... as rest}| ...` 会将 Object `context` 的 `id` 属性赋值给 `id`，其余属性组成的 Object 赋值给 `rest`。
- 对 Tuple 进行解构并收集剩余元素：`|(first, ... as rest)| ...` 会将 Tuple `context` 的第一个元素赋值给 `first`，其余元素组成的 Tuple 赋值给 `rest`。

当剩余运算符不加标识符时，会丢弃剩余的元素或属性。例如：
- 对 List：`if let [head, ...] = list ...` 会将 `list` 的第一个元素赋值给 `head`，其余元素被丢弃。
- 对 Object：`|{id, ...}| ...` 会将 Object `context` 的 `id` 属性赋值给 `id`，其余属性被丢弃。
- 对 Tuple：`|(first, ...)| ...` 会将 Tuple `context` 的第一个元素赋值给 `first`，其余元素被丢弃。

注意，剩余运算符只能用于 Tuple、List 或 Object，对于其他类型的数据使用剩余运算符会导致运行时错误。

剩余运算符也常用于 match 模式匹配中充当 “PATTERN”。


### 展开(Spread)运算

展开运算用于对 Tuple、List 或者 Object 进行展开，从而将其元素或属性合并到新的集合中。常见的展开操作包括：

- 对 List 进行展开：`[0, ...list]` 会将 `list` 中的元素展开并插入到新的 List 中（还有 `[...a, ...b]`）。
- 对 Object 进行展开：`{id, ...product}` 会将 `product` 对象的属性展开并合并到新的 Object 中（如果有同名属性，后面的会被丢弃）。
- 在函数调用中展开参数：`sum([], ...args)` 会将 `args` 中的元素作为独立的参数传入 `sum` 函数。

注意，展开运算只能用于 Tuple、List 或 Object，对于其他类型的数据使用展开运算会导致运行时错误。


### 类型提升

### 内置函数

## 文本型 ASON 的类型推断

TODO::