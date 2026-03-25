# 初级：为什么要采纳 Superpowers + 第一次成功

阅读前请先完成安装，见仓库根目录 [README.md](../../README.md) 的 **Installation** 与 **Verify Installation**。

---

## Superpowers 是什么：不是工具，是工作方式

Superpowers 不是一个 API 库，也不是一个新的 AI 模型。它是一套**安装在 coding agent 里的工作流纪律**：一批可组合的「skills」加上每次会话开始时的引导，让 agent 在开始做任何事之前，先对齐目标、出设计、再实施。

用一句话概括：**它把「会写代码的 AI」变成「会做软件的 AI」。**

装上之前，你说「帮我加个搜索」，agent 立刻写代码。装上之后，agent 先问：「搜索是前端过滤还是后端 API？数据量有多大？」——五分钟对齐，换掉三十分钟的返工。

---

## 本目录内容

初级文档按「先了解是什么 → 再了解怎么用 → 最后查参考」的顺序组织：

| 文件 | 内容 | 建议阅读顺序 |
|------|------|------------|
| [01-first-session.md](./01-first-session.md) | 第一次对话实录：两个完整场景（新功能 + bug fix），让你知道装上之后实际交互是什么感觉 | **第 1 篇** |
| [02-how-skills-work.md](./02-how-skills-work.md) | Skills 是如何自动触发的：机制解释、在不同工具里的 UI 表现、触发 vs 不触发的示例 | **第 2 篇** |
| [03-controllability.md](./03-controllability.md) | 你说了算：如何用 `CLAUDE.md` / `AGENTS.md` 覆盖任意默认行为，附常见场景配置片段和初学者模板 | **第 3 篇** |
| [04-skills-reference.md](./04-skills-reference.md) | 14 个 skill 全览：每个 skill 的触发时机、做什么、初学者需要知道什么 | 参考手册（按需查） |
| [05-design-philosophy.md](./05-design-philosophy.md) | 设计哲学：Evidence over claims、先对齐后实施、YAGNI、上下文隔离——理解为什么这么设计 | 第 4 篇（推荐读） |
| [06-post-install-checklist.md](./06-post-install-checklist.md) | 安装后验证清单：5 步冒烟测试 + 每步失败时的排查入口 | 安装后立刻对照 |
| [07-faq.md](./07-faq.md) | 初级常见疑问 FAQ：15 个问题，覆盖「是不是变慢了」「能不能只用部分 skill」等 | 遇到疑问时查 |

---

## 下一步

- 日常交付与七步工作流：[中级](../intermediate/README.md)
- 扩展与治理：[高级](../advanced/README.md)
- 各工具如何挂入 + 不止是 skills：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
