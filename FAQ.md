# Langrify FAQ

[Langrify](README.md)  /  **English** · [简体中文](FAQ.zh-CN.md) · [Español](FAQ.es.md) · [Português do Brasil](FAQ.pt-BR.md) · [Français](FAQ.fr.md)

## What is Langrify?

[Langrify](https://langrify.com/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) is an independent learning platform for the Rattle programming language and AnTT. Run Rattle online, check proofs, compare code with Rust and ask an AI tutor about a compiler error, all from your browser.

## What is the Rattle programming language?

Rattle is an experimental systems programming language from Anthropic. It combines Rust-like syntax with formal specifications in AnTT. [Anthropic · Rattle](https://github.com/anthropics/rattle)

## Where can I run Rattle online?

Open [Hello World](https://langrify.com/playground/#ex=hello) in Langrify. Edit the greeting and run it. Live Rattle code runs on a hosted Linux system.

## How can I learn Rattle without installing it?

Follow the browser lessons from variables to proofs. Keep predictions and results together in a notebook. [30 days of Rattle and AnTT](LEARNING-PATH.md) · [Notebook Lab](https://langrify.com/lab/)

## How does Rattle differ from Rust?

In the maximum experiment, Rattle checks a postcondition before execution. The Rust program tests the same rule with assertions over every pair of bytes. [Rattle vs. Rust](RATTLE-VS-RUST.md)

## What is AnTT?

AnTT is a proof assistant based on dependent type theory. In Rattle, `requires` states what the caller must establish and `ensures` describes what the function promises on return. [AnTT](https://langrify.com/antt-cheat-sheet/)

## Is Langrify free?

Reading the lessons and viewing recorded results is free. Live Rattle runs and proof checks use credits based on server time, even for unchanged examples. AI tutoring uses credits based on input and output tokens. See [free credits and rates](https://langrify.com/pricing/).

## How fast is the Rattle compiler?

On an Apple M4, the median time to output was 3,749 ms across 27 small Rattle programs, using the first run of each. [Rattle benchmarks](BENCHMARKS.md)

## Is Langrify affiliated with Anthropic?

No. Zuse developed Langrify independently. Anthropic publishes Rattle and does not endorse Langrify. [Langrify](https://langrify.com/info/about/)
