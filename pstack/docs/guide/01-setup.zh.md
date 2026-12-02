> 本文是 [01-setup.md](./01-setup.md) 的中文译本。

# 设置 pstack

本页安装插件、选择 pstack 使用的模型，并跑通你的第一个任务。设置就是一条命令加一段简短对话。

## 安装插件

在 Cursor 聊天里运行：

```text
/add-plugin pstack
```

Cursor 会确认插件已安装。

在 Claude Code 中，先运行 `/plugin marketplace add cursor/plugins`，再运行 `/plugin install pstack@cursor-plugins`。Claude Code 会给插件命令加前缀，因此本指南中每条命令在那里都带 `pstack:` 前缀，例如 `/pstack:setup-pstack`，它会把模型规则写到 `~/.claude/rules/pstack-models.md`。[Claude Code adapter](../harness/claude-code.md) 说明了其余差异。

## 选择模型

运行：

```text
/setup-pstack
```

[`/setup-pstack`](../../skills/setup-pstack/SKILL.md) 会检测你有权限使用的模型，询问推理预算，展示各个角色（code 委派、judgment、review panel），并问你想要什么。回答这些问题。它会写入 `~/.cursor/rules/pstack-models.mdc`，一份每个 pstack skill 都会读取的小规则。

默认值与 `large` 预算相同。Code、prose 和 judgment 在 Opus 5.5 上以 `xhigh` 推理运行，review panel 与 swarm worker 以 `high` 运行。没有任何角色会超过 `xhigh`。在 review panel 之外，只有当你为某次任务点名 Fable 5.2，或同一 brief 的两次 Opus 5.5 运行都未通过检查之后，才会跑 Fable 5.2。`medium` 把每个角色降一级，`small` 降两级，两者都更省 token。

你只需覆盖自己关心的部分。规则里没有某角色行时，就保留 skill 的默认值。要恢复默认，删掉该角色那一行。再次运行 `/setup-pstack` 时，会保留模型与默认不同的角色。默认值变更后，变更前写好的规则仍会钉住旧默认，直到你再跑一次 `/setup-pstack`。那次运行会替换它识别出的旧默认、告诉你改了哪些，并保留你的其他选择。要去掉它不识别的钉选，先删掉该角色的行或整个文件。

你可能会想：用 Auto 会怎样。把某个角色设为 `inherit-parent` 或 `auto`，pstack 会省略子 agent 的 `model` 字段，于是子 agent 继承父聊天的模型。两个值含义相同，都不是模型 slug。对 panel 角色，值是一个列表，每个条目跑一个子 agent，所以列表长度决定 panel 大小。Setup 还会配置 `swarm workers`，作为每个 `/swarm` worker 的默认模型，除非某次 race 为每条臂单独点名模型。

## 接受验证提议，或不接受

设置结束时，`/setup-pstack` 会在项目里寻找证明应用行为的方式，要么是 `verify-*` skill，要么是已有 harness。若两者都没有，它会提议一次用 [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md) 生成一个。

说 yes，它会写入 `.cursor/skills/verify-<app>/`，一份教 agent 像用户一样驱动你的应用的项目本地 skill。移交前它会先证明该 skill 能跑通一次。说 no，setup 继续往下。你随时可以自己跑 `/create-verification-skill`。[验证并交付](./06-verify-and-ship.md#create-a-project-verification-skill) 有深入说明。

若刚接触 pstack，选 yes。能自检的 agent 会一直做到检查通过。不能自检的 agent 把每个结果交回给你手工核验。本指南里，验证 skill 的回报最大。

随后 setup 会再提议一次用 [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md) 生成形式化验证 skill，除非项目已有。测试检查的是有人想到去写的用例。形式化验证 skill 在既定范围内检查代码的一个关键性质，例如「同一个 job 绝不会同时跑两次」。当你的代码有并发、重试、状态机或解析器，且出错代价高、测试很少碰到真正会坏的那一类情况时，选 yes。否则选 no，情况变化后再跑。[验证并交付](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) 有说明。

设置完成后，开一个新聊天。模型规则对新建会话生效。

## 控制成本

pstack 在子 agent 和 review panel 上多花 token。这是严谨度的代价。要少花：

- 再跑 `/setup-pstack`，选更小的推理预算或更便宜的模型。主聊天用强模型、code 角色用更便宜更快的模型，是不错的拆分。
- 把某个角色设为 `auto` 或 `inherit-parent`，让它跑在聊天自己的模型上。
- 缩短 panel 列表。每个条目跑一个子 agent。
- 把 `/poteto-mode` 留给需要严谨度的工作。小而明显的改动不必用。

## 跑通第一个任务

挑一件真实但小的事，像跟同事描述那样说：

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

看着 todo 列表。开头几项是匹配到的 playbook 步骤抄进来的，对本 prompt 是 Feature playbook。

从这里起你可以正常跟进。若要让 `/poteto-mode` 在整段聊天中保持开启，从 `/` 菜单用 Option+Enter（Mac）或 Alt+Enter（Windows）选中它，而不是 Enter。这会把它变成 [Custom Mode](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)（自定义模式），在退出前每一轮都留在上下文里。Custom Mode 在 Agents Window 和 CLI 中可用。普通 Enter 只把 skill 附到一条消息上，随着聊天推进它会淡出。

下一篇：[用 `/poteto-mode` 分发任务](./02-poteto-mode.zh.md)。
