# Rattle 性能实测

[Langrify](README.zh-CN.md)  /  [English](BENCHMARKS.md) · **简体中文** · [Español](BENCHMARKS.es.md) · [Português do Brasil](BENCHMARKS.pt-BR.md) · [Français](BENCHMARKS.fr.md)

在 Apple M4 上，对 27 个小型 Rattle 程序各取首次运行，从启动到输出的耗时中位数为 3,749 毫秒。 [测量说明](https://langrify.com/zh/rattle-benchmarks/) · 2026-12-22

## Apple M4

下载 [43 次运行记录](https://langrify.com/records/rattle-times.csv.txt)，筛选 `round = 1`，分别计算各列中位数。总耗时包含运行器开销，各阶段的中位数相加会得到不同的值。

| `mir` (ms) | `theorem` (ms) | `interpret` (ms) | 总耗时 (ms) |
| ---: | ---: | ---: | ---: |
| 406 | 3076 | 214 | 3749 |

## [Cloudflare · Linux x86-64](https://langrify.com/zh/rattle-benchmarks/#cloudflare)

Rattle `3237c14` · 2 vCPU · 8 GiB RAM

每格取库已预热时三次运行的中位数，排除网络和容器启动时间。`theorem` 包含证明进程的启动、证明构建与检查。

| 程序 | `mir` (ms) | `theorem` (ms) | `interpret` (ms) |
| --- | ---: | ---: | ---: |
| [极简 Hello](https://langrify.com/zh/playground/#ex=hello_mir) | 119 | 4188 | 68 |
| [500 行 · 票价累加](https://langrify.com/zh/playground/#ex=fare_sum) | 117 | 9706 | 67 |
| [1000 行 · 99 条航线](https://langrify.com/zh/playground/#ex=fare_routes) | 121 | 11172 | 118 |

两份 500 行程序都计算 270 张票的总价。逐张累加的版本有一次触及 48 秒的证明时限。按路线分组累加的版本通过并输出 `2350`。复现实验时，除了行数，也要记录累加方式和环境。
