# Rendimiento de Rattle

[Langrify](README.es.md)  /  [English](BENCHMARKS.md) · [简体中文](BENCHMARKS.zh-CN.md) · **Español** · [Português do Brasil](BENCHMARKS.pt-BR.md) · [Français](BENCHMARKS.fr.md)

En un Apple M4, la mediana del tiempo hasta obtener la salida fue de 3749 ms en la primera ejecución de cada uno de 27 programas pequeños de Rattle. [Método de medición](https://langrify.com/es/rattle-benchmarks/) · 2026-12-22

## Apple M4

Filtra las [43 ejecuciones](https://langrify.com/records/rattle-times.csv.txt) por `round = 1` y calcula la mediana de cada columna por separado. El total incluye la gestión del proceso y difiere de la suma de las medianas.

| `mir` (ms) | `theorem` (ms) | `interpret` (ms) | Total (ms) |
| ---: | ---: | ---: | ---: |
| 406 | 3076 | 214 | 3749 |

## [Cloudflare · Linux x86-64](https://langrify.com/es/rattle-benchmarks/#cloudflare)

Rattle `3237c14` · 2 vCPU · 8 GiB RAM

Cada celda muestra la mediana de tres ejecuciones con las bibliotecas ya cargadas. Se excluyen la red y el arranque del contenedor. `theorem` incluye iniciar el proceso, construir la demostración y verificarla.

| Programa | `mir` (ms) | `theorem` (ms) | `interpret` (ms) |
| --- | ---: | ---: | ---: |
| [Hello mínimo](https://langrify.com/es/playground/#ex=hello_mir) | 119 | 4188 | 68 |
| [500 líneas · Suma](https://langrify.com/es/playground/#ex=fare_sum) | 117 | 9706 | 67 |
| [1000 líneas · 99 rutas](https://langrify.com/es/playground/#ex=fare_routes) | 121 | 11172 | 118 |

Dos programas de 500 líneas sumaban 270 tarifas. Al actualizar el total por billete, una prueba alcanzó el límite de 48 segundos. Al sumar por ruta, la verificación pasó y el programa imprimió `2350`. Al repetir el experimento, anota el algoritmo y el entorno además del número de líneas.
