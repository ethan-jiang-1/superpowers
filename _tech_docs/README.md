# Superpowers 技术文档（`_tech_docs`）

本目录是与仓库根目录 [README.md](../README.md) 互补的学习与参考材料。安装命令仍以根 README 及各平台 `INSTALL` / `docs/README.*.md` 为唯一权威。

## 子目录

| # | 子目录 | 内容 |
|---|--------|------|
| 1 | [beginner/](beginner/README.md) | **初级** — 为什么要采纳、第一次成功、可控性 |
| 2 | [intermediate/](intermediate/README.md) | **中级** — 日常交付、七步工作流、端到端示例（小功能 / 修 bug） |
| 3 | [advanced/](advanced/README.md) | **高级** — 自定义 skill、并行与子 agent、治理与演进设计 |
| 4 | [integration/](integration/README.md) | **挂入原理** — 仓库由哪些部分组成（不止是 skills）、各 coding agent 如何接入、安装语义对照表 |
| Q&A | [question_and_answer/](question_and_answer/README.md) | **典型问题解答** — 深度问题的源码级解答（安装范围、worktree 原理等） |

前三个是**采纳深度**；第四个是**背后机制**（Cursor / Claude Code / Codex / OpenCode / Gemini 的差异）。

**建议阅读顺序**：想先会用 → `beginner` → `intermediate`；想搞清「装上了到底是什么」→ `integration`（可与初级交叉读）；要扩展组织内流程 → `advanced`。

## 参考：仓库内路径速查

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
| 工作流演进（spec/plan 审查等） | [docs/superpowers/specs/2026-01-22-document-review-system-design.md](../docs/superpowers/specs/2026-01-22-document-review-system-design.md) |

## Diátaxis 与分级（简要）

[Diátaxis](https://diataxis.fr/)：教程 / 操作指南 / 参考 / 解释。

| 级别 | 主体裁 | 本目录入口 |
|------|--------|------------|
| 初级 | Tutorial + Explanation | [beginner/README.md](beginner/README.md) + 根 README **Verify** |
| 中级 | How-to + Reference | [intermediate/README.md](intermediate/README.md) + 根 README **The Basic Workflow** |
| 高级 | Explanation + How-to | [advanced/README.md](advanced/README.md) + [integration/README.md](integration/README.md) |

## 受众与载体

| 载体 | 建议用法 |
|------|----------|
| **本目录** | 默认：版本化、与代码同仓、可 PR 迭代 |
| **演讲** | [integration/](integration/README.md) 对照表 + [beginner/](beginner/README.md) + 下文 Mermaid |
| **内部培训** | [intermediate/](intermediate/README.md) 示例 + [integration/](integration/README.md) 平台差异 |

## 采纳叙事（演讲或目录骨架）

```mermaid
flowchart LR
  subgraph beginner [Beginner]
    Install[Install_and_verify]
    FirstWin[First_triggered_flow]
    Trust[User_overrides_skills]
  end
  subgraph intermediate [Intermediate]
    E2E[Full_workflow_7_steps]
    ExecMode[executing_vs_subagent]
    Debug[systematic_debug_path]
  end
  subgraph advanced [Advanced]
    Custom[writing_skills]
    Parallel[dispatching_parallel]
    Platform[hooks_and_platform_adapters]
  end
  Install --> FirstWin
  FirstWin --> Trust
  Trust --> E2E
  E2E --> ExecMode
  ExecMode --> Debug
  Debug --> Custom
  Custom --> Parallel
  Parallel --> Platform
```

## 小结

| 你想搞清楚… | 打开 |
|-------------|------|
| 初级采纳 | [beginner/README.md](beginner/README.md) |
| 中级采纳与工坊示例 | [intermediate/README.md](intermediate/README.md) |
| 高级扩展与治理 | [advanced/README.md](advanced/README.md) |
| 各 agent 如何挂入、是否只有 skills | [integration/README.md](integration/README.md) |
| 深度问题（安装范围？worktree 是什么？） | [question_and_answer/README.md](question_and_answer/README.md) |
