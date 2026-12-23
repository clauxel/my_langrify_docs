# Langrify · Aprende Rattle y AnTT programando

[English](README.md) · [简体中文](README.zh-CN.md) · **Español** · [Português do Brasil](README.pt-BR.md) · [Français](README.fr.md)

[Langrify](https://langrify.com/es/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) es una plataforma independiente para aprender el lenguaje de programación Rattle y AnTT. Desde el navegador puedes compilar y ejecutar Rattle, verificar demostraciones, comparar código con Rust y consultar errores con un tutor de IA.

[Editor](https://langrify.com/es/playground/) · [Laboratorio](https://langrify.com/es/lab/) · [18 ejercicios seleccionados de Rattle](EXAMPLES.es.md) · [Rattle y AnTT en 30 días](LEARNING-PATH.es.md)

[Rattle frente a Rust](RATTLE-VS-RUST.es.md) · [Rendimiento de Rattle](BENCHMARKS.es.md) · [Preguntas frecuentes sobre Langrify](FAQ.es.md) · [Recursos de Rattle](RESOURCES.es.md)

## ¿Por qué pasa la prueba un máximo que siempre devuelve 255?

Abre [el máximo](https://langrify.com/es/playground/#ex=max-contract). Las dos llamadas imprimen `7` y `200`. Ahora abre la [versión con el contrato débil](https://langrify.com/es/#maximum). Para dos bytes entre 0 y 255, esta condición solo exige que el resultado sea al menos tan grande como cada entrada.

```text
ensures { x ≤ result × y ≤ result }
```

Para `max(3, 7)`, tanto 7 como 255 cumplen la condición. Deja `255` en el cuerpo y sustituye la cláusula completa por la siguiente. Verifica la demostración otra vez.

```text
ensures {
    x ≤ result × y ≤ result ×
    (result ≡ x ⊎ result ≡ y)
}
```

Lee `×` como «y», `⊎` como «o» y `≡` como «igual a». Ahora el resultado debe ser una de las entradas. Repara el cuerpo con `if x < y { y } else { x }` y prueba el empate `(5, 5)`.

## Del ejemplo al cuaderno

En el [ferri](https://langrify.com/es/playground/#ex=ticket_contract), cambia `age < 6` por `age <= 6`. ¿Cuánto paga alguien que acaba de cumplir seis años? Pide una pista al tutor antes de leer la solución.

Descarga el archivo original de [la taquilla](parcel-locker.es.ipynb) desde GitHub e impórtalo en el [laboratorio](https://langrify.com/es/lab/). Ejecuta cada celda de código por separado con **Shift + Enter**. La segunda falla a propósito. ¿Qué ocurre con un paquete de 30 cm?

## Del primer programa a la prueba

AnTT es un asistente de demostración basado en la teoría de tipos dependientes. En Rattle, `requires` indica qué debe cumplir quien llama a la función y `ensures` qué garantiza la función al devolver el resultado.

[Inicio](https://langrify.com/es/learn/#hello-world) · [Contratos](https://langrify.com/es/learn/#contracts) · [30 experimentos](https://langrify.com/es/learn/#experiments) · [Instalación local](https://langrify.com/es/learn/#install) · [Guía de AnTT](https://langrify.com/es/antt-cheat-sheet/) · [Seis casos de panic](https://langrify.com/es/examples/#panic)

En el experimento del máximo, Rattle comprueba una poscondición antes de ejecutar el programa. El programa Rust prueba la misma regla con aserciones para cada par de bytes. [Rattle / Rust](https://langrify.com/es/rattle-vs-rust/#maximum)

Una prueba solo cubre las propiedades escritas bajo los supuestos de las herramientas. Consulta el [método de verificación](https://langrify.com/es/methodology/). Evita incluir datos sensibles en preguntas al tutor o enlaces compartidos. [Privacidad](https://langrify.com/es/info/privacy/)

Leer las lecciones y consultar resultados grabados es gratis. Las ejecuciones y verificaciones de Rattle en vivo consumen créditos según el tiempo de servidor, incluso sin editar el ejemplo. El tutor de IA cobra por los tokens de entrada y salida. Consulta los [créditos gratuitos y las tarifas](https://langrify.com/es/pricing/).

---

Zuse desarrolló Langrify de forma independiente. Anthropic publica Rattle y no patrocina ni avala Langrify. [Anthropic · Rattle](https://github.com/anthropics/rattle)
