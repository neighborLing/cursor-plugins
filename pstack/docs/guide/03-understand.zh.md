> 本文是 [03-understand.md](./03-understand.md) 的中文译本。

# 改代码之前先理解它

编辑你不理解的代码，就会把微妙的回归送上线；对 agent 和对你都一样成立。Agent 通常以两种方式失败：误读你想要什么，或没有把工作做对所需的上下文。[prompt 里该放什么](./02-poteto-mode.md#what-goes-in-a-prompt) 处理第一种。本页处理第二种。

pstack 给你四种入口。`/how` 解释代码现在做什么。`/why` 挖出它为何长成这样。`/teach` 把两者织成一份说明。`/recall` 重建你自己关于某个主题的近期上下文。每一项也会让 agent 用你能核对的话解释自己。这就是你如何监督一个可能比你更懂这段代码的 agent。

![A detective studies a machine blueprint with a magnifying glass while robots fetch case files; the evidence board behind her links clues under /how and /why.](./images/understanding.jpg)

## 从只读调查开始

原因不明时，要的是发现，不是修复：

```text
/poteto-mode investigate why background jobs time out every few hours. give me what we know, what data you used, and your best hypotheses. don't change any code yet.
```

「don't change any code yet」会把它路由到 [Investigation playbook](../../skills/poteto-mode/playbooks/investigation.md)。它追踪代码，对动机类问题加上 `/why`，并返回带引用的说明。在选项之间做选择时，它返回带权衡表的推荐。要求「what data you used」会让 agent 把证据和猜测分开。当发现指向修复时，把修复作为新任务开始。

## 用 `/how` 追踪行为

```text
/how do we dedupe notifications? is there an n+1 when we look up subscribers?
```

问你真正有的问题。[`/how`](../../skills/how/SKILL.md) 读代码，并以资深工程师带你上手该子系统的粒度作答：运行时流程、关键类型，以及不明显的部分。它启动一个只读子 agent 探索代码并写出说明。

## 用 `/why` 挖历史

```text
/why was the retry limit set to five? does the reason still hold?
```

[`/why`](../../skills/why/SKILL.md) 从记录作答，而不是从代码。它阅读引入该代码以及后续每次改动的 commit 与 PR 讨论，并在这条线索薄弱时查看其他来源。回答会引用作者写过的内容，把 agent 自己的推断标为推断，并说明记录没有回答什么——因为「没人写下为什么」本身就是答案。

两者自然组合。当你怀疑历史能解释乱局时，`do why first then how` 是好 prompt。

## 用 `/teach` 真正理解

```text
/teach me how this PR changes retries. convince me it fixes the cause and not the symptom.
```

[`/teach`](../../skills/teach/SKILL.md) 用于摘要不够用的时候。它跑 `/how` 和 `/why`，对小改动也许只跑其中一个，并把发现织成一份逐步用图展开的白话说明。「convince me」这种提法值得复用。它把说明变成你可以检验的论证，而不是一场游览。

它也适用于 agent 自己的选择：

```text
/teach me why you implemented it this way and not with a queue. what did you trade off, and why?
```

Teaching 对 agent 和对你一样有帮助。必须解释自己工作的 agent，得读代码并用证据支撑每个主张，而不是自信地断言然后继续。

## 用 `/recall` 重建你自己的上下文

```text
/recall catch me up on the export work from last week
```

[`/recall`](../../skills/recall/SKILL.md) 挖掘你自己的近期聊天以及共享记录（issue、先前修复、仍在触发的错误），交回一份关于现状与下一步的简报。你的旧聊天持有新 agent 没有的上下文，所以在旧主题上开新工作时，先加载它，再交上新输入：

```text
/recall my work on the virtualized list from yesterday, then read this bug report.
```

若要接续某一段具体聊天，那是下面的 Session pickup playbook，而不是 `/recall`。

## 用 Session pickup 接手先前工作

当另一个 agent（或上周的你）把分支留在半空中时：

```text
/poteto-mode take over this branch. read the decision log, figure out what's done, and continue from there. don't redo finished work.
```

[Session pickup playbook](../../skills/poteto-mode/playbooks/session-pickup.md) 把先前轨迹视为权威。它重建分支状态与决策，标出恢复点，并对照原始目标核验继承来的主张，而不是从头再推一遍。

**陷阱：** 不要因为「反正 agent 会读代码」就跳过本页的 skill。没有追踪出模型就开始改的 agent，往往会在第一个看起来说得通的地方修症状。先 `/how` 比修第二个 bug 更便宜。

下一篇：[设计改动](./04-design.zh.md)。
