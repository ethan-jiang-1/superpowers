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

## 六、Skills 全览：你有哪些武器

Superpowers 包含 14 个 skill，按用途分三组。你不需要记住它们的英文名，但了解它们的存在，有助于你理解「agent 在某个场景为什么会有那种行为」。

### 工作流主干（按七步顺序排列）

| Skill | 触发时机 | 做什么 |
|-------|---------|--------|
| `brainstorming` | 任何新功能、新需求、修改现有行为之前 | 逐步问问题 → 给 2-3 个方案 → 写 spec 文档 → 子 agent 评审 spec |
| `using-git-worktrees` | 开始实施计划之前 | 创建 git worktree（隔离工作区）→ 确认测试基线 |
| `writing-plans` | brainstorming 确认 spec 之后 | 把 spec 拆成每步 2-5 分钟的任务 → 写带 checkbox 的计划文件 |
| `executing-plans` | 有计划文件，平台不支持多 agent 或你想逐批审阅时 | 逐步执行 + 每批停下来等你确认 |
| `subagent-driven-development` | 有计划文件，平台支持多 agent，任务大部分独立时 | 每任务派独立子 agent → 两阶段评审 → 主 agent 汇总 |
| `test-driven-development` | 执行任何实施任务时（内置纪律，不需手动触发） | RED → GREEN → REFACTOR；先写测试才能写实现 |
| `requesting-code-review` | 每批任务完成后 | 派独立评审子 agent，按 spec 三级分类反馈 |
| `receiving-code-review` | 收到评审反馈时 | 先理解 → 验证 → 有序修复；允许有理由地推回不合理评审 |
| `finishing-a-development-branch` | 所有任务完成后 | 汇总测试状态 → 给出 merge/PR/保留/丢弃选项 → 清理 worktree |

### 两个"铁律"skill（随时自动激活）

| Skill | 触发时机 | 做什么 |
|-------|---------|--------|
| `systematic-debugging` | 遇到任何 bug、测试失败、意外行为 | 四阶段调查：先找根因，不得先改代码 |
| `verification-before-completion` | 即将宣称「完成」「测试通过」「bug 已修」之前 | 强制运行验证命令、看真实输出，再说话 |

### 元 skill（管理 skill 本身）

| Skill | 触发时机 | 做什么 |
|-------|---------|--------|
| `using-superpowers` | 每次会话开始（自动注入） | 建立「先查 skill，再行动」的纪律；优先级规则 |
| `writing-skills` | 需要创建新 skill 时 | TDD 方式写 skill：先跑无 skill 的失败基线，再写，再验证 |
| `dispatching-parallel-agents` | 需要并行分配多个独立任务时 | 定义子 agent 指令、上下文隔离、结果整合 |

> **总结规律**：你说「帮我加功能」→ brainstorming 接管；你说「这 bug 是怎么回事」→ systematic-debugging 接管；你说「执行计划」→ executing-plans 或 subagent-driven-development 接管；agent 准备说「完成了」→ verification-before-completion 拦截确认。

---

## 七、Superpowers 的设计哲学：为什么这么设计

理解这几条核心原则，有助于你在遇到「为什么 agent 这么做」时，自己推断出答案——而不是每次都要查文档。

### 1. Evidence over claims（证据先于断言）

Superpowers 里最重量级的一条原则。

**含义**：agent 说「测试通过」之前，**必须运行测试命令并展示真实输出**。说「bug 修了」之前，必须验证复现步骤不再触发 bug。不允许用「应该没问题了」「看起来是对的」来代替真实验证。

**为什么**：这条原则来自真实失败记录——agent 报告「已完成」但代码有未定义函数、功能未按 spec 实现。每一次虚假完成都浪费了比重做更多的时间，还破坏了信任。

**对你的实际含义**：agent 说「先跑一下测试确认」然后给你输出，不是在浪费时间，是在履行这条原则。

### 2. 先对齐，后实施（Align before build）

**含义**：brainstorming 阶段不是「聊天预热」，是**消除假设的工程步骤**。agent 在没有确认设计之前，不写一行实现代码。

**为什么**：「看起来简单的任务」是错误假设最集中的地方。「帮我加个搜索」背后可能是前端过滤、也可能是后端 API，做错一个要全部重来。

**对你的实际含义**：agent 问「这是前端过滤还是后端查询」不是在烦你，是在省你的时间。

### 3. 最小实现原则（YAGNI + 最少代码让测试通过）

**含义**：TDD 的 GREEN 阶段要求写**最少量的代码**让当前测试通过，不顺手加「以后可能用到的功能」。

**为什么**：「顺手加的功能」不受测试保护，一旦逻辑有误，没有测试告诉你哪里错了。更重要的是，它延长了每个任务的周期，导致计划失控。

**对你的实际含义**：如果你在计划里没写「加分页支持」，agent 不会在实现搜索时顺手加上。你可以后来单独加，届时有对应的测试保护。

### 4. 上下文隔离（子 agent 只知道被告知的事）

**含义**：每个子 agent 是全新启动的，它只知道主 agent 在指令里写的内容，不知道你们之前对话的任何细节。

**为什么**：这保证子 agent 不受「会话历史偏差」影响，每次评审或执行都是独立、新鲜的视角。代价是：你在对话里做的临时决定，需要显式同步到 spec 文件里，否则子 agent 不会知道。

**对你的实际含义**：spec 文件是真相的唯一来源。对话里的口头决定，养成习惯让 agent 同步更新 spec。

---

## 八、安装后第一次检查清单

完成安装后，用这个清单验证 Superpowers 已经正确接入你的工具：

```
□ 1. 打开 Cursor / Claude Code，开一个全新会话（不是继续旧对话）
□ 2. 说：「Tell me about your superpowers」
     预期：agent 列出可用 skill，能描述 brainstorming、TDD 等
     异常：agent 说不认识 superpowers → skills 没被正确加载，见 integration/README.md 排查清单

□ 3. 说：「帮我给项目加一个 hello world 函数」
     预期：agent 开始问问题（brainstorming 触发），而不是立刻写代码
     异常：agent 直接写代码 → brainstorming skill 没触发，检查插件是否已重启生效

□ 4. 说：「这里有个 bug：[随意描述一个问题]」
     预期：agent 按 systematic-debugging 流程，先问复现步骤、最近变更，不立刻猜改法
     异常：agent 立刻给出一个「可能是……」→ debugging skill 没触发

□ 5. 完成一小步代码后，说：「测试通过了，我们完成了」
     预期：agent 要求先运行测试命令，看真实输出后才确认
     异常：agent 直接说「好的，完成了」→ verification-before-completion skill 没触发
```

全部通过即为正常工作。如有失败，参考 [integration/README.md](../integration/README.md) 的排查清单。

---

## 九、初级常见疑问 FAQ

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
