# 挂入原理：Superpowers 如何接入不同 Coding Agent？

本文是 `_tech_docs` 的**第四个子目录**：说明 **「安装」在各工具里具体指什么**、Superpowers **如何与宿主融合**（不仅是 skills）。命令与逐步安装仍以仓库根目录 [README.md](../../README.md) 与 [docs/README.codex.md](../../docs/README.codex.md)、[docs/README.opencode.md](../../docs/README.opencode.md)、[.codex/INSTALL.md](../../.codex/INSTALL.md)、[.opencode/INSTALL.md](../../.opencode/INSTALL.md) 为准；此处侧重**语义、架构与仓库里实际有哪些构件**。

采纳分层阅读：[初级](../beginner/README.md) · [中级](../intermediate/README.md) · [高级](../advanced/README.md)。

---

## 仓库由哪些部分组成？（不止是 Skills）

很多人第一次接触 Superpowers 时，会把它理解成「一堆 Markdown 技能包」。**Skills 是核心交付物**，但完整仓库对 coding agent 还提供了**会话级引导**和若干**可被宿主加载的附属资源**。

### 1. Skills（`skills/`）

- 每个技能是一个目录，内含 `SKILL.md`（YAML frontmatter + 正文）。
- 描述「在什么条件下启用、具体怎么做」；工作流（brainstorming、TDD、subagent 等）主要在这里定义。
- 这是 **所有平台共有的底座**：只要宿主实现了「按描述匹配并加载 skill」，Superpowers 就能工作。

### 2. Session 引导 / 纪律注入（`hooks/session-start`）

- **作用**：在新会话（或宿主定义的等价时机）把 **`using-superpowers` 技能的全文**注入到对话上下文，强调「先查 skill、再行动」等规则。
- **实现**：[hooks/session-start](../../hooks/session-start)（Bash 读取 `skills/using-superpowers/SKILL.md` 并输出 JSON）。
- **谁在用**：**Claude Code** 与 **Cursor** 的插件通过各自的 hooks 配置调用该脚本（见下文各平台节）。  
- **注意**：**Codex 的标准安装**主要是 **symlink 技能目录**，不执行本仓库的 `session-start`；纪律更多依赖 Codex 发现 `using-superpowers` 等 skill 后的匹配与加载。

### 3. Hooks 配置（`hooks/`）

- [hooks/hooks.json](../../hooks/hooks.json)：Claude Code 的 `SessionStart` 与 `run-hook.cmd` / `session-start` 的衔接（含 Windows 路径）。
- [hooks/hooks-cursor.json](../../hooks/hooks-cursor.json)：Cursor 的 `sessionStart` → `./hooks/session-start`。
- [docs/windows/polyglot-hooks.md](../../docs/windows/polyglot-hooks.md)：跨平台钩子说明。

### 4. 插件清单（宿主如何「看见」Superpowers）

- **Cursor**：[.cursor-plugin/plugin.json](../../.cursor-plugin/plugin.json) 声明 `skills`、`agents`、`commands`、`hooks` 路径。
- **Claude Code**：[.claude-plugin/plugin.json](../../.claude-plugin/plugin.json) 描述插件元数据；hooks 由 Claude Code 插件机制加载（见 [hooks/hooks.json](../../hooks/hooks.json)）。

### 5. Commands（`commands/`）

- 例如 [commands/brainstorm.md](../../commands/brainstorm.md)、[commands/write-plan.md](../../commands/write-plan.md)：在支持「命令」的宿主里，提供**显式入口**（与「仅依赖 skill 自动触发」互补）。

### 6. Agents（`agents/`）

- 例如 [agents/code-reviewer.md](../../agents/code-reviewer.md)：可被插件声明为 **agent 定义**，供宿主在审查等场景引用（具体行为以宿主实现为准）。

### 7. Gemini CLI（`GEMINI.md` + `gemini-extension.json`）

- [gemini-extension.json](../../gemini-extension.json) 指定 `contextFileName`: `GEMINI.md`。
- [GEMINI.md](../../GEMINI.md) 通过 `@` 引用把 `using-superpowers` 与工具映射拉入上下文（与「会话注入」目标类似，载体是 Gemini 的 context 文件而非 bash hook）。

### 组成部分一览

| 组成部分 | 典型作用 |
|----------|----------|
| Skills | 工作流与纪律的**正文** |
| session-start + hooks | **Claude Code / Cursor**：每会话重申「如何用 skills」 |
| plugin.json（各宿主） | 告诉工具**去哪里读** skills / hooks / commands / agents |
| commands / agents | **可选显式入口**与子角色定义 |
| GEMINI.md | **Gemini CLI** 侧上下文装配 |

---

## 「安装」到底代表什么？

可以粗分为三类（不同平台组合不同）：

1. **把技能库挂到宿主的 skill 发现路径**（目录或注册表项）→ agent 能按需加载 `SKILL.md`。  
2. **把会话级引导挂上**（hooks 或等价机制）→ 每次新会话自动强调 `using-superpowers` 等纪律。  
3. **声明附属资源**（commands、agents、扩展元数据）→ 宿主 UI 或协议里出现「Superpowers」相关入口。

---

## 平台对照表

| 平台 | 安装大致做什么 | Skills 如何接入 | 会话级引导 / 其它 | 权威文档 |
|------|----------------|-----------------|-------------------|----------|
| **Cursor** | 通过插件市场安装插件 | [.cursor-plugin/plugin.json](../../.cursor-plugin/plugin.json) 中 `skills` 指向 `./skills/` | [hooks-cursor.json](../../hooks/hooks-cursor.json) → [session-start](../../hooks/session-start)；另注册 `agents`、`commands` | 根 [README.md](../../README.md) **Cursor** |
| **Claude Code** | Marketplace / 官方插件安装 | Claude Code 插件系统加载本仓库为插件，skills 随插件分发 | [hooks.json](../../hooks/hooks.json) 的 `SessionStart` 调用 `session-start`（经 [run-hook.cmd](../../hooks/run-hook.cmd) 跨平台） | 根 [README.md](../../README.md) **Claude Code** |
| **Codex** | Clone 仓库 + **symlink** | `~/.agents/skills/superpowers` → 仓库内 `skills/`（Codex 启动扫描） | **无**本仓库的 bash `session-start`；依赖 skill 发现后匹配 `using-superpowers` 等 | [.codex/INSTALL.md](../../.codex/INSTALL.md)，[docs/README.codex.md](../../docs/README.codex.md) |
| **OpenCode** | `opencode.json` 里声明 git 插件 | 插件 `config` hook **注册 skills 目录** | `experimental.chat.system.transform` **注入 bootstrap 上下文**（每会话） | [docs/README.opencode.md](../../docs/README.opencode.md) |
| **Gemini CLI** | `gemini extensions install` | 扩展携带 skills 目录（由扩展机制发现） | [GEMINI.md](../../GEMINI.md) 把 `using-superpowers` 与工具映射 **include** 进上下文 | 根 [README.md](../../README.md) **Gemini CLI** |

---

## Cursor：插件 = skills + hooks + commands + agents

- 插件根目录由 Cursor 加载；[.cursor-plugin/plugin.json](../../.cursor-plugin/plugin.json) 指定：
  - `skills`: `./skills/`
  - `agents`: `./agents/`
  - `commands`: `./commands/`
  - `hooks`: `./hooks/hooks-cursor.json`
- **SessionStart** 执行 [hooks/session-start](../../hooks/session-start)。脚本根据环境变量区分输出字段：
  - 若存在 `CURSOR_PLUGIN_ROOT`，输出 **`additional_context`**（Cursor 约定）；
  - 若存在 `CLAUDE_PLUGIN_ROOT`，输出 **仅** `hookSpecificOutput.additionalContext`（避免 Claude Code 重复注入）。
- **结果**：你不仅「多了一个 skill 目录」，还在**每次会话开始**把 `using-superpowers` 的全文塞进上下文，降低 agent 跳过流程的概率。

---

## Claude Code：官方 / Marketplace 插件 + SessionStart hook

- 插件包含 skills 与 [hooks/hooks.json](../../hooks/hooks.json)。
- `SessionStart` 在 `startup|clear|compact` 等时机运行 `session-start`，向 **`hookSpecificOutput.additionalContext`** 注入与 Cursor 同源的 JSON 负载（实现细节见 [session-start](../../hooks/session-start) 注释）。
- 与 Cursor 共享同一套 `session-start` 逻辑，保证「纪律注入」一致。

---

## Codex：主要是「技能发现」，没有插件 hooks

- **安装含义**：把本仓库 clone 到例如 `~/.codex/superpowers`，再 **symlink** 到 `~/.agents/skills/superpowers`（见 [.codex/INSTALL.md](../../.codex/INSTALL.md)）。
- **融合方式**：Codex 启动时扫描 `~/.agents/skills/`，解析各 `SKILL.md` frontmatter，**按需**激活 skill。
- **没有**随 Superpowers 仓库一起跑的 `session-start` bash：会话开场不会自动被注入一整段 `using-superpowers`，除非 Codex 未来另有机制。实践中 **`using-superpowers` 仍会被发现**，并在任务匹配描述或显式提及时参与行为引导（见 [docs/README.codex.md](../../docs/README.codex.md) **How It Works**）。
- **子 agent 类技能**（如 `subagent-driven-development`）可能需要 Codex 配置 `multi_agent = true`。

---

## OpenCode：插件 + 双 hook

- 插件在启动时安装，并通过（见 [docs/README.opencode.md](../../docs/README.opencode.md) **How It Works**）：
  1. **`experimental.chat.system.transform`**：向对话注入 Superpowers 相关系统层上下文；
  2. **`config` hook**：注册 skills 目录，无需手动 symlink。
- 技能正文仍来自同一 `skills/` 树；**额外**的是 OpenCode 专用的 **工具名映射**等（文档中 **Tool Mapping** 一节）。

---

## Gemini CLI：扩展 + GEMINI.md

- [gemini-extension.json](../../gemini-extension.json) 指向 **GEMINI.md** 作为上下文文件。
- [GEMINI.md](../../GEMINI.md) 用 `@./skills/...` 引用把 **using-superpowers** 与 **gemini-tools** 纳入会话上下文，相当于「静态装配」式的引导，而不是 bash hook。

---

## 常见问题

**问：Superpowers 只是 skills 吗？**  
答：**不完全是。** 对所有平台，**skills 是核心**；在 **Cursor、Claude Code、OpenCode** 上还有明确的 **bootstrap / 会话注入**；**Codex 标准安装**以 **symlink + 原生发现**为主，需理解这一差异（见上表）。

**问：为什么同一仓库在不同工具里「安装步骤」差这么多？**  
答：各宿主 **插件协议、发现路径、hook API** 不同。Superpowers 在每种环境里用**该宿主支持的最短路径**把同一内容挂进去。

**问：我想自定义流程，该改哪里？**  
答：小改：项目级 `AGENTS.md` / `CLAUDE.md` 等（优先级高于 skill，见 [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md)）。大改：自有 skill 或 fork 后改 hooks / 插件声明；见 [高级](../advanced/README.md)。

---

## 数据流：一条消息从宿主到 Skill 激活

下图展示「用户发一条消息 → skill 被加载并执行」的路径，各平台不同：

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

**关键差异**：Cursor 和 Claude Code 在**会话开始时**主动把 `using-superpowers` 内容推进上下文，agent 每次都「被提醒」先查 skill。Codex 和 Gemini 依赖**发现机制**，agent 在任务匹配时才加载 skill，没有强制推入的 bootstrap 上下文。

---

## 安装后验证与排查

### 验证 Skills 在生效

对所有平台，最简单的验证：开一个新会话，说：

> "Tell me about your superpowers"

Agent 应该能列出可用的 skill 并描述它们的用途。如果 agent 回答「我不知道 superpowers 是什么」，skills 没有被正确加载。

### 排查清单（按平台）

**Cursor / Claude Code**

1. 插件是否安装：在 Cursor 侧边栏或 Claude Code 的 `/plugins list` 查看 `superpowers` 是否出现
2. 是否在新会话里（plugins 只在新会话注入上下文，旧会话不会重新注入）
3. Hook 脚本是否可执行：`ls -la hooks/session-start`，确认有执行权限
4. 手动跑 hook 看输出：`bash hooks/session-start`，确认输出是合法 JSON（不是报错）

**Codex**

```bash
# 检查 symlink 是否存在且指向正确位置
ls -la ~/.agents/skills/superpowers

# 验证 skill 文件可读
head -5 ~/.agents/skills/superpowers/brainstorming/SKILL.md
```

如果 symlink 不存在，重跑 [.codex/INSTALL.md](../../.codex/INSTALL.md) 的安装步骤。

如果 symlink 存在但 agent 不触发 skills，检查 `SKILL.md` frontmatter 格式是否合法（name 只能用字母数字连字符，description 不能超 1024 字符）。

**OpenCode**

```bash
# 检查 opencode.json 里的 plugin 声明
cat ~/.config/opencode/opencode.json | grep plugin

# 重启后看启动日志是否有安装信息
opencode --verbose 2>&1 | grep superpowers
```

---

---

## Skill 加载机制深析：按需加载 vs 会话预注入

理解这两种机制的差异，能帮你解释「为什么有时候 agent 知道 Superpowers，有时候好像不知道」。

### 两种机制

**机制 A：会话预注入（Cursor、Claude Code、OpenCode）**

```
新会话开始
  → 宿主触发 SessionStart hook（或 system.transform）
  → 执行 hooks/session-start 脚本
  → 脚本输出：using-superpowers 技能的**全文** + 「先查 skill 再行动」的提醒
  → 这段内容**强制进入对话上下文**
  → Agent 每次收到消息前，都已经被「灌输」了 Superpowers 纪律
```

效果：就算一条普通的「帮我改个变量名」，agent 也会先检查 skill 列表，因为「先查 skill」的指令已经在上下文里了。

**机制 B：按需发现（Codex、Gemini CLI 部分场景）**

```
宿主启动
  → 扫描 skills 目录的所有 SKILL.md frontmatter（只读 name + description）
  → 这些元数据放入 agent 的「可用 skill 索引」
  → 用户发送消息
  → Agent 对照任务，判断哪个 skill 可能适用
  → 匹配到了 → 加载该 skill 的完整内容
  → 没匹配 → 按默认行为回答
```

效果：skill 只在任务匹配时才被加载，低开销，但没有「会话开头强制注入纪律」的推入机制。

### 实际差异对比

| | 会话预注入（Cursor/Claude Code/OpenCode） | 按需发现（Codex/Gemini 部分） |
|--|------------------------------------------|-------------------------------|
| using-superpowers 内容 | **每次新会话都强制存在** | 依赖 skill 描述匹配才加载 |
| 「不要直接写代码」的纪律 | 开场就建立 | 需要任务描述触发 brainstorming skill |
| 普通问候/调试问题 | 仍会走 skill 检查 | 可能直接回答，不走 skill 流程 |
| Token 开销 | 每次会话多一段 using-superpowers 全文 | 只加载匹配的 skill |

### 为什么 Codex 没有 session-start hook？

这是设计决策，不是遗漏。Codex 的插件模型（标准安装）以「目录发现」为主，没有宿主级 hook 机制来执行 bash 脚本（至少在标准安装里没有）。`using-superpowers` 这个 skill 的 description 专门写了「Use when starting any conversation」，在 Codex 里这意味着：如果你开口的第一件事是和「任何对话开始」相关，它会匹配；但如果你直接问一个技术问题，它可能不会被推入上下文。

**实践建议（Codex 用户）**：在 `AGENTS.md` 里加一行明确的引导：

```markdown
## 工作方式
所有开发任务遵循 Superpowers 工作流（brainstorming → worktree → plan → 执行 → review → 收尾）。
```

这相当于手动提供了一部分「session 注入」的效果。

---

## 跨平台工具名映射

Skills 文件里的工具名是以 **Claude Code** 为基准写的。在其他平台上，同等功能的工具有不同的名字。仓库里的 `skills/using-superpowers/references/` 目录提供了映射表，这里摘录关键部分。

### Codex 工具名对照

（完整版见 [`skills/using-superpowers/references/codex-tools.md`](../../skills/using-superpowers/references/codex-tools.md)）

| Skills 里写的（Claude Code 名） | Codex 等价工具 |
|--------------------------------|---------------|
| `Task`（派遣子 agent） | `spawn_agent` |
| 多个并行 `Task` 调用 | 多个 `spawn_agent` 调用 |
| `Task` 等待结果 | `wait` |
| `Task` 完成清理 | `close_agent` |
| `TodoWrite`（任务追踪） | `update_plan` |
| `Skill`（调用 skill） | Skills 原生加载，直接遵循 |
| `Read / Write / Edit` | Codex 原生文件工具 |
| `Bash` | Codex 原生 shell 工具 |

> **重要**：Codex 的子 agent 功能（`spawn_agent` 等）需要在配置里手动开启：
> ```toml
> # ~/.codex/config.toml
> [features]
> multi_agent = true
> ```
> 没有开启时，`subagent-driven-development` 和 `dispatching-parallel-agents` skill 会自动退回到 `executing-plans`（单会话执行）。

### Gemini CLI 工具名对照

（完整版见 [`skills/using-superpowers/references/gemini-tools.md`](../../skills/using-superpowers/references/gemini-tools.md)）

| Skills 里写的（Claude Code 名） | Gemini CLI 等价工具 |
|--------------------------------|--------------------|
| `Read` | `read_file` |
| `Write` | `write_file` |
| `Edit` | `replace` |
| `Bash` | `run_shell_command` |
| `Grep` | `grep_search` |
| `Glob` | `glob` |
| `TodoWrite` | `write_todos` |
| `Skill` | `activate_skill` |
| `WebSearch` | `google_web_search` |
| `Task`（子 agent） | **不支持** — 自动退回 executing-plans |

Gemini CLI 还提供了 Claude Code 里没有的工具：

| Gemini CLI 专有工具 | 用途 |
|--------------------|------|
| `save_memory` | 把信息持久化到 `GEMINI.md`，跨会话保留 |
| `enter_plan_mode` / `exit_plan_mode` | 切换到只读计划模式，避免在研究阶段误改文件 |
| `ask_user` | 向用户发起结构化问题 |
| `tracker_create_task` | 富文本任务管理（创建、更新、可视化） |

### OpenCode 工具适配

OpenCode 通过 `experimental.chat.system.transform` hook 注入上下文，其工具名接近 Claude Code 约定，但部分操作由 OpenCode 内部工具处理。具体见 [`docs/README.opencode.md`](../../docs/README.opencode.md) 的 **Tool Mapping** 节。

---

## 如何更新 Superpowers（各平台）

Superpowers 会持续更新 skill 内容、添加新 skill、修复工作流问题。各平台的更新方式不同。

### Cursor

```bash
# 方式 A：通过插件市场更新（推荐）
# 在 Cursor 侧边栏 → Plugins → Superpowers → Update

# 方式 B：如果本地克隆了仓库（插件指向本地路径）
cd ~/path/to/superpowers
git pull
# 然后在 Cursor 里重新加载插件（⌘⇧P → Reload Window）
```

### Claude Code

```bash
# 通过插件命令更新
/plugin update superpowers

# 或者通过 marketplace 界面手动检查更新
```

### Codex

```bash
# 进入你 clone 的 superpowers 目录
cd ~/.codex/superpowers   # 或你 clone 的实际路径
git pull

# symlink 是实时的，不需要重新链接
# 验证：
ls -la ~/.agents/skills/superpowers  # 应该还是指向你的克隆目录
```

### OpenCode

```bash
# 更新你在 opencode.json 里声明的 git 插件
# OpenCode 会在下次启动时拉取最新版本

# 手动强制更新：
opencode plugin update superpowers
```

### Gemini CLI

```bash
# 更新扩展
gemini extensions update superpowers

# 或手动：
# 进入 gemini extensions 的本地目录，git pull
```

### 更新后验证

任意平台更新后，跑一次快速验证：

```bash
# 开一个新会话，说：
"Tell me about your superpowers"
```

如果 agent 能列出最新的 skill 列表，更新成功。如果不能，检查宿主是否已重启（某些平台缓存旧版本直到重启）。

---

## 相关阅读

- [初级](../beginner/README.md) · [中级](../intermediate/README.md) · [高级](../advanced/README.md)  
- 返回 [_tech_docs 总索引](../README.md)
