> 本文是 [05-build-and-clean.md](./05-build-and-clean.md) 的中文译本。

# 构建改动并清理 diff

各 build playbook 共用同一套纪律：说出你观察到的现象，让 playbook 去索要证据。本页说明常见构建任务的 prompt 里该写什么，以及让 diff 便于评审的清理习惯。

## 用你已知的信息提示每个 build playbook

Bug 类 prompt 先陈述症状，并要求先复现：

```text
/poteto-mode this command emits two records after a retry. repro first, then fix and verify.
```

Feature 类 prompt 陈述行为，以及什么不能变：

```text
/poteto-mode add a --json flag. text output stays byte-identical. verify both forms.
```

Refactoring 类 prompt 在结构移动前先钉住行为：

```text
/poteto-mode move parsing into one module, zero behavior change. record the current output first and prove it's unchanged after.
```

Perf 类 prompt 陈述测量结果，而不是感觉：

```text
/poteto-mode startup takes 1.8s on this fixture. trace it, fix the measured cause, show me before and after.
```

以上每条都会路由到对应 playbook（[Bug fix](../../skills/poteto-mode/playbooks/bug-fix.md)、[Feature](../../skills/poteto-mode/playbooks/feature.md)、[Refactoring](../../skills/poteto-mode/playbooks/refactoring.md)、[Perf issue](../../skills/poteto-mode/playbooks/perf-issue.md)），playbook 会补上你没写的步骤：修之前先复现、实现前先点名数据形态、重构前先钉住行为、优化前先做 profile。

若要持续改进某一个数字，用 [Hillclimb playbook](../../skills/poteto-mode/playbooks/hillclimb.md)。给它指标、目标和尝试次数下限，它会在冻结的测量 harness 上一次只验证一个假设。留下有效改动，其余全部回退。

两个 perf playbook 都会对其数字跑 [`/benchmark-checklist`](../../skills/benchmark-checklist/SKILL.md)。Perf issue 会审查基线及之后的每个数字，Hillclimb 在冻结 harness 前会先审查它。[验证并交付](./06-verify-and-ship.md#vet-a-measured-number-with-benchmark-checklist) 说明何时需要你亲手输入该命令。

有时你想先弄清原因、还不修。对泄漏、空闲 CPU 空转、视觉毛刺这类在线症状，用 [Runtime forensics playbook](../../skills/poteto-mode/playbooks/runtime-forensics.md) 给运行中的进程做插桩。对你已捕获的 profile，用 [Trace forensics playbook](../../skills/poteto-mode/playbooks/trace-forensics.md) 读产物，并把热点帧映射回源码。两者都只给出诊断，不给修复：

```text
/poteto-mode here's a cpuprofile from the slow startup. tell me where the time goes and which source lines own it. no fix yet.
```

## 用 `/tdd` 先写失败的测试

当 bug 有一条便宜的本地测试路径时，整条 prompt 可以只有两个词：

```text
/tdd implement
```

结合上下文，这就够了。[`/tdd`](../../skills/tdd/SKILL.md) 会写出因预期原因而失败的最小测试，再写修复，然后重跑测试。若测试需要大范围 harness 或脆弱的 mock，skill 会说明，并改用最接近的可执行检查。不要在真实命令证据更强的地方硬塞测试。

## 按名字加载 TypeScript 规则

[`typescript-best-practices`](../../skills/typescript-best-practices/SKILL.md) 把类型系统原则落成具体规则：可判别联合、边界处用 `unknown`、穷尽变体、由 schema 派生类型。它不会自动加载，因此任务触及 `.ts` 或 `.tsx` 文件时，输入 `/typescript-best-practices`。

## 提交前先清理

[Opening a PR playbook](../../skills/poteto-mode/playbooks/opening-a-pr.md) 在每次提交前会对 diff 跑 `/deslop`，而 poteto-mode 会对 PR 描述与 commit body 应用 [`/unslop`](../../skills/unslop/SKILL.md)。`/deslop` 随 `cursor-team-kit` 插件提供，不在 pstack 里。若没有它，用白话要求同样结果：去掉叙述性注释、无依据的防护、死掉的兼容路径，以及无关改动。

对散文，`/unslop` 接受目标以及你额外的规则：

```text
/unslop the readme changes, no emdashes
```

你会逐渐形成自己的简写。skill 能从 `unslop that, tighten it` 这类简短 prompt 里读出意图。

## 用 `/no-comments` 剥掉注释

注释需要单独过一遍，而且不能由写它们的 agent 来做。作者会像你一样护着自己的注释。所以评审前，交给一双新眼睛：

```text
/no-comments the diff
```

[`/no-comments`](../../skills/no-comments/SKILL.md) 会拉起 [Comment Sicko](../../agents/comment-sicko.md)，一位只读评审，保留名单很短：许可证头、公开 API 上的文档注释、解释代码说不清之事的链接、由你无法重塑的外部依赖所强制的行为。其余一律去掉。你自己代码里的惊讶之处拿不到这种通行证。注释会变成重构标记，`/no-comments` 会在根因处修复它接受的标记。当注释声称约束（「do not remove」）时，skill 会提议把该声称编码为类型、测试或 lint。无论哪条路，注释都会被拿掉。

分工值得记清。`/deslop` 清代码里的 slop，`/unslop` 清散文里的，`/no-comments` 则把注释交给没写过它们的评审者。

**陷阱：** 清理不是可选的润色。带有叙述性注释和防御性死重量的 diff，在评审者眼里像未完成，而下一个 bug 往往藏在这些多余代码里。若 diff 显得臃肿，在提交前说 `deslop it`，别等评审点出来。

下一篇：[验证并交付](./06-verify-and-ship.zh.md)。
