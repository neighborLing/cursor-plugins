> 本文是 [10-recipes-and-pitfalls.md](./10-recipes-and-pitfalls.md) 的中文译本。

# 配方与陷阱

值得照抄的 prompt，以及人人都会犯一次的错。换成你自己的路径与完成条件。这些配方故意写得不正式——实践中就是这样敲的，而 skill 能读懂意图。

![She tastes a finished dish while robots cook from a recipe box, with pinned cards reading /how, /tdd, and /loop above the counter.](./images/recipes.jpg)

## 理解陌生子系统

```text
use /how first to understand how this initialization works. then use /why to figure out why it broke recently.
```

先机制，后历史。每个 skill 的报告会告诉你搜了哪些来源，因此你知道答案建立在什么之上。

## 动手改代码前先复述嘈杂报告

```text
/poteto-mode read this thread. restate the underlying issue in your own words, in plain english. don't change any code yet.
```

误读会出现在复述里，那时纠正只需一条消息。在 agent 说出自己的理解之前，先把你的理论留在心里。`/in-your-own-words` 只要求复述，不走 playbook。

## 发送前先 sharpen 一条 prompt

```text
/sharpen write the onboarding doc for the new billing service.
```

agent 会说出专家会做而你没要求的事、他们会从什么原始材料起步、会用哪些方法与工具，以及能证明结果正确的外部检查。它交回为这些而重写的 prompt，自己不做任务。读起来对时再发送这份重写。

## 选定之前先做原型

```text
/poteto-mode prototype a few options for the settings layout. put them behind a switcher and send me screenshots of each.
```

你从能跑的东西里选，而不是从描述里选。agent 会沿途自行回答布局与时序问题。

## 把已定设计变成计划

```text
/poteto-mode turn this design into a plan. small verifiable PRs, each with its own proof.
```

只在设计定下来之后再问。计划就是交付物，并且它会点名将执行它的 playbook。

## 给设计征求第二意见

```text
ask /arena for a second opinion on this thread and our approach
```

你当前的设计变成若干候选之一，综合结果会告诉你评审团是否找到了更好的，还是确认了你已有的。相对于代价昂贵、难以回退的设计，这花不了多少。

## 并行检查彼此独立的切片

```text
/swarm check every package under packages/ against its check.sh. one worker per package. one report.
```

每个 worker 负责一个 package。父进程等所有切片完成，并返回一份 `PASS`、`ISSUES` 或 `BLOCKED` 报告，而不是原始的 worker 倾倒。

## 带着怀疑审阅一个分支

```text
/interrogate the whole branch, but skeptically. don't change anything yet. no nitpicks unless it's an actual bug or regression in behavior.
```

这些限定语真的管用。「don't change anything yet」把它钉在只读，而禁止吹毛求疵的规则预先滤掉噪音，让已验证的发现值得你花时间。

## 经失败测试修 bug

```text
/poteto-mode repro the duplicate write first. if there's a cheap test path, /tdd it. then fix and rerun.
```

「if there's a cheap test path」很要紧。用脆弱的 mock 硬推测试，证明力不如跑真实命令，而 playbook 被允许这样说。

## 带着证明复现并修复报告

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

「if it repros on main」让 bug 已消失时可以提前停。视频让你在读 diff 之前就能检查修复。

## 证明测试很少触及的属性

```text
/create-formal-verification-skill the retry queue. a message must never be delivered twice.
```

你得到：在声明范围内每种情况都会检查的一项属性；若代码已经违反，会得到用你代码术语表述的反例；以及下一个 agent 在任何改动该代码时会跑的项目 skill。

## 发布数字之前先 vet

```text
/benchmark-checklist vet this 40% speedup before it goes in the pr description
```

你会得到更快、更慢、无可测差异，或无法下结论，以及运行次数、范围，和限制该数字的因素。

## 别再手改同一错误

```text
/correct agents keep adding new config flags without registering them in the schema
```

修复以架构、类型、lint 或测试的形式落进仓库，这样下一个 agent 就犯不成这个错。

## 只问怎么做，不启动工作

```text
/poteto-help how do i get poteto-mode to stay on every turn?
```

你得到答案、一条要发送的 prompt，以及源码链接。在你发送那条 prompt 之前，什么都不会跑。

## 人不在时保持运行诚实

```text
im going to bed, keep going autonomously until every fixture passes. do not stop. keep a decision log i can audit in the morning.
```

完整约定见 [overnight page](./07-overnight.md)。任务与完成条件已在对话里时，短形式就够用。

## 把跑偏的运行拉回来

驾驭用的 prompt 只要一行：

```text
i said the goal is to repro. i did not ask for a fix yet.
```

```text
apply prove it works. show me the real output, not the build log.
```

```text
/unslop that, no emdashes
```

你很少需要更多字。你需要正确的名字，而 [the principles page](./08-principles.md) 就是那套词汇。

## 用平常话拿到回复

```text
/bro
```

整条 prompt 就这样。[`/bro`](../../skills/bro/SKILL.md) 会像人和人说话一样复述上一条消息：无行话，更短。当回复技术上很完整、你仍不知道它说了什么时，用它。

## 赶上你放着跑的聊天

```text
/ketchup
```

[`/ketchup`](../../skills/ketchup/SKILL.md) 用平常话告诉你自你上条消息以来发生了什么，再列出每条在等你的调用及其选项、证据与风险。它在报告时什么都不改。

若要看着赶上，运行 [`/ketchup-video`](../../skills/ketchup-video/SKILL.md)。它用带字幕的短幻灯片视频展示发生了什么，并在下方以文字列出等你的调用。

## 陷阱

- **在 prompt 里枚举 skill。** 「use /architect then /arena then /interrogate」会重排 playbook 已经排好的步骤。说目标与约束。只有要覆盖默认时才点名某个 skill。
- **模糊的完成条件。** 「make it better」给不了 `/loop` 任何可检查的东西。给出一条能通过或失败的命令或产物。
- **一上来就抛出你对原因的理论。** agent 会搜你指的地方。先让它复述问题，再分享你的直觉。
- **接受第一个设计。** 一次尝试会把模型想到的第一种形状锁死。要求原型或 `/architect`，再从证据里选。
- **打磨一份抽象计划。** 对背后没有代码的计划做对抗性审阅，会发明永远不会发生的风险。用原型把开放问题定下来，再审已经建好的东西。
- **多个并行 agent 共用一个 worktree。** 它们会互相覆盖，没人分得清谁改了什么。把它们当 cloud agent 跑，或者说「own worktree per attempt」。
- **还不信任循环就开 loop。** 无法验证自身工作的循环只会让未检查的工作更快。先把 verification skill 跑通。
- **信任未经 vet 的数字。** 热缓存或跳过的代码路径能伪造加速。数字出去之前先跑 `/benchmark-checklist`。
- **用手改同一错误。** 聊天里的纠正只帮一次运行。`/correct` 修仓库，让之后的运行不再重复。
- **用 `/arena` 做覆盖。** `/arena` 重复同一设计或代码简报，再选一个基底并嫁接最好的部分。`/swarm` 划分切片或已声明的竞争分支，并汇总成一份报告。
- **接受每一条审阅评论。** bot 与人都会把真实发现与噪音混在同一列表里。`/interrogate` 只保留重跑能证明的发现，并列出丢弃了什么及原因；两边你都可以覆盖。
- **把 `auto` 当成模型 slug。** `auto` 与 `inherit-parent` 的意思是「省略 model 字段，让 subagent 继承父对话的模型」。[Setup](./01-setup.md) 覆盖各角色。
- **凭绿色构建报告成功。** 构建只证明它能编译。要求真实命令、流程、已落库的值或 profile，并期望回复里带证据。
- **手写一份 `SKILL.md`。** 经 [Authoring or modifying a skill playbook](../../skills/poteto-mode/playbooks/authoring-a-skill.md) 路由，好让校验与审阅发生。

指南到此结束。若你跳着读，回到 [setup](./01-setup.md) 并跑一次真实任务。习惯来自使用，不是来自阅读。

回到 [guide index](./README.md)。
