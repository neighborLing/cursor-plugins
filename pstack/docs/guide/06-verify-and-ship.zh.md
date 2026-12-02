> 本文是 [06-verify-and-ship.md](./06-verify-and-ship.md) 的中文译本。

# 验证结果并开 PR

「能编译」不算证据。[Prove It Works 原则](../../skills/principle-prove-it-works/SKILL.md)要求 agent 在报告成功前检查真实产物，而你的工作是让「真实产物」可被检查。本页涵盖：事先写明完成条件、审查一个测量数字、为你的应用生成验证 skill、形式化验证测试很少触及的性质、开 PR，以及把它推进到可合并。

验证是多数 agent 工作里最慢的一步，因为这一步通常在等人类。让 agent 自己能做验证，你就不再是瓶颈。跳过它，多跑 agent 只会让你审更多未经检查的工作。

![A prototype plane flies a real test course while she times it with a stopwatch and robots film and checklist the run; the terminal reads verify: pass, evidence: captured.](./images/verification.jpg)

## 事先写明完成条件

在第一条 prompt 里用合适的话写清什么叫完成：

```text
/poteto-mode add json output to this command. text output stays byte-identical, the json parses, both run against the sample project. show me the evidence.
```

现在 agent 有三条可跑的检查，而不是一种要讨好的心情。回复回来时应带上确切命令与输出。某项检查跑不了时，好的回复会说「inconclusive」。没有证据却很自信的回复是警告信号。

让检查匹配改动：

- CLI 改动跑真实命令。
- UI 改动在运行中的应用里走一遍变更流程。必须与参考图逐像素一致时，[Visual parity playbook](../../skills/poteto-mode/playbooks/visual-parity.md) 会对冻结基线做截图 diff，而不是用眼睛判断。
- 解析器或迁移会重放一份已保存的输入。
- Perf 改动对比前后 profile。
- 存储改动读回已写入的值。

把证明要成你能亲自检查的产物：先失败再通过的测试、前后对比视频、trace、截图。若修复已经合并，在 main 上再跑同一检查。产物胜过言之凿凿的解释，因为你可以质疑它，而不必重放整次运行。

对你不完全信任的小 diff，[`/blast-radius`](../../skills/blast-radius/SKILL.md) 会找出它还可能在别处弄坏什么。它会找到让这次改动安全的那一个事实，并用跑代码来证明，而不是靠论证。

## 用 `/benchmark-checklist` 审查测量数字

前后对比数字是最容易无意弄错的证据。热缓存、一侧是 debug 构建，或计时区间里从未真正跑过的工作，都能造出可信的加速。在报告或依据某个数字行动之前，输入：

```text
/benchmark-checklist vet the export speedup before it goes in the pr
```

[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 会问七个问题，并要求每次运行都有证据：

1. 什么限制了这个数字，为什么它不是两倍？
2. 每一侧是否都按生产运行方式调过？
3. 结果是否打破了物理极限，例如磁盘带宽或核心数？
4. 是否有任何错误或错误输出？
5. 是否在交替运行中可复现，并带有中位数与区间？
6. 是否在用户等待的路径上端到端重要？
7. 工作是否真的发生在计时区间内？

结论会是 faster、slower、no measurable difference 或 inconclusive，并附带运行次数、区间与限制因素。当它说不出限制因素，或某一侧未按调优方式运行时，会标为 inconclusive。`/poteto-mode` 已在 Perf issue 与 Hillclimb playbook 内运行该清单，因此你在它们之外测了数字、或别人的数字好得不像真时，才亲手输入。这是 [Explain the Number 原则](../../skills/principle-explain-the-number/SKILL.md) 的可执行形态。

## 创建项目验证 skill

上面 UI 那条背后有真实要求：agent 需要一种可脚本化的方式驱动你的应用。项目里已有就很好。没有就运行：

```text
/create-verification-skill
```

[`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 访谈的是仓库，不是你。它弄清用户会碰什么、应用如何本地启动、什么能驱动它（优先已有 harness，否则浏览器与 CDP、PTY 或纯 HTTP）、什么证据能证明行为，以及两个实例能否并排运行。它只问代码答不了的问题。

它会写入 `.cursor/skills/verify-<app>/`：面向 agent 的说明，含确切的 Launch、Doctor、Drive、Evidence 与 Cleanup 各节，Helpers 节容纳它附带的任何脚本，以及 `features/` 下的功能地图，索引应用做什么、以及什么结果证明每项功能可用。该 skill 附带一份[已完成的功能地图示例](../../skills/create-verification-skill/references/feature-map-example/)，含 README 索引，以及每个功能一个文件，使用四个必需的 H2。交接前，生成器会端到端证明一次：启动、doctor 检查、驱动一个功能、捕获证据、清理，再确认证据在清理后仍在。若这次证明失败，不要使用输出。

此后，「在应用里验证」就成了任意 agent 可执行的步骤，在本仓库里、无需再谈搭建。想要特定形态的证明时，在 prompt 里点名：

```text
/poteto-mode build the bulk-archive action. use /verify-<app> to verify your changes and show me a video and screenshots as proof.
```

```text
/poteto-mode repro this with /verify-<app>. if it repros on main, fix it and show me a video as proof.
```

验证 skill 可用后，[`/swarm`](../../skills/swarm/SKILL.md) 可按功能地图条目拆分整次通过，并汇总结果。验证者 swarm 也能在足够大的样本上确认 perf 收益，或在 PR 交付前 fuzz 应用找回归。

把验证 skill 当基础设施，而不是一次性产物。提交它，让团队里每个人与每个 agent 都以同一种方式驱动应用。然后[建造杠杆](../../skills/principle-build-the-lever/SKILL.md)。当 agent 不断写一次性脚本来点击应用时，要求一个小的控制 CLI，让 skill 去调用它。agent 花更少 token，且每次运行可重复。agent 用得好的 CLI 有这些特质：

- 少量可组合命令，每条做实事，而不是许多薄命令。
- 任何破坏性操作都有 `--dry-run`。
- 子命令逐步揭示功能，而不是一次摊开全部。
- 错误信息说明下一步该做什么。
- 丰富的 `--help` 文本。
- 机器可读输出，例如 JSON。

顺便也让开发环境可重复：种子数据、测试用户，以及一条每次都以同等方式拉起环境的命令。

## 保持验证 skill 诚实

应用会变，功能地图也会过时。至少每天跑一次，最好由定时自动化触发，这样就没人需要记得：

```text
/maintain-verification-skill
```

[`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md) 审计生成的 skill：每个功能并行一个只读源码读取者，然后一次实况通过驱动每个已映射功能。结果恰好是三种之一。`clean` 表示覆盖完整、无需交付。`changed` 表示一份已证明的修正 PR，且仅限于验证 skill 自己的目录。`blocked` 点名阻塞项。它从不改产品代码。若实况通过抓到产品回归，它会报告回归，而不是用改文档把它藏起来。

## 用形式化验证 skill 证明一个性质

验证 skill 证明你驱动过的路径。有些 bug 活在没人驱动的路径上：两次重试重叠、写入中途过期的锁、乱序到达的状态变更。测试很少触及这些情况。对这类 bug 代价高昂的代码，运行：

```text
/create-formal-verification-skill
```

[`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 从代码中挑选目标：代码所做的一个承诺，一旦打破会伤害用户，且测试很少触及打破它的情况。它挑最强目标，不是最好验证的目标。点名一个区域或一个 bug 可从那里起步：

```text
/create-formal-verification-skill the job lease and retry logic. a job must never run twice at once.
```

问题决定工具。事件能否以坏顺序发生，适合在设计的小模型上用模型检查器，任何语言默认都用 TLA+。代码是否对每个输入都行为正确，适合在代码上运行的验证器。若你的语言没有可运行的验证器，agent 会说明，并用生成输入测试真实代码，而不是手写函数模型。必须在任意规模都成立的性质可能需要证明。agent 会告诉你选了哪种工具以及为什么。

它验证一个性质，并展示该性质在代码的一个损坏变体上失败——你从未见过失败的检查什么也证明不了。若当前代码已经打破该性质，你会得到反例：以你代码术语表述的短步骤序列。性质保持原样陈述，因此发现仍是发现。除非你要求，否则产品代码不变。

它会写入一个项目本地 skill，告诉下一个 agent：改动是否触及已验证代码、如何用一条命令跑检查，以及如何区分真 bug 与建模错误。交接前，生成器会在一个破坏该性质的临时改动上按该 skill 跑一遍，且检查必须抓住它。交接说明验证了什么、用了什么工具与边界、检查发现了什么、以及它不覆盖什么。通过覆盖的是模型或边界，不是整个系统。

该 skill 还会记录每个检查覆盖哪些代码，以及检查上次与之匹配时的 commit。跳过该 skill 的合并与重构，可能让检查仍在一份已不存在的代码描述上通过。之后运行 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。它根据代码更新验证、重跑、展示每个更新后的检查仍能失败，并告诉你每次失败是验证漂移还是代码中的 bug。

## 用状态图展示行为

模型术语里的反例能说服你。拥有该行为的 PM 或设计师需要用他们的术语看到它。运行：

```text
/statechart what the user sees when they edit a note offline
```

[`/statechart`](../../skills/statechart/SKILL.md) 从 TLA+ 模型生成用户所见的 Mermaid 状态图，因此图与已检查模型不会漂移。读者的规则（「离线时你绝不会看到 Synced」）变成不变量。图会标出每个打破规则的状态，报告用读者的话给出到达它的最短路径。交接前，agent 会在真实代码里复现每条 bug 路径，以免建模错误作为 bug 传到读者手里。它还会把 Lean 4 证明编译成引理依赖流程图与证明树，标出未证明的缺口、失败步骤、原生代码与自定义公理。

## 开 PR

```text
/poteto-mode open the pr. small ordered commits, evidence in the description.
```

[Opening a PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 从 worktree 起步，把工作变基成可落地的小 commit，清理 diff，把一分钟简报写成正文，并开好待审的 PR。堆叠的后续跟进优于不断长大的分支。

## 用 Babysit 把 PR 推进到可合并

打开的 PR 立刻开始积累阻塞项。检查失败、评审者留言、主干前移。把这些 churn 交给 [Babysit playbook](../../skills/poteto-mode/playbooks/babysit.md)：

```text
/poteto-mode babysit this pr. get it green.
```

Babysit 监视 PR，在可用时用捆绑的 GitHub 监视器或 Origin CLI，并按顺序处理阻塞：冲突，再是评审线程，再是 CI。它从不 rebase 或 force-push。冲突或陈旧 base 会回到给你，并点名需要 rebase 的分支。评论分流持怀疑态度，因为人类与机器人把真发现与噪音放在同一列表里。真发现会得到修复，噪音会在线程上贴上反证后驳回。若你只要状态，问得更小，Babysit 会回答而不启动循环：

```text
/poteto-mode check on pr 123. anything outstanding?
```

Babysit 停在可合并。即便一切绿灯，它也从不合并，因为合并是另一个决定。

## 用 Shipping 落地 stack

绿灯不等于安全。准备落地时，明确说出来：

```text
/poteto-mode land the stack.
```

[Shipping playbook](../../skills/poteto-mode/playbooks/shipping.md) 在武装任何东西之前，独立验证每个 PR。每个 PR 由一个新 agent 实况证明行为，且评判改动的 agent 绝不是写它的那个。然后 Shipping 只从底部起落地连续已验证的一段，一次一个 PR，默认经 GitHub，或在 Origin CLI 可用时经 Origin，并报告打断链条的第一个 PR。已验证的 PR 若压在未验证的之上会等待，因为合并它会把缺口带进底下。

下一篇：[在你睡觉时继续干活](./07-overnight.zh.md)。
