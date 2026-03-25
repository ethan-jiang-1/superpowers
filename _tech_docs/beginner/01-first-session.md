# 第一次会话实录

本文用两个完整场景展示：装上 Superpowers 之后，**你和 agent 的对话是什么感觉**。两个场景覆盖最常见的两类工作：开发新功能、修 bug。

---

## 场景 A：加一个新功能（导出 CSV）

**项目背景**：Node.js + React 报表应用，你想给报表页面加「导出 CSV」按钮。

---

**你**：帮我给报表页面加一个导出 CSV 的按钮。

---

**Agent**：（先读了一下你的项目目录，然后）

我先了解一下背景——报表数据现在是在前端已经加载好的，还是每次从后端拿？

---

**你**：前端已经加载好了，就是那个 `reportData` 数组。

---

**Agent**：明白了。`reportData` 的结构大概是什么样——有嵌套对象吗，还是比较平的一层？导出的时候如果有嵌套字段，要展开还是跳过？

---

**你**：是平的，就是用户名、金额、日期这几列。

---

**Agent**：好的。CSV 导出一般有两个方向：

1. **纯前端生成**：用 Blob + `<a>` 标签触发下载，不依赖后端。
2. **后端生成**：发请求，后端返回文件流。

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

**Agent**：好的，我现在写实现计划。计划存到 `docs/superpowers/plans/` 之后，我开始按步骤实施。每个步骤都会先写测试确认预期行为，然后再写实现代码。

---

### 对话之后发生了什么

Agent 接下来会：

1. **写实现计划**（存到 `docs/superpowers/plans/YYYY-MM-DD-csv-export-plan.md`）——每个任务拆到 2-5 分钟，带 checkbox
2. **创建 git worktree**——新分支 `feature/csv-export`，隔离的工作目录
3. **按计划逐步执行**——TDD 顺序（先写测试，看它失败，再写最少代码让它通过）
4. **每批任务完成后评审**——派独立评审子 agent 对照设计检查
5. **完成后汇报**——测试状态 + 给你 merge/PR/保留的选项

整个过程中，你可以随时打断，调整方向，或说「先停一下，我要看一眼」。

---

### 这个场景里触发了哪些 skill

| 时机 | 触发的 skill |
|------|------------|
| 你说「帮我加导出 CSV」 | `brainstorming`（开始问问题、写 spec） |
| 你说「开始实施」 | `using-git-worktrees`（创建隔离工作区） |
| Agent 写实现步骤 | `writing-plans`（任务级计划文件） |
| Agent 执行每个任务 | `test-driven-development`（RED→GREEN→REFACTOR） |
| 每批任务完成 | `requesting-code-review`（派评审子 agent） |
| 所有任务完成 | `finishing-a-development-branch`（汇总 + 收尾选项） |

你不需要手动触发任何一个。

---

## 场景 B：修一个 bug（系统化排查，不猜）

**项目背景**：同一个应用，生产环境偶尔出现 500 错误，日志只有一段堆栈，本地难复现。

---

**你**：生产环境偶发 500，错误日志是这段：

```
TypeError: Cannot read properties of null (reading 'email')
  at UserService.createUser (/app/services/user.js:47:23)
  at async AuthController.register (/app/controllers/auth.js:31:5)
```

帮我排查。

---

**Agent**：（systematic-debugging skill 触发）

我先不改代码——在没有找到根因之前，任何修改都可能掩盖问题。

先问几个问题帮我缩小范围：

这个 500 是什么时候开始出现的？是最近上线之后才有的，还是一直就有？

---

**你**：上周三部署了一个 email validation 的 PR 之后开始出现的。

---

**Agent**：有用的线索。这个 PR 改了什么——是给 `createUser` 加了 email 格式校验，还是改了用户数据的结构？

---

**你**：给 `createUser` 加了校验，要求 email 字段不能为空。

---

**Agent**：好的，初步假设：

**最可能**：新的校验逻辑在访问 `email` 字段之前没有检查 `user` 对象是否为 null，或者某些请求传入了 `null` 的 user 对象。

**次可能**：有一部分老用户的数据里 email 字段确实是 null，新校验逻辑没有兼容这种情况。

我想先验证假设，再决定改哪里。建议的验证步骤：

1. 在 `UserService.createUser` 入口加一行临时日志：`console.log('createUser input:', JSON.stringify(user))`
2. 等下次 500 触发时，看日志里 `user` 是什么值
3. 同时查一下数据库里有没有 email 为 null 的用户记录

在验证之前，你有没有看到这个 500 在哪种操作下触发——是注册新用户，还是某个特定的操作？

---

**你**：只在注册新用户时触发，但不是每次都触发。

---

**Agent**：偶发 + 只在注册时 → 输入相关的可能性更高（某些输入会触发，某些不会）。

建议先加一行日志复现再看输入，而不是直接猜一个修法写进去。你方便加一行日志，让它在生产（或预发）跑一段时间吗？

---

**你**：可以。日志加好了，我等一下再贴给你。

---

**你**（稍后）：日志输出是这样的：

```
createUser input: {"username":"test","amount":100}
```

email 字段根本没有传进来。

---

**Agent**：找到根因了。

**根因**：`createUser` 收到的 user 对象里没有 `email` 字段（不是 null，是字段根本不存在），然后代码直接访问 `user.email` 没有做存在性检查，所以抛出 `Cannot read properties of null`。

在 `createUser` 里，应该先检查 `email` 是否存在，再访问它。修复方案：

```javascript
// 修复前（第 47 行附近）
if (user.email.length === 0) { ... }

// 修复后
if (!user.email || user.email.length === 0) { ... }
```

但在我写修复之前，我想先写一个测试，确认这个场景（没有 email 字段）确实触发 500——这样修好之后我们能证明修复有效。

---

**你**：好，按这个方向来。

---

**Agent**：好的，写测试（RED），确认它失败，然后写最小修复（GREEN），运行测试，然后确认生产日志不再出现这个错误。

---

### 这个场景里触发了哪些 skill

| 时机 | 触发的 skill |
|------|------------|
| 你贴出错误日志 | `systematic-debugging`（四阶段根因调查，不猜改） |
| 找到根因后开始写修复 | `test-driven-development`（先写测试证明 bug 存在） |
| 修复完准备收工 | `verification-before-completion`（运行完整测试确认） |

---

## 两个场景的共同模式

看完这两个场景，你应该注意到：

1. **Agent 不会立刻给代码**——无论是新功能还是 bug，第一步都是问问题或收集证据。
2. **一次只问一个问题**——brainstorming 和 debugging 都是逐步缩小范围，不是一口气问七个问题。
3. **每个行动都有理由**——agent 会说「为什么要这样做」，而不是直接做，你可以在任何时候说「不，换个方向」。
4. **「完成」需要证据**——agent 不会说「我觉得应该好了」，它会运行测试，给你看实际输出。

这四点就是 Superpowers 的核心体验。

---

## 下一步

- 了解 skill 是如何自动触发的：[02-how-skills-work.md](./02-how-skills-work.md)
- 了解如何定制 agent 行为：[03-controllability.md](./03-controllability.md)
- 返回初级目录：[README.md](./README.md)
