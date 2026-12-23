# Langrify · 动手学 Rattle 和 AnTT

[English](README.md) · **简体中文** · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · [Français](README.fr.md)

[Langrify](https://langrify.com/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) 是学习 Rattle 编程语言与 AnTT 的独立平台。你可以在浏览器里在线编译和运行 Rattle、检查证明、对照 Rust 代码，还能请 AI 助教解释编译错误。

[练习场](https://langrify.com/zh/playground/) · [笔记本](https://langrify.com/zh/lab/) · [18 个精选 Rattle 练习](EXAMPLES.zh-CN.md) · [30 天学 Rattle 和 AnTT](LEARNING-PATH.zh-CN.md)

[Rattle 与 Rust 对比](RATTLE-VS-RUST.zh-CN.md) · [Rattle 性能实测](BENCHMARKS.zh-CN.md) · [Langrify 常见问题](FAQ.zh-CN.md) · [Rattle 学习资源](RESOURCES.zh-CN.md)

[![Langrify 中文首页展示求最大值的 Rattle 函数、后置条件和已录制的证明结果。](assets/langrify-zh.jpg)](https://langrify.com/zh/playground/#ex=max-contract)

**一个求最大值的函数，无论输入什么都返回 255，为什么还能通过证明检查？** 关键在于你到底要求它证明什么。

**Langrify 选了一个容易心算的问题，让抽象的证明变得直观。** 3 和 7 谁更大，一眼就能看出来。这样你就能把注意力放在真正难懂的地方——检查器为什么会接受 255？

入门只需要看懂一个 `if` 条件。熟悉 Rust 的读者可以直接试试[双栏编辑器](https://langrify.com/zh/rattle-vs-rust/#maximum)，看同一个错误分别在哪一步被发现。

## 亲手做一次 255 实验

打开[带契约的最大值函数](https://langrify.com/zh/playground/#ex=max-contract)，点击「运行」。两次调用分别得到 `7` 和 `200`，一次取右边的数，一次取左边的数。

两个输入都是无符号字节，取值范围是 0 到 255。假设我们只要求返回值不小于任何一个输入。

```text
ensures { x ≤ result × y ≤ result }
```

如果函数永远返回 255，它就满足了这条要求。以 `max(3, 7)` 为例，3 和 7 确实都小于 255，但我们想要的答案是 7。

1. 进入[最大值实验](https://langrify.com/zh/#maximum)，打开条件较弱的版本。
2. 点击「检查证明」，然后运行程序，比较两次输出和原版有什么不同。
3. 保留函数体中的 `255`，把整个 `ensures` 子句换成下面的内容，再检查一次。

```text
ensures {
    x ≤ result × y ≤ result ×
    (result ≡ x ⊎ result ≡ y)
}
```

这里的 `×` 表示“并且”，`⊎` 表示“或者”，`≡` 表示“等于”。最后一行要求返回值必须来自两个输入之一。这样就排除了给 3 和 7 返回 255 的可能。

<details>
<summary><strong>保留完整契约，怎样修好函数？</strong></summary>

如果左边较小就返回右边，否则返回左边。

```text
if x < y { y } else { x }
```

再检查一次证明。接下来想想，如果输入是 (5, 5)，两个分支都满足要求吗？这时两个输入相等，选哪边都符合契约。

</details>

## 从感兴趣的问题开始

渡轮票价这个例子选得好。即使一行 Rattle 也没读过，你也能先算出六岁当天应该付多少钱，再带着明确的答案去找边界错误。

| 问题 | 动手试试 |
| --- | --- |
| 满六岁当天要买票吗？ | [渡轮票价](https://langrify.com/zh/playground/#ex=ticket_contract) · 把 `age < 6` 改成 `age <= 6`，哪位乘客会被误判为免票？ |
| 顺序查找也能赢过二分查找吗？ | [查找大比拼](https://langrify.com/zh/playground/#ex=search_race) · 在 127 张有序纸牌里分别找 1、64 和 150，数一数各要翻几张牌。 |
| 计算 2³¹ 需要多少次乘法？ | [快速求幂](https://langrify.com/zh/playground/#ex=fast_power) · 观察两种算法为何分别用了 31 次和 9 次乘法，再换一个指数。 |
| 怎样让一颗像素心跳得更快？ | [怦然心动](https://langrify.com/zh/playground/#ex=heart_pulse) · 先改帧间隔，再改波峰。哪一次会改变心形的大小？ |

[精选练习目录](EXAMPLES.zh-CN.md)收录了 18 个可以直接修改的程序。[示例指南](https://langrify.com/zh/examples/#panic)还拆解了 6 个触发 panic 的案例，列出了出错的输入、对应代码行和修改后再次运行的结果。 [练习场全部示例](https://langrify.com/zh/playground/)

## 把实验带进笔记本

[**包裹放得进快递柜吗？**](parcel-locker.zh-CN.ipynb) 是一份可以导入 Langrify 的中文练习笔记本。快递柜允许包裹最长边不超过 30 厘米。三个小程序分别展示条件写得太宽、边界判断出错，以及如何改一个字符修好它。

1. 打开上面的笔记本，在 GitHub 选择 **Download raw file**。
2. 进入[笔记本](https://langrify.com/zh/lab/)，选择「文件 → 上传…」，打开 `parcel-locker.zh-CN.ipynb`。
3. 选中代码单元，按 **Shift + Enter** 逐个运行。第二个程序特意保留了一个无法通过证明检查的错误，先猜猜哪个输入能暴露问题。

每个代码单元都是独立程序。可以用 Markdown 写下预测，在修改前保存检查点，最后把结果和笔记一起下载。需要额外的证明文件时，在单独的单元首行写入 `%%file specs/Lib.antt`，在下面填写定义并先运行这个单元。[双文件最大值示例](https://langrify.com/zh/what-is-rattle/)解释了怎样将程序和数学定义放在不同文件中。

## 四章课程怎么学

- **[快速上手](https://langrify.com/zh/learn/#hello-world)** — 改一句问候语，观察字符串怎样转换成字节并输出。接着记录两轮得分，再调试三轮最高分函数。
- **[全部语法](https://langrify.com/zh/learn/#contracts)** — 从 `requires` 和 `ensures` 学起，再看借用、循环、不变量、泛型、异步和向量操作。
- **[Rattle 实验](https://langrify.com/zh/learn/#experiments)** — 通过 30 个实验理解语言行为。可以先试试[字符串的字节数](https://langrify.com/zh/learn/#exp-length-units)或[循环何时结束](https://langrify.com/zh/learn/#exp-loop-termination)。
- **[本地安装](https://langrify.com/zh/learn/#install)** — 根据 Linux、WSL 2 或 Apple Silicon 环境选择安装方式，再检查工具链是否可用。

使用 [AnTT 速查表](https://langrify.com/zh/antt-cheat-sheet/)可以复制符号、查找输入快捷键，跟着例子读懂尚未完成的证明。分不清某个条件应由调用方还是函数保证时，可以先查 `requires`。

## 对照 Rattle 和 Rust

[双栏编辑器](https://langrify.com/zh/rattle-vs-rust/)提供 8 个主题、24 组程序。可以单独修改一边，也可以依次运行两边。

把「错误版」和[「删除 ensures」](https://langrify.com/zh/rattle-vs-rust/#case-without-contract)放在一起对照，是个很实用的设计。两个版本保留了同一个错误，只相差一条后置条件。对比检查结果，就能看清这条契约的作用。

- **[最大值](https://langrify.com/zh/rattle-vs-rust/#maximum)** — 把比较方向写反。Rust 测试在 (0, 1) 这组输入上失败，Rattle 则无法证明后置条件。你会选哪组输入来说明错误？
- **[整数溢出](https://langrify.com/zh/rattle-vs-rust/#overflow)** — 给值为 255 的无符号字节加 1。比较 Rust 开启和关闭溢出检查时的表现，再看 Rattle 要求证明哪条性质。
- **[所有权](https://langrify.com/zh/rattle-vs-rust/#ownership)** — 读完票号却留下票据，看看为什么处理票据本身也很重要。

另外五个主题涵盖数组越界、除零、禁止 panic、循环终止和泛型约束。还可以用[同一道最大值题比较 Rust、Verus、Kani、Dafny 和 Lean](https://langrify.com/zh/rattle-alternatives/)，查看各自的命令与运行记录。

## 怎样读懂结果

| 界面显示 | 代表什么 |
| --- | --- |
| 已录制 | 来自原始示例之前的运行。选择「实时运行」或「实时检查」可以重新获取结果。 |
| 运行 | 将程序编译成中间表示 MIR，检查证明义务，成功后解释执行。 |
| 检查证明 | 在当前假设下检查程序应满足的性质。失败可能源自代码错误，也可能是证明还缺一步。 |
| 询问 AI | 助教能结合代码解释诊断信息，或给出更小的例子。可以用编译器验证它的建议。 |

做完渡轮练习，试着问助教：“六岁乘客会进入哪个分支？哪一条契约规定了票价？先给我提示，暂时别说怎么改。”

Rattle 实时运行使用托管的 Linux 环境。对照实验中的单文件 Rust 2021 程序编译为 WebAssembly，在浏览器中运行。证明能保证哪些性质，取决于写下的契约和工具链的假设。[运行与证明方法](https://langrify.com/zh/methodology/)详细说明了录制环境、执行限制和证明范围。

## 使用方式与语言

阅读课程和查看录制结果免费。实时运行 Rattle 和检查证明按服务器耗时扣除积分，未修改的示例也一样。AI 助教按输入和输出的 token 总量计费。详见[赠送积分和费率](https://langrify.com/zh/pricing/)。

分享链接可能包含完整源码。提问时，助教可能收到代码、输出和相关笔记内容。请避免填写敏感信息，运行别人分享的程序前先检查源码。[隐私与存储说明](https://langrify.com/zh/info/privacy/)

[English](https://langrify.com/) · [简体中文](https://langrify.com/zh/) · [Español](https://langrify.com/es/) · [Português do Brasil](https://langrify.com/pt/) · [Français](https://langrify.com/fr/)

---

Langrify 由 Zuse 独立开发，用于编程学习和实验。[Rattle](https://github.com/anthropics/rattle) 由 Anthropic 发布，目前处于研究预览阶段。Langrify 与 Anthropic 没有隶属关系，也未获得其官方背书。

[关于 Langrify](https://langrify.com/zh/info/about/) · [更新记录](https://langrify.com/zh/changelog/) · [版权和许可](https://langrify.com/zh/info/copyright/) · [反馈](https://langrify.com/zh/info/about/#feedback)
