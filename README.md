# ASON Query

_ASON Query_ is a powerful tool for processing ASON data. It can query, manipulate, and generate new ASON data.

ASON Query also serves as an interpreter for the _ASON Query Language (AQL)_.

<!-- @import "[TOC]" {cmd="toc" depthFrom=2 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [它是如何工作的？](#它是如何工作的)

<!-- /code_chunk_output -->

## 它是如何工作的？

_ASON Query_ （以下简称 _aq_）从标准输入 stdin（或者指定的文件 、管道 pipe）读取 ASON 数据，然后根据查询表达式（query expression）构建新的 ASON 数据，并输出到标准输出 stdout（或者指定的文件、管道 pipe）。

例如有一个 ASON 格式的文件 `inventory.ason`，它的数据是：

```json5
[
    {id: 101, quantity: 11},
    {id: 102, quantity: 13},
    {id: 103, quantity: 17},
    {id: 104, quantity: 19},
]
```

现在要计算所有产品的总数量，则可以运行下面的命令：

`aq '.[].quantity.sum()' inventory.ason`

其中 `'.[].quantity.sum()'` 是查询表达式（后面的章节会详细讲解），`inventory.ason` 是输入的数据的文件名。程序运行完之后输出结果 `60`。

![How aq works](./images/how-aq-works.png)

如果输入的数据和查询表达式都没有错误，则 aq 运行后输出的结果也是一个有效的 ASON 数据。我们可以把前一个 aq 输出的结果通过管道作为下一个 aq 的输入，通过一系列的查询从而可以实现非常强大的查询。比如想要查询 "数量大于 15 的产品的所占的比例"，我们可以通过几个步骤实现：

1. 计算所有商品的总量。
2. 筛选数量大于 15 的商品。
3. 将筛选后的每个商品的数量除于商品的总量，即得到这些商品的数量所占的比例。

将上面 3 个步骤写成相应的查询表达式，然后通过 Shell 的管道将三个 aq 程序串联起来，得到的命令如下：

```sh
cat inventory.ason | \
  aq '(., .[].quantity.sum())' | \
  aq '(.0.filter(.quantity > 15), .1)' | \
  aq '.0.map({id: .id, percent: .quantity / parent.1})'
```

注：这些查询表达式可能没那么容易读懂，但请不要紧张，后面的章节会详细讲解，这里只是为了演示 aq 和 Shell 管道的用法。

程序运行完后输出结果：

```json5
[
    {id: 103, percent: 28},
    {id: 104, percent: 31},
]
```

![How aq and pipe works](./images/how-aq-and-pipe-works.png)

因为使用一系列的查询的操作很常见，所以 aq 内置了管道功能，比如上面的例子可以将 3 个查询表达式使用符号 '|' 连接起来，然后只需运行 aq 一次：

```sh
aq '(., .[].quantity.sum()) |
>   (.0.filter(.quantity > 15), .1) |
>    .0.map({
>       id: .id
>       percent: f32(.quantity) / parent.1
>   })' inventory.ason
```

注：如果你已经了解过查询语言，你也许已注意到前两个查询是可以合并为一个的，这里之所以这样写只是为了演示 aq 的管道功能。

总的来说，aq 像一个只有一个参数和只有一个返回值的函数，查询表达式就是该函数的身体（body）。一个 ASON 数据通过（pass through）这个函数，得到一个新的 ASON 数据。

## 快速开始

### 安装 aq

首先确认你的系统环境已安装好 [Rust](https://rustup.rs/) 开发工具，并且确认你已把目录 `~/.cargo/bin` 追加到你的系统环境变量 `$PATH` 里。

然后运行命令 `cargo install ason-query`，命令运行完之后，会在目录 `~/.cargo/bin` 里添加可执行文件 `aq`，这样就完成安装 aq 了。注意

除此之外，也可以通过源代码的方式安装：从 ASON Query 的 [代码仓库](https://github.com/hemashushu/ason-query) 下载源代码，然后在源代码的顶层目录里运行命令 `cargo build --release`，就可以在目录 `target/release` 得到可执行文件 `aq`，把它复制到环境变量 `$PATH` 任一目录里就完成安装了。

也可以在源代码的顶层目录里运行命令 `cargo install --path .`，命令运行完之后结果跟第一种方法是相同的。

### 命令行的使用方法


### 示例

要了解 aq 是如何工作的以及查询表达式是如何书写的，最好的方法是通过示例来实践。

提示：不要仅复制示例的代码到虚拟终端运行，最好花点时间敲一遍这些代码，如果在运行时发生异常也不必紧张，只需仔细检查输入的代码以及步骤是否一致即可。经过一些时间之后，你就会自然学会 aq 以及查询表达式。

