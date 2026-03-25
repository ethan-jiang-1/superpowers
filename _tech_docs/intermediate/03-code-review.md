# Code Review 双向循环

Superpowers 把 code review 拆成了两个方向：**发起评审（requesting）**和**接收评审（receiving）**。本文包含三级分类的真实示例、推回不合理评审的示例，以及当评审意见之间冲突时怎么处理。

---

## 发起评审：requesting-code-review

### 触发时机

每批任务完成后，agent 自动触发评审流程：

1. 组装评审上下文：
   - 做了什么（从哪个 commit 到哪个 commit）
   - Spec 要求是什么（spec 文件链接 + 本次任务摘要）
   - 变更了哪些文件
2. 派出评审子 agent（全新启动，不知道你们对话历史）
3. 子 agent 只看：代码 diff + spec 文档

**关键设计**：评审子 agent 的视角是新鲜的——它不会被「我们之前讨论过这个，所以这里可以接受」这类偏见影响。

### 两阶段评审（subagent-driven 模式）

在 `subagent-driven-development` 模式下，每个任务完成后有两轮独立评审：

```
任务完成
  → Spec compliance reviewer：「代码是否符合 spec 要求？」
  → Code quality reviewer：「代码质量、测试、边界处理是否达标？」
  → 两个都通过 → 标记任务完成，推进下一个
  → 任何一个有 Critical/Important → 停下来，修复后重审
```

---

## 评审结果：三级分类的真实示例

### Critical（阻塞）—— 必须修复才能继续

**定义**：功能方向错误、安全漏洞、或完全没有实现 spec 要求的核心功能。

**示例 1：功能实现方向错误**
```
Critical: The spec requires server-side validation of email format,
but the implementation only validates on the frontend.
A malformed email can be submitted by bypassing the UI.

Required: Add email validation in POST /api/users before database insert.
```

**示例 2：安全漏洞**
```
Critical: User ID is taken directly from request body without authentication check:
  const { userId } = req.body;
  await UserService.updateUser(userId, data);

Any user can update any other user's data by supplying a different userId.
Required: Use authenticated user's ID from session/token, not from request body.
```

**示例 3：核心功能缺失**
```
Critical: The spec requires pagination (page, pageSize parameters),
but the GET /api/users endpoint returns all records without any limit.
On large datasets this will cause memory issues and timeouts.

Required: Implement pagination before this can be considered complete.
```

---

### Important（重要）—— 进入下一批任务前修复

**定义**：边界情况未处理、测试覆盖不足、错误处理缺失。不会立即导致功能错误，但会在生产环境引发问题。

**示例 1：边界情况未处理**
```
Important: createUser does not handle the case where email already exists.
The database will throw a unique constraint violation and the unhandled error
will bubble up as a 500 response.

Required: Catch unique constraint errors and return 409 Conflict with a clear message.
```

**示例 2：测试覆盖不足**
```
Important: The validateEmail function has tests for empty string and valid email,
but no tests for:
- Emails without @ symbol
- Emails with multiple @ symbols
- Emails with spaces
- Very long email addresses (> 254 characters)

These edge cases are in the spec's "Validation Rules" section.
Required: Add tests for these cases before marking validation complete.
```

**示例 3：错误处理缺失**
```
Important: The database connection error is not handled in UserService.createUser.
If the database is unavailable, the function throws an unhandled exception.

Required: Wrap database operations in try/catch and return appropriate error response.
```

---

### Minor（轻微）—— 记录，不阻塞

**定义**：代码可以工作，但有改进空间——命名不清晰、可以抽出的重复、轻微的风格问题。

**示例 1：命名不清晰**
```
Minor: Variable name 'data' in UserService.createUser is generic.
Consider 'userData' or 'userInput' to make the purpose clearer.
```

**示例 2：可以抽出的重复**
```
Minor: The email validation regex appears in both UserService.createUser
and AdminService.updateUser. Consider extracting to a shared utility:
  // src/utils/validators.ts
  export const isValidEmail = (email: string) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
```

**示例 3：缺少 JSDoc**
```
Minor: The public function UserService.createUser lacks JSDoc documentation.
Per project conventions (CLAUDE.md), all public functions need JSDoc.
```

---

## 接收评审：receiving-code-review

### 处理流程

当 agent 收到评审反馈时，它遵循「先理解，再验证，再实施」的顺序：

```
1. 完整读完所有反馈（不立刻开始改）
2. 按三级分类整理：Critical / Important / Minor
3. 对不清楚的项目先问清楚（宁可多问一句）
4. 对照代码库验证反馈是否准确
5. 如果反馈有误，说明理由推回
6. 按顺序修复：Critical → Important → Minor（可选）
7. 修复后对变更过的部分重新验证
```

**为什么不立刻开始改**：如果有 3 条 Important，先全部读完，再决定修复顺序。有些 Important 修复可能会互相影响，先看全局再下手。

---

## 推回评审：正当的拒绝是允许的

评审子 agent 可能会犯错——它没有你们对话的历史，可能不知道某个设计决定的理由。Agent 有权利（也有责任）推回不合理的评审意见。

### 推回的三种情况

**情况 1：YAGNI——代码库里根本不需要这个功能**

```
评审意见：
  Important: The user creation endpoint should support batch creation
  (creating multiple users in one request) for efficiency.

推回：
  Reviewing the codebase, there are no callers that create users in bulk.
  All existing usage creates users one at a time (registration flow, admin panel).
  
  Adding batch creation now would be unused code with no tests exercising it
  in real scenarios. Per YAGNI principle, I'll defer this unless there's a
  confirmed use case.
  
  If batch creation is required, it should be a separate spec and implementation.
```

**情况 2：评审误解了架构决定**

```
评审意见：
  Critical: UserService directly imports db, violating the repository pattern.
  Should use UserRepository instead.

推回：
  This project intentionally uses the Active Record pattern, not Repository.
  See CLAUDE.md: "We use Active Record pattern. Services may directly use db connection."
  
  This is a documented architectural decision, not a violation.
  Marking this as "not applicable" per project conventions.
```

**情况 3：评审指出的「问题」是已知权衡**

```
评审意见：
  Important: No retry logic for database operations. Network hiccups will
  cause request failures.

推回：
  The spec explicitly scopes this PR to "basic CRUD without resilience patterns."
  See spec section 4: "Out of scope: retry logic, circuit breakers."
  
  Retry logic is tracked in a separate ticket. Adding it here would expand
  scope beyond what was approved in brainstorming.
```

---

## 当多条评审意见互相冲突

有时候 spec compliance reviewer 和 code quality reviewer 的意见会冲突：

```
Spec compliance reviewer：
  The spec says return all user fields in the response.
  Current response omits `created_at`. → Important

Code quality reviewer：
  API response includes internal fields (created_at, updated_at, internal_id).
  These should be excluded from public API responses. → Important
```

**处理方式**：

1. 识别冲突（「这两条意见在说相反的事」）
2. 回头看 spec：spec 里对「response 字段」有没有明确说明？
3. 如果 spec 明确了 → 按 spec 执行，对另一条说明原因
4. 如果 spec 不明确 → 把冲突提给你（用户），让你决定

```
Agent：
  我发现两条评审意见冲突：
  - Spec compliance 说响应应该包含 created_at（spec 里写了「返回所有字段」）
  - Code quality 说 created_at 不应该暴露给公开 API
  
  Spec 里的「所有字段」表述比较模糊。你的偏好是：
  A. 返回所有字段，包括 created_at（字面遵循 spec）
  B. 只返回业务字段，排除时间戳（安全最佳实践）
  
  选好后我来更新 spec，以后保持一致。
```

---

## 评审后的 spec 同步

每次评审发现了「spec 没有明确覆盖的情况」，修复后要同步更新 spec：

```
情况：评审发现 email 已存在时应该返回 409，spec 里没写这个

修复代码后：
  → 更新 spec 文档，加一行：
    "POST /api/users: if email already exists, return 409 Conflict with 
     { error: 'Email already registered' }"
  → 确保下次 spec compliance review 不会再把这个标记为「不符合 spec」
```

这是一个小习惯，但能防止「相同的问题被评审反复发现」。

---

## 常见问题

**Q：评审说 Critical 但我觉得它说错了，怎么办？**

按「推回」流程处理：说明你的理由，引用 spec 或架构决定文档，明确说「这条我认为不是 Critical，原因是……」。Agent 不会无条件接受评审意见。

**Q：Minor 的问题要全部修吗？**

不强制。Minor 的定义是「记录下来，不阻塞」。你可以选择：现在修（如果改动很小）、放进 backlog、或者直接接受现状（如果有充分理由）。

**Q：评审子 agent 的反馈太严格（把很多东西标成 Important）怎么办？**

这通常意味着 spec 里的质量标准写得很高，或者 agent 的质量标准超出了你的项目实际需求。可以在 `CLAUDE.md` 里调整：

```markdown
## Code Review Standards
Mark as Important only when:
- Feature does not meet spec requirements
- Security vulnerabilities
- Missing error handling for known error paths

Style improvements and "nice to have" refactoring should be Minor.
```

---

## 下一步

- 端到端示例（含评审实战）：[04-worked-examples.md](./04-worked-examples.md)
- 调试流程：[05-debugging.md](./05-debugging.md)
- 返回中级目录：[README.md](./README.md)
