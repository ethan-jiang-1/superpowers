# Superpowers 技术文档（`_tech_docs`）

本目录是与仓库根目录 [README.md](../README.md) 互补的学习与参考材料，用来解释 **怎么采纳**、**怎么理解平台接入**、以及 **怎么审查这套系统**。

安装命令、宿主安装步骤、平台原生能力，仍以仓库根 `README.md`、各平台 `INSTALL`、以及 `docs/README.*.md` 为权威来源。

---

## Knowledge Map

`_tech_docs` 不是一条线，而是三条并行的阅读主线：

| 主线 | 目录 | 回答的问题 |
|------|------|-----------|
| **采纳主线** | [beginner/](beginner/README.md) → [intermediate/](intermediate/README.md) → [advanced/](advanced/README.md) | 我如何从第一次成功，走到日常使用，再走到扩展和治理？ |
| **平台机制主线** | [integration/](integration/README.md) | Superpowers 在 Cursor / Claude Code / Codex / OpenCode / Gemini 里到底是怎么接进去的？ |
| **审查问答主线** | [question_and_answer/](question_and_answer/README.md) | 如果我没时间通读仓库，怎样用大问题快速审查它的边界、影响和风险？ |

这三条主线是并列关系，不是上下级关系。

- `beginner / intermediate / advanced` 按**采纳深度**切分
- `integration` 按**平台接入机制**切分
- `question_and_answer` 按**高价值问题**切分

---

## 目录边界

| 目录 | 应该放什么 | 不应该放什么 |
|------|-----------|-------------|
| [beginner/](beginner/README.md) | 第一次使用、基本概念、触发体验、可控性、安装后验证 | 深入平台内部实现、组织治理细节 |
| [intermediate/](intermediate/README.md) | 日常交付流程、TDD、review、debug、worked examples | 宿主接入细节、fork 策略 |
| [advanced/](advanced/README.md) | 自定义 skill、并行 agent、团队治理、fork / internalization、演进模式 | 平台安装说明、平台机制事实主稿 |
| [integration/](integration/README.md) | 各宿主如何接入、仓库里有哪些构件、hooks / bootstrap / discovery / context 机制 | 教程式采纳路径、问题驱动的长问答 |
| [question_and_answer/](question_and_answer/README.md) | 大问题驱动的源码级解释、审查入口、交叉主题结论 | 再造一套完整教程，或重复平台参考手册 |

简单说：

- **采纳怎么走** → 看 `beginner / intermediate / advanced`
- **平台怎么挂入** → 看 `integration`
- **大问题怎么审** → 看 `question_and_answer`

---

## SSOT 约束

为了后续持续整理内容时不打架，这里统一定义几条放置规则：

1. **安装命令和平台安装步骤**
   以根 [README.md](../README.md)、[.codex/INSTALL.md](../.codex/INSTALL.md)、[.opencode/INSTALL.md](../.opencode/INSTALL.md)、以及 `docs/README.*.md` 为准。

2. **平台接入与宿主行为解释**
   优先收在 [integration/](integration/README.md)。  
   `question_and_answer/` 可以引用这些事实，但不应平行维护另一套平台说明书。

3. **高阶审查问题**
   优先收在 [question_and_answer/](question_and_answer/README.md)。  
   `integration/` 负责机制，`question_and_answer/` 负责把机制组织成“值得问的大问题”。

4. **采纳和使用路径**
   优先收在 `beginner / intermediate / advanced`。  
   如果一篇文档主要在回答“用户该怎么学、怎么用、怎么 rollout”，就不要放进 `integration/`。

这几条规则只放在这里，不复制到各个单篇正文里。

---

## 建议阅读路径

| 你现在的目标 | 建议入口 |
|-------------|---------|
| 第一次接触，想先会用 | [beginner/README.md](beginner/README.md) |
| 已经会用，想稳定交付 | [intermediate/README.md](intermediate/README.md) |
| 想扩展 skill、治理团队、考虑 fork | [advanced/README.md](advanced/README.md) |
| 想搞清“安装”到底意味着什么 | [integration/README.md](integration/README.md) |
| 想快速审查 blast radius / worktree / 控制边界 | [question_and_answer/README.md](question_and_answer/README.md) |

推荐的典型顺序：

- 普通采纳：`beginner` → `intermediate` → `advanced`
- 平台评估：`integration` → `question_and_answer`
- 高阶审查：`question_and_answer` → `integration` → `advanced`

---

## 仓库路径速查

| 主题 | 路径 |
|------|------|
| 总览、安装、验证、七步工作流 | [README.md](../README.md) |
| Codex | [docs/README.codex.md](../docs/README.codex.md)，[.codex/INSTALL.md](../.codex/INSTALL.md) |
| OpenCode | [docs/README.opencode.md](../docs/README.opencode.md)，[.opencode/INSTALL.md](../.opencode/INSTALL.md) |
| 技能与优先级 | [skills/using-superpowers/SKILL.md](../skills/using-superpowers/SKILL.md) |
| 撰写技能 | [skills/writing-skills/SKILL.md](../skills/writing-skills/SKILL.md) |
| Cursor 插件声明 | [.cursor-plugin/plugin.json](../.cursor-plugin/plugin.json) |
| Claude hooks | [hooks/hooks.json](../hooks/hooks.json) |
| Session 注入脚本 | [hooks/session-start](../hooks/session-start) |
| Windows 钩子 | [docs/windows/polyglot-hooks.md](../docs/windows/polyglot-hooks.md) |

---

## 采纳主线骨架

```mermaid
flowchart LR
  subgraph adoption [Adoption Track]
    B[beginner]
    I[intermediate]
    A[advanced]
  end

  subgraph platform [Platform Architecture]
    P[integration]
  end

  subgraph audit [Audit Track]
    Q[question_and_answer]
  end

  B --> I --> A
  B -. 交叉理解 .-> P
  I -. 遇到平台差异时回看 .-> P
  Q -. 审查问题回指 .-> P
  Q -. 治理与控制问题回指 .-> A
```

---

## 小结

| 你想整理的是… | 优先去哪里 |
|---------------|-----------|
| 学习路径是否顺 | `beginner / intermediate / advanced` |
| 平台解释是否重复 | `integration` |
| 大问题是否压住高价值审查点 | `question_and_answer` |
| 全局切分是否还稳 | 当前这个 `README.md` |
