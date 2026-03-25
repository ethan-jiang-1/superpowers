# 高级：改造、扩展与治理

**听众**：需要把 Superpowers 融入组织流程的工程师或工程效能团队；想上游贡献的开发者。  
**目标**：能写自定义 skill、使用并行子 agent 模式、在组织内统一治理配置、理解如何 fork 或内网化。

各宿主的挂入机制见 [integration/README.md](../integration/README.md)。

---

## 本目录内容

| 文件 | 内容 | 建议阅读顺序 |
|------|------|------------|
| [01-writing-skills.md](./01-writing-skills.md) | Skill 全程写作指南：结构、frontmatter 规则、CSO、token 效率、TDD 验证、存放位置 | **第 1 篇**（核心） |
| [02-skill-examples.md](./02-skill-examples.md) | 3 个完整 skill 示例（技术型 / 流程型 / 参考型），每个含 RED-GREEN-REFACTOR 验证过程 | **第 2 篇** |
| [03-parallel-agents.md](./03-parallel-agents.md) | 并行子 agent 深入：判断依据、精确指令模板、具体案例、结果整合检查 | 第 3 篇 |
| [04-team-governance.md](./04-team-governance.md) | 团队治理：`AGENTS.md` / `CLAUDE.md` 完整模板、新人入职流程、团队 skill 分发策略 | 第 4 篇 |
| [05-fork-internalization.md](./05-fork-internalization.md) | Fork 与内网化：需要改的文件、CI 验证流水线、自定义 skill 与上游共存、更新策略 | 按需查 |
| [06-upstream-contribution.md](./06-upstream-contribution.md) | 向上游贡献：Anthropic 官方资源、贡献前自检清单、完整 PR 流程、好 skill 与差 skill 对比 | 按需查 |
| [07-advanced-patterns.md](./07-advanced-patterns.md) | 演进中的设计：spec/plan 双审查环原理、在 skill 里调度子 agent、自定义 hook 模式 | 扩展阅读 |

---

## 下一步

- [初级](../beginner/README.md) · [中级](../intermediate/README.md)
- 挂接原理：[integration](../integration/README.md)
- 官方 skill 写作指南：[skills/writing-skills/anthropic-best-practices.md](../../skills/writing-skills/anthropic-best-practices.md)

返回 [_tech_docs 总索引](../README.md)。
