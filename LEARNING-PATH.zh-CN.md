# 30 天学 Rattle 和 AnTT

[Langrify](README.zh-CN.md)  /  [English](LEARNING-PATH.md) · **简体中文** · [Español](LEARNING-PATH.es.md) · [Português do Brasil](LEARNING-PATH.pt-BR.md) · [Français](LEARNING-PATH.fr.md)

[互动学习日历](https://langrify.com/zh/#study-plan) · [笔记本](https://langrify.com/zh/lab/)

用 30 天写出一个返回三轮最高分的函数。保留两组测试，一组并列第一，一组最后一轮最高。想一想，为什么 255 不低于任何得分，却可能是错误答案？

## 第 1–6 天 · Rattle 入门

1. [运行 Hello World](https://langrify.com/zh/learn/#hello-world)
2. [逐行读懂 main](https://langrify.com/zh/learn/#line-by-line)
3. [用 let 记录 u8 分数](https://langrify.com/zh/learn/#crate)
4. [用 if 选出高分](https://langrify.com/zh/learn/#checked-build)
5. [封装 max 函数](https://langrify.com/zh/learn/#fast-build)
6. [用 match 覆盖所有分支](https://langrify.com/zh/learn/#exp-match-coverage)

## 第 7–12 天 · 数据与边界

7. [移动与克隆字符串](https://langrify.com/zh/learn/#exp-move-vs-clone)
8. [读取共享引用](https://langrify.com/zh/learn/#topic-borrow-now)
9. [对比借用前后的值](https://langrify.com/zh/learn/#topic-borrow-change)
10. [找出数组的最后一个下标](https://langrify.com/zh/learn/#exp-array-limit)
11. [检查 u8 加法溢出](https://langrify.com/zh/learn/#exp-one-more)
12. [排除除数为零的情况](https://langrify.com/zh/learn/#exp-divisor)

## 第 13–18 天 · AnTT 契约

13. [用 requires 限制输入](https://langrify.com/zh/learn/#topic-requires)
14. [用 ensures 约束返回值](https://langrify.com/zh/learn/#topic-ensures)
15. [用 ≡ 表示相等](https://langrify.com/zh/learn/#topic-equality)
16. [用 × 同时约束两个下界](https://langrify.com/zh/learn/#topic-logical-and)
17. [用 ⊎ 表示二选一](https://langrify.com/zh/learn/#topic-logical-or)
18. [用 → 写出条件推论](https://langrify.com/zh/learn/#topic-logical-implication)

## 第 19–24 天 · AnTT 证明

19. [把契约读成一句话](https://langrify.com/zh/antt-cheat-sheet/#read)
20. [定义 AnTT 函数 larger](https://langrify.com/zh/antt-cheat-sheet/#definition)
21. [检查调用方的证明义务](https://langrify.com/zh/learn/#exp-call-bound)
22. [证明不会触发 panic](https://langrify.com/zh/learn/#topic-never-panics)
23. [用 total 要求函数终止](https://langrify.com/zh/learn/#topic-total)
24. [证明倒计时循环会结束](https://langrify.com/zh/learn/#exp-loop-termination)

## 第 25–30 天 · 实战 · 三轮最高分

25. [交换 max 分支，观察错误](https://langrify.com/zh/learn/#exp-maximum-test)
26. [检查全部 65,536 对输入](https://langrify.com/zh/learn/#exp-all-pairs)
27. [找出常量 255 通过的原因](https://langrify.com/zh/learn/#exp-weak-contract)
28. [调试 `best_of_three`](https://langrify.com/zh/learn/#exercise)
29. [修正函数并测试并列最高分](https://langrify.com/zh/learn/#score-faq-1)
30. [证明结果来自三轮得分之一](https://langrify.com/zh/learn/#score-faq-2)
