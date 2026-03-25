# Cursor 深度集成指南

Cursor 是 Superpowers 支持最完整的平台：插件声明了 skills、agents、commands、hooks 四类资源，并通过 SessionStart hook 在每次新会话时主动注入 `using-superpowers` 纪律。

---

## 插件结构：plugin.json

Cursor 通过 `.cursor-plugin/plugin.json` 识别 Superpowers 插件：

```json
{
  "name": "superpowers",
  "displayName": "Superpowers",
  "description": "Core skills library: TDD, debugging, collaboration patterns, and proven techniques",
  "version": "5.0.5",
  "author": { "name": "Jesse Vincent", "email": "jesse@fsck.com" },
  "homepage": "https://github.com/obra/superpowers",
  "license": "MIT",
  "skills":   "./skills/",
  "agents":   "./agents/",
  "commands": "./commands/",
  "hooks":    "./hooks/hooks-cursor.json"
}
```

四个路径字段告诉 Cursor 分别去哪里找：

| 字段 | 指向 | Cursor 的处理方式 |
|------|------|-----------------|
| `skills` | `./skills/` | 扫描所有 `SKILL.md` frontmatter，建立 skill 索引 |
| `agents` | `./agents/` | 注册可调用的 agent 定义（如 `code-reviewer`） |
| `commands` | `./commands/` | 在命令面板里注册 `/brainstorm`、`/write-plan` 等命令 |
| `hooks` | `./hooks/hooks-cursor.json` | 注册 sessionStart hook |

---

## Hooks 配置：hooks-cursor.json

`hooks/hooks-cursor.json` 的内容很简单：

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [
      {
        "command": "./hooks/session-start"
      }
    ]
  }
}
```

**作用**：告诉 Cursor「每次 sessionStart 事件时，执行 `./hooks/session-start` 脚本」。

触发时机：
- 打开新的 Cursor 对话
- 在对话里按「新建聊天」
- 重新加载 Cursor 窗口后的第一次对话

---

## session-start 脚本：注入机制全解

`hooks/session-start` 是 Cursor 和 Claude Code 共用的脚本，但输出格式不同。

### 脚本做了什么

```bash
# 1. 检查遗留 skill 目录，如有则生成警告消息
legacy_skills_dir="${HOME}/.config/superpowers/skills"
if [ -d "$legacy_skills_dir" ]; then
    warning_message="⚠️ WARNING: Move custom skills to ~/.claude/skills"
fi

# 2. 读取 using-superpowers/SKILL.md 全文
using_superpowers_content=$(cat "${PLUGIN_ROOT}/skills/using-superpowers/SKILL.md")

# 3. 构造注入内容（包裹在 <EXTREMELY_IMPORTANT> 标签里）
session_context="<EXTREMELY_IMPORTANT>
You have superpowers.
**Below is the full content of your 'superpowers:using-superpowers' skill...**
${using_superpowers_content}
</EXTREMELY_IMPORTANT>"

# 4. 根据环境变量决定输出格式
if [ -n "${CURSOR_PLUGIN_ROOT:-}" ]; then
  # Cursor 格式
  printf '{ "additional_context": "%s" }' "$session_context"
elif [ -n "${CLAUDE_PLUGIN_ROOT:-}" ]; then
  # Claude Code 格式
  printf '{ "hookSpecificOutput": { "additionalContext": "%s" } }' "$session_context"
fi
```

### Cursor 和 Claude Code 的格式差异

Cursor 读取 `additional_context` 字段，Claude Code 读取 `hookSpecificOutput.additionalContext`。这两个字段的语义相同，但 JSON 结构不同。

**重要**：Claude Code 同时读取这两个字段。如果同时输出两个字段，Claude Code 会双重注入，导致 agent 收到两倍的上下文。脚本通过 `CURSOR_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_ROOT` 环境变量区分运行环境，确保只输出当前平台需要的字段。

### `<EXTREMELY_IMPORTANT>` 标签的作用

注入内容被包裹在 `<EXTREMELY_IMPORTANT>` 标签里，这不是 Markdown 语法，而是**给 LLM 的语义标记**：告诉模型这段内容的优先级高于普通对话内容。实际效果是提高 `using-superpowers` 纪律（「先查 skill」）被遵守的概率。

---

## Commands：显式入口

Cursor 的命令系统允许用户在聊天里输入 `/command` 来触发预定义操作。Superpowers 注册了以下命令：

```
commands/
  brainstorm.md    → /brainstorm
  write-plan.md    → /write-plan
```

**效果**：用户可以直接输入 `/brainstorm` 而不是写「帮我做 brainstorming」，触发更精确的 skill 加载。

这不是必须的——skill 的自动触发机制也会在你说「我想加一个新功能」时触发 brainstorming skill——但命令入口对需要「明确触发」的用户更友好。

---

## Agents：注册子 agent 定义

Superpowers 在 `agents/` 目录里定义了可复用的 agent 角色。Cursor 通过 plugin.json 的 `agents` 字段发现并注册这些定义。

```
agents/
  code-reviewer.md    ← 代码评审 agent 的角色定义
```

注册后，当 `requesting-code-review` skill 调度子 agent 时，Cursor 知道「code-reviewer」这个角色的具体行为定义。

---

## 安装验证

### 步骤 1：确认插件已安装

```
Cursor → Settings → Plugins（或 Extensions）
→ 搜索「superpowers」
→ 状态应该是「已安装」或「Installed」
```

### 步骤 2：确认 Skills 被加载

打开新的 Cursor 对话，输入：

```
Tell me about your superpowers
```

期望响应：agent 能列出可用的 skill 列表（brainstorming、test-driven-development 等）并简短描述它们。

### 步骤 3：确认 Session Hook 在运行

打开新的 Cursor 对话（不是已有的对话），如果 hook 正常工作，agent 的行为应该更「有规矩」——比如开始实现功能前会主动问你要不要先做 brainstorming。

---

## 调试排查清单

### 问题：「agent 不知道 superpowers 是什么」

```
□ 插件是否安装？
  → Cursor → Settings → Plugins 里是否有 superpowers

□ 是新会话吗？
  → Plugin 在旧会话里不会重新注入上下文
  → 新建一个对话再试

□ Cursor 版本是否过旧？
  → 检查 Cursor 更新，确保插件 API 版本兼容
```

### 问题：「agent 知道 skills，但不遵循工作流」

```
□ Session hook 是否执行成功？
  → 手动验证脚本输出：
    cd /path/to/superpowers
    CURSOR_PLUGIN_ROOT=/path/to/superpowers bash hooks/session-start
  → 应该输出合法 JSON，不应该有报错

□ 脚本是否有执行权限？
  → ls -la hooks/session-start
  → 确认有 -rwxr-xr-x 或类似权限

□ using-superpowers/SKILL.md 是否存在？
  → cat skills/using-superpowers/SKILL.md
```

### 问题：「插件升级后 skills 没有更新」

```
□ 重新加载 Cursor 窗口（⌘⇧P → Reload Window）
□ 如果是本地克隆路径，确认 git pull 已完成
□ 新建对话（不是继续旧对话）
```

### 手动跑 hook 检查输出

```bash
cd /path/to/superpowers

# 模拟 Cursor 环境运行 hook
CURSOR_PLUGIN_ROOT="$(pwd)" bash hooks/session-start

# 期望：输出合法 JSON，包含 "additional_context" 字段
# 如果输出报错或空白，检查 skills/using-superpowers/SKILL.md 是否存在
```

---

## Cursor 特有的行为说明

### 旧会话不会重新注入

SessionStart hook 只在**新会话**开始时触发。如果你在一个已有几小时历史的对话里继续工作，hook 不会重新运行。这意味着：
- 在很长的会话末尾，agent 可能「忘记」了某些 Superpowers 纪律
- 解决方式：开一个新对话，或者手动提醒 agent「请按 Superpowers 工作流操作」

### skills 按描述动态匹配

即使没有 hook 注入，agent 仍然能「发现」skills，因为 Cursor 在插件加载时把所有 SKILL.md 的 frontmatter 建立了索引。这意味着：
- 你不需要在每条消息里说「使用 TDD skill」——只要任务描述触发了匹配条件，skill 就会自动加载
- 但没有 session-start 注入的话，`using-superpowers`（「先查 skill 再行动」的总纪律）不会在开头被强调

### 遗留 skill 目录警告

如果你以前在 `~/.config/superpowers/skills/` 存放了自定义 skill（旧版 Superpowers 的路径），新版本的 session-start 会在**第一次回复时显示警告**，提醒你迁移到 `~/.claude/skills/`（Claude Code 的个人 skill 路径）。

---

## 下一步

- Claude Code 集成：[03-claude-code.md](./03-claude-code.md)
- 排查更多问题：[07-troubleshooting.md](./07-troubleshooting.md)
- 返回目录：[README.md](./README.md)
