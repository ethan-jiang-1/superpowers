# Q：Worktree 放项目内部（.worktrees/）好，还是放同级目录好？

这篇和 `01-installation-scope.md` 不同，**不是纯源码审校稿**，而是“源码 + 常见实践”结合的 tradeoff 分析。

先说边界：

- 源码能明确证明的是：`using-git-worktrees` 会优先检查项目里的 `.worktrees/` / `worktrees/`，也允许使用 `~/.config/superpowers/worktrees/<project-name>/`，在没有既有目录和没有项目偏好时要问用户
- 源码**不能**证明“所有团队都应该默认选项目内目录”或“同级目录一定更主流”

所以本文讨论的是：**在这些合法布局里，哪种更适合什么人。**

---

## 三种常见布局

### 布局 A：项目内部子目录（Superpowers 优先检查的候选之一）

```
~/projects/my-app/
  ├── src/
  ├── package.json
  ├── .git/
  └── .worktrees/           ← 在 .gitignore 里，git 忽略它
      ├── feature-login/    ← feature/login 分支
      └── feature-payment/  ← feature/payment 分支
```

### 布局 B：与原始 repo 同级（你以前的做法）

```
~/projects/
  ├── my-app/               ← 原始 repo（main 分支）
  ├── my-app-feature-login/ ← worktree（feature/login 分支）
  └── my-app-feature-payment/ ← worktree（feature/payment 分支）
```

### 布局 C：Bare repo + 全部是 worktree（高级用法）

```
~/projects/
  ├── my-app.git/           ← bare repo（只有 .git 数据，没有工作文件）
  ├── my-app-main/          ← worktree（main 分支）
  └── my-app-feature/       ← worktree（feature 分支）
```

---

## 对比分析

下面这些“优点 / 缺点”主要是使用层面的经验总结，用来帮助你做取舍；它们不是仓库源码本身直接声明的事实。

### 布局 A（项目内部 .worktrees/）

**优点**：
- **一目了然**：打开项目目录就能看到所有进行中的 feature，不会忘记
- **路径清晰**：worktree 和主项目的关系在文件系统上就能看出来
- **AI agent 友好**：agent 知道去哪找 worktree，不需要在文件系统里搜索
- **`git worktree list` 直接在项目目录里运行**，不需要导航

**缺点**：
- **必须配置 .gitignore**——这是强制要求，漏掉了会把整个 worktree 内容意外提交进主 repo（Superpowers 的 skill 会自动处理这个）
- 一些 IDE 打开项目根目录时，会看到 `.worktrees/` 下的文件出现在文件树里，略显混乱

---

### 布局 B（同级平行目录，你以前的做法）

**优点**：
- **不需要 .gitignore 管理**——worktree 完全在主 repo 之外，主 repo 不知道它的存在
- **视觉上更干净**：主 repo 目录里没有任何 worktree 相关文件
- **对很多人类开发者更直觉**：相当于「在旁边开了一个平行工作区」
- **IDE 友好**：每个 worktree 是独立的项目窗口，互不干扰

**缺点**：
- **时间长了容易忘**：`~/projects/` 里有很多 `my-app-xxx/` 目录，不知道哪些还活着
- **命名需要自律**：目录名必须一眼就能看出是哪个 repo 的哪个 feature（`my-app-feature-login` 比 `feature-login` 更清楚）
- 需要 `cd` 到主 repo 才能执行 `git worktree list`，确认哪些 worktree 还存在

---

### 布局 C（Bare repo，高级）

**优点**：
- 最干净的架构：bare repo 里没有工作文件，所有工作都在 worktree 里
- 所有 worktree「地位平等」，没有「主」worktree 的概念

**缺点**：
- **设置复杂**：bare clone 默认不配置 remote tracking，需要手动修复：
  ```bash
  git config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
  git fetch
  ```
- 不适合初学者，日常工作中基本不需要用到

---

## 哪种适合你？

| 情况 | 可优先考虑的布局 |
|------|---------|
| 主要用 AI agent（Superpowers）开发 | **A（项目内部）**：agent 更容易拿到确定性路径，且会处理 `.gitignore` |
| 人类开发者为主，偶尔开多个 feature | **B（同级目录）**：更直觉，不需要 .gitignore 管理 |
| worktree 寿命长（几周以上） | **B（同级目录）**：长期项目，独立目录更清晰 |
| worktree 寿命短（一两天一个 feature） | **A（项目内部）**：快速创建销毁，统一管理 |
| 高级用户，多 repo 并行维护 | **C（Bare repo）**：架构最干净，但配置成本高 |

---

## Superpowers 为什么更容易落到布局 A？

更准确地说，不是“无条件默认选 A”，而是：

- 如果项目里已经有 `.worktrees/`，skill 会优先用它
- 如果 `CLAUDE.md` 指定了别的位置，skill 应该遵从那个偏好
- 如果两者都没有，skill 应该问用户

但从仓库的候选顺序来看，A 是被优先检查的路径之一。之所以经常会落到 A，和 AI agent 的工作方式有关：

1. **Agent 需要确定性路径**：agent 不擅长在文件系统里搜索「我的 worktree 在哪」。`.worktrees/feature-login/` 是一个可预测的路径，agent 直接 `cd` 过去。
2. **子 agent 需要知道上下文**：在 `subagent-driven-development` 里，主 agent 派遣多个子 agent 各自工作在不同 worktree。子 agent 需要被明确告知路径，项目内部的路径最简洁。
3. **.gitignore 由 skill 自动处理**：Superpowers 在创建 worktree 前强制验证 `.gitignore`，所以布局 A 的主要缺点（忘记配置 .gitignore）被自动消除了。

---

## 如果你更习惯布局 B，怎么告诉 Superpowers？

在项目的 `CLAUDE.md` 里指定：

```markdown
## Worktree 配置

偏好：把 worktree 创建在项目目录之外，与主 repo 同级。

命名规范：
  ../my-app-<branch-name>/

示例：feature/login → ../my-app-feature-login/
```

如果你的项目规则文件明确这么写，skill 应该遵循这个偏好，创建同级目录而不是项目内目录。

或者用 skill 里的「全局位置」选项：

```markdown
## Worktree 配置

偏好：使用全局位置 ~/.config/superpowers/worktrees/<project-name>/
```

---

## 使用习惯小结（经验性）

无论选哪种布局，以下习惯都适用：

```
✅ 命名有规律（project-branchname 或 .worktrees/branchname）
✅ 创建 worktree 后立刻装依赖（npm install / pip install）
✅ 功能完成立刻删 worktree（不要让废弃的 worktree 堆积）
✅ 定期运行 git worktree list 确认哪些还活着
✅ 用 git worktree remove 删除，不要手动 rm -rf（否则留下孤儿记录，需要 git worktree prune 清理）
✅ 注意：stash 是所有 worktree 共享的，pop stash 时确认是自己的
```

---

相关阅读：
- Worktree 基础：[02-git-worktrees.md](./02-git-worktrees.md)
- 项目级配置覆盖 Superpowers 默认行为：[../beginner/03-controllability.md](../beginner/03-controllability.md)
- Git worktree 官方文档：`git help worktree`
