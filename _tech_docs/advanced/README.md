# 高级：改造、扩展与治理

**听众**：需要把 Superpowers 融入组织流程的工程师或工程效能团队；想上游贡献的开发者。  
**目标**：能写自定义 skill、使用并行子 agent 模式、在组织内统一治理配置、理解如何 fork 或内网化。

**各宿主的挂入机制（hooks、symlink、OpenCode transform 等）**：[integration/README.md](../integration/README.md)。

---

## 一、写一个 Skill：从零到可用

### 什么时候该写新 skill？

Skill 是「可复用的流程或技术的参考文档」。写新 skill 的判断依据：

- 这个技巧对你来说**不是显而易见**的，你花时间才搞清楚
- 你**会在多个项目里重复用到**它
- 它**可以泛化**，不是某个项目的特定约定（特定约定放 `CLAUDE.md`）

**不该写 skill 的情况**：
- 一次性解决方案
- 标准做法，文档很多
- 可以用代码自动化的约束（比如 lint 规则）
- 项目级的特定约定（放 `AGENTS.md` / `CLAUDE.md` 即可）

### Skill 文件结构

```
skills/
  your-skill-name/
    SKILL.md              ← 主文件（必须）
    supporting-file.md    ← 可选，重量级参考资料或可复用模板
```

所有 skill 平铺在一个命名空间下，不要嵌套子目录。

### SKILL.md 格式

一个最小可用的 skill 长这样：

```markdown
---
name: always-validate-input-first
description: Use when implementing any function or method that accepts user input or external data, before writing the function body
---

# 输入前置校验

## 概述

函数收到不可信输入时，在做任何业务逻辑之前先做校验。未校验的输入是最常见的 bug 来源之一。

## 核心规则

在函数开头校验所有参数：
- 类型是否符合预期
- 必填字段是否存在
- 值是否在合法范围内

校验失败立即返回明确的错误，不进入后续逻辑。

## 示例

**❌ 不好：假设输入合法**
```typescript
function calculateDiscount(price: number, rate: number) {
  return price * rate;  // 如果 rate 是 NaN 或负数，结果无意义
}
```

**✅ 好：先校验**
```typescript
function calculateDiscount(price: number, rate: number) {
  if (typeof price !== 'number' || price < 0) {
    throw new Error('price must be a non-negative number');
  }
  if (typeof rate !== 'number' || rate < 0 || rate > 1) {
    throw new Error('rate must be a number between 0 and 1');
  }
  return price * rate;
}
```

## 常见疏忽

- 信任「应该是数字」的参数而不检查类型
- 不检查可选参数是否存在就直接用
- 校验了类型但没检查边界值（负数、空字符串、零值）
```

### Frontmatter 的关键规则

`description` 字段是**触发条件**，不是功能描述：

```yaml
# ❌ 错误：描述了 skill 的流程
description: Validates input by checking type, range, and required fields before processing

# ✅ 正确：描述触发条件（什么情况下该用这个 skill）
description: Use when implementing any function that accepts user input or external data, before writing the function body
```

**为什么这很重要**：Agent 读 `description` 来判断「我现在该调用这个 skill 吗」。如果 description 总结了 skill 的流程，agent 可能直接按 description 行事而不去读完整的 skill 文件，导致它只遵循了你写下的摘要，而不是完整的规则。触发条件描述（Use when...）才能让 agent 在正确时机加载完整 skill。

其他约束：
- `name` 只能用字母、数字和连字符，不能有括号或特殊字符
- frontmatter 总长度不超过 1024 字符
- `description` 第三人称（它会被注入系统提示词）

### 用 TDD 验证你的 Skill

写完 skill 不等于 skill 有效。验证方式（来自 `writing-skills` skill 的核心原则）：

**RED**：先让一个子 agent **在没有你的新 skill** 的情况下处理一个应该触发该 skill 的场景，观察它是否违反了你要解决的问题。把它具体的违规表现记录下来。

**GREEN**：让子 agent 在**有你的新 skill** 的情况下处理同一个场景，观察它是否遵循了 skill 的要求。

**REFACTOR**：如果子 agent 找到了「绕过」你规则的合理化方式（它仍然违规，但理由听起来合理），你就发现了 skill 里的漏洞，把漏洞补上，再验证一遍。

关键原则：**如果你没有看到 agent 在没有 skill 的情况下违规，你不知道这个 skill 是否在解决真实的问题。**

### 个人 Skill 存放位置

- **Claude Code**：`~/.claude/skills/your-skill-name/SKILL.md`
- **Codex**：`~/.agents/skills/your-skill-name/SKILL.md`
- **OpenCode**：`~/.config/opencode/skills/your-skill-name/SKILL.md`

项目级 skill（只在这个仓库里使用）：
- **Claude Code / Cursor**：`.claude/skills/your-skill-name/SKILL.md`（项目根目录下）
- **OpenCode**：`.opencode/skills/your-skill-name/SKILL.md`

优先级：**项目 skill > 个人 skill > Superpowers 核心 skill**。

---

## 二、并行子 Agent：适用模式与边界

### 什么时候并行是对的

**核心判断**：两个任务之间是否有**状态依赖**？

- Task A 完成之后，Task B 的做法会改变吗？→ **不能并行**（有依赖）
- Task A 和 Task B 各自改不同的文件，互不影响？→ **可以并行**

实际场景中，适合并行的典型情况：
- 3 个不同测试文件各自失败，根因不同 → 每个派一个调试 agent
- 给 4 个独立的 service 各写文档 → 并行处理
- 同时修复两个不相关模块的 lint 报错 → 并行
- 做研究：同时调查两个不同的技术选型 → 并行

**不能并行的情况**：
- Task B 需要 Task A 的输出作为输入
- 两个任务会写同一个文件
- 任务之间有共享状态（比如同一个数据库 migration 文件）
- 一个任务可能揭示另一个任务的前提假设是错的

### 上下文隔离：子 agent 只知道你告诉它的

每个子 agent 是全新启动的，**它不知道你们对话里发生了什么**。这是设计，不是缺陷。

好处：子 agent 不受之前会话里错误决定的影响，注意力高度集中在被分配的任务上。

代价：你需要**精确构建它的指令**。一个写得好的子 agent 指令包含：
- **具体目标**：做什么、不做什么（范围边界）
- **必要上下文**：相关文件路径、相关接口定义、约束条件
- **预期输出**：完成后返回什么格式的汇报

一个写得差的子 agent 指令（缺少上下文）会导致子 agent 在边界模糊的地方做出错误的假设，而它不会告诉你它的假设是什么——它只会给你一个结果。

### 汇总子 agent 结果时要检查什么

并行子 agent 返回结果后，主 agent（或你）需要：

1. **确认没有冲突**：两个子 agent 是否都修改了某个共享文件？
2. **验证各自的输出**：运行测试，确认各自的修改是正确的
3. **整合**：如果子 agent 的修改需要一起工作，确认集成后仍然有效

---

## 三、团队治理：统一组织内的 Superpowers 用法

### 最小治理配置

一个使用 Superpowers 的团队，最少需要明确三件事：

**1. 哪些 Superpowers 默认行为需要覆盖**

在项目根目录的 `AGENTS.md`（Codex）或 `CLAUDE.md`（Cursor / Claude Code）里写明：

```markdown
## Superpowers 配置

### 测试框架
我们使用 Jest + React Testing Library。TDD 规则全部适用。

### Spec 文档位置
设计文档存到 `internal/specs/` 而不是 `docs/superpowers/specs/`。

### 计划文档位置
实现计划存到 `internal/plans/` 而不是 `docs/superpowers/plans/`。

### Commit 格式
所有 commit 必须以 Jira ticket ID 开头：`PROJ-123: feat: add ...`

### 禁用的流程
我们不使用 git worktrees（CI 环境限制）。跳过 using-git-worktrees 步骤，直接在当前分支工作。
```

**2. 哪些额外约定需要 agent 知道**

代码审查标准、命名规范、特定 API 的使用限制等，也可以写进 `AGENTS.md`：

```markdown
## 代码规范

- 所有公共函数必须有 JSDoc 注释
- 禁止直接调用 `process.env`，只能通过 `src/config.ts` 访问环境变量
- 数据库查询只能在 `src/repositories/` 目录下写
```

**3. 是否需要团队级自定义 skill**

如果你们团队有特定的技术栈或流程（比如专用的部署脚本、特定的错误处理模式），可以写成团队 skill，放在一个内部 git 仓库里，通过 symlink 或 git submodule 分发给所有人。

### 分发团队级 Skill

**方案 A：Git Submodule（推荐用于需要版本控制的场景）**

```bash
# 在每个项目里
git submodule add https://your-internal-git/team-skills .team-skills
```

然后在 `CLAUDE.md` 里告诉 agent：
```markdown
## 额外技能
项目内的 `.team-skills/` 目录包含团队级技能，在相关场景下请加载使用。
```

**方案 B：Symlink 到共享目录（推荐用于单台机器或同一环境）**

```bash
# 把团队 skill 克隆到统一位置
git clone https://your-internal-git/team-skills ~/.team-skills

# 链接到 agent 的 skill 发现路径
ln -s ~/.team-skills/skills ~/.agents/skills/team-skills  # Codex
ln -s ~/.team-skills/skills ~/.claude/skills/team-skills  # Claude Code
```

更新时：
```bash
cd ~/.team-skills && git pull
```

### 在 Code Review 流程里要求「对照 plan」

Superpowers 的评审 agent 会对照 spec 审查代码。如果你的团队 PR 评审也想要求「功能是否符合已批准的设计文档」，可以在 `AGENTS.md` 里加：

```markdown
## Code Review 要求
在提交 PR 之前，必须确认：
1. `internal/specs/` 里有对应的设计文档
2. 实现与设计文档一致
3. 设计文档里有的成功标准都已验证

PR 描述里必须包含指向设计文档的链接。
```

---

## 四、Fork 与内网化

这一节面向：需要把 Superpowers 托管在内部基础设施上的组织（例如不能访问 github.com 的环境）。

### 需要修改哪些文件

从 github.com/obra/superpowers fork 之后，以下文件可能需要调整：

| 文件 | 需要改什么 |
|------|-----------|
| `.claude-plugin/plugin.json` | `homepage`、`repository` 字段改成内部 URL |
| `.cursor-plugin/plugin.json` | 同上 |
| `.codex/INSTALL.md` | clone 命令改为内部 git 仓库 URL |
| `.opencode/INSTALL.md` | plugin 声明里的 git URL 改为内部 URL |
| `gemini-extension.json` | `name` 字段可保留或改成内部名字 |

技能内容（`skills/` 目录）本身不依赖任何外部服务，无需修改。

### 验证 fork 后 skills 仍然能被发现

每个平台的验证方式不同：

**Claude Code / Cursor**：安装 fork 后的插件，开一个新会话，说「Tell me about your superpowers」。如果 agent 能描述 skills 列表，说明 `using-superpowers` skill 被正确注入了。

**Codex**：

```bash
ls -la ~/.agents/skills/superpowers/
```

应该看到 symlink 指向你内部克隆的 `skills/` 目录。然后：

```bash
# 让 Codex 列出 skills
codex "list your available superpowers skills"
```

**OpenCode**：重启 OpenCode，在 `opencode.json` 里的 plugin URL 改成内部地址，观察启动时是否有「installing plugin」日志。

### 内部版本更新策略

上游会持续更新。维护内部 fork 时，推荐做法：

1. **定期从上游 rebase** 或 cherry-pick 你关心的更新（而不是完整 merge，因为你可能有自己的修改）
2. **打 tag 发布内部版本**（`v5.0.5-internal`），让各项目 pin 到稳定版本
3. **用 CI 验证**：每次更新后跑一次集成测试（让 agent 执行一个小任务），确认 skills 正常工作

---

## 五、Skill Token 效率：写得小才加载得快

每个 SKILL.md 是共享上下文窗口的一部分。写 skill 时有一个常被忽视的性能问题：**skill 越大，每次它被加载时消耗的 token 就越多**，挤压对话历史和其他 skill 的空间。

### 加载时机：只有元数据是始终在线的

关键事实（来自 Anthropic 官方 skill 最佳实践）：

- **启动时**：只预加载所有 skill 的 `name` 和 `description` 元数据（`SKILL.md` 的 frontmatter）
- **按需时**：当 agent 判断某 skill 匹配当前任务，才读取 `SKILL.md` 正文
- **更按需**：`SKILL.md` 里通过链接引用的附属文件（`supporting-file.md`），只有 agent 显式需要时才读

这意味着：
- **description 写得好** = skill 被正确发现，成本极低（只是元数据）
- **description 写得差** = 该触发的 skill 触发不了，或错误的 skill 被触发
- **SKILL.md 正文精简** = 每次加载消耗的 token 少，留更多空间给对话

### 精简原则

**默认假设：agent 已经很聪明了。**

只写 agent **不能从通用知识推断出来的**内容。每段话问自己：「agent 真的需要这个解释吗？它不知道这个吗？」

**好的例子（～50 tokens）**：

```markdown
## 输入校验

校验所有参数：类型、必填、范围。失败立即抛出明确错误，不进入业务逻辑。
```

**差的例子（～150 tokens）**：

```markdown
## 输入校验

在软件开发中，输入校验是一个非常重要的实践。当函数接收参数时，我们需要
确保这些参数是有效的。有效的参数是指类型正确、值在合理范围内的参数……
```

后者解释了 agent 早就知道的事，浪费了 100 个 token，每次这个 skill 被加载就浪费一次。

### 什么内容适合拆成附属文件

当 SKILL.md 里有重量级参考材料时（API 文档、100 行以上的代码样本、可复用模板），应该拆成独立文件，在 SKILL.md 里用相对路径引用：

```markdown
## 参考

完整 API 参数见 [./api-reference.md](./api-reference.md)（仅在需要具体参数时读取）。
```

这样 api-reference.md 只有在 agent 真正需要那些参数时才会被加载，不会每次 skill 激活都加载。

### CSO（Claude Search Optimization）：让你的 skill 被正确发现

`description` 字段是 skill 的「搜索引擎」。它的唯一职责是告诉 agent：**我现在该加载这个 skill 吗？**

**最重要的规则（来自实测发现）**：

> **description 只写触发条件，不写 skill 的流程或做什么。**

原因：测试显示，如果 description 总结了 skill 的工作流（比如「执行计划时派子 agent，每任务完成后做代码评审」），agent 会**按 description 行事而不读完整 skill 文件**。结果是它只做了 description 描述的简化版，跳过了 SKILL.md 里更精确的规则（比如「两个评审 agent」变成了「一个评审」）。

```yaml
# ❌ 错：总结了流程，agent 可能按摘要行事而不读完整 skill
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 错：过多流程细节
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 对：只有触发条件，不描述流程
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 对：触发条件 + 范围，不涉及怎么做
description: Use when implementing any feature or bugfix, before writing implementation code
```

**还要注意**：

- 第三人称（description 会被注入系统提示）
- 技术中立（除非 skill 本身就是平台相关的）
- 描述的是**症状和情境**，而不是 skill 的名字或方法

---

## 六、Anthropic 官方最佳实践 + 向上游贡献

### 官方文档资源

仓库里自带了一份从 Anthropic 官方文档提取的 skill 写作最佳实践：

```
skills/writing-skills/anthropic-best-practices.md
```

这份文件覆盖了：

- **适当的自由度**（text instructions vs structured steps vs code）：什么时候让 agent 自由发挥，什么时候用精确步骤约束它
- **测试 skill 的方法**：`testing-skills-with-subagents.md` 里有具体的子 agent 测试方法
- **说服力原则**：`persuasion-principles.md` 里有让 agent 更可能遵循规则的写法模式

在写自定义 skill 时，建议先读这三个附属文件再动手。

### 向上游贡献

如果你写了一个对 Superpowers 社区有价值的 skill（满足「对我来说不是显而易见的 + 可以跨项目复用 + 可以泛化」），可以考虑 PR 给上游仓库。

**贡献前的自检清单**：

```
□ 这个 skill 解决的问题，是 agent 在没有 skill 时会犯的真实错误吗？
  （用 writing-skills skill 的 RED 阶段验证：先跑无 skill 的基线）

□ description 只写触发条件，不写流程？

□ SKILL.md 正文没有解释 agent 早就知道的常识？

□ 如果有重量级参考材料，是否已拆成附属文件？

□ name 只用字母、数字、连字符？frontmatter 不超过 1024 字符？

□ 在你的实际项目里用过至少一次，确认它有效？
```

**贡献流程**（上游使用 Superpowers 自己的七步工作流）：

1. Fork [github.com/obra/superpowers](https://github.com/obra/superpowers)
2. 在 fork 上走完整的 brainstorming → worktree → plan → 实施 → review 流程
3. PR 描述里说明：这个 skill 解决了什么问题、基线验证（没有 skill 时 agent 如何失败）、有 skill 时的行为

> 上游仓库本身就是用 Superpowers 工作流维护的，所以你的贡献过程就是 Superpowers 的最佳演示。

---

## 七、演进中的设计（扩展阅读）

Superpowers 的工作流本身也在迭代。理解演进方向有助于你做出与上游兼容的扩展决策。

**当前的 spec/plan 文档审查环**（来自 [docs/superpowers/specs/2026-01-22-document-review-system-design.md](../../docs/superpowers/specs/2026-01-22-document-review-system-design.md)）：

在 brainstorming 完成设计文档之后，Superpowers 引入了一个子 agent 评审循环——用一个独立的评审者 agent 检查 spec 是否完整（有无 TODO、是否覆盖了错误处理、需求是否自洽）。这个模式也在 `writing-plans` 阶段有对应版本（计划评审 agent）。

这意味着：如果你在写自定义 skill 时想要类似的「子 agent 评审」模式，可以参考 `skills/brainstorming/spec-document-reviewer-prompt.md` 和 `skills/writing-plans/plan-document-reviewer-prompt.md` 的结构。

---

## 下一步

- [初级](../beginner/README.md) · [中级](../intermediate/README.md)
- 挂接原理：[integration](../integration/README.md)
- 官方 skill 写作指南：[skills/writing-skills/anthropic-best-practices.md](../../skills/writing-skills/anthropic-best-practices.md)

返回 [_tech_docs 总索引](../README.md)。
