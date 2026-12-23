# Rattle 与 Rust 对比

[Langrify](README.zh-CN.md)  /  [English](RATTLE-VS-RUST.md) · **简体中文** · [Español](RATTLE-VS-RUST.es.md) · [Português do Brasil](RATTLE-VS-RUST.pt-BR.md) · [Français](RATTLE-VS-RUST.fr.md)

在最大值实验里，Rattle 在执行前检查后置条件。Rust 程序则用断言遍历每一对字节，测试同一条规则。 [8 个主题、24 组对照](https://langrify.com/zh/rattle-vs-rust/)

## [能测多少组输入？](https://langrify.com/zh/rattle-vs-rust/#maximum)

两个 `u8` 共有 256 × 256 = 65,536 对输入。反转 `max` 的比较符号，Rust 断言在 `(0, 1)` 处失败，实际值为 `0`。Rattle 无法证明结果不小于两个输入。

## [删除 `ensures`](https://langrify.com/zh/rattle-vs-rust/#case-without-contract)

保留错误分支，删掉后置条件，检查器就失去了暴露错误的那条规则。恢复条件，修复代码，再试 `(5, 5)`。

## [下标 2](https://langrify.com/zh/rattle-vs-rust/#bounds)

长度为 2 的数组只有下标 0 和 1 有效。允许 2 会使 Rattle 的边界证明失败，Rust 示例读到该下标时会触发 panic。

## [`255 + 1`](https://langrify.com/zh/rattle-vs-rust/#overflow)

对照两个 Rust 构建。开启溢出检查会触发 panic，使用 `-C overflow-checks=no` 时这个字节加法得到 0。要让 Rattle 中的加一安全，输入上限该是多少？

[Rust · Verus · Kani · Dafny · Lean](https://langrify.com/zh/rattle-alternatives/) · [Rattle 性能实测](BENCHMARKS.zh-CN.md)
