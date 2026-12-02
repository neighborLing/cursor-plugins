> 本文是 [08-principles.md](./08-principles.md) 的中文译本。

# 用原则名称来驾驭

pstack 以独立 skill 的形式附带 24 条原则。`/poteto-mode` 在每次多步骤任务开始时读取它们的索引，触发时应用相关原则，并在回复中点名每条已应用的原则，以及它改变了哪项决策。

你不调用原则。你用它们的名字来驾驭。每个名字指向 agent 已经读过的完整规则，因此一句话比重写一整段指令更能精确地改道工作。

## 实际中的驾驭

比方说 agent 正要把新 adapter 硬接到三个已有的上：

```text
use subtract before you add. delete the obsolete adapters first, then design what's left.
```

比方说它因为构建通过就声称成功：

```text
apply prove it works. run the real import flow and show me the written records.
```

比方说两个并行尝试即将写入同一分支：

```text
separate before serializing shared state. give each attempt its own worktree, no locks.
```

每句话能落地，是因为背后的规则足够具体。agent 仍须在回复中说明这条规则改变了哪项决策。只引用原则、却没有对应决策，说明它点了名却没有真正应用。

## 24 条原则速览

核心原则决定建多少、何时重思设计：

- [Laziness Protocol](../../skills/principle-laziness-protocol/SKILL.md) 偏好删除，以及能解决问题的最小改动。
- [Foundational Thinking](../../skills/principle-foundational-thinking/SKILL.md) 在写逻辑之前先选定核心数据结构。
- [Redesign from First Principles](../../skills/principle-redesign-from-first-principles/SKILL.md) 把新需求当作从第一天就存在来整合。
- [Attack the Premise](../../skills/principle-attack-the-premise/SKILL.md) 写下两次或更多次失败修复所共有的前提，并在下一次修复前直接检验它。
- [Subtract Before You Add](../../skills/principle-subtract-before-you-add/SKILL.md) 先去掉死重，再在其上构建。
- [Minimize Reader Load](../../skills/principle-minimize-reader-load/SKILL.md) 压扁读者必须在脑子里同时握住的层级与隐式状态。
- [Outcome-Oriented Execution](../../skills/principle-outcome-oriented-execution/SKILL.md) 让重写收敛到目标设计，而不是保留可抛弃的兼容态。
- [Experience First](../../skills/principle-experience-first/SKILL.md) 优先用户结果，而不是实现上的方便。
- [Exhaust the Design Space](../../skills/principle-exhaust-the-design-space/SKILL.md) 没有先例时，做两到三个相互竞争的原型。
- [Build the Lever](../../skills/principle-build-the-lever/SKILL.md) 写出能完成或证明这项工作的脚本，好让审阅者能重跑。当 agent 反复亲手做同一件事时，让它写出它希望自己拥有的工具或 skill。若脚本能每次以同样方式完成某一步，就用脚本，把 agent 留给需要判断的地方。

架构原则决定状态、校验与兼容性放在哪里：

- [Model the Domain](../../skills/principle-model-the-domain/SKILL.md) 把反复出现的规则编码进一个结构，而不是散落的条件分支。
- [Boundary Discipline](../../skills/principle-boundary-discipline/SKILL.md) 在边界校验，信任内部类型。
- [Type System Discipline](../../skills/principle-type-system-discipline/SKILL.md) 让非法状态无法表示。
- [Make Operations Idempotent](../../skills/principle-make-operations-idempotent/SKILL.md) 让重试收敛到同一终态。
- [Migrate Callers Then Delete Legacy APIs](../../skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) 在同一波次里迁移并删除。
- [Separate Before Serializing Shared State](../../skills/principle-separate-before-serializing-shared-state/SKILL.md) 先去掉共享，再加协调。

验证原则定义什么算证明：

- [Prove It Works](../../skills/principle-prove-it-works/SKILL.md) 验证真实产物，而不是代理物。
- [Fix Root Causes](../../skills/principle-fix-root-causes/SKILL.md) 在改代码之前，先复现并追溯到原因。
- [Sequence Work into Verifiable Units](../../skills/principle-sequence-verifiable-units/SKILL.md) 每个小单元在开始下一个之前以检查收尾。
- [Test Behavior, Not Implementation](../../skills/principle-test-behavior-not-implementation/SKILL.md) 断言代码使用者能观察到的东西，这样行为破坏时测试会失败，内部改动时测试仍能通过。
- [Explain the Number](../../skills/principle-explain-the-number/SKILL.md) 在任何人信任或报告某个测得数字之前，先说出限制它的因素，并排除它其实量的是别的东西。[`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md) 把它变成你根据真实运行作答的七个问题。

委托原则让并行工作保持清醒：

- [Guard the Context Window](../../skills/principle-guard-the-context-window/SKILL.md) 把大批量阅读交给 subagent，把发现留在主对话里。
- [Never Block on the Human](../../skills/principle-never-block-on-the-human/SKILL.md) 对可逆工作先推进，再呈上结果。

还有一条元原则：

- [Encode Lessons in Structure](../../skills/principle-encode-lessons-in-structure/SKILL.md) 把你重复说过两次的建议变成 lint、检查或脚本。[`/correct`](../../skills/correct/SKILL.md) 把它应用到整个仓库，见 [Make it yours](./09-make-it-yours.md#fix-the-environment-with-correct)。

不必背下这份列表。现在扫一眼，等你发现 agent 在做某个名字本可以拦住的事时再回来。词汇就是这样记住的。

下一篇：[Make it yours](./09-make-it-yours.zh.md)。
