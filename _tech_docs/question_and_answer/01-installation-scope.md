# Q：Superpowers 是针对某一个项目安装的吗？每个项目都要装一遍吗？

**结论先说：通常不需要每个项目都装。安装主要是“用户级 / 工具级”的，一次安装后，你在这台机器上打开的很多项目都会受它影响。**

但这里的“全局”不是一句“装在 `~` 目录”就讲清楚的。你真正想问的是：

1. 安装到底装到了哪一层？
2. 装完后，对任意项目的影响到底有多大？
3. 这个影响来自 plugin、hooks、skills 的哪一部分？
4. 哪些影响是“所有项目都默认吃到的”，哪些又是“只有命中任务才触发”的？

下面按这四层解释。

---

## 一、什么叫“全局”？

在 Superpowers 里，“全局”至少有 **4 个层次**：

| 层次 | 含义 | 影响范围 |
|------|------|---------|
| **安装层全局** | 插件 / skills / 扩展装在用户级位置，不绑某个 repo | 这台机器上的很多项目 |
| **会话层全局** | 每次启动 agent 会话时，先被注入一段 Superpowers 上下文 | 你打开的每个新会话 |
| **能力层全局** | 所有核心 skills 都变成“可用能力” | 任意项目都可能触发 |
| **行为层非全局** | 具体哪个 skill 真正生效，要看任务描述是否命中 | 不是每个项目、每条消息都一样强 |

所以“全局”不是说：

> Superpowers 会直接改你所有项目的代码。

它真正的意思是：

> 你安装之后，**所有新开的 agent 会话**都会带着这套能力和纪律进入项目；但真正执行到多深，要看平台的 plugin / hook 机制，以及当前任务有没有命中 skill。

---

## 二、为什么说它主要是“用户级安装”？

因为源码里的安装入口都不是“在当前 repo 下执行某个初始化脚本”，而是接到**宿主工具自己的插件 / skill 发现系统**里。

### 各平台的安装落点

| 平台 | 安装方式 | 实际挂载到哪 |
|------|---------|-------------|
| Claude Code | `/plugin install ...` | Claude Code 的用户级插件系统 |
| Cursor | `/add-plugin superpowers` | Cursor 的用户级插件系统 |
| Codex | clone 到 `~/.codex/superpowers`，再 symlink 到 `~/.agents/skills/superpowers` | Codex 的用户级 skills 发现路径 |
| OpenCode | `opencode.json` 里加 `plugin` | OpenCode 的全局或项目级 plugin 配置 |
| Gemini CLI | `gemini extensions install` | Gemini 的用户级扩展系统 |

注意这里最关键的一点：

- **Cursor / Claude Code / Gemini**：本质上是“给工具装插件/扩展”
- **Codex**：本质上是“把 skills 接到 Codex 的全局 skills 索引”
- **OpenCode**：可以是全局配置，也可以是项目级配置，但推荐理解成“宿主插件声明”

所以，绝大多数情况下，它不是“给某个 repo 安装 Superpowers”，而是“给你的 coding agent 安装 Superpowers”。

---

## 三、装完以后，对任意项目到底影响有多大？

这个问题必须分 **plugin / hooks / skills** 三部分看，而且要区分：

- **源码明确支持的事实**
- **只能谨慎推断、不能说死的地方**

### 1. Plugin / extension 这一层，源码能确认什么？

#### Cursor

`plugin.json` 明确声明了：

```json
{
  "skills": "./skills/",
  "agents": "./agents/",
  "commands": "./commands/",
  "hooks": "./hooks/hooks-cursor.json"
}
```

**源码可确认**：

- Cursor 插件会暴露 `skills/`
- Cursor 插件会暴露 `agents/`
- Cursor 插件会暴露 `commands/`
- Cursor 插件会加载 `hooks/hooks-cursor.json`

#### Claude Code

README 明确给的是插件安装命令，`hooks/hooks.json` 也存在。

**源码可确认**：

- Claude Code 是按插件方式安装
- 插件带有 hooks 配置
- 会使用 `hooks/session-start`

**不能在这份源码里直接确认的**：

- Claude Code 插件内部到底如何发现 `skills/`、`agents/`、`commands/` 的全部细节  
  这部分仓库没有像 Cursor 那样用 `plugin.json` 显式列出来，所以这里只能说“插件机制会用到它们”，不能把细节说得和 Cursor 一样确定。

#### Codex

Codex 的安装步骤是：

```bash
git clone https://github.com/obra/superpowers.git ~/.codex/superpowers
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers
```

`docs/README.codex.md` 还明确写了：

```text
Codex has native skill discovery — it scans ~/.agents/skills/ at startup,
parses SKILL.md frontmatter, and loads skills on demand.
```

**源码可确认**：

- Codex 不是靠 plugin hooks 接入
- Codex 主要是靠 `~/.agents/skills/` 的 skills discovery
- skills 是全局可见、按需加载

#### OpenCode

`docs/README.opencode.md` 里明确写了：

1. `experimental.chat.system.transform` 注入 bootstrap context
2. `config` hook 注册 skills 目录

**源码可确认**：

- OpenCode 通过 plugin 声明接入
- 这个 plugin 不只是暴露 skills，还会注入 bootstrap context
- `opencode.json` 可以是 global 或 project-level

#### Gemini CLI

`gemini-extension.json` 写的是：

```json
{
  "contextFileName": "GEMINI.md"
}
```

而 `GEMINI.md` 里直接包含：

```markdown
@./skills/using-superpowers/SKILL.md
@./skills/using-superpowers/references/gemini-tools.md
```

**源码可确认**：

- Gemini 扩展会使用 `GEMINI.md`
- `GEMINI.md` 会把 `using-superpowers` 和工具映射装配进上下文

---

### 2. Hooks / bootstrap 这一层，源码能确认什么？

#### Cursor

`hooks-cursor.json`：

```json
{
  "hooks": {
    "sessionStart": [
      { "command": "./hooks/session-start" }
    ]
  }
}
```

`session-start` 脚本会：

1. 读取 `skills/using-superpowers/SKILL.md` 全文
2. 包进 `<EXTREMELY_IMPORTANT> ... </EXTREMELY_IMPORTANT>`
3. 输出为 `additional_context`

**源码可确认**：

- Cursor 会在 `sessionStart` 时执行 `session-start`
- 注入内容不是摘要，而是 `using-superpowers` 的全文

#### Claude Code

`hooks/hooks.json`：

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

**源码可确认**：

- Claude Code 会在 `startup|clear|compact` 这些时机执行 `session-start`
- 注入字段是 `hookSpecificOutput.additionalContext`
- 也会读取 `using-superpowers` 全文

#### OpenCode

OpenCode 文档明确说：

```text
The plugin does two things:
1. Injects bootstrap context via the experimental.chat.system.transform hook
2. Registers the skills directory via the config hook
```

**源码可确认**：

- OpenCode 有 bootstrap context 注入
- 还会注册 skills 目录

#### Codex

**源码可确认：没有仓库内的 session-start / bootstrap hook 机制。**

Codex 的文档写的是 native skill discovery，不是 hook 注入。

#### Gemini CLI

Gemini 这里没有 bash hook，但 `GEMINI.md` 是上下文装配文件。

**源码可确认**：

- `using-superpowers` 会通过 `GEMINI.md` 被带入上下文

**不能直接从当前源码确认的**：

- 这个装配是“每个会话都一定发生一次”，还是“按 Gemini 扩展自身规则加载”  
  从仓库看，设计意图很明显是会话上下文装配；但具体频率属于 Gemini 扩展宿主行为，不应在这里说死。

---

### 3. Skills 这一层，源码能确认什么？

**Skills 的影响是“全局可用，但按需激活”。**

这点特别重要。

以 `using-superpowers` 为例，它的 frontmatter 是：

```yaml
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use skills, requiring Skill tool invocation before ANY response including clarifying questions
```

它的正文里更强：

```text
If you think there is even a 1% chance a skill might apply ...
YOU ABSOLUTELY MUST invoke the skill.
```

但 skill 的影响分两步：

1. **先被发现**：宿主看到 `name` 和 `description`
2. **再被激活**：当前任务命中时，才读 skill 正文

所以对任意项目来说，源码能支持的说法是：

- **能力层**：安装完成后，相关平台能发现这些 skills
- **行为层**：不是所有 skill 都会无条件触发，而是要看任务是否匹配 `description`

这也是为什么同样装了 Superpowers，不同项目、不同时刻，agent 的表现深度会不一样。

---

## 四、不同平台，“全局影响力”到底差多大？

下面这张表只写**源码能直接支持**的事实，不再给“很强 / 中等”这类主观评级：

| 平台 | 安装是否主要在用户/工具层 | 仓库里是否有 bootstrap / hook 证据 | skills 是否被全局发现/可用 |
|------|--------------------------|-----------------------------------|---------------------------|
| **Cursor** | 是 | 是，`sessionStart -> session-start` | 是 |
| **Claude Code** | 是 | 是，`SessionStart -> session-start` | 是（通过插件机制） |
| **OpenCode** | 可以是全局，也可以项目级 | 是，`system.transform` + `config` hook | 是 |
| **Gemini CLI** | 是（扩展层） | 有上下文装配证据：`GEMINI.md` | 是 |
| **Codex** | 是 | 否，主要是 native skill discovery | 是 |

---

## 五、对“任何一个启动的项目”，到底有哪些默认影响？

把它按你真正关心的角度展开：

### 影响 1：项目一打开，agent 会不会默认更守纪律？

**源码支持的最稳妥说法是：**

- **Cursor / Claude Code / OpenCode**：有明确的 bootstrap / hook 注入证据，所以它们会在会话起点就加入 Superpowers 上下文
- **Gemini CLI**：有明确的上下文装配文件 `GEMINI.md`
- **Codex**：没有仓库内 hook 注入证据，主要靠 skill discovery 和任务命中

### 影响 2：会不会自动改项目文件？

**不会。**

安装本身不改你的业务代码，不往每个项目里自动写配置文件。

真正会改项目的是后续工作流里的行为，例如：

- 创建 `CLAUDE.md` / `AGENTS.md`（如果你要求）
- 创建 spec / plan 文档
- 创建 `.worktrees/`

这些不是安装动作，而是你开始使用 workflow 后的执行动作。

### 影响 3：会不会自动影响所有项目的“开发方式”？

**源码支持的说法是：会影响 agent 的可用工作流和默认上下文，但影响深度因平台而异。**

可以确定的是：

- 如果平台会注入 `using-superpowers`，agent 会在会话开头就看到“先查 skill、再行动”的纪律
- 如果平台只是 skills discovery（如 Codex），那就更依赖任务是否命中 `description`
- 无论哪个平台，具体的工作流步骤仍然不是“每条消息都无条件强制执行到最深”，而是由 skill 匹配和用户指令共同决定

### 影响 4：会不会被项目覆盖？

**会。**

`using-superpowers/SKILL.md` 里写得很明确：

1. 用户显式指令（`CLAUDE.md` / `GEMINI.md` / `AGENTS.md` / 直接要求）
2. Superpowers skills
3. 默认系统提示

所以项目级文件可以压过 Superpowers 默认行为。

这意味着：

> Superpowers 是全局装上的，但它不是“绝对统治每个项目”，项目仍然可以局部覆盖它。

---

## 六、所以这件事最准确的表述是什么？

最准确的说法不是：

> “Superpowers 是全局安装的。”

而是：

> **Superpowers 主要安装在“用户的 coding agent 层”，不是安装在单个项目层。**

安装后：

- **Plugin / extension / skill discovery** 让所有项目都“能用到它”
- **Hooks / bootstrap** 决定它对每个新项目会话“渗入得有多深”
- **Skills** 决定它在具体任务里“真正激活到哪一步”
- **项目级 `CLAUDE.md` / `AGENTS.md` / project skills** 决定当前项目是否覆盖默认行为

---

## 七、你现在最该怎么理解“全局”？

你可以把 Superpowers 想成三层：

```text
第 1 层：给 agent 装上一整套新操作系统（全局）
第 2 层：每次新会话时，先把“怎么用这套系统”塞进脑子里（部分平台是 hook）
第 3 层：到了某个具体任务，再按 skill description 决定调哪一个模块出来用
```

所以你问“全局到底影响多大”，答案不是一个数字，而是：

- **对宿主工具的接入层面：很大**
- **对每个新会话的行为层面：在有 hook 的平台上很大**
- **对具体项目代码本身：安装阶段几乎没有**
- **对具体任务处理方式：非常大，但按需激活**

---

## 八、用户能不能选择“完全影响”还是“受控影响”？

**源码能支持的说法是：可以做“受控影响”，但仓库里没有一个统一的“强/弱模式开关”。**

更准确地说，当前可见的控制杆有这些：

### 控制杆 1：用项目级 `CLAUDE.md` / `AGENTS.md` 限制默认行为

这是最推荐、最稳妥的方式。

因为 `using-superpowers` 明确写了优先级：

```text
1. 用户显式指令（CLAUDE.md, GEMINI.md, AGENTS.md, direct requests）
2. Superpowers skills
3. Default system prompt
```

也就是说，你可以在项目里明确写：

```markdown
## Superpowers 使用边界

- 本项目不使用 git worktrees，直接在当前分支工作
- 小于 15 分钟的简单改动，不需要先写完整 spec 文档
- 只有涉及业务逻辑变更时才强制 TDD
- 文档修改、注释修改、重命名等轻量任务可直接执行
```

这说明：**项目可以明确覆盖 Superpowers 的默认行为。**

### 控制杆 2：把安装范围缩到项目级（仅部分平台有明确证据）

这个是你最想问的控制方式之一：  
能不能不是“全局影响所有项目”，而是“只影响某些项目”？

答案是：

- **OpenCode：可以。** 文档明确写了 `opencode.json` 可以是 **global or project-level**
- **项目级 skills：可以。** 例如 `.claude/skills/`、`.opencode/skills/`
- **Cursor / Claude Code**：从当前仓库看，默认文档给的是用户级插件安装路径，没有明确的项目级插件模式说明

### 控制杆 3：改 bootstrap 强度（高级 / fork）

如果你要更深的控制，可以 fork / 自定义：

- 修改 `hooks/session-start`
- 不再注入完整的 `using-superpowers`
- 只注入一个简化版提示

比如从现在的：

```text
You have superpowers.
Below is the full content of your 'using-superpowers' skill...
```

改成轻量版：

```text
Superpowers skills are available. Use them when tasks clearly match.
Project instructions take precedence.
```

这属于定制版本，不是仓库现成提供的标准模式。

---

## 九、给你的直接结论

基于当前源码，最稳妥的结论是：

1. **Superpowers 默认更像“用户级 / 工具级安装”，不是每个项目重装一遍。**
2. **不同平台的“全局影响深度”确实不同，关键差异在有没有 bootstrap / hook 注入。**
3. **用户可以做“受控影响”，最可靠的手段是项目级 `CLAUDE.md` / `AGENTS.md` 覆盖。**
4. **如果你要更强的控制，只能靠平台自身支持的项目级插件能力，或者 fork / 改 hook。**

---

## 一句话总结

```text
Superpowers 不是“给某个项目装一个库”，
而是“给你的 coding agent 装一套新的工作方式”。

它的“全局”主要体现在：
  1. 安装是用户级 / 工具级
  2. 很多平台会在每个新会话自动注入纪律
  3. 所有项目都默认拥有这套 skills
  4. 具体执行多深，再由任务命中和项目级覆盖决定
```

---

相关阅读：
- 安装步骤：[仓库根 README.md](../../README.md)
- 挂入原理总览：[../integration/01-architecture.md](../integration/01-architecture.md)
- Cursor 深度集成：[../integration/02-cursor.md](../integration/02-cursor.md)
- Claude Code 深度集成：[../integration/03-claude-code.md](../integration/03-claude-code.md)
- Codex 深度集成：[../integration/04-codex.md](../integration/04-codex.md)
- 项目配置与可控性：[../beginner/03-controllability.md](../beginner/03-controllability.md)
