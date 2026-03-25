# 初级常见疑问 FAQ

---

## 使用体验类

**Q1：装上 Superpowers 之后，agent 是不是变慢了，什么都要先讨论？**

对于「小改」（一行 bug fix、改个变量名、加一行注释），brainstorming 的问题会很短，甚至 agent 判断不需要澄清就直接给方案。Superpowers 的设计原则是：「设计可以短到只有几句话（对于真正简单的任务），但必须展示并得到确认。」对于真正简单的事情，开销极小——可能只是 agent 说「我的理解是：改第 42 行的变量名，不改其他任何地方。可以吗？」然后你说「可以」，结束。

感觉「变慢了」通常出现在：你说了一个看起来简单但实际上有设计决策的任务（比如「加个缓存」——缓存是什么级别的？用什么实现？失效策略是什么？）。这类任务 brainstorming 问的问题确实多，但省下的是实施后返工的时间。

---

**Q2：我每次说话 agent 都会触发 skill 吗？会不会很烦？**

不会每条消息都有明显感知。Skill 检查发生在 agent 内部，触发后 agent 通常只有一行说明（`Using brainstorming to clarify requirements`），然后直接进入工作。你不会看到 skill 文件内容，也不会有额外的确认弹窗。

唯一你会「感受」到 skill 触发的是：brainstorming（它会问你问题）和 systematic-debugging（它会先问复现步骤而不是直接猜原因）。其他大部分 skill 在后台工作，你感受到的是 agent 行为模式的变化，而不是 skill 本身。

---

**Q3：如果任务真的很简单，agent 还会走完整的 brainstorming 流程吗？**

不会强制走完整流程。brainstorming 的规则是：「设计必须展示给用户确认」，但对于真的简单的任务，「设计」可能就是一句话：「我的理解是把第 42 行的 `getUserById` 改成 `fetchUser`，不影响其他地方。这样对吗？」

你说「对」，就结束 brainstorming，开始实施。整个过程可能 30 秒。

---

**Q4：我能不能说「跳过 brainstorming，直接写代码」？**

可以。你的指令优先级高于 Superpowers skills。直接说「跳过设计讨论，直接帮我加一个 [具体描述]」，agent 会遵从你的指令。

注意：这对当次交互有效。如果你经常想跳过，可以在 `CLAUDE.md` 里加规则；如果只是这次，直接说就行。

---

## 配置类

**Q5：如果我已经有一份 `CLAUDE.md`，Superpowers 会不会覆盖我写的规则？**

不会。优先级明确：你的 `CLAUDE.md` > Superpowers skills。如果你的规则和某个 skill 冲突，agent 遵从你的规则。

---

**Q6：我的项目已经有自己的 spec 文档，Superpowers 还会再写一份吗？**

Superpowers 默认会把 spec 写到 `docs/superpowers/specs/`。如果你想让它用你已有的文档位置，在 `CLAUDE.md` 里加：

```markdown
## Document Locations
Design specs: internal/design/
```

Agent 会把 spec 写到你指定的位置，而不是默认路径。

---

**Q7：brainstorming 之后一定要用 Superpowers 的计划格式吗？**

不一定。如果你的团队用 Jira 或其他项目管理工具，可以在 `CLAUDE.md` 里说明：

```markdown
## Planning
Export implementation plans to Jira tickets, not local markdown files.
```

Agent 会适应你的工作方式。

---

**Q8：我在 Cursor 里装了 Superpowers，在 Claude Code 里还需要再装一次吗？**

是的。Cursor 和 Claude Code 各自有独立的插件系统，需要分别安装。Skills 内容是相同的（来自同一个仓库），只是挂接方式不同。安装两次不会导致任何冲突，因为每个工具在各自的上下文里加载 skill，互不干扰。

---

## Skills 类

**Q9：我能不能只用某几个 skill，不用全套流程？**

可以。每个 skill 是独立的，触发条件是场景匹配。如果你的工作流不涉及某类任务，对应 skill 就不会被触发。你也可以在 `AGENTS.md` 里明确说「不要走 [某个 skill] 的流程」，agent 会遵从。

---

**Q10：skills 会更新吗？我需要手动维护吗？**

Skills 随仓库更新。各平台的更新方式：
- **Cursor**：插件市场更新（或本地 clone 的 `git pull`）
- **Claude Code**：`/plugin update superpowers`
- **Codex**：进入 clone 目录 `git pull`，symlink 即时生效
- **OpenCode / Gemini**：各自的 plugin 更新命令

完整更新指南见 [integration/README.md](../integration/README.md#如何更新-superpowers各平台)。

---

**Q11：为什么 skill 用英文写，我能不能用中文和 agent 交流？**

Skill 文件用英文是为了最大化兼容性（英文描述匹配率更高，因为模型的英文理解更稳定）。但你可以完全用中文和 agent 交流——skills 触发后，agent 会用**你发消息的语言**来回应。你说中文，agent 回中文；你说日文，agent 回日文。Skill 文件的语言和对话语言是独立的。

---

**Q12：如果 agent 没有触发应该触发的 skill，我能怎么做？**

两种方式：

1. **显式要求**：「按 brainstorming skill 帮我澄清这个需求」「用 systematic-debugging 的流程排查这个 bug」。Agent 会遵从你的要求。

2. **重新描述**：有时候是措辞问题。「帮我加个缓存」可能不触发，但「帮我给用户列表 API 加一个 Redis 缓存层，先澄清需求」会触发。

如果 skill 反复不触发，参考 [06-post-install-checklist.md](./06-post-install-checklist.md) 的排查步骤。

---

## TDD 类

**Q13：TDD 要求先写测试，但我的项目没有测试环境怎么办？**

在 `CLAUDE.md` 里写：

```markdown
## Testing
This project has no test setup. Do not use TDD. Write implementation code directly.
```

Agent 会跳过测试先行的要求。之后如果你想加测试，可以单独处理，不会影响正常的开发流程。

---

**Q14：遗留代码里有大量没有测试的函数，agent 会直接删掉现有代码来强制 TDD 吗？**

不会，前提是你给了正确的指示。如果你让 agent「给现有的 `UserService` 加测试」而不说明是遗留代码场景，TDD skill 会按照「先写测试看失败，再写实现」的顺序来，可能会触发「删掉实现代码重来」的规则。

正确做法：在 `CLAUDE.md` 里加：

```markdown
## Testing Legacy Code
For adding tests to existing code, write characterization tests.
Do NOT delete existing implementation code to force TDD order.
```

然后说：「给 `UserService.createUser` 写表征测试（characterization tests），目的是记录现有行为，不是驱动新实现。」Agent 会按这个方式处理，不会删代码。

详细场景见[中级文档的示例 C](../intermediate/README.md#七示例-c给遗留代码补测试)。

---

**Q15：为什么 agent 在修完 bug 之后还要写一个专门的回归测试？**

这来自 verification-before-completion skill 里的一条规则：

> **回归测试（Regression test）：写 → 运行（通过）→ 还原修复 → 运行（必须失败）→ 还原修复 → 运行（通过）**

「回归测试通过」不等于「回归测试真的在测这个 bug」。如果你不做「还原修复，测试必须失败」这一步，你不知道这个测试是否真的在测你刚修的那个问题。

这一步让你有信心：测试通过 = bug 确实修好了，而不是测试通过 = 测试写得不够精确。

---

## 平台类

**Q16：Superpowers 支持哪些 coding agent？**

Cursor、Claude Code、Codex（OpenAI）、OpenCode、Gemini CLI。各平台的安装方式见仓库根目录 [README.md](../../README.md)，挂接原理见 [integration/README.md](../integration/README.md)。

---

**Q17：在 Codex 上，Superpowers 的行为和 Cursor / Claude Code 有什么不同？**

主要差异：Cursor 和 Claude Code 在**每次新会话开始时**，把 `using-superpowers` 的内容强制推入上下文（通过 session-start hook）。Codex 是「按需发现」——skill 的 description 被扫描到索引里，遇到匹配的任务时才加载完整内容。

实际影响：在 Codex 上，如果你直接问一个技术问题而不涉及「新功能」或「bug」，Superpowers 的纪律可能不会主动介入。建议在 `AGENTS.md` 里加一段说明：「所有开发任务遵循 Superpowers 工作流（brainstorming → worktree → plan → 执行 → review → 收尾）。」

详细说明见 [integration/README.md](../integration/README.md#skill-加载机制深析按需加载-vs-会话预注入)。

---

## 返回

- 安装后验证清单：[06-post-install-checklist.md](./06-post-install-checklist.md)
- 返回初级目录：[README.md](./README.md)
- 日常使用七步工作流：[中级](../intermediate/README.md)
