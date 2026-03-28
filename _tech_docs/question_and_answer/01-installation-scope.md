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

这个问题必须分 **plugin / hooks / skills** 三部分看。

### 1. Plugin 的影响有多大？

**很大，但主要是“让能力变得可用”，不是直接改项目。**

#### Cursor

`plugin.json` 里直接声明了 4 类资源：

```json
{
  "skills": "./skills/",
  "agents": "./agents/",
  "commands": "./commands/",
  "hooks": "./hooks/hooks-cursor.json"
}
```

这意味着一旦你在 Cursor 里安装插件：

- 所有核心 skills 都被 Cursor 看见
- agents 定义可用
- commands 可用
- hooks 会在每次新会话时执行

**影响强度：很强。**  
因为它不是只“把一堆 markdown 放那儿”，而是把 skills、commands、agents、hooks 整套都接进 Cursor 的插件协议里。

#### Claude Code

Claude Code 也是插件级安装，虽然 `plugin.json` 看起来更短，但 hooks 另有单独配置文件 `hooks/hooks.json`。

**影响强度：很强。**  
它和 Cursor 一样，会把会话级上下文注入进来，不只是“技能可发现”。

#### Codex

Codex 没有这种插件协议。它的安装就是：

```bash
git clone https://github.com/obra/superpowers.git ~/.codex/superpowers
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers
```

所以对 Codex 来说，**plugin 级影响几乎没有**，因为根本不是 plugin 机制，而是**skills discovery**。

**影响强度：中等。**  
它让 skills 对所有项目都可见，但不会像 Cursor / Claude Code 那样，在每个新会话里强制注入整段纪律。

#### OpenCode

OpenCode 的插件做两件事：

1. 通过 `config` hook 注册 skills 目录
2. 通过 `experimental.chat.system.transform` 注入 bootstrap context

**影响强度：很强。**  
因为它既注册技能，又在会话层改系统上下文。

#### Gemini CLI

Gemini 用扩展系统 + `GEMINI.md`。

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

这等于每次会话默认带上 `using-superpowers`。

**影响强度：强。**  
虽然不是 bash hook，但效果上很接近“开局先注入纪律”。

---

### 2. Hooks 的影响有多大？

**Hooks 才是“为什么装完以后，任何项目一打开都感觉 agent 变了”的关键。**

很多人会误以为 Superpowers 的核心是 skills。其实对 Claude Code / Cursor / OpenCode 来说，**真正让它“渗入”宿主行为的，是 hooks / bootstrap 注入。**

#### Cursor 的 hook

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

意味着：**每个新会话**都跑 `hooks/session-start`。

而 `session-start` 做的事非常重：

1. 读取 `skills/using-superpowers/SKILL.md` 全文
2. 包进 `<EXTREMELY_IMPORTANT> ... </EXTREMELY_IMPORTANT>`
3. 输出成 `additional_context`
4. 注入会话

这不是“提示一下而已”，而是把一整份“先查 skill、即使 1% 可能性也要用 skill”的纪律塞进了系统上下文。

#### Claude Code 的 hook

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

比 Cursor 更强一点，因为它不止在 startup 触发，还会在：

- `clear`
- `compact`

重新注入。

也就是说，**即使上下文被清空 / 压缩，Superpowers 的纪律也会再次灌进去。**

#### OpenCode 的 hook

OpenCode 文档直接写了：

1. `experimental.chat.system.transform` 注入 bootstrap context
2. `config` hook 注册 skills 目录

这说明它也是**显著改变每个会话的起始状态**。

#### Codex 的 hook

**没有。**

这就是 Codex 和其他平台最本质的区别：

- Cursor / Claude Code / OpenCode / Gemini：会话一开始就“被 Superpowers 化”
- Codex：只是“知道有这堆 skills 可用”，但不会在每个项目的每个新会话里都强制灌入整份纪律

所以你如果问：

> 哪个平台的“全局影响”最强？

答案其实是：

> **有 hook / bootstrap 注入的平台最强。**

---

### 3. Skills 的影响有多大？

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

所以对任意项目来说：

- **能力层**：所有项目都带着这些 skills
- **行为层**：不一定所有 skill 都会激活

这也是为什么你有时会感觉：

> “它已经全局安装了，可不同项目里表现好像又不完全一样。”

因为项目类型、任务描述、平台机制不同，导致 skill 激活深度不一样。

---

## 四、不同平台，“全局影响力”到底差多大？

这是最值得记住的一张表。

| 平台 | 安装是否用户级 | 会话是否被自动注入 | skills 是否全局可用 | 对任意项目的默认影响强度 |
|------|---------------|------------------|-------------------|----------------------|
| **Cursor** | 是 | 是，`sessionStart` | 是 | **很强** |
| **Claude Code** | 是 | 是，`SessionStart` + `clear/compact` 重新注入 | 是 | **很强** |
| **OpenCode** | 通常是 | 是，`system.transform` | 是 | **很强** |
| **Gemini CLI** | 是 | 是，`GEMINI.md` 静态装配 | 是 | **强** |
| **Codex** | 是 | 否 | 是 | **中等** |

### 怎么理解“很强 / 中等”？

#### 很强

意思不是“它会乱改你的项目”，而是：

- 你一开新会话，它就已经在系统层面改写了 agent 的起始行为
- 即使你没主动提 skill，它也更容易先走 Superpowers 流程
- 所有项目都会明显感觉到“这个 agent 变了”

#### 中等

意思是：

- 能力已经装上了，skills 也都在
- 但 agent 没有被强行 bootstrap
- 触发更依赖任务描述、项目里的 `AGENTS.md`、以及你有没有明确提到 workflow

这就是 Codex 常让人觉得“也安装了，但味儿没那么浓”的原因。

---

## 五、对“任何一个启动的项目”，到底有哪些默认影响？

把它按你真正关心的角度展开：

### 影响 1：项目一打开，agent 会不会默认更守纪律？

- **Cursor / Claude Code / OpenCode / Gemini**：会，明显会
- **Codex**：不一定，需要任务触发或 `AGENTS.md` 补一层

### 影响 2：会不会自动改项目文件？

**不会。**

安装本身不改你的业务代码，不往每个项目里自动写配置文件。

真正会改项目的是后续工作流里的行为，例如：

- 创建 `CLAUDE.md` / `AGENTS.md`（如果你要求）
- 创建 spec / plan 文档
- 创建 `.worktrees/`

这些不是安装动作，而是你开始使用 workflow 后的执行动作。

### 影响 3：会不会自动影响所有项目的“开发方式”？

**会。**

只要这个项目里启动的是你已安装 Superpowers 的 agent，会倾向于：

- 先 brainstorming
- 先 plan
- 先测试后写代码
- 走 review

也就是说，它**不一定自动改文件，但会显著改变 agent 处理任务的方法论。**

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

**可以，但目前不是一个官方的单一开关，而是通过不同层级的配置来实现。**

你可以把它理解成两种使用策略：

### 模式 A：完全影响

目标是：

> 只要我打开 agent，几乎所有项目、所有新会话都默认进入 Superpowers 的工作方式。

这种模式的典型特征：

- 安装在**用户级 / 工具级**
- 保留 **plugin + hooks/bootstrap**
- 不主动在项目里写很多“放宽限制”的 `CLAUDE.md` / `AGENTS.md`
- 让 `using-superpowers` 保持默认强度

适合：

- 你已经决定长期用 Superpowers 作为默认开发方式
- 你希望 agent 一上来就更“守纪律”
- 你不想每个项目单独提醒它走 brainstorming / TDD / review

**最接近“完全影响”的平台**：

| 平台 | 原因 |
|------|------|
| Claude Code | `SessionStart` 在 `startup|clear|compact` 都会注入 |
| Cursor | 每个新会话执行 `session-start`，自动注入 `using-superpowers` 全文 |
| OpenCode | `system.transform` 让每次会话都带 bootstrap |
| Gemini CLI | `GEMINI.md` 把 `using-superpowers` 静态装配进上下文 |

这些平台都更接近：

> “只要我开新会话，就先按 Superpowers 的脑回路来。”

---

### 模式 B：受控影响

目标是：

> Superpowers 仍然装着，但我希望它是“可用能力”，不是“默认全面接管”。

这也是完全可行的，但方式要分平台。

#### 方式 1：用项目级 `CLAUDE.md` / `AGENTS.md` 限制默认行为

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

这等于把“默认全面接管”改成“在这个项目里受控介入”。

#### 方式 2：选“弱注入”的平台

如果你本来就不想让 Superpowers 太强势，**Codex** 其实天然更接近受控模式。

原因：

- Codex 安装主要是 skills discovery
- 没有 `session-start` 这类强 bootstrap
- 技能是“全局可用”，但不是“每次会话强制灌输”

所以 Codex 更像：

> “我把这套能力装上了，但它只有在命中任务时才出来。”

这天然比 Cursor / Claude Code 更温和。

#### 方式 3：把安装范围缩到项目级（仅部分平台可行）

这个是你最想问的控制方式之一：  
能不能不是“全局影响所有项目”，而是“只影响某些项目”？

答案是：

- **OpenCode：可以。** 文档明确写了 `opencode.json` 可以是 **global or project-level**
- **项目级 skills：可以。** 例如 `.claude/skills/`、`.opencode/skills/`
- **Cursor / Claude Code 市场插件：默认是用户级插件，不是天然项目级**

所以如果你真的很在意“只让某些 repo 吃到 Superpowers”，OpenCode 这类支持项目级插件声明的平台更适合做精细控制。

#### 方式 4：改 bootstrap 强度（高级）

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

这就把“强纪律注入”改成“弱能力提醒”。

但这已经不是普通使用，而是定制发行版 / fork 策略了。

---

## 九、如果真的要设计成“用户可选强度”，最合理的层级是什么？

如果从产品设计角度看，我会把“影响强度”拆成 3 档：

### 档位 1：强接管（Full Mode）

特征：

- hooks / bootstrap 开启
- `using-superpowers` 全文注入
- 默认严格走 brainstorming / TDD / review

适合：想把 Superpowers 当“默认操作系统”的用户

### 档位 2：受控默认（Controlled Mode）

特征：

- skills 仍然全局安装
- 允许 bootstrap，但项目级 `CLAUDE.md` 明确限制边界
- 只对中大型任务强制执行完整工作流

适合：大多数真实团队

### 档位 3：仅能力模式（Skills-Only Mode）

特征：

- 只安装 / 暴露 skills
- 不做会话级强注入
- 靠任务描述或显式调用触发

适合：希望 agent 主要按原生风格工作，只在需要时调用 Superpowers 的用户

从当前仓库的实现来看：

| 模式 | 当前最接近的实现 |
|------|----------------|
| Full Mode | Cursor / Claude Code / OpenCode / Gemini 默认安装 |
| Controlled Mode | 默认安装 + 项目级 `CLAUDE.md` / `AGENTS.md` 限制 |
| Skills-Only Mode | Codex 默认安装最接近；或 fork 后去掉 hooks/bootstrap |

---

## 十、给你的直接建议

如果你的目标不是“要不要装”，而是“装完后我想自己控制它渗透多深”，那最实用的建议是：

### 如果你想强影响

- 选 Cursor / Claude Code / OpenCode / Gemini
- 保持默认 bootstrap
- 少写限制性 `CLAUDE.md`

### 如果你想受控影响

- 仍然安装 Superpowers
- 但在每个项目写一份短小、明确的 `CLAUDE.md` / `AGENTS.md`
- 把哪些任务必须走完整 workflow、哪些任务可以放松写清楚

### 如果你想尽量轻影响

- 优先用 Codex 这种“skills discovery 为主”的平台
- 或者 fork 掉 session-start/bootstrap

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
