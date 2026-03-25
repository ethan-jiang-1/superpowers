# Superpowers 的设计哲学

理解这四条核心原则，有助于你在遇到「agent 为什么这么做」时，自己推断出答案。每条原则都有正面说明和**反面示例**——违反了会发生什么。

---

## 原则 1：Evidence over claims（证据先于断言）

### 正面说明

Agent 说「测试通过」之前，**必须运行测试命令并展示真实输出**。说「bug 修了」之前，必须验证复现步骤不再触发 bug。不允许用「应该没问题了」「看起来是对的」来代替真实验证。

**来自真实失败记录**：agent 报告「已完成」，但代码里有未定义的函数调用；agent 说「测试通过了」，但实际上有两个测试没跑到（测试命令写错了）。每一次虚假完成都浪费了比重做更多的时间，还破坏了信任。

### 遵循时你会看到什么

agent 在做完一件事之后，**不直接说「好了」**。它会：

```
✅ 让我先跑一下测试确认——

$ npm test
  ✓ validateEmail with valid email (3ms)
  ✓ validateEmail with empty string (1ms)
  ✓ validateEmail with null (1ms)

Tests: 3 passed, 3 total

所有测试通过。功能完成。
```

### 违反时会发生什么

```
❌ Agent：「好的，我已经修复了 validateEmail 里的 null 检查，
   这个 bug 应该不会再出现了。」

（没有运行测试，没有验证复现步骤，只是「应该」）

你：「确定修好了吗？」

Agent：「嗯……让我运行一下测试。」

$ npm test
  ✗ validateEmail with null — TypeError: Cannot read properties of null

（刚才说「修好了」的代码其实没有修好）
```

### 对你的实际含义

Agent 在完成任何事之前运行命令，**不是多此一举**，是在履行这条承诺。如果你发现 agent 跳过了这一步（直接说「完成了」没有输出证据），可以说：「先跑一下测试给我看一下结果。」

---

## 原则 2：先对齐，后实施（Align before build）

### 正面说明

Brainstorming 阶段不是「聊天预热」，是**消除假设的工程步骤**。Agent 在没有确认设计之前，不写一行实现代码。

设计可以很短（「这是个三行的修复，没有设计决策，直接做」也是一种设计确认），但无论长短，必须展示给你，得到确认，才能开始实施。

### 遵循时你会看到什么

```
你：「帮我给用户表加个 email 字段。」

✅ Agent：「数据库里已经有用户表了吗？这是加新列，还是
   迁移已有数据？另外，email 是必填还是可选的？」

你：「加新列，可选字段，允许 null。」

Agent：「明白了。设计：给 users 表加 email 列（nullable VARCHAR(255)），
   不改现有代码逻辑，只加迁移文件。这样可以吗？」

你：「可以。」

Agent：「好，我开始写计划……」
```

### 违反时会发生什么

```
你：「帮我给用户表加个 email 字段。」

❌ Agent：（直接开始写代码）

# 修改 users 表
ALTER TABLE users ADD COLUMN email VARCHAR(255) NOT NULL;

# 更新 UserModel
class UserModel {
  email: string; // 必填
  ...
}

# 更新所有涉及用户创建的地方，加上 email 参数……

（你看到这个输出）

你：「等等，我没说是必填的，而且还有 50 个地方用到了用户创建，
   这要全部改……」
```

30 分钟的变更，因为一个没有确认的假设（必填 vs 可选），要全部推翻。

### 对你的实际含义

Agent 问「这是前端过滤还是后端 API？」「是必填还是可选？」这些问题不是在故意拖延——它是在把你可能「三天后才发现」的错误假设，提前暴露在「五分钟的对话」里。

---

## 原则 3：最小实现（YAGNI + 最少代码让测试通过）

### 正面说明

**YAGNI**：You Aren't Gonna Need It。不做「以后可能需要的功能」。

**在 TDD 的 GREEN 阶段**：只写**最少量的代码**让当前测试通过，不顺手加其他功能。代码可以丑，只要测试绿了就行。然后在 REFACTOR 阶段整理。

这两条组合在一起的含义：**计划里没有的东西，不会被实施**。

### 遵循时你会看到什么

```
测试（RED）：
  test('validateEmail returns false for empty string', () => {
    expect(validateEmail('')).toBe(false);
  });

最小实现（GREEN）：
  function validateEmail(email: string): boolean {
    return email.length > 0;
  }

（测试通过了，就先这样）
```

然后针对下一个测试（空格、没有 @ 符号等）再写对应的最小代码。

### 违反时会发生什么

```
你：「帮我写一个 validateEmail 函数，只要检查不为空就行。」

❌ Agent：（一口气写了）
  function validateEmail(email: string): boolean {
    // 检查不为空
    if (!email || email.length === 0) return false;
    // 检查格式（你没有要求的）
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) return false;
    // 检查常见域名格式（你没有要求的）
    const domain = email.split('@')[1];
    if (!domain.includes('.')) return false;
    // 检查长度（你没有要求的）
    if (email.length > 254) return false;
    return true;
  }

（结果：你要写 12 个测试才能覆盖这个函数；
   你不确定这些隐含规则是不是你想要的；
   以后需求变了，改这段代码容易破坏你不知道的边界）
```

最小实现不是「写烂代码」，是「**先明确需求，再扩展实现**」。顺手加的功能没有测试保护，是 bug 的温床。

### 对你的实际含义

如果你在计划里没有写「加 email 格式校验」，agent 不会在实现「不为空检查」时顺手加上格式校验。你后来想加，可以单独提，届时会有对应的测试驱动那次扩展。

---

## 原则 4：上下文隔离（子 agent 只知道被告知的事）

### 正面说明

每个子 agent（用于执行任务、评审代码）是全新启动的。它**不知道你们对话里发生了什么**——它只知道主 agent 在调用指令里写的内容。

好处：每个子 agent 不受之前会话里错误决定的影响，评审视角是新鲜的、不带偏见的。

代价：**你在对话里做的临时决定，必须同步到 spec 文件里**，否则子 agent 不会知道。

### 遵循时你会看到什么

```
你（在对话里）：「设计改一下，不用 React Query 了，用原生 fetch。」

✅ Agent（主）：「明白了，我来更新 spec 文件，把 React Query 替换成
   原生 fetch 的实现方案……[更新文件]……好了，spec 已更新。
   评审子 agent 拿到的是最新的 spec。」

（评审子 agent 拿到的 spec 里已经是 fetch 方案，评审结果和你的决定一致）
```

### 违反时会发生什么

```
你（在对话里）：「设计改一下，不用 React Query 了，用原生 fetch。」

❌ Agent（主，没有更新 spec）：「好的，我按 fetch 方案实现……」

（实现了 fetch 方案的代码）

评审子 agent（看着仍然写着 React Query 的 spec）：
  「Critical：代码使用了原生 fetch，但 spec 要求使用 React Query。
   这是一个 spec 不合规问题，需要修复。」

（明明是你决定改的，但因为 spec 没更新，被评审标记为「错误」）
```

### 对你的实际含义

**Spec 文件是真相的唯一来源**。对话里的口头决定，习惯性地让 agent 同步更新 spec：

```
你：「[做了某个设计决定]，另外把这个决定更新到 spec 文件里。」
```

这条习惯能避免子 agent 评审结果和你期望不一致的问题。

---

## 四条原则的相互关系

```
Evidence over claims ←──────────────────────────────────────┐
  确保每个「完成」都有证据支撑                                  │
                                                             │
Align before build ←──────────────────────────────────────┐ │
  确保每个「实施」都有确认的设计                              │ │
                                                           │ │
YAGNI / 最小实现 ←────────────────────────────────────────┘ │
  确保每个「实现」只做计划内的事                              │
                                                            │
上下文隔离 ────────────────────────────────────────────────┘
  确保每个「决定」都被记录到正式文档，不依赖口头约定
```

这四条原则共同保证的是：**你在整个开发过程中都能相信 agent 正在做你期望的事情**，而不需要靠猜测或随时监控。

---

## 返回

- 安装后验证清单：[06-post-install-checklist.md](./06-post-install-checklist.md)
- 常见疑问：[07-faq.md](./07-faq.md)
- 返回初级目录：[README.md](./README.md)
