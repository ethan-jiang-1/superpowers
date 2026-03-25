# OpenCode 深度集成指南

OpenCode 是一个开源的 AI 代码助手。Superpowers 通过 OpenCode 的 git 插件系统接入，同时使用两个 hook 机制：会话级 bootstrap 注入（`system.transform`）和 skill 目录注册（`config` hook）。

---

## 安装方式：Git 插件声明

OpenCode 使用 `opencode.json` 声明插件，支持从 git 仓库直接安装：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
```

这行配置告诉 OpenCode：从指定 git URL 安装名为 `superpowers` 的插件。

**配置文件位置**：

| 级别 | 路径 | 作用范围 |
|------|------|---------|
| 全局 | `~/.config/opencode/opencode.json` | 所有项目 |
| 项目 | `./opencode.json`（项目根目录） | 仅当前项目 |

**安装步骤**：

```bash
# 1. 打开或创建全局配置
mkdir -p ~/.config/opencode
cat > ~/.config/opencode/opencode.json << 'EOF'
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"]
}
EOF

# 2. 重启 OpenCode
# 插件自动通过 Bun 安装，无需手动 clone
```

### 版本锁定

如果需要 pin 到特定版本（生产环境推荐）：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#v5.0.5"]
}
```

支持：branch 名、tag 名、commit hash。

---

## 两个 Hook：完整的接入机制

OpenCode 插件接入使用两个不同的 hook，各司其职：

### Hook 1：`experimental.chat.system.transform`（会话 Bootstrap）

**作用**：在每次请求发送给 AI 之前，修改系统提示词，注入 Superpowers 的 bootstrap 上下文。

```
用户发送消息
  ↓
OpenCode 准备系统提示词
  ↓
system.transform hook 被调用（传入当前系统提示词）
  ↓
Hook 函数返回修改后的系统提示词（加入 using-superpowers 内容）
  ↓
修改后的系统提示词 + 用户消息一起发给 AI
```

**效果**：类似 Cursor/Claude Code 的 SessionStart，但作用于**每次请求**（不只是会话开始）。这意味着即使在一个很长的会话里，每次请求都会有 Superpowers 纪律在上下文里。

**注意**：`experimental` 前缀说明这是 OpenCode 的实验性 API，接口可能在未来版本中变化。

### Hook 2：`config` Hook（Skill 目录注册）

**作用**：在 OpenCode 启动时，把 Superpowers 的 `skills/` 目录注册到 OpenCode 的 skill 发现路径。

```
OpenCode 启动
  ↓
执行所有插件的 config hook
  ↓
Superpowers 的 config hook 执行：注册 ./skills/ 目录
  ↓
OpenCode 扫描注册的 skill 目录，建立 skill 索引
  ↓
用户会话开始，skill 可用
```

**与 Codex symlink 的区别**：Codex 需要手动创建 symlink，OpenCode 的 config hook 自动完成这个步骤。你不需要手动 symlink 任何目录。

---

## 工具名映射

Skills 文件以 Claude Code 工具名为基准。OpenCode 的工具名接近 Claude Code，但有几个差异：

| Claude Code 名 | OpenCode 等价 |
|---------------|--------------|
| `TodoWrite` | `todowrite` |
| `Task`（子 agent） | OpenCode 的 `@mention` 系统 |
| `Skill`（调用 skill） | OpenCode 原生 `skill` 工具 |
| `Read` / `Write` / `Edit` | OpenCode 原生文件工具 |
| `Bash` | OpenCode 原生 shell 工具 |

**子 agent 注意**：OpenCode 使用 `@mention` 语法调度子 agent，不是 `Task()` 函数调用。如果 skill 里的指令涉及「派遣子 agent」，agent 会自动用 OpenCode 的 @mention 机制替代。

---

## Skill 系统使用

### 列出可用 skill

```
use skill tool to list skills
```

### 加载特定 skill

```
use skill tool to load superpowers/brainstorming
```

注意路径格式：`superpowers/skill-name`（插件名/skill名）。

### 个人 Skill

```bash
mkdir -p ~/.config/opencode/skills/my-skill
cat > ~/.config/opencode/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Use when [触发条件]
---

# My Skill

[skill 内容]
EOF
```

### 项目 Skill

在项目根目录创建：

```
.opencode/
  skills/
    project-skill/
      SKILL.md
```

**优先级**：项目 skill > 个人 skill > Superpowers skill

---

## 更新 Superpowers

OpenCode 的更新方式与其他平台不同：

```bash
# OpenCode 在每次重启时从 git 仓库重新安装插件
# 所以只需要重启 OpenCode，就会自动获取最新版本

# 验证更新成功：
# 重启后在会话里问：
# "What version of superpowers do you have?"
```

如果需要**锁定版本不自动更新**，使用版本 tag：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git#v5.0.5"]
}
```

---

## 安装验证

```bash
# 1. 确认插件配置正确
cat ~/.config/opencode/opencode.json
# 应该包含 superpowers 的 plugin 声明

# 2. 验证插件加载成功（查看日志）
opencode run --print-logs "hello" 2>&1 | grep -i superpowers
# 应该看到类似「installing plugin: superpowers」的日志

# 3. 在会话里验证
# > Tell me about your superpowers
# 期望：agent 能列出 skill 列表
```

---

## 调试排查清单

### 问题：「插件没有加载」

```
□ opencode.json 格式是否正确？
  → cat ~/.config/opencode/opencode.json
  → 用 JSON 验证工具检查语法（plugin 值是数组，不是字符串）

□ OpenCode 版本是否够新？
  → 检查 OpenCode 更新日志，确认当前版本支持 git 插件
  → opencode --version

□ 网络访问是否正常？
  → 插件安装需要访问 github.com
  → 如果在内网：配置代理或使用内部 fork URL
  → 参见 advanced/05-fork-internalization.md

□ 查看详细日志：
  → opencode run --print-logs "hello" 2>&1 | grep -i "error\|superpowers"
```

### 问题：「Skills 找不到」

```
□ 使用 skill tool 列出 skill：
  → 在会话里：use skill tool to list skills
  → 如果列表里没有 superpowers 的 skill，说明 config hook 没有执行

□ 重启 OpenCode 后再试（插件在启动时安装）

□ 检查 OpenCode 版本是否支持 experimental.chat.system.transform
  → 不支持的版本，bootstrap 不会注入（skill 发现仍然工作，只是没有 bootstrap 纪律）
```

### 问题：「Bootstrap 没有注入（agent 不遵循工作流）」

```
□ 确认 OpenCode 版本支持 experimental.chat.system.transform hook
  → 查看 OpenCode changelog 或文档

□ 尝试重启 OpenCode（配置变更后需要重启）

□ 临时替代方案：在 opencode.json 里手动注入（见下面）
```

**临时替代方案（如果 system.transform 不支持）**：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"],
  "instructions": "All development tasks follow the Superpowers workflow: brainstorming → git worktree → writing-plans → execution → TDD → code review → finish branch. Always check available skills before starting any task."
}
```

---

## 从旧版安装方式迁移

如果你之前使用旧版的 symlink 方式安装 Superpowers for OpenCode：

```bash
# 删除旧的 symlink 安装
rm -f ~/.config/opencode/plugins/superpowers.js
rm -rf ~/.config/opencode/skills/superpowers

# 可选：删除旧的 clone
rm -rf ~/.config/opencode/superpowers

# 如果你在 opencode.json 里手动加了 skills.paths，也删掉

# 然后用新方式安装（在 opencode.json 里加 plugin 声明）
```

---

## 下一步

- Gemini CLI 集成：[06-gemini-cli.md](./06-gemini-cli.md)
- 排查更多问题：[07-troubleshooting.md](./07-troubleshooting.md)
- 返回目录：[README.md](./README.md)
