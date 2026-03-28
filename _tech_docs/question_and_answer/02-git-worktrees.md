# Q：Git Worktree 是什么？什么时候创建？目录在哪里？

---

## Git Worktree 是什么？

Git worktree 是 **git 原生支持的功能**：在同一个 git 仓库上，同时把**多个分支**检出到**不同的目录**，每个目录可以独立工作，互不干扰，但共享同一份 git 历史。

### 和「平时切换分支」有什么不同？

**平时的做法（同一目录切换分支）**：

```
同一时间只能工作在一个分支上
git checkout feature/login   → 改代码
git stash                    → 保存未完成的工作
git checkout main            → 切回看主线
git stash pop                → 恢复回来继续
```

这很麻烦，而且两件事不能同时进行。

**Git Worktree 的做法（多个目录同时存在）**：

```
myproject/                    ← main 分支，始终干净，可以随时查看
myproject/.worktrees/
  login/                      ← feature/login 分支，在这里开发登录功能
  payment/                    ← feature/payment 分支，同时开发支付功能
```

三个目录**共享同一个 `.git` 数据库**，互相知道对方的 commit 历史，但各自的工作区完全独立。

---

## 为什么 Superpowers 要用 Worktree？

Superpowers 的源码（`using-git-worktrees/SKILL.md`）里写明了理由：

> "Git worktrees create isolated workspaces sharing the same repository, allowing work on multiple branches simultaneously without switching."

核心目的是**隔离**：

1. **agent 在 worktree 里工作，主目录始终干净**——如果 agent 搞砸了，主分支不受影响
2. **可以并行开多个功能**——每个 worktree 是一个独立的子 agent 工作环境
3. **测试有基线**——worktree 创建后立刻跑一次测试，确认从「干净起点」开始

---

## 什么时候创建？

根据源码，以下场景会触发 `using-git-worktrees` skill：

```
brainstorming 完成，你批准了设计
        ↓
using-git-worktrees skill 自动触发（必须步骤，不能跳过）
        ↓
创建 worktree，切换到新分支
        ↓
在 worktree 里开始实施（执行计划 / 子 agent 开发）
        ↓
功能完成 → finishing-a-development-branch skill → 合并回主分支 → 删除 worktree
```

源码原文（Skill 的 `Integration` 章节）：

```
Called by:
- brainstorming（Phase 4）- REQUIRED when design is approved
- subagent-driven-development - REQUIRED before executing any tasks
- executing-plans - REQUIRED before executing any tasks
```

`REQUIRED` 的意思是：这是硬性要求，agent 不允许跳过。

---

## 目录在哪里？有几个选项

Agent 会按以下优先级决定把 worktree 放哪里：

### 选项 A（项目内部候选）

```
/Users/you/myproject/            ← 你的项目，main 分支
/Users/you/myproject/.worktrees/
    feature-login/               ← worktree，feature/login 分支
    feature-payment/             ← worktree，feature/payment 分支
```

`.worktrees/` 是一个**隐藏子目录**，在项目文件夹**内部**。如果 agent 选择项目内目录，它会先确认这个目录被 `.gitignore` 忽略，避免被 git 追踪。

### 选项 B（项目外部候选，全局统一位置）

```
/Users/you/myproject/            ← 你的项目（不动）

~/.config/superpowers/worktrees/
    myproject/
        feature-login/           ← worktree 完全在项目目录之外
        feature-payment/
```

这个选项把所有项目的 worktree 统一放在主目录下，项目目录本身保持绝对干净。

### Agent 如何选择？

源码里写的优先级：

```
1. 检查项目里是否已有 `.worktrees/` 或 `worktrees/` 目录 → 有就用
2. 检查 `CLAUDE.md` / `AGENTS.md` 里是否指定了偏好 → 有就用
3. 以上都没有 → 问你要项目内目录，还是 `~/.config/superpowers/worktrees/<project-name>/`
```

所以要特别注意：**源码并不是“永远默认用 `.worktrees/`”**。更准确的说法是：

- 如果项目里已经有 `.worktrees/`，它优先
- 如果项目规则文件里指定了位置，遵从规则文件
- 如果两者都没有，agent 应该问用户

---

## 创建过程中 Agent 会做什么？

根据源码，创建 worktree 的完整步骤：

```
1. 检测项目名称
   project=$(basename "$(git rev-parse --show-toplevel)")

2. 创建 worktree 并切换到新分支
   git worktree add .worktrees/feature-login -b feature/login

3. 自动安装依赖（根据项目类型检测）
   Node.js  → npm install
   Python   → pip install -r requirements.txt
   Rust     → cargo build
   Go       → go mod download

4. 跑一次测试，验证「干净基线」
   npm test / pytest / cargo test / go test ./...

5. 报告结果
   "Worktree ready at /Users/you/myproject/.worktrees/feature-login
    Tests passing (47 tests, 0 failures)
    Ready to implement login feature"
```

如果测试失败，agent 会停下来告诉你，**不会强行继续**（因为你需要知道「这些失败是本来就有的，还是我刚造成的」）。

---

## 一句话总结

```
Git worktree = 同一个仓库，多个目录，每个目录一个分支，可以同时工作

位置 = 项目内的 `.worktrees/` / `worktrees/`（如果已有或你指定）
      或 `~/.config/superpowers/worktrees/`（如果你指定全局位置）

时机 = brainstorming 批准设计后，开始实施之前，自动创建
```

---

## .worktrees/ 目录是特殊的吗？主 repo 提交时会把它忽略吗？

**是的，它被刻意排除在主 repo 的 git 追踪之外。**

`.worktrees/` 目录在主 repo 里是**被 `.gitignore` 忽略的**。这是 Superpowers 的 `using-git-worktrees` skill 强制要求的步骤——创建 worktree 之前，skill 必须先验证这个目录已经在 `.gitignore` 里，如果不在，**立刻加进去并提交**，然后才创建 worktree。

源码原文：

```
MUST verify directory is ignored before creating worktree:
  git check-ignore -q .worktrees

If NOT ignored:
  1. Add appropriate line to .gitignore
  2. Commit the change
  3. Proceed with worktree creation

Why critical: Prevents accidentally committing worktree contents to repository.
```

所以实际效果是：

```
主 repo（main 分支）的 .gitignore 里有：
  .worktrees/

你在主目录执行 git status、git add .、git commit
  → .worktrees/ 目录及里面的所有内容完全不可见
  → git 当它不存在
  → 不会被意外提交进主 repo
```

这不是 git worktree 机制本身自动做的，而是 Superpowers 强制要求在安装前配置好的安全措施。原因很直接：如果没有忽略，`git add .` 会把整个 worktree 里的文件当成主分支的修改提交进去，污染 git 历史。

---

## Worktree 会自动提交吗？

**不会。** 创建 worktree 本身不产生任何 commit。

```bash
git worktree add .worktrees/feature-login -b feature/login
# 做了两件事：
#   1. 创建 feature/login 分支
#   2. 把这个分支检出到 .worktrees/feature-login/ 目录
# 没有产生任何 commit
```

在 worktree 目录里工作时，提交方式和平时完全一样：

```bash
cd .worktrees/feature-login/
# 改文件...
git add .
git commit -m "feat: add login form"
# 这个 commit 提交到 feature/login 分支，main 分支不受影响
```

两个分支共享同一个 `.git` 数据库——在主目录里 `git log feature/login` 能看到 worktree 里的 commit，但 `main` 始终干净。

---

## Worktree 是临时的吗？

**是的。Worktree 就是一个临时的工作目录，用完就删。**

完整生命周期：

```
1. 创建 worktree   → 建目录，checkout feature 分支，无 commit
        ↓
2. 在里面工作      → 正常 git commit 到 feature 分支
        ↓
3. 功能完成        → PR 或 git merge 把 feature 分支合并回 main
        ↓
4. 删除 worktree   → git worktree remove .worktrees/feature-login
                     目录消失，但 commit 历史永久留在 git 里
```

**目录是临时的，commit 是永久的。** 删掉 worktree 目录不会删掉已经提交的代码，那些 commit 已经进了 git 历史，合并后永远留在 main 分支里。

---

相关阅读：
- Skill 源码：[skills/using-git-worktrees/SKILL.md](../../skills/using-git-worktrees/SKILL.md)
- 七步工作流完整说明：[intermediate/01-seven-steps.md](../intermediate/01-seven-steps.md)
- 收尾流程（worktree 如何删除）：[intermediate/01-seven-steps.md — 步骤七](../intermediate/01-seven-steps.md)
