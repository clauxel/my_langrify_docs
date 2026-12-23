# Langrify 常见问题

[Langrify](README.zh-CN.md)  /  [English](FAQ.md) · **简体中文** · [Español](FAQ.es.md) · [Português do Brasil](FAQ.pt-BR.md) · [Français](FAQ.fr.md)

## Langrify 是什么？

[Langrify](https://langrify.com/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) 是学习 Rattle 编程语言与 AnTT 的独立平台。你可以在浏览器里在线编译和运行 Rattle、检查证明、对照 Rust 代码，还能请 AI 助教解释编译错误。

## Rattle 是什么编程语言？

Rattle 是 Anthropic 推出的实验性系统编程语言，结合了类似 Rust 的语法与 AnTT 形式化规约。 [Anthropic · Rattle](https://github.com/anthropics/rattle)

## 在哪里可以在线运行 Rattle？

打开 Langrify 的 [Hello World](https://langrify.com/zh/playground/#ex=hello)，修改问候语再运行。实时 Rattle 代码在托管的 Linux 环境中执行。

## 不安装工具链怎么学 Rattle？

用浏览器从变量学到证明，把预测与实际结果一起记在笔记本里。 [30 天学 Rattle 和 AnTT](LEARNING-PATH.zh-CN.md) · [笔记本](https://langrify.com/zh/lab/)

## Rattle 和 Rust 有什么区别？

在最大值实验里，Rattle 在执行前检查后置条件。Rust 程序则用断言遍历每一对字节，测试同一条规则。 [Rattle 与 Rust 对比](RATTLE-VS-RUST.zh-CN.md)

## 什么是 AnTT？

AnTT 是基于依赖类型理论的证明助手。在 Rattle 中，`requires` 写明调用方必须满足的条件，`ensures` 描述函数返回时保证的性质。 [AnTT](https://langrify.com/zh/antt-cheat-sheet/)

## Langrify 免费吗？

阅读课程和查看录制结果免费。实时运行 Rattle 和检查证明按服务器耗时扣除积分，未修改的示例也一样。AI 助教按输入和输出的 token 总量计费。详见[赠送积分和费率](https://langrify.com/zh/pricing/)。

## Rattle 编译和运行需要多久？

在 Apple M4 上，对 27 个小型 Rattle 程序各取首次运行，从启动到输出的耗时中位数为 3,749 毫秒。 [Rattle 性能实测](BENCHMARKS.zh-CN.md)

## Langrify 隶属于 Anthropic 吗？

没有。Langrify 由 Zuse 独立开发，与 Rattle 的发布方 Anthropic 没有隶属关系，也未获得其官方背书。 [Langrify](https://langrify.com/zh/info/about/)
