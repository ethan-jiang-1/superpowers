# Codex 深度集成指南

Codex（OpenAI）使用最简洁的安装方式：clone + symlink。没有插件 API，没有 bash hook，完全依赖 Codex 的原生 skill 发现机制。

---

## 安装原理：Symlink 到 Skill 发现路径

Codex 在启动时扫描 `~/.agents/skills/` 目录下所有子目录里的 `SKILL.md` 文件。Superpowers 安装只需要把 `skills/` 目录 symlink 到这个路径：

```bash
# 1. Clone 仓库到固定位置
git clone https://github.com/obra/superpowers.git ~/.codex/superpowers

# 2. 创建 skill 发现路径（如果不存在）
mkdir -p ~/.agents/skills

# 3. Symlink：把 superpowers 的 skills/ 目录挂入 Codex 的发现路径
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers

# Windows（PowerShell）：
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agents\skills"
cmd /c mklink /J "$env:USERPROFILE\.agents\skills\superpowers" "$env:USERPROFILE\.codex\superpowers\skills"
```

安装结果：

```
~/.agents/skills/
  superpowers/          ← symlink → ~/.codex/superpowers/skills/
    brainstorming/
      SKILL.md
    test-driven-development/
      SKILL.md
    ...（14 个 skill）
```

### Symlink 的优点

- **实时更新**：执行 `git pull` 后，无需重新链接，Codex 下次启动就能看到更新的 skill 内容
- **无状态**：Symlink 本身不存储任何状态，也不会因为系统重启失效
- **透明**：可以随时检查 symlink 指向哪里，Codex 看到的 skill 文件就是你 clone 目录里的文件

---

## Skill 发现机制

Codex 启动时的 skill 加载过程：

```
Codex 启动
  ↓
扫描 ~/.agents/skills/ 下所有子目录
  ↓
找到 SKILL.md 文件
  ↓
只读取 YAML frontmatter（name + description）
  ↓
建立 skill 索引（键：name，值：文件路径 + description）
  ↓
用户发送消息
  ↓
Agent 对照 skill 索引，判断是否匹配当前任务
  ↓
匹配 → 读取 SKILL.md 正文（加载 skill 完整内容）
不匹配 → 不加载
```

**与 Cursor/Claude Code 的核心差异**：没有 SessionStart hook，`using-superpowers` 的「先查 skill 再行动」纪律不会在每次会话开头被强制注入。Codex 完全依赖 skill 描述匹配来触发 skill 加载。

---

## AGENTS.md：弥补缺失的会话注入

由于 Codex 没有 session-start hook，推荐在项目的 `AGENTS.md` 里手动补偿这部分缺失的纪律：

```markdown
# [项目名] Agent 配置

## 工作方式

所有开发任务必须遵循 Superpowers 工作流，按顺序执行：

1. **brainstorming**：在开始写代码前，与用户一起明确需求、设计方案，保存 spec 文档
2. **using-git-worktrees**：为新功能创建独立的 git worktree
3. **writing-plans**：把 spec 拆解成可执行的实施计划
4. **执行**：用 executing-plans 或 subagent-driven-development 执行计划
5. **test-driven-development**：所有实现必须先写失败的测试，再写实现
6. **requesting-code-review**：完成后做代码评审
7. **finishing-a-development-branch**：按收尾流程合并分支

在开始任何开发任务之前，先查可用的 Superpowers skill 列表，确认当前任务对应哪个 skill。
```

这相当于把 `using-superpowers` 的核心纪律手动注入到了每次任务的上下文里。

---

## 多 Agent 功能：需要手动开启

Superpowers 的 `subagent-driven-development` 和 `dispatching-parallel-agents` skill 依赖「派遣子 agent」的能力。Codex 的这个功能默认是关闭的，需要在配置文件里开启：

```toml
# ~/.codex/config.toml（如果不存在则创建）
[features]
multi_agent = true
```

**开启后的能力**：

| Skill | 开启前 | 开启后 |
|-------|-------|-------|
| `subagent-driven-development` | 自动退回到 `executing-plans`（单会话） | 正常运行（每个任务派独立子 agent） |
| `dispatching-parallel-agents` | 自动退回到串行执行 | 正常运行（并行多个 agent） |
| `requesting-code-review` | 评审者 agent 由主 agent 内联执行 | 评审者作为独立子 agent 运行 |

**注意**：`multi_agent = true` 会增加 API 调用次数（每个子 agent 是一个独立的 API 会话），相应地增加使用成本。

---

## 工具名映射

Superpowers 的 skill 文件是以 **Claude Code 工具名**为基准写的。在 Codex 里，对应功能有不同的工具名。

完整映射表见 `skills/using-superpowers/references/codex-tools.md`。关键映射：

| Skills 里写的（Claude Code） | Codex 等价工具 |
|-----------------------------|--------------|
| `Task`（派遣子 agent） | `spawn_agent` |
| 多个并行 `Task` | 多个 `spawn_agent` 调用 |
| `Task` 等待结果 | `wait` |
| `Task` 完成后清理 | `close_agent` |
| `TodoWrite`（任务追踪） | `update_plan` |
| `Read` / `Write` / `Edit` | Codex 原生文件工具 |
| `Bash` | Codex 原生 shell 工具 |

**你不需要手动维护这个映射**：`using-superpowers` skill 的附属文件 `codex-tools.md` 已经提供了完整映射表，Codex 的 agent 在加载 `using-superpowers` skill 时会读取这个映射，自动做工具名转换。

---

## 个人 Skill 存放位置

| 类型 | 路径 |
|------|------|
| 个人 skill（跨项目） | `~/.agents/skills/your-skill-name/SKILL.md` |
| 项目级 skill | `.codex/skills/your-skill-name/SKILL.md`（项目根目录） |
| 团队 skill | 独立 git 仓库，symlink 到 `~/.agents/skills/` |

优先级：项目 skill > 个人 skill > Superpowers skill

---

## 安装验证

```bash
# 1. 确认 symlink 存在且指向正确位置
ls -la ~/.agents/skills/superpowers
# 期望：~/.agents/skills/superpowers -> ~/.codex/superpowers/skills/

# 2. 确认 skill 文件可读
head -5 ~/.agents/skills/superpowers/brainstorming/SKILL.md
# 期望：输出 SKILL.md 开头几行（frontmatter）

# 3. 在 Codex 里验证
codex "list your available superpowers skills"
# 期望：agent 列出 brainstorming、test-driven-development 等 skill 名字
```

---

## 调试排查清单

### 问题：「agent 不触发任何 Superpowers skill」

```
□ Symlink 是否存在？
  → ls -la ~/.agents/skills/superpowers
  → 如果不存在：重新执行安装步骤 2

□ Symlink 是否指向正确位置？
  → readlink -f ~/.agents/skills/superpowers
  → 应该指向 ~/.codex/superpowers/skills/（或你实际 clone 的路径）

□ SKILL.md 的 frontmatter 是否合法？
  → head -5 ~/.agents/skills/superpowers/brainstorming/SKILL.md
  → 开头应该是 ---，然后 name: 和 description:
  → name 只能用字母数字连字符
  → description 不能超过 1024 字符

□ 是否重启了 Codex？
  → Symlink 安装后需要完全退出并重新启动 Codex
```

### 问题：「skill 能触发但 subagent skill 不工作」

```
□ multi_agent 是否开启？
  → cat ~/.codex/config.toml
  → 应该包含 [features] 和 multi_agent = true

□ 如果没有 config.toml：
  → mkdir -p ~/.codex
  → echo "[features]\nmulti_agent = true" >> ~/.codex/config.toml
  → 重启 Codex
```

### 问题：「更新后 skills 没有变化」

```
□ 确认 git pull 成功：
  → cd ~/.codex/superpowers && git log --oneline -3

□ Symlink 还是指向原来的位置吗？
  → ls -la ~/.agents/skills/superpowers
  → Symlink 是「实时的」，不需要重新链接，更新后立即生效

□ Codex 是否使用了旧的 skill 缓存？
  → 完全退出并重启 Codex
```

---

## 从旧版安装方式迁移

旧版 Superpowers 使用不同的安装方式（在 AGENTS.md 里注入 bootstrap 内容）。如果你之前用旧方式安装，需要迁移：

```bash
# 1. 更新仓库
cd ~/.codex/superpowers && git pull

# 2. 创建 symlink（新方式）
mkdir -p ~/.agents/skills
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers

# 3. 从 ~/.codex/AGENTS.md 里删除旧的 bootstrap 块
# （任何引用 superpowers-codex bootstrap 的内容都可以删除）

# 4. 重启 Codex

# 5. 验证
ls -la ~/.agents/skills/superpowers
```

---

## 下一步

- OpenCode 集成：[05-opencode.md](./05-opencode.md)
- 工具名映射完整表：[07-troubleshooting.md](./07-troubleshooting.md)
- 返回目录：[README.md](./README.md)
