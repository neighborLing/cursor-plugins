> 本文是 [04-design.md](./04-design.md) 的中文译本。

# 写代码之前先设计

在难题上只试一次，就会锁死模型最先想到的形状。`/architect` 在实现前定下类型与边界。`/arena` 对同一 brief 跑若干次尝试并合并最好的部分。`/interrogate` 让其他模型设法打破结果。当任务是覆盖面而不是设计综合时，`/swarm` 扇出切片或 race，并汇总结果。

最常见的两种设计失误是：采纳 agent 的第一版设计，以及打磨一份从未用代码检验过的计划。本页修正两者。你通过代码来规划。原型回答开放问题，README 或教程定下目标，书面计划放在最后。

![Three robots draft competing bridge models at their own tables under /architect, /arena, and /interrogate panels, while a judge robot with a clipboard inspects skeptically.](./images/design.jpg)

## 用 `/architect` 定下形状

```text
/architect design the import pipeline before writing any code. i care most about how callers use it.
```

[`/architect`](../../skills/architect/SKILL.md) 先追踪改动触及的每个系统。然后勾勒两种不同形状，各自带类型、签名与模块边界，并选出那种每块状态有一个所有者、每项任务有一种做法、调用方需要知道得最少的方案。对大型或有争议的设计，它会跑 `/arena` 而不是独自勾勒。若想在写任何代码前先看设计，在 prompt 里说清楚。

代码一旦开始，设计就不是神圣的。若同一套变通做法反复出现，`/architect` 会重新设计，而不是绕着它打补丁。

## 用 `/arena` 扇出尝试

```text
/arena take my prompt to the arena verbatim. i want to compare their proposals with yours.
```

[`/arena`](../../skills/arena/SKILL.md) 是底层的通用工具。N 个子 agent 并行尝试同一设计或代码 brief，各自写到自己的 worktree 或目录。来自不同模型厂商的只读裁判按评分标准给每个候选打分。当没有其他厂商的模型可跑时，协调者跳过裁判，自己挑 base。协调者通读每个候选，挑一个 base，把落选方案里最好的想法嫁接进去，并验证结果。

```mermaid
flowchart LR
    A[One task] --> B[Configured panel]
    B --> C[Candidate 1]
    B --> D[Candidate 2]
    B --> E[Candidate N]
    C --> F[Cross-judge]
    D --> F
    E --> F
    F --> G[Pick a base]
    G --> H[Graft the best parts]
    H --> I[Verify]
```

Panel 来自你的 [`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 配置，也可以按任务调整。决策要紧时多要候选，不紧要时少要：

```text
/arena this, 5 candidates. the cache key format is expensive to change later.
```

## 用 `/swarm` 覆盖切片与 race

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

[`/swarm`](../../skills/swarm/SKILL.md) 把 N 个 worker 扇出到独立切片、覆盖矩阵、gauntlet 通道、探索分区，或事先声明的 race 臂。每个 worker 拿到自己的范围与检查，然后报告 `PASS`、`ISSUES` 或 `BLOCKED`。父进程等待 worker，返回一份紧凑报告，并标出缺口或掉线。

当并行能换来覆盖面，或让独立检查竞速时，用它。`/arena` 给每个 worker 同一设计或代码 brief，再挑 base 并嫁接最好的部分。`/swarm` 覆盖切片，或按事先声明的选择规则跑 race。它不用挑 base 与嫁接那套仪式。

## 用 `/interrogate` 打破它

```text
/interrogate the whole branch, but skeptically. no nitpicks unless it's an actual bug or regression.
```

[`/interrogate`](../../skills/interrogate/SKILL.md) 把改动及其意图交给配置模型上的对手，每个对手都对真实代码跑一遍，试图打破它。对手们会发现不同的失败。一条发现只有在重跑其命令仍显示出破坏意图的失败时才成立。报告列出每条已验证的发现及发现它的对手，再列出每个对手丢掉了什么以及为什么，并且不应用任何改动。

也要读 Dropped 列表。你可以推翻裁决。

## 用原型代替争论

永远不要采纳第一版设计。要几份，并从你能看见的证据里挑：

```text
/poteto-mode prototype a few options for the new dropdown menu. take screenshots or videos for me to compare.
```

[Prototype playbook](../../skills/poteto-mode/playbooks/prototype.md) 在 scratch 目录里搭可扔掉的草图，把变体放在一个切换器后面，驱动每一个，并截图或计时。它也适用于行为与算法，不只是 UI。原型是用代码做规划。它们让 agent 靠跑起来回答自己的开放问题，而不是问你，并给一个你想不到的选项留出空间。

同一思路可以放大到真正的设计。把 `/architect` 与原型配对，并保留审阅关卡：

```text
/poteto-mode we need rate limiting for external webhooks. /architect it first, and answer open questions with prototypes. let me review before proceeding.
```

不要把对手花在抽象计划上。`/interrogate` 会丢掉每一次运行未能证明的发现，所以没有代码支撑的计划几乎没什么可打破的。让原型先定问题，再审阅已建成的东西。

## 对共享代码先写 README

对其他代码会用到的包或 API，从用户会读的文档开始：

```text
/poteto-mode write a tutorial for how i would use the new config package first. then /teach me why it beats the current one.
```

先写教程会逼出调用方视角。你向假想用户描述 API，再倒推到实现。文档也成为 agent 用来对照自检的具体目标。当文档本身要紧时，点名 [`/technical-writing`](../../skills/technical-writing/SKILL.md)，这样教程仍是教程，而不会同时滑向参考与说明。

## 设计定了再写计划

pstack 故意没有 planning skill。当你确实想要书面计划时，等设计定了再要：

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own verification steps.
```

[Multi-phase plan playbook](../../skills/poteto-mode/playbooks/multi-phase-plan.md) 用原型解决剩余开放问题，然后为每个 PR 写一节，每节以证明改动有效收尾。仅靠测试套件通过不算那种证明。计划就是交付物。该 playbook 不实现它，只有你说 go 才开始执行。

对迁移，在 prompt 里说清标准：

```text
/poteto-mode plan the migration of our ui library to the new styling system. small verifiable PRs, each with visual regression checks. the result must match the original exactly, bugs included.
```

「bugs included」避免迁移途中悄悄修东西，那会让新旧输出无法比较。对跨很多天的项目，可以把计划暂时提交到仓库，让其他 agent 看到进行中的工作。工作落地后删掉它。

## 一项任务值得多少设计工作？

你可能会想：是否每次改动都需要这些。不。多数改动一项都不需要。粗略阶梯：

- 你不确定的小而完成的改动，单独用 `/interrogate` 就够。
- 跨函数边界或转移所有权的改动配得上 `/architect`；设计大或有争议时，它会带上 `/arena`。
- 独立尝试有帮助的独立决策——如命名、格式或算法——直接用 `/arena`。
- 覆盖矩阵、一组并行检查，或有事先声明臂的 race，用 `/swarm`。
- 靠跑起来就能回答的开放问题——如布局、计时或做法——用原型，不要争论。
- 昂贵难逆的有争议设计：先 `/architect`，交付前再 `/interrogate`。
- 跨多个 PR 的工作：设计定了再写计划。

`/poteto-mode` 已经套用这套阶梯。跨边界的工作会自行触发 `/architect`，所以你主要在想要比默认更多或更少审视时，才直接调用这些。

下一篇：[构建并清理改动](./05-build-and-clean.zh.md)。
