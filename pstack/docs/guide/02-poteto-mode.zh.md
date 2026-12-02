> 本文是 [02-poteto-mode.md](./02-poteto-mode.md) 的中文译本。

# 用 `/poteto-mode` 分发任务

`/poteto-mode` 是入口。你给出目标，它从二十二个 playbook 中匹配一个，把该 playbook 的步骤写入 todo 列表，并在各步骤需要时调用其他 skill。本页说明怎样写好 prompt，以及其实你只需要写多少。

![A dispatcher pulls a switch lever to route robots on rail handcars toward lit gates, under a /poteto-mode departure board listing BUG FIX, FEATURE, and INVESTIGATION.](./images/router.jpg)

## 你的 prompt 会怎样被处理

```mermaid
flowchart TD
    A[Your prompt] --> B[poteto-mode]
    B --> C[Read the Principles section]
    C --> D{Match the task}
    D -->|Read-only question| E[Investigation]
    D -->|Defect| F[Bug fix]
    D -->|New behavior| G[Feature]
    D -->|Structure only| H[Refactoring]
    D -->|Measured slowness| I[Perf issue]
    D -->|Large work or no match| J[figure-it-out]
    E --> K[Verify and report]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

图里是常见路由。此外还有这些 playbook：按指标做 hillclimbing、诊断运行时症状与捕获的 trace、原型、视觉对齐、编写与评估 skill、自主运行、开 PR、照看 PR 或 stack 直到可合并、交付已验证的 stack、用 autopilot 跑 PR 队列或 stack、会话接续、安全暂停、多阶段计划，以及 worktree 清理。[playbook 目录](../../skills/poteto-mode/playbooks/) 有完整列表。

## 说目标，别说仪式

你不用写规格说明。说清楚哪里不对或你想要什么，再加上你已经知道、能帮 agent 省时间的信息：

```text
/poteto-mode users get two notifications after a retry. repro first, then fix and verify.
```

这是一条 Bug fix 的 prompt。「repro first」是真实约束，不是客套话，playbook 会遵守它。看着 todo 列表被填入 Bug fix 的步骤。

## prompt 里该放什么

一条有用的 prompt 最多带五样东西，每样一句话就够：

- **目标。** 说哪里不对，或你想要什么。
- **完成标准。** 必须能判定通过或失败。「Make it better」和「work on it for an hour」不算检查项。
- **你想看到的证据。** 要求真实命令输出、流程视频、已落库的值，或前后对比数字。
- **你已知道的信息。** 一个症状、复现步骤、日志行或链接，都能替 agent 省一次搜索。
- **真实约束。** 「repro first」「don't change any code yet」「zero behavior change」和「let me review before proceeding」都会改变 agent 的行为。

下面这条 prompt 五样都有：

```text
/poteto-mode the csv export drops its last row since yesterday's deploy. failing job id is 4812. repro first, then fix. done means the 60k-row fixture exports every row. show me the row counts before and after.
```

有两样值得刻意不写：

- **怎么做。** 说要达成什么，留给 agent 空间去找比你预设更好的路径。同理不要罗列 skill，见下文陷阱。
- **一开始就抛出你对根因的猜测。** 说死猜测会把搜索缩到你指的地方。先让 agent 复述问题，再分享你的直觉。

遇到嘈杂的报告（比如长线程或含糊的 bug），把复述设为第一步：

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会先出现在复述里，那时还没有任何代码。在那里纠正，只花一条消息，而不是一次错误修复。若只要复述、不要 playbook，运行 [`/in-your-own-words`](../../skills/in-your-own-words/SKILL.md)。它会用自己的话复述它认为你的目标是什么、你要解决什么问题。

不确定 prompt 是否瞄准正确时，发送前先对它跑 [`/sharpen`](../../skills/sharpen/SKILL.md)：

```text
/sharpen write a migration guide for the v2 config format.
```

agent 会说明顶尖专业人士会做而你没要求的事、他们会从什么最原始的材料起步、会用哪些方法与工具，以及除你或 agent 之外什么能证明结果正确。然后它会重写你的 prompt，精确要求这些——更深，但不更大。重写会要求 agent 对实验能定夺的选择先做原型，并依据观察推荐方案，而把产品和偏好选择留给你。它不执行任务本身。读完重写后再发送，例如用 `/poteto-mode`。

说不清自己到底想要什么时，先对自己的描述和文件跑 [`/reframe`](../../skills/reframe/SKILL.md)：

```text
/reframe the settings page saves some fields right away and others only on submit, and people lose edits.
```

agent 会给出 8 到 12 个专家术语，按每个术语会多大程度改变你要做的东西排序。每个术语附带：它对应你描述中的哪一部分、使用该术语的真实项目（链接已核验），以及它让你能向 agent 提出什么。它还会从解决过同类问题、但用了别的名字的两三个相邻领域借术语，并说明每个类比在哪里失效。然后用新词重写你的描述。发送这份重写，或再对它跑 `/sharpen`。

## 后续跟进尽量短

对话里已有上下文时，prompt 可以缩到几乎什么都没有。下面这些都够用：

```text
/poteto-mode do it
```

```text
continue
```

```text
keep going until done
```

之所以能短，是因为 playbook 管住了结构，而 Custom Mode（自定义模式）在每一轮都把 `/poteto-mode` 留在上下文里。[设置 pstack](./01-setup.md#run-your-first-task) 说明如何启动一个。你的话携带意图，skill 携带严谨度。

## 用「new task」切换任务

长对话会积攒上一任务的上下文。换主题时要说清楚：

```text
/poteto-mode new task. figure out why the cache entry survives logout. don't change any code yet.
```

「new task」告诉 `/poteto-mode` 重新匹配，而不是继续先前的 playbook。「don't change any code yet」把这次钉在 Investigation。少了这两句，处于 Feature 中途的 mode 往往会把你的问题当成下一步功能步骤。

## 给并行工作单独机器

若在一台电脑上对同一仓库跑多个 agent，它们会争抢工作树、端口和构建产物。最干净的隔离是 [cloud subagent](https://cursor.com/docs/subagents#cloud-subagents)（云端子 agent）。每个有自己的 VM 和分支，可以安装依赖、跑你的应用、录制结果视频，且不碰你的本机。在任务前输入 `/in-cloud`，或让父对话把工作交给 cloud subagent。

工作必须留在本地时，一开始就要求 worktree：

```text
/poteto-mode new task. branch off <base> in a fresh worktree, then port the parser change there.
```

每个任务各自的分支和 worktree，意味着没有 agent 会踩到别人的文件。Worktree 占用磁盘和机器资源，所以一台笔记本一次只能跑少数几个。[Opening a PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 对代码变更已经从 worktree 起步，因此大多只在特定 base 或位置要紧时才需要你说这句。

Worktree 会堆积。磁盘紧张时问：

```text
/poteto-mode what's eating my disk? prune the worktrees that are safe to prune.
```

[Worktree cleanup playbook](../../skills/poteto-mode/playbooks/worktree-cleanup.md) 会按合并状态、未提交改动、以及仍触及它的聊天，给每个 worktree 分类。它只删除证据允许删除的，对仍有未提交改动的会暂停等你决定。

## 让它继续跑

你要离开时，说清什么叫完成，然后走：

```text
/poteto-mode im stepping away. keep going until the migration check reports zero old callers. log your decisions.
```

你稍后才审阅的工作会经 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md) 路由，它设计本次运行的阶段，并维护一份 [`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 决策日志。[在你睡觉时继续干活](./07-overnight.md) 覆盖完整的过夜约定。

**陷阱：** 不要在 prompt 里枚举 skill（「use /architect, then /arena, then /interrogate...」）。Playbook 已经排好顺序，手写序列通常会重排或丢掉 playbook 本会保留的步骤。只有要覆盖某个具体选择时，才点名某个 skill。

完整路由规则见 [`poteto-mode`](../../skills/poteto-mode/SKILL.md) 本身。

下一篇：[理解代码](./03-understand.zh.md)。
