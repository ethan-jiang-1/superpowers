# TDD 在 Superpowers 里的含义

TDD（测试驱动开发）在 Superpowers 里不是可选项，而是执行阶段的**内置纪律**。本文深入解释红-绿-重构循环，并覆盖异步代码、UI 组件、API 接口等实际场景的测试写法。

---

## 核心循环：RED → GREEN → REFACTOR

### RED：写一个目前会失败的测试

写一个**描述你期望行为**的测试，运行它，确认它**因为正确的原因**失败。

「正确的原因失败」是关键：

```typescript
// ✅ 正确的 RED：因为函数不存在而失败
test('validateEmail returns false for empty string', () => {
  expect(validateEmail('')).toBe(false);
});
// 失败：ReferenceError: validateEmail is not defined
// → 这是正确的 RED，函数还没写

// ❌ 错误的 RED：因为语法错误失败
test('validateEmail returns false for empty string', () => {
  expect(validateEmail(  // 没有闭合括号
    // 失败：SyntaxError
    // → 这不是 RED，这是写错了测试
```

如果测试因为语法错误、import 路径错误等「不相关的原因」失败，先修好测试，再算作有效的 RED。

### GREEN：写最少量的代码让测试通过

目标：让刚写的测试通过，仅此而已。不顺手加其他功能，不考虑「以后可能用到的逻辑」。

```typescript
// 刚才的测试：validateEmail('') 应该返回 false

// ✅ 最小实现（代码很简单，但测试通过了）
function validateEmail(email: string): boolean {
  return email.length > 0;
}

// ❌ 过度实现（你没有为这些行为写测试）
function validateEmail(email: string): boolean {
  if (!email || email.length === 0) return false;
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;  // 超出当前测试要求
  return emailRegex.test(email);
}
```

「代码很丑没关系，只要测试通过」——REFACTOR 阶段会整理。

### REFACTOR：在测试全绿的前提下整理代码

不添加新功能，只整理结构：提取重复、改名、拆函数、优化可读性。

**整理过程中随时运行测试**，确保没有变红。如果测试因为重构变红了，你知道是这次改动引起的，立刻定位。

```typescript
// GREEN 阶段的丑代码
function validateEmail(email: string): boolean {
  if (email.length === 0) return false;
  if (!email.includes('@')) return false;
  const parts = email.split('@');
  if (parts.length !== 2) return false;
  if (parts[1].length === 0) return false;
  return true;
}

// REFACTOR 后（逻辑相同，可读性更好）
function validateEmail(email: string): boolean {
  if (!email) return false;
  const [local, domain] = email.split('@');
  return Boolean(local && domain && domain.includes('.'));
}
```

重构后跑测试：全绿 → 重构有效。

---

## 为什么「看到测试失败」是必须的

如果你写了测试但没有看到它失败，你不知道这个测试是否真的在测它声称要测的东西。

**反例：一个永远通过的测试**

```typescript
// ❌ 这个测试从来不会失败（因为 mock 永远返回 true）
jest.mock('./emailService', () => ({
  sendEmail: jest.fn().mockResolvedValue(true)
}));

test('email is sent on registration', async () => {
  await registerUser({ email: 'test@example.com' });
  // 忘记写 expect()，或 expect 写错了
  expect(emailService.sendEmail).toBeCalled();
  // 即使 registerUser 实现里根本没有调用 sendEmail，
  // 这个测试也可能通过（如果 mock 设置有问题）
});
```

**Superpowers 的要求**：在写测试之后、写实现之前，**运行测试并看到它失败**。这一步是验证「这个测试真的在测我以为的那个行为」。

---

## 「发现先写了实现代码」规则

如果在执行过程中，agent 发现实现代码已经存在但没有对应的测试，它**会删掉实现代码**，从写测试开始重来：

> Write code before the test? Delete it. Start over.  
> No exceptions: Don't keep it as "reference", don't "adapt" it while writing tests, don't look at it. Delete means delete.

这条规则很严格，但有充分理由：你永远不知道「先写了实现再补测试」的测试是否真的在测正确的东西——因为你没有看到它失败。

**遗留代码的例外处理**：见 [01-seven-steps.md](./01-seven-steps.md) 的示例 C，以及 [04-worked-examples.md](./04-worked-examples.md)。

---

## 实际场景：异步代码的 TDD

**场景**：给 `UserService.createUser` 写测试，它是一个异步函数，涉及数据库操作。

### RED 阶段

```typescript
// src/services/user.test.ts
import { UserService } from './user';
import { db } from '../db/connection';

// Mock 数据库，专注测试 UserService 的逻辑
jest.mock('../db/connection');

describe('UserService.createUser', () => {
  test('creates user with valid data', async () => {
    // Arrange
    const mockUser = { id: '123', email: 'test@example.com', name: 'Test User' };
    (db.insert as jest.Mock).mockResolvedValue(mockUser);

    // Act
    const result = await UserService.createUser({
      email: 'test@example.com',
      name: 'Test User'
    });

    // Assert
    expect(result.id).toBe('123');
    expect(result.email).toBe('test@example.com');
  });
});
```

运行：`npm test -- user.test.ts` → 失败（`UserService` 没有 `createUser` 方法）→ ✅ 正确的 RED。

### 异步测试的常见陷阱

**陷阱 1：忘记 `await`，测试变成「永远通过」**

```typescript
// ❌ 这个测试永远通过，因为 Promise 本身是 truthy
test('creates user', () => {
  const result = UserService.createUser({ email: 'test@example.com' }); // 没有 await
  expect(result).toBeTruthy(); // Promise 对象是 truthy
});

// ✅ 正确：await 等待结果
test('creates user', async () => {
  const result = await UserService.createUser({ email: 'test@example.com' });
  expect(result.id).toBeDefined();
});
```

**陷阱 2：没有处理 reject 的测试**

```typescript
// ✅ 测试错误路径
test('throws when email is invalid', async () => {
  await expect(
    UserService.createUser({ email: 'not-an-email' })
  ).rejects.toThrow('Invalid email format');
});
```

---

## 实际场景：UI 组件的 TDD（React 示例）

**场景**：给 `LoginForm` 组件写测试，它有邮箱 + 密码输入，以及提交按钮。

### RED 阶段

```typescript
// src/components/LoginForm.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { LoginForm } from './LoginForm';

test('shows error when email is empty and form is submitted', () => {
  render(<LoginForm onSubmit={jest.fn()} />);

  // 不填邮箱，直接提交
  fireEvent.click(screen.getByRole('button', { name: /login/i }));

  // 期望看到错误提示
  expect(screen.getByText('Email is required')).toBeInTheDocument();
});
```

运行 → 失败（`LoginForm` 还没有 `onSubmit` prop，也没有 email 错误逻辑）→ ✅ RED。

### UI 测试的 TDD 要点

**测试「用户看到什么」，不是「组件内部状态是什么」**：

```typescript
// ❌ 测试内部状态（脆弱，实现变了就失败）
expect(component.state.errors.email).toBe('Email is required');

// ✅ 测试用户看到的结果（稳定，关注行为而非实现）
expect(screen.getByText('Email is required')).toBeInTheDocument();
```

**测试用户交互序列**：

```typescript
test('submits form with valid data', async () => {
  const mockOnSubmit = jest.fn();
  render(<LoginForm onSubmit={mockOnSubmit} />);

  fireEvent.change(screen.getByLabelText('Email'), {
    target: { value: 'user@example.com' }
  });
  fireEvent.change(screen.getByLabelText('Password'), {
    target: { value: 'password123' }
  });
  fireEvent.click(screen.getByRole('button', { name: /login/i }));

  await waitFor(() => {
    expect(mockOnSubmit).toHaveBeenCalledWith({
      email: 'user@example.com',
      password: 'password123'
    });
  });
});
```

---

## 实际场景：API 接口的 TDD（集成测试）

**场景**：给 `POST /api/users` 接口写集成测试（Express + Supertest）。

### RED 阶段

```typescript
// src/routes/users.test.ts
import request from 'supertest';
import { app } from '../app';
import { db } from '../db/connection';

// 使用测试数据库（不是生产库）
beforeEach(async () => {
  await db.migrate.latest();
  await db.seed.run();
});

afterEach(async () => {
  await db.migrate.rollback();
});

test('POST /api/users creates a user', async () => {
  const response = await request(app)
    .post('/api/users')
    .send({ email: 'test@example.com', name: 'Test User' });

  expect(response.status).toBe(201);
  expect(response.body.email).toBe('test@example.com');
  expect(response.body.id).toBeDefined();
});

test('POST /api/users returns 400 for invalid email', async () => {
  const response = await request(app)
    .post('/api/users')
    .send({ email: 'not-an-email', name: 'Test User' });

  expect(response.status).toBe(400);
  expect(response.body.error).toContain('email');
});
```

运行 → 失败（路由还没写）→ ✅ RED。

### 集成测试的 TDD 要点

**每个测试独立：用事务回滚保证**

```typescript
// 每个测试用独立事务，避免测试之间互相影响
beforeEach(async () => {
  await db.raw('BEGIN');
});

afterEach(async () => {
  await db.raw('ROLLBACK');
});
```

**测试成功路径和失败路径都要有**：

```
POST /api/users
  ✅ 有效数据 → 201 + 用户对象
  ✅ 邮箱无效 → 400 + 错误信息
  ✅ 邮箱已存在 → 409 + 冲突信息
  ✅ 缺少必填字段 → 400 + 字段列表
```

---

## 当 TDD 感觉「别扭」时

TDD 在某些场景里确实会感觉不自然。以下是常见的「别扭点」和处理方式：

### 场景 1：我不知道接口长什么样，怎么先写测试？

**问题**：「我还不知道函数签名，怎么先写调用它的测试？」

**处理**：这正是 TDD 的价值——**强迫你在实现之前先想清楚接口**。写测试时你在问「我希望这个函数怎么用？」，这比「我实现了什么接口」更重要。

如果接口真的不确定，先在 brainstorming 阶段确认接口设计，然后再写测试。

### 场景 2：我有一个明显的实现，先写了感觉更快

**问题**：「这个逻辑很简单，先写实现只要 2 分钟，再写测试也很快。」

**处理**：按规则，删掉实现，从测试开始。不是因为你不能先想出实现，而是因为「你先写了实现」这件事让你的测试有偏向——你会写能通过这个实现的测试，而不是能描述正确行为的测试。这两种测试在边界情况上可能不同。

### 场景 3：遗留代码里有大量没有测试的函数

**问题**：「这个函数 200 行，要我先写测试，再删掉它，再用 TDD 重写？」

**处理**：遗留代码是 TDD 的特殊场景。见 [04-worked-examples.md](./04-worked-examples.md) 的示例 C：用**表征测试**（characterization tests）记录现有行为，而不是删掉重写。在 `CLAUDE.md` 里加：

```markdown
## Testing Legacy Code
Write characterization tests for existing code.
Do NOT delete existing implementation to force TDD order.
```

### 场景 4：外部依赖难以测试（第三方 SDK、数据库）

**问题**：「这段代码调用了支付 SDK，测试环境没法真的发起支付。」

**处理**：Mock 外部依赖，测试你自己的逻辑。原则是：**你不负责测试第三方 SDK，你负责测试你如何使用它**。

```typescript
// Mock 支付 SDK
jest.mock('@stripe/stripe-js', () => ({
  loadStripe: jest.fn().mockResolvedValue({
    confirmPayment: jest.fn().mockResolvedValue({ paymentIntent: { status: 'succeeded' } })
  })
}));

// 测试你的 checkout 逻辑
test('shows success message after payment', async () => {
  render(<CheckoutForm />);
  fireEvent.click(screen.getByRole('button', { name: /pay/i }));
  await screen.findByText('Payment successful');
});
```

### 场景 5：UI 测试很脆弱，经常因为样式改动就失败

**问题**：「每次 UI 调整，一堆测试都失败了，TDD 维护成本太高。」

**处理**：脆弱的 UI 测试通常是因为测试依赖了实现细节（CSS class、DOM 结构），而不是用户可见的行为。

```typescript
// ❌ 脆弱：依赖 CSS class
expect(container.querySelector('.error-message')).toBeInTheDocument();

// ✅ 稳定：测试用户看到的文字
expect(screen.getByText('Email is required')).toBeInTheDocument();

// ❌ 脆弱：依赖 DOM 层级
expect(wrapper.find('div > p').first().text()).toBe('Hello');

// ✅ 稳定：通过角色或标签查找
expect(screen.getByRole('heading', { name: 'Hello' })).toBeInTheDocument();
```

---

## TDD 快速参考

| 阶段 | 做什么 | 验证 |
|------|---------|------|
| RED | 写描述期望行为的测试 | 运行，确认因为正确原因失败 |
| GREEN | 写最少代码让测试通过 | 运行，确认测试通过 |
| REFACTOR | 整理代码结构 | 每次修改后运行，确认仍然全绿 |

**不能跳过的检查**：
- RED：必须看到测试失败（不能直接假设失败）
- GREEN：代码可以丑，但测试必须通过
- REFACTOR：不添加新功能，只整理

---

## 下一步

- Code Review 循环：[03-code-review.md](./03-code-review.md)
- 端到端示例（含 TDD 实战）：[04-worked-examples.md](./04-worked-examples.md)
- 返回中级目录：[README.md](./README.md)
