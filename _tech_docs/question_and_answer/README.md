# 典型问题解答（Q&A）

本目录不再只是零散问答，而是逐步变成一份**高阶用户审查 Superpowers 的问题入口**。适合已经熟悉 AI Coding、Agent workflow、SDD，但没有时间逐文件啃完整仓库的人。

---

## Knowledge Map

为了避免这组文档互相重复、互相打架，目录级别的分工统一放在这里说：

- `01-installation-scope.md`：安装范围、全局影响、平台差异、控制杆证据的**事实主稿**
- `02-git-worktrees.md`：worktree 机制、创建时机、提交语义、路径选择规则的**事实主稿**
- `03-worktree-location-comparison.md`：建立在 `02` 之上的**布局 tradeoff 分析**，不是机制事实主稿
- `04-review-checklist-for-advanced-users.md`：高阶用户的**审查提纲**，不是事实定义页
- `05-global-impact-control-options.md`：建立在 `01` 之上的**行动决策页**，不是安装证据主稿

如果两篇文档看起来有重叠，优先以这里定义的“事实主稿”为准；不要把这套分工再复制进各个单篇文档里。

---

## 建议阅读顺序

1. 先看 [04-review-checklist-for-advanced-users.md](./04-review-checklist-for-advanced-users.md)，了解高阶用户最容易漏掉哪些审查主题
2. 再看 [01-installation-scope.md](./01-installation-scope.md)，理解“全局安装 / 受控影响”的边界
3. 如果你重点关心 worktree，再看 [02](./02-git-worktrees.md) 和 [03](./03-worktree-location-comparison.md)
4. 如果你已经确认“全局影响”是核心问题，再看 [05-global-impact-control-options.md](./05-global-impact-control-options.md)

---

## 问题列表

| # | 文件 | 问题 |
|---|------|------|
| 01 | [01-installation-scope.md](./01-installation-scope.md) | Superpowers 是针对某一个项目安装的吗？每个项目都要装一遍吗？ |
| 02 | [02-git-worktrees.md](./02-git-worktrees.md) | Git worktree 是什么？什么时候创建？目录结构是怎样的？提交怎么算？ |
| 03 | [03-worktree-location-comparison.md](./03-worktree-location-comparison.md) | Worktree 放项目内部（`.worktrees/`）好，还是和原始 repo 平级的同级目录好？ |
| 04 | [04-review-checklist-for-advanced-users.md](./04-review-checklist-for-advanced-users.md) | 一个很懂 AI Coding / SDD 的用户，在审查 Superpowers 时最容易漏掉哪些问题？ |
| 05 | [05-global-impact-control-options.md](./05-global-impact-control-options.md) | 如果不想让 Superpowers 对所有项目都强介入，今天到底有哪些控制方案？ |

---

## 按主题找问题

| 主题 | 建议打开 |
|------|---------|
| 安装范围、全局影响、用户级 vs 项目级 | [01-installation-scope.md](./01-installation-scope.md) |
| worktree 机制与日常使用 | [02-git-worktrees.md](./02-git-worktrees.md) |
| worktree 目录布局 tradeoff | [03-worktree-location-comparison.md](./03-worktree-location-comparison.md) |
| 专业用户审查清单 | [04-review-checklist-for-advanced-users.md](./04-review-checklist-for-advanced-users.md) |
| 全局影响如何降到受控范围 | [05-global-impact-control-options.md](./05-global-impact-control-options.md) |

---

返回 [_tech_docs 总索引](../README.md)
