---
title: 'Zig、C、Rust 与 Go：什么活儿用什么语言'
description: 'Mihalis Tsoukalos 把 Zig、C、Rust、Go 四种语言放在一起比较，说明他在什么情况下会选哪一种：C 适合既有项目和硬件，Rust 适合内存错误会变成安全问题的程序，Go 适合网络服务和复杂命令行工具，Zig 适合小工具和需要掌控每一字节内存的代码。'
contentKind: translation
source:
  title: 'Zig, C, Rust and Go: Which One for Which Job'
  url: 'https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/'
  publishedDate: '2026-12-05'
  author:
    name: 'Mihalis Tsoukalos'
    url: 'https://www.mtsoukalos.eu/'
pubDate: '2026-12-12'
category: '翻译'
tags: ['Zig', 'C', 'Rust', 'Go', '系统编程']
draft: false
---

本文译自 Mihalis Tsoukalos 的文章。[英文原文](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/)

今年我写了[《系统编程为什么选 Zig 而不选 Rust》](https://www.mtsoukalos.eu/2026/04/why-zig-over-rust-for-systems-programming/)、[《Zig 还是 Go：我怎么选》](https://www.mtsoukalos.eu/2026/10/zig-or-go-how-i-choose/)和[《系统编程为什么选 Zig 而不选 C》](https://www.mtsoukalos.eu/2026/11/why-zig-over-c-for-systems-programming/)。每篇都是拿 Zig 和另一种语言比，而且大多数时候 Zig 胜出，看起来好像我觉得 Zig 是万能答案。我并不这么想。这篇文章把四种语言放在一起，说说我会在什么情况下选哪一种。

> ***注（2026 年 12 月 9 日补充）：**这类文章流量很大，所以我想把一件事说清楚。文章里的内容全是我的个人意见，是我自己工作中遵循的准则，不是给任何人的规则或定律。如果你的工作或团队和我的不同，你的答案完全可以不同，这没什么问题。*

## C

当代码必须住进一个已经用 C 写成的东西里时，我选 C。给一个 UNIX 工具打补丁、写一个内核模块、给现有的 C 库加一个函数，都应该用 C，因为没人愿意为了一个文件，在项目里再引入第二种语言和第二个编译器。当硬件替我做选择时，我也选 C，比如那些厂商只提供 C 编译器的微控制器。最后一个理由是时间。~~一个 1990 年代的 C 程序至今仍能编译~~ C 变化很慢，一个 1990 年代的 C 程序只需要几处小改动或几个编译选项，今天就能构建出来。所以如果我知道一个程序二十年内没人会碰它，我可能会用 C 来写。

## Rust

当内存错误会变成安全问题时，我选 Rust。四种语言里，只有 Rust 没有垃圾回收器，却能在编译时阻止我在释放内存之后再使用它。C 和 Zig 都做不到这一点，我在[《Zig 能发现哪些内存错误？》](https://www.mtsoukalos.eu/2026/11/which-memory-bugs-does-zig-catch/)里演示过。对于读取我不信任的人提供的数据的程序——比如文件格式解析器、网络协议或密码学库——这份保证值得借用检查器要求的额外付出。在我无法逐一确认每个人有多仔细的大团队里，也是如此。Rust 是我最不喜欢的语言，我平时不用它。我写过一篇文章说明原因，但对于这类程序，我不会反对用它。

## Go

网络服务，以及要和数据库、消息队列、HTTP API 打交道的程序，我选 Go。Go 标准库几乎包含了这类程序需要的一切，而 goroutine 让并发部分写起来很容易。我在[《给 Go 的锁分片：四种缓存设计的基准测试》](https://www.mtsoukalos.eu/2026/11/shard-your-locks-in-go-benchmarking-four-cache-designs/)里测过这样一个程序。带命令和子命令的复杂命令行工具，比如 `docker` 和 `hugo`，我也选 Go。这两个工具都用的 `cobra` 包负责命令、子命令和它们的标志位，`viper` 包则从文件和环境变量里读取配置。当别人要维护这个程序很多年时，我选它，因为 Go 兑现了自己的承诺：为 Go 1 写的代码至今仍能编译。对于这类工作，垃圾回收器不是问题。当我需要快速拿出一个能用的版本时，Go 仍然是我所知最快的方法。

命令行工具要在别人的机器上运行。下面这条命令在我的 Mac 上构建一个面向 ARM 上 Linux 的静态链接可执行文件，不需要再安装任何东西。`file` 的输出我做了缩减：

```console
$ GOOS=linux GOARCH=arm64 go build -o hello-linux-arm64 hello.go

$ file hello-linux-arm64

hello-linux-arm64: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, ...
```

## Zig

小型 UNIX 工具、我想决定每一字节内存从哪里来的代码，以及~~读写二进制格式的程序~~读写我信任的二进制数据的程序，我选 Zig。内存那部分我写在[《Zig 的分配器：用哪个、什么时候用》](https://www.mtsoukalos.eu/2026/10/allocators-in-zig-which-one-and-when/)里。当我必须调用 C 库时，我选它，因为 Zig 直接使用 C ABI，还能用同一条命令构建 C 代码，我在[《Zig 中的 C 字符串》](https://www.mtsoukalos.eu/2026/12/c-strings-in-zig/)里就是这么做的。当我想理解操作系统在做什么时，我也选它，因为 Zig 不向我隐藏系统调用。Zig 还没到 1.0 版，迄今每个版本都弄坏过我的一些代码，[《@cImport() 在 Zig 0.17 中没了》](https://www.mtsoukalos.eu/2026/10/cimport-removed-in-zig-0.17/)就是一个例子，所以对于必须多年不碰的程序，我不会选它。

## 不止一种

这四种语言并不互相排斥。Zig 能编译 C 文件、调用 C 函数，所以一个 C 项目可以一次一个文件地引入 Zig 代码。Rust 和 Go 也都能调用 C，不过 cgo 会让 Go 程序的构建和交叉编译变难。`zig cc` 命令对从不写 Zig 的人也有用，因为它无需任何额外配置就能交叉编译 C 代码。下面这条命令在我的 Mac 上为 Linux 构建一个 C 程序：

```console
$ zig cc -target x86_64-linux-musl -o hello-linux-x86_64 hello.c

$ file hello-linux-x86_64

hello-linux-x86_64: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, ...
```

## 我怎么选

以下是我问自己的问题，按顺序排列：

- 代码要进一个现有项目吗？*我用这个项目的语言。*
- 目标平台只有 C 编译器吗？我用 C。
- 它读取我不信任的人提供的数据，而且内存错误会成为安全问题吗？我用 Rust。
- 它是别人要维护很多年的网络服务吗？我用 Go。
- 它是带命令和子命令的命令行工具吗？我用 Go。
- 它是小工具、内存有硬性上限的程序，或者调用 C 库的代码吗？我用 Zig。
- 我想了解某样东西底层是怎么工作的吗？我用 Zig。

## 结语

这些天我写的新代码大多是 Zig 或 Go，因为我写的多数是工具、服务、编译器、解释器和书中的示例。这更多说明的是我的工作，而不是这些语言。如果我的工作是固件，我会多写 C；如果是浏览器，我会写 Rust。

我写的相关书籍是《Practical Systems Programming in Go》和《Systems Programming with Zig》。
