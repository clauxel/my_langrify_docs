# Rattle vs. Rust

[Langrify](README.md)  /  **English** · [简体中文](RATTLE-VS-RUST.zh-CN.md) · [Español](RATTLE-VS-RUST.es.md) · [Português do Brasil](RATTLE-VS-RUST.pt-BR.md) · [Français](RATTLE-VS-RUST.fr.md)

In the maximum experiment, Rattle checks a postcondition before execution. The Rust program tests the same rule with assertions over every pair of bytes. [24 pairs across eight topics](https://langrify.com/rattle-vs-rust/)

## [How many pairs can you test?](https://langrify.com/rattle-vs-rust/#maximum)

Two `u8` inputs give 256 × 256 = 65,536 pairs. Reverse the comparison in `max`. The Rust assertion fails at `(0, 1)` with result `0`. Rattle cannot prove that the result is at least both inputs.

## [Remove `ensures`](https://langrify.com/rattle-vs-rust/#case-without-contract)

Keep the wrong branch and remove the postcondition. The checker loses the rule that exposed the bug. Restore the condition, repair the code and test `(5, 5)`.

## [Index 2](https://langrify.com/rattle-vs-rust/#bounds)

For a two-element array, only indices 0 and 1 are valid. Allowing 2 breaks the Rattle bounds proof. The Rust example panics when it reads that index.

## [`255 + 1`](https://langrify.com/rattle-vs-rust/#overflow)

Compare the Rust builds. The checked addition panics, while the build with `-C overflow-checks=no` returns 0 for this byte sum. Which bound would make the addition safe in Rattle?

[Rust · Verus · Kani · Dafny · Lean](https://langrify.com/rattle-alternatives/) · [Rattle benchmarks](BENCHMARKS.md)
