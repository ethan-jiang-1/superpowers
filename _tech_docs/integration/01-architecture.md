# 架构全景：Superpowers 如何与宿主融合

理解这张全景图，是读懂各平台具体接入方式的前提。

---

## Superpowers 仓库由哪些部分组成？

很多人第一次接触 Superpowers 时，把它理解成「一堆 Markdown 技能包」。**Skills 是核心交付物**，但完整仓库对 coding agent 还提供了**会话级引导**和若干**可被宿主加载的附属资源**。

### 七类构件

| 构件 | 目录/文件 | 作用 |
|------|---------|------|
| **Skills** | `skills/` | 工作流与纪律的主体；所有平台共有的底座 |
| **Session 引导脚本** | `hooks/session-start` | 新会话开始时把 `using-superpowers` 全文注入上下文 |
| **Hooks 配置** | `hooks/hooks.json`、`hooks/hooks-cursor.json` | 告诉宿主：什么事件触发 session-start |
| **插件清单** | `.cursor-plugin/plugin.json`、`.claude-plugin/plugin.json` | 告诉宿主：去哪里读 skills / hooks / commands / agents |
| **Commands** | `commands/` | 在支持「命令」的宿主里提供显式入口（如 `/brainstorm`） |
| **Agents** | `agents/` | 可被插件声明为 agent 定义（如 `code-reviewer`） |
| **Gemini 扩展** | `GEMINI.md` + `gemini-extension.json` | Gemini CLI 的静态上下文装配（替代 bash hook） |

### Skills：所有平台的底座

```
skills/
  brainstorming/
    SKILL.md              ← YAML frontmatter（name + description） + 正文
    spec-document-reviewer-prompt.md  ← 附属文件（按需加载）
  test-driven-development/
    SKILL.md
  using-superpowers/
    SKILL.md
    references/
      codex-tools.md      ← Codex 工具名映射（按需加载）
      gemini-tools.md     ← Gemini 工具名映射（按需加载）
  ...（共 14 个核心 skill）
```

每个 `SKILL.md` 的结构：
```yaml
---
name: skill-name              ← 发现索引
description: Use when ...     ← 触发条件（agent 据此判断是否加载）
---

# Skill 正文
[具体规则、步骤、示例]
```

**Skills 只写触发条件和规则，不依赖任何外部服务**，所以跨平台兼容性最好。

### Session 引导：Bootstrap 机制

Skills 告诉 agent「如何做」，但 agent 需要先知道「应该查 skill」。Session 引导（`hooks/session-start`）解决这个问题：

```bash
# hooks/session-start 做了什么（简化）

# 1. 读取 using-superpowers/SKILL.md 的全文
SKILL_CONTENT=$(cat skills/using-superpowers/SKILL.md)

# 2. 构造 JSON 输出，注入到会话上下文
if [ -n "$CURSOR_PLUGIN_ROOT" ]; then
  # Cursor 格式
  echo '{ "additional_context": "'"$SKILL_CONTENT"'" }'
elif [ -n "$CLAUDE_PLUGIN_ROOT" ]; then
  # Claude Code 格式
  echo '{ "hookSpecificOutput": { "additionalContext": "'"$SKILL_CONTENT"'" } }'
fi
```

效果：每次新会话，agent 的「记忆」里就已经有了 `using-superpowers` 的内容，包括「先查 skill 再行动」的纪律。

---

## 「安装」到底代表什么？

不同平台的「安装」虽然步骤不同，但本质上都在做三件事的子集：

```
安装 = 任意组合以下三件事：

  [A] 把技能库挂到宿主的 skill 发现路径
      → Agent 能按需加载 SKILL.md
      → 所有平台都做这件事

  [B] 把会话级引导挂上（hooks 或等价机制）
      → 每次新会话自动强调 using-superpowers 等纪律
      → Cursor、Claude Code、OpenCode 做这件事

  [C] 声明附属资源（commands、agents、扩展元数据）
      → 宿主 UI 或协议里出现「Superpowers」相关入口
      → Cursor、Claude Code 做这件事（通过 plugin.json）
```

各平台组合：

| 平台 | [A] Skill 发现 | [B] 会话引导 | [C] 附属资源 |
|------|--------------|------------|------------|
| **Cursor** | plugin.json 声明 `skills/` | hooks-cursor.json → session-start | commands, agents |
| **Claude Code** | 插件携带 `skills/` | hooks.json → session-start | （通过插件系统） |
| **Codex** | symlink → `~/.agents/skills/` | ❌（无 bash hook） | ❌ |
| **OpenCode** | config hook 注册 | system.transform hook | ❌ |
| **Gemini CLI** | 扩展携带 `skills/` | GEMINI.md @-引用（静态） | ❌ |

---

## 平台对照表

| 平台 | 安装做了什么 | Skills 如何接入 | 会话级引导 | 权威文档 |
|------|------------|----------------|-----------|---------|
| **Cursor** | 插件市场安装 | `.cursor-plugin/plugin.json` 中 `skills` 指向 `./skills/` | hooks-cursor.json → session-start（每次新会话） | 根 README → Cursor 节 |
| **Claude Code** | Marketplace 官方插件 | 插件系统加载本仓库，skills 随插件分发 | hooks.json → SessionStart → session-start | 根 README → Claude Code 节 |
| **Codex** | Clone 仓库 + symlink | `~/.agents/skills/superpowers` → `skills/`（启动时扫描） | 无（依赖 skill 发现） | `.codex/INSTALL.md` |
| **OpenCode** | opencode.json 声明 git 插件 | config hook 注册 skills 目录 | system.transform 注入 bootstrap（每会话） | `docs/README.opencode.md` |
| **Gemini CLI** | `gemini extensions install` | 扩展携带 skills 目录 | GEMINI.md @-引用（静态装配） | 根 README → Gemini CLI 节 |

---

## 数据流：一条消息从宿主到 Skill 激活

```mermaid
flowchart TD
  UserMessage[用户发送消息]

  subgraph cursor_flow [Cursor]
    CursorHook["SessionStart hook\n(hooks-cursor.json → session-start)"]
    CursorCtx["additional_context\n注入 using-superpowers 全文"]
    CursorSkill["插件声明的 skills/ 目录\n按 description 匹配加载"]
  end

  subgraph claude_flow [Claude_Code]
    ClaudeHook["SessionStart hook\n(hooks.json → run-hook.cmd / session-start)"]
    ClaudeCtx["hookSpecificOutput.additionalContext\n注入 using-superpowers 全文"]
    ClaudeSkill["插件携带的 skills/ 目录\n按 description 匹配加载"]
  end

  subgraph codex_flow [Codex]
    CodexSym["~/.agents/skills/superpowers/ → skills/ symlink"]
    CodexScan["启动时扫描 SKILL.md frontmatter"]
    CodexMatch["按 description 匹配，按需激活"]
  end

  subgraph opencode_flow [OpenCode]
    OCTransform["system.transform hook\n注入 bootstrap 上下文"]
    OCConfig["config hook\n注册 skills 目录"]
    OCSkill["按 description 匹配加载"]
  end

  subgraph gemini_flow [Gemini_CLI]
    GeminiMD["GEMINI.md @ 引用\nusing-superpowers + gemini-tools 静态装配"]
    GeminiSkill["按 activate_skill 工具激活"]
  end

  UserMessage --> cursor_flow
  UserMessage --> claude_flow
  UserMessage --> codex_flow
  UserMessage --> opencode_flow
  UserMessage --> gemini_flow

  CursorHook --> CursorCtx --> CursorSkill
  ClaudeHook --> ClaudeCtx --> ClaudeSkill
  CodexSym --> CodexScan --> CodexMatch
  OCTransform --> OCSkill
  OCConfig --> OCSkill
  GeminiMD --> GeminiSkill
```

**关键差异**：Cursor 和 Claude Code 在**会话开始时主动推入** `using-superpowers` 内容；Codex 和 Gemini CLI 依赖**发现机制**，skill 在任务匹配时才加载，没有强制推入的 bootstrap。

---

## Skill 加载机制深析：两种路径

### 机制 A：会话预注入（Cursor、Claude Code、OpenCode）

```
新会话开始
  ↓
宿主触发 SessionStart hook（或 system.transform）
  ↓
执行 hooks/session-start 脚本（或 transform 函数）
  ↓
脚本输出：using-superpowers 技能的全文 + 「先查 skill 再行动」的提醒
  ↓
这段内容强制进入对话上下文
  ↓
Agent 每次收到消息前，都已经被「灌输」了 Superpowers 纪律
```

**实际效果**：就算用户发一条「帮我改个变量名」，agent 也会先检查 skill 列表，因为「先查 skill」的指令已经在上下文里了。

**代价**：每次新会话多消耗一段 `using-superpowers` 全文的 token（约 1000-2000 tokens）。

### 机制 B：按需发现（Codex、Gemini CLI 部分场景）

```
宿主启动
  ↓
扫描 skills/ 目录的所有 SKILL.md frontmatter（只读 name + description）
  ↓
这些元数据放入 agent 的「可用 skill 索引」
  ↓
用户发送消息
  ↓
Agent 对照任务，判断哪个 skill 可能适用
  ↓
匹配到了 → 加载该 skill 的完整内容
没匹配 → 按默认行为回答
```

**实际效果**：skill 只在任务匹配时才加载，token 开销低。但「先查 skill 再行动」的纪律没有在每次会话开头被强调。

### 对比

| | 机制 A（预注入） | 机制 B（按需发现） |
|--|----------------|----------------|
| using-superpowers 内容 | 每次新会话强制存在 | 依赖 skill 描述匹配才加载 |
| 「不要直接写代码」的纪律 | 开场就建立 | 需要任务触发 brainstorming skill |
| 普通问候 / 调试问题 | 仍会走 skill 检查 | 可能直接回答，不走 skill 流程 |
| Token 开销 | 每次会话多 ~1500 tokens | 只加载匹配的 skill |
| 稳定性 | 高（纪律始终在） | 取决于 skill 描述的匹配精度 |

### 为什么 Codex 没有 session-start？

设计决策，不是遗漏。Codex 的标准安装以「目录发现」为主，没有宿主级 hook 机制执行 bash 脚本。`using-superpowers` 这个 skill 的 description 写了「Use when starting any conversation」，在 Codex 里：如果你开口的第一件事和「开始对话」相关，它会匹配；但如果你直接问一个技术问题，可能不被推入。

**实践建议（Codex 用户）**：在 `AGENTS.md` 里手动补偿：

```markdown
## 工作方式
所有开发任务遵循 Superpowers 工作流：
brainstorming → git worktree → writing-plans → 执行 → test-driven-development → 代码评审 → 收尾。
```

这相当于手动提供了一部分预注入的效果。

---

## 下一步

按你使用的平台选择：

- **Cursor 用户** → [02-cursor.md](./02-cursor.md)
- **Claude Code 用户** → [03-claude-code.md](./03-claude-code.md)
- **Codex 用户** → [04-codex.md](./04-codex.md)
- **OpenCode 用户** → [05-opencode.md](./05-opencode.md)
- **Gemini CLI 用户** → [06-gemini-cli.md](./06-gemini-cli.md)
- 排查问题 → [07-troubleshooting.md](./07-troubleshooting.md)
