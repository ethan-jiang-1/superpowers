# 初级：为什么要采纳 Superpowers + 第一次成功

阅读前请先完成安装，见仓库根目录 [README.md](../../README.md) 的 **Installation** 与 **Verify Installation**。本文不重复安装命令。

---

## 一、Superpowers 是什么：不是工具，是工作方式

Superpowers 不是一个 API 库，也不是一个新的 AI 模型。它是一套**安装在 coding agent 里的工作流纪律**：一批可组合的「skills」加上每次会话开始时的引导，让 agent 在开始做任何事之前，先对齐目标、出设计、再实施。

用一句话概括：**它把「会写代码的 AI」变成「会做软件的 AI」。**

这个区别比听起来更关键。一个会写代码的 AI，你说「帮我加个登录」，它立刻给你贴一段 Express 路由 + JWT 逻辑，然后问你「这样 OK 吗？」。它可能写的功能完全正确，但它没问过你：

- 这个项目已经有 session 管理了吗？
- 你想用邮箱还是 OAuth？
- 错误要怎么展示给用户？
- 有测试环境吗？

等你发现它的假设和你的需求不符，三十分钟的代码可能要全部推翻。

Superpowers 改变的是 agent 的**默认反应**：收到任务之后，先退一步。

---

## 二、价值主张：装上之后会发生什么变化

### 装上之前（默认 agent 行为）

你说：「帮我给用户列表加个搜索功能。」

Agent 立刻开始写代码。可能五分钟后给你一个 `filter()` 方案，也可能给你一个完整的后端 API。你不知道它选了哪条路，也不知道它为什么这样选。

### 装上之后（Superpowers agent 行为）

你说同样的话。

Agent 会先问几个问题（一次一个，不会一口气问七个）：
- 「搜索是前端过滤已加载数据，还是发请求到后端？」
- 「要支持模糊匹配吗，还是精确关键字？」
- 「这个列表现在有多大——几十条还是几万条？」

问完之后，它把理解到的设计分段展示给你确认，比如：

> **设计方案：前端实时过滤**  
> 在已加载的用户数组上用 `useMemo` 计算过滤结果，监听 input onChange。不增加 API 请求。适合当前数据量（< 200 条）。  
> 这部分看起来合理吗？

你确认之后，它才写出一个具体、可跟踪的实现计划，然后按计划实施，实施过程中测试先行。

这不是让 agent 变慢。这是把「花 30 分钟重做」的时间，换成「花 5 分钟对齐」。

---

## 三、第一次会话实录：你会看到什么

以下是一段真实场景的对话，展示安装 Superpowers 之后第一次用 Claude Code 或 Cursor 做一个新功能时，交互是什么感觉。

**场景**：你的项目是一个 Node.js + React 应用，你想加一个「导出 CSV」功能。

---

**你**：帮我给报表页面加一个导出 CSV 的按钮。

---

**Agent**：（先读了一下你的项目目录）

我先了解一下背景——报表数据现在是在前端已经加载好的，还是每次从后端拿？

---

**你**：前端已经加载好了，就是那个 `reportData` 数组。

---

**Agent**：明白了。`reportData` 的结构大概是什么样——有嵌套对象吗，还是比较平的一层？导出的时候如果有嵌套字段，要展开还是跳过？

---

**你**：是平的，就是用户名、金额、日期这几列。

---

**Agent**：好的。CSV 导出一般有两个方向：  
1. 纯前端生成：用 Blob + `<a>` 标签触发下载，不依赖后端。  
2. 后端生成：发请求，后端返回文件流。  

你的数据已经在前端，方案 1 更简单，没有额外的 API 调用。我推荐方案 1。有什么特别的要求，比如大文件或者权限控制，需要走方案 2 吗？

---

**你**：不需要，方案 1 就好。

---

**Agent**：明白了，我来整理一下设计：

**导出 CSV（前端方案）**  
- 在报表页面添加「导出 CSV」按钮  
- 点击时把 `reportData` 序列化成 CSV 字符串（第一行是表头）  
- 用 `Blob` + `URL.createObjectURL` 触发浏览器下载  
- 文件名带当前日期，例如 `report-2026-03-25.csv`  

这部分看起来合理吗？

---

**你**：合理。

---

**Agent**：好的，我来写实现计划，然后开始实现……

---

这就是「第一次成功」：**你没有收到一大段代码，你收到了一个对话**，然后在你理解并认可之后才开始实现。如果设计有偏差，你在这里就能发现，而不是等实现完了才调整。

---

## 四、Skills 是如何自动触发的

你不需要记住 14 个 skill 的英文名，也不需要手动启用它们。**Skills 自动匹配场景并激活。**

机制是这样的：

每个 skill 文件（`SKILL.md`）的开头有一个 `description` 字段，描述「在什么情况下应该用这个 skill」。比如：

```yaml
name: brainstorming
description: "You MUST use this before any creative work - creating features,
  building components, adding functionality, or modifying behavior."
```

Agent 在收到你的消息后，**在回应你之前**，先检查所有可用的 skill 描述，判断哪个（或哪几个）与当前任务匹配。如果匹配，它就加载并遵循那个 skill。

关键原则是：**即使只有 1% 的概率某个 skill 适用，也必须检查。** 这不是建议，是硬规则（来自 `using-superpowers` 这个引导 skill）。这保证了 agent 不会因为「看起来很简单」就跳过流程。

实际体验上，这意味着：
- 你说「帮我加个功能」→ brainstorming skill 自动激活，agent 开始问问题
- 你说「这个 bug 怎么回事」→ systematic-debugging skill 激活，agent 系统排查而不是猜改
- 你说「写个测试」→ test-driven-development skill 激活，强制红-绿-重构顺序

你不用做任何事。只需用自然语言说你想做什么，剩下的 agent 自己查 skill。

---

## 五、可控性：你说了算，不是 Superpowers

在正式使用之前，有一个重要认识：**Superpowers 的所有流程都可以被用户指令覆盖。**

优先级从高到低：

1. **你的显式规则**（`CLAUDE.md`、`GEMINI.md`、`AGENTS.md`，或直接在对话里说）
2. Superpowers skills
3. Agent 的默认系统行为

这意味着，如果某个流程对你的项目不合适，你不用卸载或修改 Superpowers，只需在你的项目配置文件里说明即可。

以下是三个常见场景：

---

**场景 A：你的团队不使用 TDD，或遗留代码没有测试基础**

在项目根目录的 `CLAUDE.md`（Cursor 用）或 `AGENTS.md`（Codex 用）里加一行：

```markdown
## Testing
We do not use test-driven development. Write implementation code first, add tests after if applicable.
```

Agent 看到这条规则，会跳过 TDD 的强制红-绿-重构，按你的方式工作。

---

**场景 B：你想快速改一个小 bug，不想进入完整的 brainstorming 流程**

直接在对话里说：

> 「这是个很小的拼写错误修复，跳过设计讨论，直接改。」

Agent 会遵从你的直接指令，不触发 brainstorming。

---

**场景 C：你的项目有特定的文件命名规范或 commit 格式**

在 `CLAUDE.md` 里写：

```markdown
## Conventions
- Design docs go in `internal/specs/`, not `docs/superpowers/specs/`
- Commit messages must start with a Jira ticket ID, e.g. `PROJ-123: ...`
```

Agent 会用你的规范，覆盖 Superpowers 的默认路径和格式。

---

## 六、初级常见疑问 FAQ

**Q1：装上 Superpowers 之后，agent 是不是变慢了，什么都要先讨论？**

对于「小改」（一行 bug fix、改个变量名），brainstorming 的问题会很短，甚至 agent 判断不需要澄清就直接给方案。Superpowers 的设计文档里明确说：「设计可以短到只有几句话（对于真正简单的项目），但必须展示并得到确认。」对于真正简单的事情，开销很小。

**Q2：我每次说话 agent 都会触发 skill 吗？会不会很烦？**

不会每条消息都有明显感知。Skill 检查发生在 agent 内部，触发后 agent 会简单说一句「Using [skill] to [purpose]」，然后按流程行事。你不会看到 skill 文件内容，也不会有额外的对话轮次，除非 skill 本身要求问你问题（比如 brainstorming）。

**Q3：如果我已经有一份 `CLAUDE.md`，Superpowers 会不会覆盖我写的规则？**

不会。优先级明确：你的 `CLAUDE.md` > Superpowers skills。如果你的规则和某个 skill 冲突，agent 遵从你的规则。

**Q4：Superpowers 支持哪些 coding agent？**

Cursor、Claude Code、Codex（OpenAI）、OpenCode、Gemini CLI。各平台的安装方式不同，见根目录 [README.md](../../README.md) 的 Installation 节。各平台的挂接原理见 [integration/README.md](../integration/README.md)。

**Q5：skills 会更新吗？我需要手动维护吗？**

技能库随仓库更新。在 Cursor 和 Claude Code 里，通过插件更新命令即可（`/plugin update superpowers`）。Codex 用户在 clone 目录里 `git pull` 即可，通过 symlink 即时生效。

**Q6：我能不能只用某几个 skill，不用全套流程？**

可以。每个 skill 是独立的，触发条件是场景匹配。如果你的工作流不涉及某类任务，对应 skill 就不会被触发。你也可以在 `AGENTS.md` 里明确禁用某个 skill 的流程。

**Q7：brainstorming 之后一定要用 Superpowers 的计划格式吗？**

不一定。如果你的团队有固定的 ticket 格式或已有项目管理工具，你可以在 `CLAUDE.md` 里指定「计划输出到 Jira 而不是本地文件」等规则，agent 会适应。

**Q8：我在 Cursor 里装了 Superpowers，在 Claude Code 里还需要再装一次吗？**

是的，两个工具各自有独立的插件系统，需要分别安装。不过 skills 内容相同，只是挂接方式不同（见 [integration/README.md](../integration/README.md)）。

---

## 下一步

- 日常交付与七步工作流：[中级](../intermediate/README.md)
- 扩展与治理：[高级](../advanced/README.md)
- 各工具如何挂入 + 不止是 skills：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
