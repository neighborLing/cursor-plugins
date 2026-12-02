> 本文是 [07-overnight.md](./07-overnight.md) 的中文译本。

# 在你睡觉时继续干活

这是此前一切的回报。你能信任去验证自己工作的 agent，就能让它独自扛硬任务。让这安全的不是希望，而是可检查的完成条件、隔离的 worktree 或 cloud agent，以及你早上审计的决策日志。

![She waves goodnight from the door while robots keep the factory running, one updating a DECISION LOG wall board under a BUILD LOOP ACTIVE sign.](./images/overnight.jpg)

## 先赢得信任，再开循环

你不信任的循环只会更快产出未经检查的工作，混乱会随每次迭代加剧。离开它去跑之前，确认它已赢得信任：

- 你亲手做过一次该任务，或看过 agent 做过，因此知道好的样子。
- agent 具备你会自己用的工具与信号：验证 skill、profiler、日志。
- 每一阶段都证明自己的工作，并在未达标准时能停线。
- 你读过几份 transcript，并把反复出现的失败变成了工具、skill 或检查。

四条都成立后再让循环自主。在那之前，看着它跑。

## 过夜约定

好的交接包含目标、完成条件、权限与逃生口。不必很长：

```text
/poteto-mode im going to bed. migrate every caller to the new parser in a fresh worktree off <base>.
done means zero old callers, all parser fixtures pass, old api deleted.
keep a decision log. don't ask me before committing.
/loop until done. if you're truly stuck after a few hours, stop and write up why.
```

逐行看它买到了什么：

- 「im going to bed」是会话覆盖。agent 不再提问，继续干。
- 「done means...」把目标变成每次迭代都能跑的检查。
- 「fresh worktree off `<base>`」让这次运行不与你打开的其他东西冲突。
- 「don't ask me before committing」预先回答了否则会卡住的权限。
- `/loop` 是 Cursor 内置的唤醒机制，不是 pstack skill。[Autonomous run playbook](../../skills/poteto-mode/playbooks/autonomous-run.md) 用它在事件或心跳上重新检查完成条件。
- 逃生口让它在真正死胡同停下并写明原因，这好过八小时创造性地重新解释目标。

因为你会在离开后再审这份工作，`/poteto-mode` 会经 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md) 路由，它在写任何代码前设计运行阶段，并接入决策日志。

要有意停下一次运行，告诉 agent 暂停，或说你即将离线或重启 Cursor。[Pause safely playbook](../../skills/poteto-mode/playbooks/pause-safely.md) 会完成或退出当前步骤、提交一份进行中检查点，并写恢复说明。新聊天经 Session pickup playbook 从该说明接上工作。说「keep going」从不触发暂停。

## 循环整晚在做什么

```mermaid
flowchart TD
    A[Check the finish condition] --> B[Make the smallest justified change]
    B --> C[Verify against the real artifact]
    C --> D{Progress?}
    D -->|Yes| E[Commit]
    D -->|No| F[Discard]
    E --> G[Log one decision row]
    F --> G
    G --> A
```

每次迭代：一次改动、一次检查、一行日志。没帮助的改动会被丢弃，而不是留下来。平台期意味着转向，不是停止，完成条件也从不会悄悄放宽来宣布胜利。

## 早晨审计

[`/show-me-your-work`](../../skills/show-me-your-work/SKILL.md) 让这次运行可审。每行记录时间、阶段、决策、理由、证据指针与结果，放在 `decisions.tsv` 的 TSV 里（多个运行共享目录时用 `.audit/<task-slug>.tsv`）。默认留在本地。当工作足够大胆、评审者需要轨迹才能信任结果时，再提交它。

回来后，以评审形态要这次运行：

```text
/show-me-your-work catch me up on what you did last night
```

skill 交回摘要前，会拉起另一模型族的评审者读轨迹与 transcript，回复末尾有 Attention 节，列出值得你细看的内容。先读那一节，再看它指向的日志行。你在审计决策，不是重读整晚。

若只要快速状态而不是审计，在跑过工作的聊天里运行 [`/ketchup`](../../skills/ketchup/SKILL.md)。它只读，并用白话告诉你自上次消息以来变了什么，附上工作产生的截图与小图。然后列出每个在等你的调用——合并、批准，或选项之间的选择——并附上它的选择、证据与风险，让你单凭回复就能决定。

## 当夜里是队列，而不是一个任务

上面的约定把一个任务推到一个完成条件。有些夜里装的更多：一队独立改动，或整个计划。两个 playbook 与一个 skill 把同样的信任放大上去。

[Autopilot-full](../../skills/poteto-mode/playbooks/autopilot-full.md) 把一队独立 PR 跑到合并。每个 PR 有一个 owner agent，从构建带到合并，且没有 owner 按自己的判决合并。一群新的验证者检查 owner 的 code-ready head。之后的 rebase 或小修复只再找一个新验证者，只有新行为或大块新 diff 才再叫满员 swarm。只有对即将合并的那份补丁给出干净判决，才授权合并：

```text
/poteto-mode full autopilot on this queue. each item is independent. i want them merged by morning.
```

[Autopilot-stack](../../skills/poteto-mode/playbooks/autopilot-stack.md) 是去掉合并的 Autopilot-full。你醒来看到已验证的 PR，各带判决，你自己审阅并落地。PR 只堆在它所构建于其上的 PR 上。想在任何东西合并前亲眼看一看时，选它而不是 Autopilot-full：

```text
/poteto-mode autopilot these five changes, but don't merge. i'll land them in the morning.
```

整个计划（例如跨许多包的迁移）没有自己的 playbook。`/poteto-mode` 把大型或横切工作路由到 [`/figure-it-out`](../../skills/figure-it-out/SKILL.md)，它为此设计一次严谨运行：

```text
/poteto-mode migrate every package to the new store. own it until each one is converted and merged. i'll check in twice a day.
```

## 并行跑多个项目

一个 [Cursor Project](https://cursor.com/blog/projects) 给协调者 agent 一条持久线程。协调者不写代码。它指挥子 agent，默认在云端跑，因此笔记本合上时工作仍继续。对协调者的 prompt 以 `/poteto-mode` 开头，它拉起的子 agent 会遵循 playbook。它启动的每个 agent 先读 [`worker.md`](../../skills/poteto-mode/worker.md)，因此 worker 守住 kickoff 的标准、对可逆决定自行定夺而不问你，并开好待审的 PR。

几条习惯有帮助：

- 给每块工作单独的 Project，例如功能、迁移、perf 推进或技术债清理。几个可以并排跑。
- 把相关聊天拖进 Project，包括已结束的。它们成为其中每个 agent 的上下文。
- 每个 PR 在合并前给一个验证 swarm，并让 Autopilot-stack 或 Autopilot-full 带着队列走。
- 向协调者要有数据支撑的计划，并让它用原型回答开放问题，再来问你。

一条 prompt 可以带起整个 Project，从调研到执行：

```text
/poteto-mode refactor this repo so its architecture is more agent friendly. use /correct and /architect on past commits and review comments to find the mistakes agents make most here. use /recall for context from past chats. answer open questions with prototypes instead of asking me. come back with a plan backed by real data. once i approve it, run it with autopilot-stack or autopilot-full, and ask me which.
```

## 让循环自己启动

上面每个循环仍等你来启动。定时或事件驱动的自动化去掉这一步。软件维护拆成很适合此的阶段：分流报告、复现、修复、验证修复。两条规则让这样的流水线可信：

- 每一阶段都能停线。分流可判定报告是预期行为，复现可能复现不了，修复者可判定改动风险过高。这些结果都有用，因为它们阻止坏工作进入下一阶段——那里撤销成本更高。
- 每一阶段交接证据。复现附上损坏状态的截图与视频，修复附上前后对比证明。人类就能在读一行代码前确认 agent 修对了东西。

pstack 以休眠的 [automation pack](../../automations/benny/README.md) 形式提供，面向 Slack 问题报告。一个自动化分流每份报告。另一个复现已确认的 bug，并可准备小的草稿修复。把 agent 指向其 [`FOR_AGENTS.md`](../../automations/benny/FOR_AGENTS.md) 并点名目标仓库即可搭建。

**陷阱：** 时长不是完成条件。「work on this for 4 hours」没给 agent 任何可检查项，你醒来只会看到四小时的动作，而不是结果。给 `/loop` 一个能通过或失败的谓词。

下一篇：[用原则名驾驭](./08-principles.zh.md)。
