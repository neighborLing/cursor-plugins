> 本文是 [09-make-it-yours.md](./09-make-it-yours.md) 的中文译本。

# 做成你自己的

poteto-mode 是某个人的风格。其下的 playbook、路由与模型角色，用你的风格同样好用。本页涵盖：生成个人 mode、从一次会话里沉淀教训、修仓库好让 agent 不再重复犯错、编写聚焦的 skill，以及在信任之前测试 skill 改动。

起步比你以为的更小。第一天不需要很多 skill，甚至不需要整个插件。用平常话写 prompt，观察 agent 在哪里失败，同一种失败出现两次时再加 skill 或检查。

## 用 `/automate-me` 生成你自己的 mode

```text
/automate-me
```

你不用描述自己的风格，因为 [`/automate-me`](../../skills/automate-me/SKILL.md) 会从你的历史里读出来。它在当前工作区挖掘你最近的 transcript，找出回复、委托、验证、代码、文案与流程上的反复偏好，再问你哪些模式真的是你。它通过 Cursor 内置的 `create-skill` 流程起草 `.cursor/skills/<your-name>-mode/SKILL.md`，用 [`/unslop`](../../skills/unslop/SKILL.md) 过一遍草稿，并从 worktree 开出 PR，好让你像审任何其他改动一样审它。

习惯漂移时再跑一次：

```text
/automate-me update my mode skill with everything since its last edit
```

Update mode 只挖掘 skill 上次改动之后的历史。它保留你没有推翻的规则，依据新证据修订旧规则，并只为新模式增加章节。

## 用 `/reflect` 沉淀一次会话的教训

刚完成一次让你学到东西的任务后，运行：

```text
/reflect that took way too long. capture what we learned so the next run doesn't repeat it.
```

[`/reflect`](../../skills/reflect/SKILL.md) 读取 transcript，只保留会改变未来 agent 工作的教训，并把提案分成 `Accepted`、`Rejected` 与 `Backlog`。在任何 skill 改动之前，它会等你批准。只有当提案会改变未来决策时才批准。一次奇怪的会话是轶事，不是规则。

## 用 `/correct` 修正环境

当你一次又一次纠正 agent 犯同样的错时，修复应落在仓库里，而不是下一条 prompt。按「能多牢地站住」给选项排序：

1. 用架构或更好的数据结构让错误变得不可能。
2. 用类型挡住，或用 lint / CI 检查挡住，且错误信息点明修法。
3. 用测试抓住它。
4. 写成文档或 agent 规则。agent 跳过规则时什么都不会失败，所以这一项排最后。

人工审阅不在列表上。若审阅者必须在每个 PR 上抓住同一错误，那正是这里要修的问题。[`/correct`](../../skills/correct/SKILL.md) 来做这件事：

```text
/correct agents keep calling the database client directly instead of going through the repository layer
```

它读取最近的提交、回退、审阅评论，以及解释 workaround 的评论，再把错误归成类。一类错误发生两次才算数。它按频率从高到低、每次一个提交地修复，选能生效的最高层级，并用真实的历史错误证明每项新检查会失败。它还会在 agent 指令文件里维护一张表，把每条规则与强制执行它的东西配对，这样「没有任何东西在强制」的规则会作为重复项显出来。回复会列出每一类及其证据、所选层级，以及更高层级为何不行。

不带参数运行时，它会自行从历史中发现这些类。`/reflect` 与 `/correct` 分工。`/reflect` 从一次会话改进 skill。`/correct` 改仓库，让一类错误回不来。修法是新边界时，与 `/architect` 配对。[Run many projects in parallel](./07-overnight.md#run-many-projects-in-parallel) 有一条 prompt，能在整个仓库上两者并用。

## 编写聚焦的 skill

当你已经清楚要沉淀的工作流时：

```text
/poteto-mode write a skill for verifying database migrations in this repo
```

编写 skill 会匹配 [Authoring or modifying a skill playbook](../../skills/poteto-mode/playbooks/authoring-a-skill.md)，它经 Cursor 内置的 `create-skill` 路由，校验 frontmatter 与链接，并经 Opening a PR playbook 交付结果。面向 agent 的文案比面向人的标准更高，因为一句没用的句子会变成未来某个 agent 遵守的指令。让 playbook 守住那道门槛，而不是手写一份 `SKILL.md`。

两类特殊情况有各自的生成器。必须驱动你的应用并证明行为的 skill 是 verification skill，因此改用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 与 [`/maintain-verification-skill`](../../skills/maintain-verification-skill/SKILL.md)。用 model checker、证明或其他验证器检查代码某属性的 skill 是 formal verification skill，因此改用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 与 [`/maintain-formal-verification-skill`](../../skills/maintain-formal-verification-skill/SKILL.md)。[Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) 覆盖这两种。

## 用 `/technical-writing` 按标准写文档

Skill 不是你交付的唯一文案。对文档、RFC、readme、PR 描述与提交信息：

```text
/technical-writing review the readme changes
```

[`/technical-writing`](../../skills/technical-writing/SKILL.md) 应用分层标准。目标是让疲惫的工程师第一遍就能读懂。它先选定文档模式（tutorial、how-to、reference 或 explanation），再逐句打磨：谁对什么做了什么、一句一个意思、没有两种读法。用它审你或 agent 刚写的东西，或在要文档时一开始就点名它。

## 盲测一次 skill 改动

Skill 编辑会影响之后每一次会话，因此要像对待实验一样测试它。采用别人的 skill 也一样。先确认它在你的工作上让 agent 更好，再留下它。

```text
/poteto-mode run the eval playbook on this skill change. same task for both variants, candidates stay blind.
```

当某个 skill 反复失手、而你知道它该做什么时，在同一任务里改并测：

```text
/poteto-mode update the review skill so it flags missing migrations, and eval the change.
```

一开始就要求 eval，能让编辑保持诚实。从一次糟糕会话写出的修复往往过拟合那次会话，多次编辑后 skill 会漂移。Eval 在交付前抓住漂移。

[Eval playbook](../../skills/poteto-mode/playbooks/eval.md) 围绕一种失败模式构建：观察者效应。知道自己在被评估的 agent 会表现不同。因此候选 agent 在经过净化的目录里拿到看起来自然的任务，从不出现「eval」或「candidate」这些词，也互不知对方存在。一名评判者在中性标签下给所有输出打分，而是否遵循链条则根据每个候选实际读了哪些文件来评分，而不是它声称读了什么。

在接受裁决之前，自己读每一份输出。若你不同意评判者，先怀疑评分标准，再怀疑自己的判断。

## 用 `/make-bot-ui` 做 bot UI

有一个情景 skill 面向 Grok Bot 用户。[`/make-bot-ui`](../../skills/make-bot-ui/SKILL.md) 做一页小页面，按钮通过 webhook routine 唤醒 bot。例如，你可以在审阅队列里滑动，每次滑动让 bot 处理该项。你机器上的服务器持有 webhook 的发送密钥，因此密钥不会到达浏览器或聊天。该 skill 也涵盖经 Tailscale 暴露该页面。

**陷阱：** 不要因为 skill 表现不好就在任务中途改它。在单独的 PR 里修，并让任务继续推进。缠进功能工作里交付的 skill 编辑，对审阅不可见，也无法评估。

下一篇：[Recipes and pitfalls](./10-recipes-and-pitfalls.zh.md)。
