# 高级：改造、扩展与治理

**听众**：维护组织内 agent 规范、CI/插件分发，或想向上游贡献者。  
**目标**：能扩展 skill、并行子 agent、理解平台注入与演进设计。

**各宿主如何挂入（hooks、symlink、OpenCode transform 等）**：[integration/README.md](../integration/README.md)。

---

## 章节目录

1. **自定义与覆盖（How-to + Explanation）**  
   - 撰写规范：[skills/writing-skills/SKILL.md](../../skills/writing-skills/SKILL.md)。  
   - 个人 / 项目 skill 目录模式见 [docs/README.codex.md](../../docs/README.codex.md)、[docs/README.opencode.md](../../docs/README.opencode.md) 等（**Personal Skills** / **Project Skills**）。  
   - 与 Superpowers 的优先级：始终以 [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md) 的用户优先级为准。

2. **并行与子 agent（Explanation + 治理 How-to）**  
   - **dispatching-parallel-agents**、**subagent-driven-development** 及相关 prompt 资源见 [skills/subagent-driven-development/](../../skills/subagent-driven-development/)。  
   - 治理关注点：成本、上下文隔离、审查标准统一、与团队安全/合规策略一致。

3. **平台注入与钩子（How-to + Reference）**  
   - 各宿主差异总览：[integration/README.md](../integration/README.md)。  
   - OpenCode：`experimental.chat.system.transform`、`config` 等，见 [docs/README.opencode.md](../../docs/README.opencode.md) **How It Works**。  
   - Windows 多环境钩子：[docs/windows/polyglot-hooks.md](../../docs/windows/polyglot-hooks.md)。  
   - 面向 fork、内网镜像、统一 bootstrap 的场景。

4. **演进中的设计（Explanation，可选深读）**  
   - 例如 spec / plan **文档审查环**：[docs/superpowers/specs/2026-01-22-document-review-system-design.md](../../docs/superpowers/specs/2026-01-22-document-review-system-design.md)。  
   - 适合说明「上游工作流会持续迭代」，非初级必读。

## 下一步

- [初级](../beginner/README.md) · [中级](../intermediate/README.md)  
- 挂接原理：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
