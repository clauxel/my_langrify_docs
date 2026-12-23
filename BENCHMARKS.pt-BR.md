# Desempenho do Rattle

[Langrify](README.pt-BR.md)  /  [English](BENCHMARKS.md) · [简体中文](BENCHMARKS.zh-CN.md) · [Español](BENCHMARKS.es.md) · **Português do Brasil** · [Français](BENCHMARKS.fr.md)

Em um Apple M4, a mediana do tempo até a saída foi de 3749 ms na primeira execução de cada um dos 27 pequenos programas em Rattle. [Método de medição](https://langrify.com/pt/rattle-benchmarks/) · 2026-12-22

## Apple M4

Filtre as [43 execuções](https://langrify.com/records/rattle-times.csv.txt) por `round = 1` e calcule a mediana de cada coluna separadamente. O total inclui o custo de iniciar e gerenciar a execução e difere da soma das medianas.

| `mir` (ms) | `theorem` (ms) | `interpret` (ms) | Total (ms) |
| ---: | ---: | ---: | ---: |
| 406 | 3076 | 214 | 3749 |

## [Cloudflare · Linux x86-64](https://langrify.com/pt/rattle-benchmarks/#cloudflare)

Rattle `3237c14` · 2 vCPU · 8 GiB RAM

Cada célula mostra a mediana de três execuções com as bibliotecas já carregadas. A medição exclui a rede e a inicialização do contêiner. `theorem` inclui iniciar o processo, construir a prova e verificá-la.

| Programa | `mir` (ms) | `theorem` (ms) | `interpret` (ms) |
| --- | ---: | ---: | ---: |
| [Hello mínimo](https://langrify.com/pt/playground/#ex=hello_mir) | 119 | 4188 | 68 |
| [500 linhas · Soma](https://langrify.com/pt/playground/#ex=fare_sum) | 117 | 9706 | 67 |
| [1000 linhas · 99 rotas](https://langrify.com/pt/playground/#ex=fare_routes) | 121 | 11172 | 118 |

Dois programas de 500 linhas somavam 270 tarifas. Ao atualizar o total a cada passagem, uma tentativa atingiu o limite de 48 segundos para a prova. A soma por rota passou na verificação e imprimiu `2350`. Ao repetir, registre também o algoritmo e o ambiente.
