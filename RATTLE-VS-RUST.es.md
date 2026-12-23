# Rattle frente a Rust

[Langrify](README.es.md)  /  [English](RATTLE-VS-RUST.md) · [简体中文](RATTLE-VS-RUST.zh-CN.md) · **Español** · [Português do Brasil](RATTLE-VS-RUST.pt-BR.md) · [Français](RATTLE-VS-RUST.fr.md)

En el experimento del máximo, Rattle comprueba una poscondición antes de ejecutar el programa. El programa Rust prueba la misma regla con aserciones para cada par de bytes. [24 pares en ocho temas](https://langrify.com/es/rattle-vs-rust/)

## [¿Cuántos pares puedes probar?](https://langrify.com/es/rattle-vs-rust/#maximum)

Dos valores `u8` dan 256 × 256 = 65 536 pares. Invierte la comparación de `max`. La aserción de Rust falla en `(0, 1)` con resultado `0`. Rattle no puede demostrar que el resultado sea mayor o igual que ambas entradas.

## [Quita `ensures`](https://langrify.com/es/rattle-vs-rust/#case-without-contract)

Conserva la rama equivocada y borra la poscondición. El verificador pierde la regla que revelaba el error. Restaura la condición, corrige el código y prueba `(5, 5)`.

## [Índice 2](https://langrify.com/es/rattle-vs-rust/#bounds)

En un arreglo de dos elementos solo valen 0 y 1. Admitir 2 impide demostrar el límite en Rattle. El ejemplo en Rust produce un panic al leer ese índice.

## [`255 + 1`](https://langrify.com/es/rattle-vs-rust/#overflow)

Compara las compilaciones de Rust. La suma comprobada provoca un panic. Con `-C overflow-checks=no` el byte vuelve a 0. ¿Qué límite permitiría sumar uno sin riesgo en Rattle?

[Rust · Verus · Kani · Dafny · Lean](https://langrify.com/es/rattle-alternatives/) · [Rendimiento de Rattle](BENCHMARKS.es.md)
