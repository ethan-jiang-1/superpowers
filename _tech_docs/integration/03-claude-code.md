# Claude Code 深度集成指南

Claude Code 是 Anthropic 官方的命令行 AI 编程助手。Superpowers 通过 Claude Code 的插件系统接入，利用 `SessionStart` hook 在每次新会话时注入 `using-superpowers` 纪律。

---

## 插件结构：plugin.json

Claude Code 通过 `.claude-plugin/plugin.json` 识别插件：

```json
{
  "name": "superpowers",
  "description": "Core skills library for Claude Code: TDD, debugging, collaboration patterns, and proven techniques",
  "version": "5.0.5",
  "author": { "name": "Jesse Vincent", "email": "jesse@fsck.com" },
  "homepage": "https://github.com/obra/superpowers",
  "license": "MIT",
  "keywords": ["skills", "tdd", "debugging", "collaboration", "best-practices", "workflows"]
}
```

注意：Claude Code 的 `plugin.json` **没有** `skills`、`agents`、`commands` 字段——这些资源通过 Claude Code 的**插件系统约定路径**（而非显式声明）自动加载。插件安装目录结构本身就决定了 skills 的位置。

Claude Code 的 hooks 由 `hooks/hooks.json`（不是 plugin.json）指定：

---

## Hooks 配置：hooks.json

`hooks/hooks.json` 定义了 Claude Code 的 hook 事件：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|clear|compact",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd\" session-start",
            "async": false
          }
        ]
      }
    ]
  }
}
```

**关键细节**：

1. **事件名是 `SessionStart`**（大写 S，与 Cursor 的 `sessionStart` 不同）
2. **matcher** `startup|clear|compact`：触发时机不只是「新会话」，还包括：
   - `startup`：Claude Code 启动时
   - `clear`：用户执行 `/clear` 清除对话历史时
   - `compact`：对话被压缩（上下文过长时自动触发）时
   这意味着：即使在一个很长的对话里执行了 `/clear`，Superpowers 纪律也会重新注入。
3. **`async: false`**：hook 同步执行，Claude Code 等待 hook 完成后才继续处理用户消息。这确保 hook 注入的上下文在 agent 处理消息时已经可用。
4. **命令路径**：`"${CLAUDE_PLUGIN_ROOT}/hooks/run-hook.cmd" session-start`——注意是 `run-hook.cmd`，不是 `session-start`。

---

## run-hook.cmd：跨平台 Bash 包装器

Claude Code 在 **Windows 上也被广泛使用**，但 `session-start` 是 bash 脚本，Windows 原生不支持。`run-hook.cmd` 是一个解决这个问题的「双栖文件」：

### 文件设计（同一个文件既是 `.cmd` 也是 bash）

```
: << 'CMDBLOCK'
@echo off
REM === Windows 部分（cmd.exe 执行这里）===

REM 寻找 Git for Windows 的 bash
if exist "C:\Program Files\Git\bin\bash.exe" (
    "C:\Program Files\Git\bin\bash.exe" "%HOOK_DIR%session-start"
    exit /b %ERRORLEVEL%
)

REM 在 PATH 里找 bash
where bash >nul 2>nul
if %ERRORLEVEL% equ 0 (
    bash "%HOOK_DIR%session-start"
    exit /b
)

REM 找不到 bash，静默退出（插件仍然工作，但没有 session-start 注入）
exit /b 0
CMDBLOCK

# === Unix 部分（bash 执行这里）===
# 对 bash 来说，上面的 CMD 块是注释（: << 'CMDBLOCK'...CMDBLOCK 是 heredoc 语法）
exec bash "${SCRIPT_DIR}/session-start" "$@"
```

**工作原理**：
- **Windows（cmd.exe）**：`.cmd` 扩展名让 cmd.exe 执行批处理部分，寻找 Git for Windows 的 bash 来运行 `session-start`
- **Unix（bash）**：`bash` 遇到 `: << 'CMDBLOCK'` 是一个 heredoc 到 `:` 命令（即 no-op），直接跳过 CMD 块，执行最后的 `exec bash session-start`

**为什么不直接用 `session-start.sh`？** Claude Code 在 Windows 上有一个行为：如果命令包含 `.sh` 扩展名，会自动在前面加 `bash`，变成 `bash bash session-start.sh`，这会导致错误。使用无扩展名的文件 + `run-hook.cmd` 包装器绕开了这个问题。

---

## SessionStart 注入内容

当 `session-start` 脚本检测到 `CLAUDE_PLUGIN_ROOT` 环境变量时，输出 Claude Code 格式的 JSON：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n[using-superpowers 全文]\n</EXTREMELY_IMPORTANT>"
  }
}
```

Claude Code 把 `additionalContext` 里的内容注入到对话的系统上下文里。注入内容被包裹在 `<EXTREMELY_IMPORTANT>` 标签，告诉模型这段内容的优先级高于普通对话历史。

### clear 和 compact 时的重新注入

`matcher: "startup|clear|compact"` 意味着：

```
场景 1：用户执行 /clear
  → SessionStart hook 触发
  → using-superpowers 重新注入
  → Agent 从「干净」的状态开始，但仍然有 Superpowers 纪律

场景 2：对话被 compact（上下文太长自动压缩）
  → SessionStart hook 触发
  → using-superpowers 重新注入
  → Agent 恢复 Superpowers 纪律（compact 会删除旧的注入内容）
```

这比 Cursor 更健壮——Cursor 的 SessionStart 只在开新对话时触发，而 Claude Code 在 `/clear` 和 compact 后也重新注入。

---

## Skills 的加载路径

Claude Code 插件系统会在插件安装目录里自动查找 `skills/` 目录。具体路径取决于安装方式：

**通过 Marketplace 安装**：插件被安装到 Claude Code 的内部插件目录，路径由 Claude Code 管理。

**通过本地路径安装**（开发者常用）：

```bash
# 在 Claude Code 里配置本地插件
claude config add plugin /path/to/superpowers

# 或者在 ~/.claude/settings.json 里配置
{
  "plugins": ["/path/to/superpowers"]
}
```

**个人自定义 skill**（不通过插件管理）：

```
~/.claude/skills/your-skill-name/SKILL.md
```

个人 skill 的优先级高于插件 skill，低于项目级 skill（`.claude/skills/`）。

---

## 与 Cursor 的差异对比

| 方面 | Claude Code | Cursor |
|------|------------|--------|
| plugin.json 的 skills 字段 | 无（通过约定路径） | 有（显式声明） |
| Hook 事件名 | `SessionStart`（大写） | `sessionStart`（小写） |
| Hook 触发时机 | startup + clear + compact | 仅新会话开始 |
| Hook 输出字段 | `hookSpecificOutput.additionalContext` | `additional_context` |
| 跨平台支持 | run-hook.cmd（Windows 兼容） | 直接执行 session-start（Unix） |
| Commands 注册 | 不在 plugin.json 声明 | 在 plugin.json `commands` 字段声明 |

---

## 安装验证

### 步骤 1：确认插件已安装

```bash
# 列出已安装的插件
claude plugins list

# 应该看到 superpowers 插件
```

### 步骤 2：确认 Skills 被加载

打开新的 Claude Code 会话：

```bash
claude
```

在会话里输入：

```
Tell me about your superpowers
```

期望响应：agent 能描述 skills 列表（brainstorming、test-driven-development 等）。

### 步骤 3：确认 Hook 在运行

新建对话后，agent 的**第一条回复**应该表现出「有 Superpowers 纪律」——比如：
- 在回复开发任务时主动提到会先做 brainstorming
- 在你说「帮我加一个功能」时，不会立刻写代码

---

## 调试排查清单

### 问题：「agent 不知道 superpowers」

```
□ 插件是否安装？
  → claude plugins list

□ 是新会话（不是续接旧对话）？
  → 开一个全新的 claude 会话

□ Hook 脚本是否有执行权限？
  → ls -la hooks/session-start  （需要 -rwxr-xr-x）
  → ls -la hooks/run-hook.cmd

□ 手动测试 hook：
  → CLAUDE_PLUGIN_ROOT=/path/to/superpowers bash hooks/session-start
  → 期望：输出包含 "hookSpecificOutput" 的合法 JSON
```

### 问题：「hook 不触发（Windows）」

```
□ 是否安装了 Git for Windows？
  → 检查 C:\Program Files\Git\bin\bash.exe 是否存在

□ 如果没有 Git for Windows，是否有其他 bash？
  → 在 PowerShell 里运行 where.exe bash
  → 如果没有，安装 Git for Windows：https://gitforwindows.org/

□ 确认 run-hook.cmd 的换行符是 CRLF（Windows 需要）
  → file hooks/run-hook.cmd 应该显示 "CRLF line terminators"
```

### 问题：「hook 运行但 agent 行为没变化」

```
□ 手动查看 hook 输出：
  CLAUDE_PLUGIN_ROOT=/path/to/superpowers bash hooks/session-start 2>&1
  → 确认没有 JSON 语法错误
  → 确认 additionalContext 字段不为空

□ using-superpowers/SKILL.md 是否存在且可读？
  → cat skills/using-superpowers/SKILL.md | head -20

□ compact 或 clear 后有没有好转？
  → 执行 /clear 后测试（clear 会重新触发 SessionStart hook）
```

---

## 个人 Skill 管理

Claude Code 支持在用户级别添加自定义 skill，无需修改 Superpowers 仓库：

```bash
# 创建个人 skill
mkdir -p ~/.claude/skills/my-custom-skill
cat > ~/.claude/skills/my-custom-skill/SKILL.md << 'EOF'
---
name: my-custom-skill
description: Use when [触发条件]
---

# 自定义 Skill 标题

[skill 内容]
EOF
```

个人 skill 在下次启动 Claude Code 后自动生效，不需要重启或重新加载插件。

---

## 下一步

- Codex 集成：[04-codex.md](./04-codex.md)
- 排查更多问题：[07-troubleshooting.md](./07-troubleshooting.md)
- 返回目录：[README.md](./README.md)
