# Langrify · Learn Rattle and AnTT by writing code

**English** · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · [Français](README.fr.md)

[Langrify](https://langrify.com/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) is an independent learning platform for the Rattle programming language and AnTT. Run Rattle online, check proofs, compare code with Rust and ask an AI tutor about a compiler error, all from your browser.

[Playground](https://langrify.com/playground/) · [Notebook Lab](https://langrify.com/lab/) · [18 selected Rattle exercises](EXAMPLES.md) · [30 days of Rattle and AnTT](LEARNING-PATH.md)

[Rattle vs. Rust](RATTLE-VS-RUST.md) · [Rattle benchmarks](BENCHMARKS.md) · [Langrify FAQ](FAQ.md) · [Rattle resources](RESOURCES.md)

[![Langrify shows a Rattle maximum function with its postcondition highlighted and the recorded proof result.](assets/langrify-en.jpg)](https://langrify.com/playground/#ex=max-contract)

**Can a function return 255 for every input and still pass a proof check?** Yes, even if you named it `max`. The interesting part is figuring out which promise you forgot to write.

**Langrify makes proofs approachable by starting with a question you can answer in your head.** You already know the larger of 3 and 7. That leaves you free to ask why a checker would accept 255.

If you know how an `if` statement works, you can follow the first experiment. If you already write Rust, try the [paired editors](https://langrify.com/rattle-vs-rust/#maximum) and see where each tool catches the same mistake.

## Try the 255 experiment

[Open the maximum function](https://langrify.com/playground/#ex=max-contract) and select **Run**. The two calls should print `7` and `200`. The larger number comes from a different side each time.

The function takes two unsigned bytes. Each can be anything from 0 to 255. Suppose we promise that the answer is at least as large as both inputs.

```text
ensures { x ≤ result × y ≤ result }
```

A function that always returns 255 keeps that promise. For the call `max(3, 7)`, both 3 and 7 are less than 255. Yet the answer we wanted was 7.

1. Open the [weaker version in the lesson](https://langrify.com/#maximum) and follow **Inspect the weaker contract**.
2. Choose **Check proofs**. Then select **Run** and compare the two answers with the original.
3. Leave the body set to `255`. Replace the entire `ensures` clause with the one below and check again.

```text
ensures {
    x ≤ result × y ≤ result ×
    (result ≡ x ⊎ result ≡ y)
}
```

Read `×` as **and**, `⊎` as **or** and `≡` as **equals**. The last line requires the answer to be one of the inputs. That single condition rules out 255 for the pair (3, 7).

<details>
<summary><strong>Can you repair the function without changing the contract?</strong></summary>

Return the second value when the first is smaller. Otherwise return the first.

```text
if x < y { y } else { x }
```

Check the proof again. Then try the tie case (5, 5). Both branches would satisfy the contract because the two values are equal.

</details>

## Pick a question

The ferry exercise is a particularly good introduction to boundary errors. You can work out the fare for a six-year-old on paper before reading a single line of Rattle.

| Question | Experiment |
| --- | --- |
| Who pays on their sixth birthday? | [Ferry fares](https://langrify.com/playground/#ex=ticket_contract) · Change `age < 6` to `age <= 6`. Work out which passenger now travels free. |
| When does a simple scan beat binary search? | [Search race](https://langrify.com/playground/#ex=search_race) · Look for 1, 64 and 150 in a sorted deck of 127 cards. Count the cards inspected. |
| How many multiplications does 2³¹ take? | [Fast powers](https://langrify.com/playground/#ex=fast_power) · Compare 31 multiplications with 9, then change the exponent. |
| What makes a heart beat faster? | [Pixel heart](https://langrify.com/playground/#ex=heart_pulse) · Change the frame delay, then change the peaks. Which edit changes the shape? |

[Explore 18 selected programs](EXAMPLES.md) for puzzles, animation, data structures, error handling and contracts. The [examples guide](https://langrify.com/examples/#panic) also walks through six programs that panic, with the triggering inputs and a successful second run for each. [All programs in the Playground](https://langrify.com/playground/)

## Take an experiment into Notebook Lab

**[Will the parcel fit?](parcel-locker.ipynb)** is a small Rattle notebook you can try in Langrify. A locker accepts parcels up to 30 cm. Three short programs show how a weak promise can pass, how a stronger one exposes an error and how one character fixes the boundary.

1. Open the notebook above and select **Download raw file** on GitHub.
2. In [Notebook Lab](https://langrify.com/lab/), choose **File → Upload…** and select `parcel-locker.ipynb`.
3. Select a code cell and press **Shift + Enter**. Run the cells individually. The middle program deliberately fails its proof. Try to name the failing input before reading the explanation.

Each code cell is a complete program. Keep predictions in Markdown cells, save a checkpoint before an experiment and download the notebook with your notes. For a multi-file proof, register a supporting file in a separate cell with `%%file specs/Lib.antt` on the first line. The [two-file maximum lesson](https://langrify.com/what-is-rattle/) explains what belongs there.

## Find your way through the course

- **[Quick Start](https://langrify.com/learn/#hello-world)** — Change the greeting, read the output and trace the text from a string to the bytes written by the program. Then track two scores and debug a three-way maximum.
- **[All Syntax](https://langrify.com/learn/#contracts)** — Start with `requires` and `ensures`. Follow the examples into borrowing, loops, invariants, generics, async code and vector operations.
- **[Rattle Experiments](https://langrify.com/learn/#experiments)** — Work through 30 experiments. Try [counting bytes in a string](https://langrify.com/learn/#exp-length-units) or [checking whether a loop finishes](https://langrify.com/learn/#exp-loop-termination).
- **[Local Installation](https://langrify.com/learn/#install)** — Choose a setup for Linux, WSL 2 or Apple Silicon and check that the toolchain works.

Keep the [AnTT cheat sheet](https://langrify.com/antt-cheat-sheet/) open while you work. It includes copyable symbols, keyboard shortcuts and a walkthrough of an unfinished proof. Try searching for `requires` when you're unsure whether a condition belongs to the caller or the function.

## Compare Rattle and Rust

The [side-by-side editors](https://langrify.com/rattle-vs-rust/) offer 24 paired examples across eight topics. Edit either program or choose **Run both**.

A thoughtful comparison pairs **Incorrect** with [**Remove ensures**](https://langrify.com/rattle-vs-rust/#case-without-contract). The faulty code stays the same. Only the postcondition disappears, making its effect easy to see.

- **[Maximum](https://langrify.com/rattle-vs-rust/#maximum)** — Reverse the comparison. The Rust test reaches a failing pair at (0, 1). Rattle fails to prove the stated postcondition. Which input makes the problem obvious to you?
- **[Overflow](https://langrify.com/rattle-vs-rust/#overflow)** — Add 1 to a byte holding 255. Compare Rust with overflow checks on and off, then inspect the Rattle obligation.
- **[Ownership](https://langrify.com/rattle-vs-rust/#ownership)** — Read a ticket number and leave the ticket behind. See why consuming the ticket matters.

The other comparisons cover array bounds, division by zero, panic guarantees, termination and generic bounds. For a wider view, [follow the maximum problem through Rust, Verus, Kani, Dafny and Lean](https://langrify.com/rattle-alternatives/). Each worked example includes the command and recorded result.

## Read the evidence

| What you see | What it tells you |
| --- | --- |
| **Recorded** | Output captured earlier for the unchanged starter. Choose **Run live** or **Check live** for a fresh result. |
| **Run** | Langrify compiles Rattle to an intermediate representation called MIR, checks the proof obligations and interprets the program if those steps succeed. |
| **Check proofs** | The checker examines the obligations under the current assumptions. A failed check may point to a bug or a missing proof step. |
| **Ask AI** | The tutor can explain a diagnostic or suggest a smaller example. Test the suggestion against the code and the checker. |

A useful tutor question after the ferry exercise is *“Which branch handles age 6, and which clause says what that passenger should pay? Give me a hint before showing the fix.”*

Live Rattle runs use a hosted Linux environment. The Rust comparison runs single-file Rust 2021 programs as WebAssembly in the browser. A successful check applies to the stated properties under the toolchain's assumptions. [How results are checked](https://langrify.com/methodology/) explains the recordings, execution limits and proof boundaries.

## Access and languages

Reading the lessons and viewing recorded results is free. Live Rattle runs and proof checks use credits based on server time, even for unchanged examples. AI tutoring uses credits based on input and output tokens. See [free credits and rates](https://langrify.com/pricing/).

Shared links can contain the full source. Tutor questions can include code, output and relevant notebook context. Keep sensitive material out of examples and review shared programs before running them. [Privacy and storage](https://langrify.com/info/privacy/)

[English](https://langrify.com/) · [简体中文](https://langrify.com/zh/) · [Español](https://langrify.com/es/) · [Português do Brasil](https://langrify.com/pt/) · [Français](https://langrify.com/fr/)

---

Langrify is an independent educational project by Zuse. Anthropic publishes [Rattle](https://github.com/anthropics/rattle). Langrify has no affiliation with or endorsement from Anthropic. Rattle is a research preview for learning and experimentation.

[About Langrify](https://langrify.com/info/about/) · [Changelog](https://langrify.com/changelog/) · [Credits and licenses](https://langrify.com/info/copyright/) · [Send feedback](https://langrify.com/info/about/#feedback)
