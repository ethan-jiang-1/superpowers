# Skills 是如何自动触发的

你不需要记住 14 个 skill 的英文名，也不需要手动启用它们。**Skills 自动匹配场景并激活。**本文解释这套机制的运作方式，以及在不同工具里的实际表现。

---

## 机制：从你发消息到 skill 被加载

每个 skill 文件（`SKILL.md`）的开头有一个 `description` 字段，描述「在什么情况下应该用这个 skill」。比如：

```yaml
name: brainstorming
description: "You MUST use this before any creative work - creating features,
  building components, adding functionality, or modifying behavior."
```

每次你发一条消息，agent 在**回应你之前**先做这件事：

```
收到消息
  → 检查所有可用 skill 的 description
  → 判断哪个（或哪几个）与当前任务匹配
  → 如果匹配：加载完整 SKILL.md → 按 skill 的要求行动
  → 如果不匹配：按默认方式回答
```

关键原则来自 `using-superpowers` 引导 skill：

> **即使只有 1% 的概率某个 skill 适用，也必须检查并加载它。**

这保证了 agent 不会因为「任务看起来很简单」就跳过流程。「加个按钮」可能触发 brainstorming，因为它属于「添加功能」；「改个变量名」可能不触发，因为没有 skill 的描述匹配这种纯命名修改。

---

## 你会在界面上看到什么

Skill 触发是**轻量级的**——你不会被打断，不会突然弹出一个对话框。

**在 Claude Code 里**：

Agent 回复的第一行通常是：

```
Using brainstorming to clarify requirements before implementation.
```

这一行说明「我认为这个任务适用 brainstorming skill，我正在按它的要求行事」。然后直接进入提问环节，没有额外停顿。

**在 Cursor 里**：

行为类似，agent 可能在第一句话里说「I'll use the brainstorming skill here」或直接开始问问题（较新版本会更自然地融入）。

**在 Codex 里**：

Codex 的 skill 是按需发现的（不是会话预注入），所以你可能不会看到明确的「Using X skill」声明，但 agent 的行为模式是一样的——遇到功能请求就先问问题。

---

## 触发 vs 不触发：具体示例对照

以下是同类型任务的不同措辞，帮助你理解哪些会触发 skill。

### brainstorming skill（触发条件：创建功能、修改行为）

| 你说的话 | 触发 brainstorming？ | 原因 |
|---------|---------------------|------|
| 「帮我加个用户搜索」 | ✅ 是 | 「加功能」 |
| 「帮我重构这个函数」 | ✅ 是 | 「修改行为」 |
| 「这个按钮的颜色改成蓝色」 | ✅ 是 | 「修改现有行为」 |
| 「解释一下这段代码是什么意思」 | ❌ 否 | 纯问答，不涉及创建或修改 |
| 「把这个变量重命名为 userId」 | ❌ 否 | 纯重命名，无设计决策 |
| 「跳过设计讨论，直接帮我加个按钮」 | ❌ 否（你显式覆盖了） | 你的指令优先级更高 |

### systematic-debugging skill（触发条件：bug、测试失败、意外行为）

| 你说的话 | 触发调试流程？ |
|---------|--------------|
| 「这里有个 bug：[描述]」 | ✅ 是 |
| 「测试失败了：[错误]」 | ✅ 是 |
| 「这个函数返回的值不对」 | ✅ 是 |
| 「帮我看看这段代码有没有问题」 | 通常是（agent 会按调试思路排查） |
| 「帮我优化这段代码的性能」 | ❌ 否（性能优化不是 bug） |

### test-driven-development skill（触发条件：执行实施任务时内置）

TDD skill 比较特殊——它**不单独触发**，而是在执行 `executing-plans` 或 `subagent-driven-development` 时作为内置纪律存在。agent 一旦开始实施代码，就自动遵循红-绿-重构顺序，不需要你单独说「用 TDD」。

### verification-before-completion skill（触发条件：agent 准备说「完成了」之前）

这个 skill 你几乎感觉不到它的存在，但它会在以下时刻自动拦截：

- Agent 准备说「测试通过了」→ 先运行测试命令，贴出输出
- Agent 准备说「bug 修好了」→ 先验证复现步骤不再触发
- Agent 准备说「功能完成了」→ 先对照计划逐项检查

你会看到的是：agent 在做完之后**不是直接说「好了」**，而是先运行一个命令，把结果贴给你，然后才说「已完成，测试全部通过（34/34）」。

---

## 多个 skill 同时触发是正常的

一条消息可以触发多个 skill，它们组合工作。比如：

**你说**：「帮我给 UserService 加一个 `deleteUser` 方法，然后执行我们之前写的计划。」

这条消息同时触发：
- `brainstorming`（「加一个方法」→ 创建功能）
- `writing-plans` 的后置触发（brainstorming 确认 spec 之后）
- `executing-plans` 或 `subagent-driven-development`（「执行计划」）
- `test-driven-development`（执行期间内置）

Agent 会按顺序处理：先做 brainstorming（问问题确认设计），然后写计划，然后执行计划（含 TDD）。

---

## 哪些消息不会触发任何 skill

以下类型的交互不会触发任何工作流 skill，agent 直接回答：

- **问问题**：「这个语法是什么意思？」「TypeScript 的 `never` 类型用在哪？」
- **纯查询**：「这个文件里有多少个函数？」「最近改了哪些文件？」
- **你明确说不触发**：「跳过设计讨论」「直接帮我改」「不用问问题，直接写」（用户指令优先）
- **非代码话题**：「今天天气怎么样」（agent 不会突然用 brainstorming）

---

## 为什么是「1% 也要检查」

这条原则来自真实失败经验：

agent 在「看起来很简单的任务」上最容易跳过流程。「加个登录按钮」看起来很简单，但背后有：认证方式、跳转逻辑、错误处理、测试覆盖……每一个都可能是隐患。

「1% 也要检查」的设计，是把「要不要走流程」的判断权从 agent 的主观判断移走，变成一个机械规则：**凡是有可能适用 skill 的任务，不允许跳过检查**。你可以覆盖它（见 [03-controllability.md](./03-controllability.md)），但 agent 不能自己决定跳过。

---

## 下一步

- 如何覆盖和调整默认行为：[03-controllability.md](./03-controllability.md)
- 查看所有 14 个 skill 的详细说明：[04-skills-reference.md](./04-skills-reference.md)
- 返回初级目录：[README.md](./README.md)
