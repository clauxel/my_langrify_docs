# 18 个精选 Rattle 练习

[Langrify](README.zh-CN.md)  /  [English](EXAMPLES.md) · **简体中文** · [Español](EXAMPLES.es.md) · [Português do Brasil](EXAMPLES.pt-BR.md) · [Français](EXAMPLES.fr.md)

点击标题打开程序，先预测输出，再改一处，对照实际结果。

[练习场全部示例](https://langrify.com/zh/playground/) · [笔记本](https://langrify.com/zh/lab/)

阅读课程和查看录制结果免费。实时运行 Rattle 和检查证明按服务器耗时扣除积分，未修改的示例也一样。AI 助教按输入和输出的 token 总量计费。详见[赠送积分和费率](https://langrify.com/zh/pricing/)。

## 文字与小程序

**[你好，世界](https://langrify.com/zh/playground/#ex=hello)** — 把 `hello` 换成自己的名字。去掉末尾的 `\n` 会有什么变化？

**[词频统计](https://langrify.com/zh/playground/#ex=word_frequency)** — 在原文里加一个 `Rain!`，它会计入 `rain` 吗？找出处理大小写和标点的那一步。

**[写一封小情书](https://langrify.com/zh/playground/#ex=love_note)** — 把画笔从 `*` 改成 `+`。哪些字符属于图案，哪些属于留言？

**[藏在诗里的告白](https://langrify.com/zh/playground/#ex=secret_message)** — 写四行首字母连起来为 CODE 的句子。在中间插入一个空行，预测隐藏的文字。

## 逐帧观察动画

**[怦然心动](https://langrify.com/zh/playground/#ex=heart_pulse)** — 把 110 毫秒的帧间隔加倍。复原后，再降低 `BEAT` 中的两个峰值。

**[弹跳小球](https://langrify.com/zh/playground/#ex=bouncing_ball)** — 把 `HEIGHT` 从 9 改成 5，逐帧查看小球在哪一帧到达最高点。

**[跳舞的光波](https://langrify.com/zh/playground/#ex=dancing_wave)** — 盯住一列，把波峰和波谷从 5 和 −5 改成 3 和 −3，周期会缩短吗？

## 规律与算法

**[神奇的 6174](https://langrify.com/zh/playground/#ex=kaprekar)** — 分别从 3524 和 7777 开始，把数字按降序组成的数减去升序组成的数。为什么有一条路径会到 0？

**[快乐数](https://langrify.com/zh/playground/#ex=happy_numbers)** — 分别从 19 和 4 开始追踪。第二条数列中，哪个数最先重复出现？

**[寻找素数](https://langrify.com/zh/playground/#ex=prime_explorer)** — 把 `LIMIT` 从 100 提到 200，多了几对孪生素数？

**[分数运算](https://langrify.com/zh/playground/#ex=fraction_arithmetic)** — 比较 6/8 和 3/4，跟着构造函数看最大公约数如何参与约分。

**[查找大比拼](https://langrify.com/zh/playground/#ex=search_race)** — 保持牌堆不变，先找 64，再找 1。两轮分别是哪种查找更快？

**[快速求幂](https://langrify.com/zh/playground/#ex=fast_power)** — 比较指数 16 和 31。把平方和乘入结果的操作都统计进去。

**[走出迷宫](https://langrify.com/zh/playground/#ex=maze_solver)** — 在最短路上封住一格，保留起点、终点和每行长度。队列能找到绕路方案吗？

## 错误与契约

**[逆波兰计算器](https://langrify.com/zh/playground/#ex=rpn)** — 追踪 `3 4 +`、`8 +` 和 `1 0 /`。哪个错误只要数一数栈中的元素就能发现？

**[银行转账](https://langrify.com/zh/playground/#ex=bank)** — 观察失败的转账记录。请求被拒绝后，两个账户的余额总和会变吗？

**[渡轮票价](https://langrify.com/zh/playground/#ex=ticket_contract)** — 只把函数体中的优惠年龄从 65 改成 66。哪位乘客会多付钱？

**[带契约的函数](https://langrify.com/zh/playground/#ex=max-contract)** — 反转比较方向。输入 0 和 1 时，哪条不等式排除了较小的结果？

## 再走一步

在[笔记本](https://langrify.com/zh/lab/)里打开 `examples`，从上面的程序中挑一个。先写下猜想，再记录结果。哪个输入最能说明你猜错了？
