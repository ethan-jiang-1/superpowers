# 中级：如何日常用 Superpowers 稳定交付

**听众**：愿意把 Superpowers 当作默认协作方式的开发者或小团队。  
**目标**：能重复跑通「从想法到可合并分支」的完整流程，并处理 debug / review 分支场景。

阅读前请先了解基本概念，见 [初级](../beginner/README.md)。各平台能力差异见 [integration/README.md](../integration/README.md)。

---

## 本目录内容

| 文件 | 内容 | 建议阅读顺序 |
|------|------|------------|
| [01-seven-steps.md](./01-seven-steps.md) | 七步工作流逐步详解 + 两种执行模式选择 + 每步常见错误和耗时参考 | **第 1 篇**（核心） |
| [02-tdd-in-depth.md](./02-tdd-in-depth.md) | TDD 在 Superpowers 里的含义，红-绿-重构全解，异步 / UI / API 测试场景，当 TDD 感觉别扭时怎么办 | **第 2 篇** |
| [03-code-review.md](./03-code-review.md) | Code Review 双向循环：发起评审、接收评审、三级分类真实示例、如何推回不合理评审 | **第 3 篇** |
| [04-worked-examples.md](./04-worked-examples.md) | 四个端到端示例：新功能 / bug fix / 遗留代码补测试 / 外部 API 集成 | 第 4 篇（推荐读） |
| [05-debugging.md](./05-debugging.md) | Systematic Debugging 深入：四阶段流程、异步 bug、竞争条件、性能问题场景、调试工具箱 | 按需查 |
| [06-verification.md](./06-verification.md) | Verification Before Completion 深入 + 各类工作的验证清单模板（功能 / bug fix / 重构 / PR） | 按需查 |
| [07-faq.md](./07-faq.md) | 中级常见卡点 FAQ：15 个问题，覆盖计划粒度、遗留代码、子 agent 隔离、spec 同步等 | 遇到问题时查 |

---

## 下一步

- 入门叙事：[初级](../beginner/README.md)
- 扩展与治理：[高级](../advanced/README.md)
- 挂接原理：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
