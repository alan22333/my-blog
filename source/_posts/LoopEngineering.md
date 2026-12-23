---
title: LoopEngineering
description: '最近比较火的循环工程'
tags: ['Agent']
toc: true
date: 2026-07-27 16:21:04
categories:
    - 技术
    - AI
---

> 转载自：https://www.dailydoseofds.com/p/loop-engineering-clearly-explained/

无论你使用何种框架，每个agent都执行相同的流程。

```python
while True:
    response = model(context)
    if response.has_tool_calls():
        context += run_tools(response.tool_calls)
    else:
        break
```

- 将上下文信息发送给模型
- 它通过调用相应的工具来做出响应
- 运行工具
- 将结果添加到上下文中
- 然后把它发送回去

这个过程会一直持续下去，直到模型能够自行回复问题，而无需再请求使用任何工具。

那个循环结构很短，而且在 LangGraph、OpenAI Agents SDK 以及 Claude Code 中几乎完全相同。
因此，没有人会在“while”语句的实现上与别人竞争。

这正是为什么相关工程工作被转移到了别的地方的原因。更具体地说，模型和循环部分是无需用户自行编写的。

![pasted_1785140902081_xb6v7y.png](https://pic1.imgdb.cn/i/033weGMMMFj0yMsBDPSBaO.png)

你所写的内容涵盖了与之相关的所有方面：比如循环停止后，哪些信息会保留下来；模型能够使用哪些工具；以及如何验证结果。

那么，让我们先来了解一下这个循环的运作方式，然后再重点探讨其中四个较难处理的部分。

### 工程实际进行的地点/工程实施的具体区域

它向外延伸，进入包裹着该模型的各个层次中。

![pasted_1785140993898_em1llc.png](https://pic1.imgdb.cn/i/033weIZJ4CeKQULjRCu4e6.png)

- prompt工程，其实就是你发送的那些文字而已。

- context工程指的是模型在每一轮中所能看到的所有信息，而不仅仅是用户的指令而已。

- Harness工程指的是围绕该模型而存在的各种机制：它们负责运行各种工具、管理状态信息，以及处理各种错误。

- loop工程决定了智能体应该处理哪些任务，以及何时完成这些任务。可以说，循环工程是整个系统的外在调控机制。

每一层都会包裹住其上一层的内容，这样一来，你的输入就变成了一个更大系统的输入数据。

以下是这些系统目前的运作状况。

#### 1 结束一轮（turn）并不意味着任务已经完成。

该循环在满足某个特定条件时才会停止：即当模型在回答问题时没有使用任何工具。
因此，一旦模型决定自己已经完成回答，循环就会结束。也就是说，模型会自行判断自己是否已经完成了任务

```python
while True:
    response = model(context)
    if response.has_tool_calls():
        context += run_tools(response.tool_calls)
    else:
        break
```
这种判断往往是错误的。coding agent进行修改后，会给出一个看似合理的总结，而无需再调用其他工具。即便该agent根本没有运行测试，或者测试结果为失败，循环也会结束。虽然这一轮处理结束了，但任务实际上并未完成。

既然无法信任模型自身的停止信号，那就需要添加一些模型无法控制的条件来加以约束：
![pasted_1785141355562_i6qbc9.png](https://pic1.imgdb.cn/i/033weRbNcyjJwQHkqn6KXc.png)

最大迭代次数：这是一个上限，确保了陷入僵局的智能体不会无限期地运行下去。

- 预算和时间限制，对代币、金钱以及时间的严格限制。
- 无进展检测：用于识别智能体反复使用相同的参数来发起相同的调用行为。
- 真正的完成检查，一种能够自动验证工作是否已妥善完成的机制。

完成度检查非常重要，因为它是唯一能将模型自身的评估结果替换为客观数据的手段。

“完成”应该意味着测试已经通过，而不是模型仅仅报告了“任务已完成”。Claude Code 的 /goal 命令就是这么工作的：它会不断循环执行，直到满足某个可验证的条件为止，同时还会使用另一个模型来确认这一结果。
![pasted_1785141552753_bi01sr.png](https://pic1.imgdb.cn/i/033weWZk6kOB4TuwQnAlap.png)

#### 2 上下文失效与恶性循环

循环运行的时间越长，其“上下文”中就会积累越多的无用信息——比如旧的运算结果、无用的死路、以及过时的推理过程。随着这些无用信息的不断增加，模型的质量就会下降。这种现象在学术界被称为“上下文腐化”。 

这个循环使得“腐朽”现象不断恶化：原本已经腐朽的情境会导致更糟糕的决策，而这些决策又会带来更多的“噪音”，进而进一步加剧了情境的腐朽程度。
![pasted_1785141623876_x82g40.png](https://pic1.imgdb.cn/i/033weYPdxViDH2fWonRQnv.png)

社区将这种现象称为“死循环”：该智能体运行时间越长，其效用就越低。LangChain 专门开发了中间件，用于检测系统中的死循环现象。

解决这个问题的方法是：把“上下文”视为一种“预算”，而不是无限制的资源。
- 在谈话变得冗长时，先对其进行总结，然后从总结的内容继续对话。
- 将大量数据输出到文件中，仅保留自己需要的部分即可。
- 子agent将复杂的子任务分配给另一个agent来处理，从而只接收该agent处理后的结果。

人的本能是把所有东西都留着，以备日后有用。而真正的技巧则在于知道该丢弃什么。

#### 3 循环过程中的工具设计变更

添加工具只会让选择变得更困难，而不会更简单。

给agent一百种功能重叠的工具，他就会搞不清该使用哪一种了。因此，最好还是提供一组功能专注、互不重叠的工具。

Anthropic 的准则是：如果人类工程师都无法确定该使用哪种工具，那么智能体也同样无法做出判断。
![pasted_1785141786117_76dh0s.png](https://pic1.imgdb.cn/i/033wecfCq4UNcq1adiLy5t.png)

Vercel 发现，限制agent可使用的工具数量，反而能提高其成功率。

另外两个属性很重要，因为这里是一个循环操作，而不是单次调用：
- 这些操作必须能够被重复执行，因为循环会重新尝试那些失败的操作。如果“创建客户”这一操作被重复执行，就会导致出现重复的记录和双重计费的问题。
- 错误信息必须告诉智能体接下来该做什么，而不仅仅是说明哪里出了问题。因为在循环处理过程中，这些错误信息会作为下一次处理的输入。所以，含糊的错误信息只会浪费处理时间，而明确的错误信息则有助于解决问题。

#### 4 在流程中加入能够拒绝的机制/步骤。
之前的完成检查，其实只是更广泛规则中的一个具体体现而已。

决定某项工作是否优秀的标准，绝不能与生成该工作的模型本身相同。如果让模型来评价自己的输出，那么它很可能会给自己打高分。因此，没有外部监督的循环机制，其实只不过是模型在自我认可罢了。
![pasted_1785141881612_2yufwg.png](https://pic1.imgdb.cn/i/033weevhkxsOVwqPZ0WeZ8.png)

也就是说，将代码的编写者和代码的检测者分开。一个智能体负责编写代码，另一个智能体则负责对代码进行检测。检测的结果可能是各种错误，比如测试失败或类型错误；也可能是由另一个按照不同指令运行的智能体所给出的结果。

正是这张支票让你能够真正跳出这个循环——因为现在，决定何时该停止的，不再是编写代码的人了。

---

What is user’s job now?
用户现在要做什么呢？
Prompting steers the agent move by move.
提示词会一步步引导智能体的行动。

Loop engineering involves building the system that steers it, and then stepping back. The work becomes three artifacts:
循环工程包括构建用于控制该系统的机制，然后再退一步观察其运行情况。最终会形成三种成果：

The goal is written as a success criterion that the agent can check itself against.
该目标被视为一项成功标准，agent可以据此自我评估是否达标。
The loop, with brakes, so it stops for the right reasons.
这个循环系统配有刹车装置，因此能够因恰当的理由而停止运行。
The verifier, so “done” is proven, not claimed.
验证者负责证明“已完成”这一事实，而非仅仅声称而已。
Karpathy said something along these lines too.
卡帕西也说了类似的话。

“Don’t tell it what to do, give it success criteria and watch it go.”
“不要去指挥它该做什么，只要给它设定成功标准，然后让它自行运作即可。”

His AutoResearch project runs exactly this, an agent that tweaks a training script, measures the result, keeps what works, and discards what doesn’t, with no human editing the code between rounds. He arranges it once and lets it run.
他的 AutoResearch 项目正是如此运作的：该系统会自动调整训练脚本，评估训练结果，保留有效的部分，丢弃无效的部分。在整个过程中，完全不需要人工来编辑代码。他只需设置好相关参数，然后让系统自动运行即可。

---

You don’t need an overnight autonomous agent on day one. Build up to it:
第一天不必就启用自动化的agent。可以逐步来实现这一目标。

Start with the basic loop and add a max-iteration cap, a timeout, and a cost ceiling immediately.
从最基本的循环结构开始，立即添加最大迭代次数限制、超时机制以及成本上限。
Define “done” as an automated check before you start, not a vibe afterward.
把“完成”定义为在开始之前进行的自动检查，而不是事后凭感觉来判断是否完成。
Protect the context, compacting long runs, offloading big outputs, and isolating messy subtasks.
保护整体上下文，压缩冗长的处理流程，将庞大的输出结果分开处理，同时将那些复杂的子任务单独处理。
Audit your tools, keeping them few and focused, making writes safe to repeat, and rewriting errors so an agent can act on them.
仔细检查你所使用的工具，确保其数量适中且功能明确。确保所有的写入操作都是可重复的，同时把错误信息以适当的形式记录下来，以便相关程序能够据此采取行动。
Put a critic in the loop, and only go fully hands-off once you trust the thing that says no.
先让批评者参与进来，只有当你完全信任那些提出反对意见的人之后，才可完全不插手。

---

### 要点/核心内容

“循环工程”并非某种需要被安装的框架或工具，而是一种关于如何分配精力的方式上的转变。

该模型已经变得毫无特色可言，而围绕它的各种运作机制，才真正体现了当今工程的精髓所在。
![pasted_1785142441021_uaprr6.png](https://pic1.imgdb.cn/i/033wetH7NU84e8XwbOcPYC.png)