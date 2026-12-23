# Rattle benchmarks

[Langrify](README.md)  /  **English** · [简体中文](BENCHMARKS.zh-CN.md) · [Español](BENCHMARKS.es.md) · [Português do Brasil](BENCHMARKS.pt-BR.md) · [Français](BENCHMARKS.fr.md)

On an Apple M4, the median time to output was 3,749 ms across 27 small Rattle programs, using the first run of each. [Measurement notes](https://langrify.com/rattle-benchmarks/) · 2026-12-22

## Apple M4

Filter the [43 recorded runs](https://langrify.com/records/rattle-times.csv.txt) to `round = 1` and take each column’s median separately. The total includes runner overhead. Adding stage medians gives a different value.

| `mir` (ms) | `theorem` (ms) | `interpret` (ms) | Total (ms) |
| ---: | ---: | ---: | ---: |
| 406 | 3076 | 214 | 3749 |

## [Cloudflare · Linux x86-64](https://langrify.com/rattle-benchmarks/#cloudflare)

Rattle `3237c14` · 2 vCPU · 8 GiB RAM

Each cell is the median of three runs with warm libraries. Timings exclude network and container startup. The `theorem` column includes starting the proof process, building the proof and checking it.

| Program | `mir` (ms) | `theorem` (ms) | `interpret` (ms) |
| --- | ---: | ---: | ---: |
| [Minimal Hello](https://langrify.com/playground/#ex=hello_mir) | 119 | 4188 | 68 |
| [500 lines · Fare total](https://langrify.com/playground/#ex=fare_sum) | 117 | 9706 | 67 |
| [1,000 lines · 99 routes](https://langrify.com/playground/#ex=fare_routes) | 121 | 11172 | 118 |

Why can two 500-line programs behave differently? Both summed 270 fares. Updating the total after every ticket hit a 48-second proof limit in one trial. Grouping fares by route passed and printed `2350`. Record the algorithm and environment alongside the line count when you repeat the experiment.
