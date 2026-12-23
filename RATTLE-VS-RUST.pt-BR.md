# Rattle e Rust lado a lado

[Langrify](README.pt-BR.md)  /  [English](RATTLE-VS-RUST.md) · [简体中文](RATTLE-VS-RUST.zh-CN.md) · [Español](RATTLE-VS-RUST.es.md) · **Português do Brasil** · [Français](RATTLE-VS-RUST.fr.md)

No experimento do máximo, Rattle verifica uma pós-condição antes da execução. O programa em Rust testa a mesma regra com asserções para cada par de bytes. [24 pares em oito temas](https://langrify.com/pt/rattle-vs-rust/)

## [Quantos pares você pode testar?](https://langrify.com/pt/rattle-vs-rust/#maximum)

Dois valores `u8` geram 256 × 256 = 65 536 pares. Inverta a comparação de `max`. A asserção em Rust falha em `(0, 1)` com resultado `0`. Rattle não consegue provar que o resultado é maior ou igual a ambas as entradas.

## [Remova `ensures`](https://langrify.com/pt/rattle-vs-rust/#case-without-contract)

Mantenha o ramo errado e apague a pós-condição. O verificador perde a regra que revelava o erro. Restaure a condição, corrija o código e teste `(5, 5)`.

## [Índice 2](https://langrify.com/pt/rattle-vs-rust/#bounds)

Em um vetor de dois elementos, apenas 0 e 1 são índices válidos. Permitir 2 invalida a prova de limites em Rattle. O exemplo em Rust gera um panic ao ler esse índice.

## [`255 + 1`](https://langrify.com/pt/rattle-vs-rust/#overflow)

Compare as compilações em Rust. A soma com verificação gera um panic. Com `-C overflow-checks=no` o byte volta a 0. Qual limite tornaria seguro somar um em Rattle?

[Rust · Verus · Kani · Dafny · Lean](https://langrify.com/pt/rattle-alternatives/) · [Desempenho do Rattle](BENCHMARKS.pt-BR.md)
