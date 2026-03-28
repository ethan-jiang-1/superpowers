# Q：Superpowers 是针对某一个项目安装的吗？每个项目都要装一遍吗？

**结论：通常不需要每个项目都装。**

更准确地说，Superpowers 默认是安装在**用户的 coding agent / 宿主工具层**，不是安装在单个仓库层。装完之后，多个项目都会受到影响，但影响不是同一种：

- 有的影响是“能力变得可用”
- 有的影响是“会话开头就被注入一段 Superpowers 上下文”
- 有的影响只在任务命中某个 skill 时才出现

这篇只按**源码和仓库文档能直接支持的证据**来讲，不做额外脑补。

---

## 一、先把“全局”拆开

在这个问题里，“全局”至少有 4 层含义：

| 层次 | 具体意思 | 是否等于“每个项目都被同等强度影响” |
|------|----------|-------------------------------|
| **安装层** | 安装位置在用户目录、插件系统、扩展系统，而不是某个 repo 内 | 否 |
| **能力层** | skills 对多个项目都可见、可触发 | 否 |
| **会话层** | 新会话一开始就被注入 Superpowers 上下文 | 否，不同平台差异很大 |
| **行为层** | agent 最终实际走到多深的工作流 | 否，取决于任务命中、平台、用户覆盖 |

所以“全局”**不等于**：

> Superpowers 会直接改你所有项目的代码。

更接近的事实是：

> Superpowers 安装后，会把一套能力和部分平台上的 bootstrap 机制接到你的 coding agent 上，因此你在不同项目里启动同一个 agent 时，都会不同程度地受到它影响。

---

## 二、源码证据：为什么说它不是“每个项目装一遍”？

### 证据 1：README 里的安装入口是“给工具装”

仓库根 [README.md](../../README.md) 给出的安装方式：

- Claude Code：`/plugin install ...`
- Cursor：`/add-plugin superpowers`
- Codex：clone 到 `~/.codex/superpowers`，再链接到 `~/.agents/skills/`
- OpenCode：在 `opencode.json` 里声明 plugin
- Gemini CLI：`gemini extensions install ...`

这些入口的共同点是：

- 不是“在某个项目目录执行初始化脚本”
- 而是“接到宿主工具自己的插件 / skills / extensions 体系里”

### 证据 2：Codex 安装路径明确在用户目录

[.codex/INSTALL.md](../../.codex/INSTALL.md)：

```bash
git clone https://github.com/obra/superpowers.git ~/.codex/superpowers
mkdir -p ~/.agents/skills
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers
```

这里的 `~/.codex/` 和 `~/.agents/skills/` 都是用户主目录下的路径，不是某个项目目录。

### 证据 3：OpenCode 文档明确说配置可以是 global 或 project-level

[docs/README.opencode.md](../../docs/README.opencode.md)：

```text
Add superpowers to the plugin array in your opencode.json (global or project-level)
```

这说明：

- OpenCode 支持**全局配置**
- 也支持**项目级配置**
- 这是当前仓库里最明确说明“可以不全局”的平台

### 能确认到哪

可以确认：

- 当前仓库给出的主要安装叙事是“给 agent / 宿主工具安装”，不是“给某个 repo 安装”
- 至少 Codex、Gemini、Cursor、Claude Code 在当前仓库展示的安装入口都偏用户级
- OpenCode 明确支持 project-level 配置

### 不能确认到哪

不能直接从当前仓库证明：

- Cursor 或 Claude Code 是否存在一个官方的“只对某个工作区启用插件”的机制
- 如果宿主工具本身支持某种工作区级插件隔离，这个仓库里没有把它写成正式用法

---

## 三、平台矩阵：全局影响到底来自哪一层？

| 平台 | 安装层 | 会话层证据 | skills 发现方式 | 项目级缩小范围的证据 |
|------|--------|-----------|----------------|---------------------|
| **Cursor** | 用户级插件安装 | 有：`sessionStart -> session-start` | plugin 暴露 `skills/` | 仓库内无明确项目级插件模式证据 |
| **Claude Code** | 用户级插件安装 | 有：`SessionStart -> session-start` | 插件机制 + skill 使用文档 | 仓库内无明确项目级插件模式证据 |
| **Codex** | 用户级 clone + symlink | 无仓库内 session hook 证据 | native skill discovery | 可用 `AGENTS.md` 做行为覆盖，但不是项目级安装 |
| **OpenCode** | global 或 project-level plugin | 有：`system.transform` | `config` hook 注册 skills | **有明确 project-level 配置证据** |
| **Gemini CLI** | 用户级 extension | 有上下文装配证据：`GEMINI.md` | extension + `activate_skill` | 仓库里未明确写 project-only 扩展模式 |

```mermaid
flowchart TD
  installLayer[InstallLayer]
  bootstrapLayer[BootstrapLayer]
  skillLayer[SkillDiscovery]
  projectLayer[ProjectOverrides]

  installLayer --> cursor[Cursor]
  installLayer --> claude[ClaudeCode]
  installLayer --> codex[Codex]
  installLayer --> opencode[OpenCode]
  installLayer --> gemini[GeminiCLI]

  cursor --> bootstrapLayer
  claude --> bootstrapLayer
  opencode --> bootstrapLayer
  gemini --> bootstrapLayer
  codex --> skillLayer

  bootstrapLayer --> projectLayer
  skillLayer --> projectLayer
```

这张图表达的是：

- 所有平台都有安装层
- 不是所有平台都有同样强的会话注入层
- Codex 更明显依赖 skill discovery
- 最后都可以被项目级规则部分覆盖

---

## 四、逐平台看：到底会影响任意项目到什么程度？

下面按“源码证据 / 能确认 / 不能确认”来写。

### 1. Cursor

#### 源码证据

[.cursor-plugin/plugin.json](../../.cursor-plugin/plugin.json)：

```json
{
  "skills": "./skills/",
  "agents": "./agents/",
  "commands": "./commands/",
  "hooks": "./hooks/hooks-cursor.json"
}
```

[hooks/hooks-cursor.json](../../hooks/hooks-cursor.json)：

```json
{
  "hooks": {
    "sessionStart": [
      { "command": "./hooks/session-start" }
    ]
  }
}
```

[hooks/session-start](../../hooks/session-start)：

- 读取 `skills/using-superpowers/SKILL.md` 全文
- 输出 `additional_context`
- 包在 `<EXTREMELY_IMPORTANT>` 标签里

#### 能确认到哪

可以确认：

- Cursor 不是只“看见一堆 skills”
- 它还会加载 commands、agents、hooks
- 每个 `sessionStart` 都会执行 `session-start`
- 注入内容不是摘要，而是 `using-superpowers` 的全文

这意味着：**Cursor 上的影响不只是能力可用，还包括会话起点的上下文注入。**

#### 不能确认到哪

不能仅凭这个仓库确认：

- Cursor 是否支持一种官方的“只在某个项目启用 Superpowers 插件”的模式
- Cursor 对 `sessionStart` 的宿主级触发边界是否还有别的细节（这里只能确认它会调用这个 hook 文件）

---

### 2. Claude Code

#### 源码证据

[README.md](../../README.md) 给的是插件安装命令。  
[hooks/hooks.json](../../hooks/hooks.json)：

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

同一个 [hooks/session-start](../../hooks/session-start) 会在 Claude Code 分支下输出：

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "..."
  }
}
```

#### 能确认到哪

可以确认：

- Claude Code 是插件安装
- Claude Code 有 `SessionStart` hook
- 它会在 `startup|clear|compact` 时机运行 `session-start`
- 也会读取 `using-superpowers` 全文注入上下文

#### 不能确认到哪

不能仅凭当前仓库把 Claude Code 的插件资源发现机制说得和 Cursor 一样细。比如：

- `.claude-plugin/plugin.json` 并没有像 Cursor 那样显式列出 `skills` / `agents` / `commands`
- 所以这里只能说“Claude Code 插件会利用这套仓库资源”，不能把宿主内部发现细节说死

---

### 3. Codex

#### 源码证据

[docs/README.codex.md](../../docs/README.codex.md)：

```text
Codex has native skill discovery — it scans ~/.agents/skills/ at startup,
parses SKILL.md frontmatter, and loads skills on demand.
```

并且：

```text
~/.agents/skills/superpowers/ → ~/.codex/superpowers/skills/
```

#### 能确认到哪

可以确认：

- Codex 默认不是靠仓库内 hook 注入
- 它主要靠 `~/.agents/skills/` 做 native skill discovery
- skills 对所有 Codex 项目都变成“可发现能力”
- 触发条件主要是：提到 skill 名字、任务命中 `description`、或 `using-superpowers` 再引导它用别的 skill

#### 不能确认到哪

不能从当前仓库证明：

- Codex 会像 Cursor / Claude Code 一样，在每个新会话起点就注入整段 bootstrap 上下文

当前证据更支持：**Codex 是全局 skills 可用，但不是仓库内 hook 强注入。**

---

### 4. OpenCode

#### 源码证据

[docs/README.opencode.md](../../docs/README.opencode.md)：

```text
The plugin does two things:
1. Injects bootstrap context via the experimental.chat.system.transform hook
2. Registers the skills directory via the config hook
```

并且文档开头直接写：

```text
Add superpowers to the plugin array in your opencode.json (global or project-level)
```

#### 能确认到哪

可以确认：

- OpenCode 既有 bootstrap context 注入
- 又有 skills 注册
- 而且配置文件可以是全局或项目级

这意味着 OpenCode 是当前仓库里**证据最充分支持“可以不全局影响所有项目”的平台**。

#### 不能确认到哪

不能从当前仓库进一步确认：

- OpenCode 宿主是否还有更多粒度的作用域机制
- `system.transform` 的宿主调用时机细节是否始终完全一致

---

### 5. Gemini CLI

#### 源码证据

[gemini-extension.json](../../gemini-extension.json)：

```json
{
  "contextFileName": "GEMINI.md"
}
```

[GEMINI.md](../../GEMINI.md)：

```markdown
@./skills/using-superpowers/SKILL.md
@./skills/using-superpowers/references/gemini-tools.md
```

[skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md) 还明确写了：

```text
In Gemini CLI: Skills activate via the activate_skill tool.
Gemini loads skill metadata at session start and activates the full content on demand.
```

#### 能确认到哪

可以确认：

- Gemini 扩展会使用 `GEMINI.md`
- `GEMINI.md` 会把 `using-superpowers` 和工具映射带入上下文
- Gemini 有 `activate_skill` 这条平台适配路径

#### 不能确认到哪

不能从这个仓库单独证明：

- Gemini 扩展宿主对 `contextFileName` 的具体装配频率和生命周期细节

因此最稳妥的说法是：**Gemini 有明确的上下文装配证据，但不要把宿主行为细节说得超过仓库文档本身。**

---

## 五、对任意项目的影响，到底来自 plugin、hooks、skills 的哪一部分？

这是这个问题最容易混淆的点。

### 1. Plugin / extension

作用：**把 Superpowers 接进宿主工具。**

它解决的是：

- 宿主能不能看到 `skills/`
- 宿主能不能加载 hook
- 宿主能不能识别 commands / agents / context files

它本身不是具体工作流，但它决定了这套系统能不能进入 agent。

### 2. Hooks / bootstrap

作用：**在会话开头就把“先查 skill 再行动”的纪律注入进来。**

这层最能解释为什么有的平台“装上之后味儿很重”。

源码里最明确的证据是 [hooks/session-start](../../hooks/session-start)：

- 它读的是 `using-superpowers` 全文
- 不是一句简短提示
- 还包了 `<EXTREMELY_IMPORTANT>` 标签

### 3. Skills

作用：**提供具体规则，但按需激活。**

`using-superpowers` 的 frontmatter：

```yaml
name: using-superpowers
description: Use when starting any conversation - establishes how to find and use skills...
```

正文还有：

```text
If you think there is even a 1% chance a skill might apply...
YOU ABSOLUTELY MUST invoke the skill.
```

但请注意：

- skill 先被发现
- 再由任务命中决定是否加载正文

所以同样是“装了 Superpowers”：

- 有的平台是“能力可用 + bootstrap 已注入”
- 有的平台只是“能力可用”

---

## 六、用户今天就能怎么做，来把影响变成“受控影响”？

这一节只写仓库里已经有明确证据支持的控制杆。

### 控制杆 1：项目级规则文件覆盖默认行为

这是最明确、最稳妥、最推荐的方式。

[skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md)：

```text
1. User's explicit instructions (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests)
2. Superpowers skills
3. Default system prompt
```

也就是说，这些文件优先级高于 Superpowers：

- `CLAUDE.md`
- `AGENTS.md`
- `GEMINI.md`
- 当前对话里的直接要求

例如你可以直接在项目规则里声明：

- 不使用 TDD
- 不使用 git worktrees
- 改 spec / plan 路径
- 限制 agent 不改某些目录

所以：**不需要卸载 Superpowers，也可以让某个项目只吃到你允许的那部分。**

### 控制杆 2：项目级 skills（当前主证据以 OpenCode 为主）

当前仓库里，关于“项目级 skill 可以覆盖 Superpowers”的**最明确主证据**来自 OpenCode：

[docs/README.opencode.md](../../docs/README.opencode.md)：

```text
Create project-specific skills in `.opencode/skills/` within your project.
Skill Priority: Project skills > Personal skills > Superpowers skills
```

仓库里还有一份直接验证优先级的测试：

[tests/opencode/test-priority.sh](../../tests/opencode/test-priority.sh)

```text
Verifies that skills are resolved with correct priority: project > personal > superpowers
```

这意味着，至少对 OpenCode，可以确认：

- 你可以在 `.opencode/skills/` 放项目级 skill
- 它的优先级高于个人 skill 和 Superpowers skill
- 这种控制是“当前项目有效”，不是影响所有项目

对其他平台，当前仓库里的公开主证据没有把“项目级 skill 路径和优先级”写到同样明确的程度，所以这里不把它说死。

### 控制杆 3：OpenCode 的 project-level plugin 配置

这是当前仓库里最明确支持“从安装层面缩小范围”的平台能力。

[docs/README.opencode.md](../../docs/README.opencode.md)：

```text
opencode.json (global or project-level)
```

所以如果你的核心诉求是：

> 我有的项目想要 Superpowers，有的项目不想要。

那 OpenCode 是当前文档里最明确支持这件事的平台。

### 控制杆 4：宿主级关闭 / 不安装

这是常识层面，但也必须讲清楚：

如果某个平台的安装本来就是用户级插件或扩展，那你要想让它完全不影响所有项目，**最直接的手段仍然是宿主级禁用 / 卸载**。

当前仓库没有提供一个统一的“当前项目关闭 Superpowers”开关。

---

## 七、哪些事当前仓库做不到，必须改集成或 fork？

### 1. 没有统一的“影响强度开关”

当前仓库里没有一个官方配置项，能让用户直接选：

- 强注入
- 弱注入
- 只暴露 skills，不做 bootstrap

如果你想做到这种程度，只能改集成层。

### 2. Cursor / Claude Code / Gemini 没有仓库内明确的项目级“关闭插件”机制

从当前仓库文档能确认的，是：

- Cursor：用户级插件安装
- Claude Code：用户级插件安装
- Gemini：用户级 extension 安装

但仓库里**没有**给出一个正式的“只在某个项目禁用 Superpowers”的内建方案。

### 3. 想减弱 bootstrap 强度，必须改 `hooks/session-start` 或等价装配文件

如果你想把：

```text
完整 using-superpowers 全文注入
```

改成：

```text
只注入一句轻量提醒
```

那就不是普通使用，而是：

- fork 仓库
- 修改 [hooks/session-start](../../hooks/session-start)
- 或修改 [GEMINI.md](../../GEMINI.md) 的装配策略
- 或改 OpenCode 的 plugin 集成方式

也就是说：**这不是配置问题，是集成实现问题。**

---

## 八、给你的最稳妥结论

如果只按源码和当前仓库文档说，最稳妥的结论是：

1. **按当前仓库的安装方式看，Superpowers 不是“给每个项目单独装一次”，而是主要装在用户的 coding agent / 宿主工具层。**
2. **不同平台的“全局影响”深度不同，关键差别在有没有 bootstrap / hook / context 装配。**
3. **今天就能做的“受控影响”手段，最可靠的是项目级规则文件覆盖，其次是项目级 skill 覆盖，OpenCode 还额外支持 project-level plugin 配置。**
4. **如果你要的是更彻底的“只在某些项目启用、在另一些项目彻底轻量化”，Cursor / Claude Code / Gemini 这类平台在当前仓库里没有现成统一开关，通常需要宿主能力、禁用插件，或者 fork 改集成。**

---

## 九、一句话总结

```text
Superpowers 的“全局”，首先是安装层和能力层的全局；
是否进一步变成“每个项目一打开就被强烈影响”，
取决于平台有没有 bootstrap / hook / context 装配。

今天想把它变成“受控影响”，
最靠谱的办法不是脑补一个开关，
而是：项目级规则文件覆盖、项目级 skill 覆盖，
以及 OpenCode 的 project-level plugin 配置。
```

---

相关阅读：
- 根安装入口：[README.md](../../README.md)
- Cursor 集成：[../integration/02-cursor.md](../integration/02-cursor.md)
- Claude Code 集成：[../integration/03-claude-code.md](../integration/03-claude-code.md)
- Codex 集成：[../integration/04-codex.md](../integration/04-codex.md)
- OpenCode 集成：[../integration/05-opencode.md](../integration/05-opencode.md)
- Gemini CLI 集成：[../integration/06-gemini-cli.md](../integration/06-gemini-cli.md)
- 覆盖与可控性：[../beginner/03-controllability.md](../beginner/03-controllability.md)
- 项目级 / 个人级 skill 优先级：[../advanced/01-writing-skills.md](../advanced/01-writing-skills.md)
