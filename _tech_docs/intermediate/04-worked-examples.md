# 端到端示例

本文包含四个完整场景，每个都覆盖从「说话」到「可合并分支」的完整路径，包含参考话术、预期 agent 行为、和培训检查点。

---

## 示例 A：新功能交付（登录表单校验）

**场景**：给登录表单加必填校验和邮箱格式校验，需要前端提示和单元测试。

### 完整话术序列

**第 1 步（brainstorming）**：
```
「我想给登录表单加必填和邮箱格式校验，先别写代码，帮我理清设计和边界。」
```

预期 Agent 问的问题：
- 「表单用的是哪个框架？React Hook Form，还是自己管理 state？」
- 「错误提示展示在哪里——每个输入框下方，还是表单顶部汇总？」
- 「后端也需要同步加校验吗，还是只做前端？」

预期产出：spec 文档，包含：校验规则（必填 + 邮箱格式正则）、错误提示位置（input 下方）、测试策略（单元测试 validateEmail + 集成测试表单提交）。

---

**第 2 步（worktree）**：
```
「设计认可了，按仓库习惯创建 worktree 开始实施。」
```

预期：新分支 `feat/login-form-validation`，基线测试通过，工作目录已切换。

---

**第 3 步（writing-plans）**：
```
「根据 spec 写实现计划，任务粒度细到每步 2-5 分钟。」
```

预期计划结构：
```
Task 1: 写 validateEmail 单元测试（RED）
  - [ ] 写空字符串测试
  - [ ] 写无效格式测试
  - [ ] 运行确认失败

Task 2: 实现 validateEmail（GREEN）
  - [ ] 写最小正则实现
  - [ ] 运行确认通过
  - [ ] Commit

Task 3: 写 LoginForm 集成测试（RED）
  - [ ] 测试空邮箱提交
  - [ ] 测试无效邮箱提交
  - [ ] 运行确认失败

Task 4: 集成校验到 LoginForm（GREEN）
  - [ ] 加 email 校验 hook
  - [ ] 加错误提示显示
  - [ ] 运行确认通过
  - [ ] Commit
```

---

**第 4 步（执行）**：
```
「按计划执行，测试先行。遇到 spec 没覆盖的边界来问我。」
```

可能遇到的中途停顿：
```
Agent：「登录按钮在校验失败时应该 disable 还是保持可点击？
         Spec 里没有说明这个。」
你：「保持可点击，点击时显示错误。」
Agent：「明白了，我来更新 spec……」
```

这是正常的——说明 brainstorming 没有覆盖所有边界，agent 遇到后来问你比自己猜好。

---

**第 5 步（评审）**：
```
「所有任务完成了，对照 spec 做一次评审。」
```

---

**第 6 步（收尾）**：
```
「评审没有 Critical 和 Important 了，汇总测试状态给我看，然后给我 PR 选项。」
```

### 培训检查点

- 你在哪一步感觉「agent 问了不必要的问题」？这里的设计问题是否真的不必要，还是你之前没想到？
- 计划里哪个任务最容易被「一步到位」跳过？（通常是「运行确认失败」的 RED 步骤）

---

## 示例 B：修 Bug（偶发 500 系统化排查）

**场景**：生产环境偶现 500，日志只有堆栈片段，本地难复现。

### 完整话术序列

**第 1 步（调查，不要先改代码）**：
```
「生产环境偶发 500，错误日志是这段：

  TypeError: Cannot read properties of null (reading 'email')
    at UserService.createUser (/app/services/user.js:47:23)

别先改代码，帮我系统化地缩小根因范围。」
```

预期：Agent 启动 `systematic-debugging` 流程：
- 「这个 500 是什么时候开始出现的？有没有最近的部署？」
- 「偶发——是特定用户触发，还是随机？」
- 「Line 47 前后的代码是什么样的？」

---

**第 2 步（形成假设 + 最小验证）**：
```
「上周三部署了 email validation PR 之后开始出现，
 只在注册新用户时触发，不是每次都触发。
 
 帮我列出可能的根因假设，以及每个假设的最小验证步骤。」
```

预期：
```
假设 1（最可能）：某些注册请求没有传 email 字段，代码没有检查字段是否存在就直接访问
  验证：在 createUser 入口加日志打印 input 对象，等一次 500 触发看 email 是否存在

假设 2：数据库里有 email 为 null 的老用户，被 email validation 逻辑处理时崩溃
  验证：查询数据库 SELECT COUNT(*) FROM users WHERE email IS NULL

假设 3：并发请求导致的竞争条件
  验证：看日志时间戳，500 是否集中在高并发时段
```

---

**第 3 步（修复后验证）**：
```
「日志确认了：input 对象里 email 字段确实不存在（某些请求没传 email）。
 修复代码已写好：在第 47 行前加 null check。
 
 在宣布解决之前，给我一个验证清单。」
```

预期（verification-before-completion 触发）：
```
修复验证清单：
□ 1. 运行 createUser 相关测试，确认全部通过
□ 2. 添加专门测试这个场景的回归测试：
     输入 {} (无 email 字段) → 应该返回 400，不是 500
□ 3. 确认回归测试先失败（用修复前代码）再通过（用修复后代码）
□ 4. 在预发环境重放一个没有 email 字段的注册请求，确认返回 400
```

### 培训检查点

- 对比你之前处理偶发 500 的方式：你通常到哪一步才「觉得可以了」收工？
- 「最小验证步骤」是否比你直觉上想做的更小？（比如先加一行日志，而不是直接猜改）

---

## 示例 C：遗留代码补测试（表征测试模式）

**场景**：`UserService` 类，几百行，没有测试。你要改它的部分逻辑，想先加测试保底。

### 预备配置

**先在 `CLAUDE.md` 里加一条**：
```markdown
## Testing Legacy Code
For adding tests to existing code without tests, write characterization tests.
Characterization tests describe what the code currently does, not what it should do.
Do NOT delete existing implementation code to force TDD order.
```

### 完整话术序列

**Step 1（brainstorming）**：
```
「我想给 UserService 里的 createUser 方法加测试，
 但这是遗留代码，我不想删掉再用 TDD 重写。
 
 帮我用表征测试的方式加安全网，先从 createUser 开始。」
```

预期：Agent 读 `createUser` 代码，列出它目前的行为（包括所有 edge case），确认「我们是在记录现有行为，不是驱动新实现」。

---

**Step 2（执行）**：

Agent 按以下流程写表征测试：
```typescript
describe('UserService.createUser - characterization tests', () => {
  // 记录：成功路径
  test('creates user and returns user object with id', async () => {
    const result = await UserService.createUser({
      email: 'test@example.com',
      name: 'Test'
    });
    expect(result.id).toBeDefined();
    expect(result.email).toBe('test@example.com');
  });

  // 记录：当前的错误行为（即使它可能不是「正确」的行为）
  test('throws TypeError when email is null (current behavior)', async () => {
    // 这个测试记录了当前的 bug：null email 抛出 TypeError 而不是 ValidationError
    // 在修复这个 bug 时，这个测试会被有意地更新
    await expect(
      UserService.createUser({ email: null, name: 'Test' })
    ).rejects.toThrow(TypeError);
  });

  // 记录：数据库约束
  test('throws when email already exists', async () => {
    await UserService.createUser({ email: 'dup@example.com', name: 'First' });
    await expect(
      UserService.createUser({ email: 'dup@example.com', name: 'Second' })
    ).rejects.toThrow();
  });
});
```

**注意**：表征测试记录了当前的 bug（`null email` 抛出 `TypeError`）。这是**故意的**——这个测试是在说「这是代码现在的行为」，而不是「这是正确的行为」。

---

**Step 3（确认安全网有效）**：
```
「测试套件跑通了。现在我要修改 createUser 里的某段逻辑，
 如果我的修改破坏了现有行为，哪些测试会失败？」
```

Agent 应该能指出：修改 X 会影响哪个测试，因为那个测试记录的是依赖 X 的行为。

### 表征测试 vs 驱动测试

| | 表征测试 | TDD 驱动测试 |
|--|---------|------------|
| 目的 | 记录现有行为 | 驱动新实现 |
| 写法 | 先读代码，再写测试描述代码 | 先写测试，再写代码让测试通过 |
| 对待 bug | 可以记录已知 bug（带注释）| 测试应该描述正确行为 |
| 适用场景 | 遗留代码加安全网 | 新功能开发 |

---

## 示例 D：外部 API 集成（第三方服务 + Mock 边界）

**场景**：接入一个第三方邮件服务（SendGrid / Mailgun 等），需要发送注册欢迎邮件，同时保证本地测试不真正发邮件。

### 核心挑战

- 单元测试里不能真的调用 SendGrid API
- 但要确保你的代码**正确地调用了** SendGrid API（参数正确、错误处理正确）
- 还要确保**发送失败不影响注册流程**（邮件失败不应该让用户注册失败）

### brainstorming 应该澄清的问题

```
1. 邮件发送失败时，注册应该：
   a. 成功（邮件异步失败，记录日志）← 推荐
   b. 失败（邮件是注册的必要步骤）

2. 发送失败时是否有重试机制？

3. 本地开发环境是否需要实际发送邮件？
   （通常不需要，用 console.log 模拟就行）
```

### Spec 关键设计决定

```markdown
## Email Service Integration

Success path: User registers → email sent asynchronously → registration succeeds
             regardless of email result.

Failure path: Email send fails → log error with userId and reason →
             registration still returns 200.

Testing: Use mock SendGridClient in tests.
         EmailService must accept a client interface, not hardcode the import.
```

### 实现计划关键点

```
Task 1: 定义 EmailClient 接口（先有接口，再有实现）
  - [ ] src/interfaces/email-client.ts：
        interface EmailClient {
          sendWelcomeEmail(to: string, name: string): Promise<void>;
        }

Task 2: 写 EmailService 的单元测试（使用 mock client）
  - [ ] 测试：注册成功时调用了 sendWelcomeEmail
  - [ ] 测试：sendWelcomeEmail 失败时，不抛出错误（只记录 log）
  - [ ] 运行，确认失败（RED）

Task 3: 实现 EmailService
  - [ ] 接受 EmailClient 实例（依赖注入，不直接 import SendGrid）
  - [ ] 异步调用，catch 错误只 log 不 throw
  - [ ] 运行测试，确认通过（GREEN）

Task 4: 写 SendGridClient（真实实现）
  - [ ] 实现 EmailClient 接口
  - [ ] 这里不写单元测试（SendGrid 自己的 SDK 不需要你测试）
  - [ ] 写一个 integration test 标记（需要真实 API key 才跑）

Task 5: 集成到注册流程
  - [ ] 在 UserService.createUser 成功后，异步调用 EmailService
  - [ ] 写集成测试：注册后 EmailService.sendWelcomeEmail 被调用了
```

### 测试里的 Mock 模式

```typescript
// src/services/email.test.ts

// Mock 实现：不调用真实 API
class MockEmailClient implements EmailClient {
  public sentEmails: Array<{ to: string; name: string }> = [];
  public shouldFail = false;

  async sendWelcomeEmail(to: string, name: string): Promise<void> {
    if (this.shouldFail) {
      throw new Error('SendGrid connection failed');
    }
    this.sentEmails.push({ to, name });
  }
}

describe('EmailService', () => {
  let mockClient: MockEmailClient;
  let emailService: EmailService;

  beforeEach(() => {
    mockClient = new MockEmailClient();
    emailService = new EmailService(mockClient);
  });

  test('sends welcome email on user registration', async () => {
    await emailService.sendRegistrationEmail('user@example.com', 'Alice');
    expect(mockClient.sentEmails).toHaveLength(1);
    expect(mockClient.sentEmails[0].to).toBe('user@example.com');
  });

  test('does not throw when email client fails', async () => {
    mockClient.shouldFail = true;
    // 不应该 throw——邮件失败不影响注册
    await expect(
      emailService.sendRegistrationEmail('user@example.com', 'Alice')
    ).resolves.not.toThrow();
  });
});
```

### 培训检查点

- 「EmailClient 接口先于实现」这个决定是在哪一步做的？（brainstorming 阶段，不是实现阶段）
- MockEmailClient 里的 `shouldFail` 标志是否在测试「邮件失败时注册仍然成功」这个需求上有价值？
- 如果没有接口（直接 `import sendgrid from '@sendgrid/mail'`），测试会怎么写？会更简单还是更脆弱？

---

## 下一步

- 调试深入：[05-debugging.md](./05-debugging.md)
- 验证清单模板：[06-verification.md](./06-verification.md)
- 返回中级目录：[README.md](./README.md)
