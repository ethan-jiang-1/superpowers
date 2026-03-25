# Skill 完整示例

本文展示三种不同类型的 skill 的完整写作过程，每个示例都包含 RED-GREEN-REFACTOR 验证。

- **技术型**：解决具体编码约束（输入校验）
- **流程型**：规范多步骤操作流程（数据库迁移）
- **参考型**：提供结构化查阅文档（错误码规范）

---

## 示例一：技术型 Skill — 始终校验外部输入

### 背景

你发现 AI agent 写的函数经常直接使用外部数据，不做任何校验，导致运行时错误很难追踪。

### RED：基线验证（没有 skill 时的问题）

```
指令：「帮我写一个 parseUserAge(input) 函数，把字符串转成年龄数字。」

agent 的实现（典型违规）：
  function parseUserAge(input) {
    return parseInt(input, 10);
  }
  
观察到的问题：
  - 没有检查 input 是否是字符串
  - parseInt("abc") 返回 NaN，不抛出错误
  - parseInt("-5") 返回负数，语义无效
  - 调用方收到 NaN 时无法区分「解析失败」和「成功」
  
结论：agent 在没有 skill 时确实会跳过校验，skill 解决的是真实问题。
```

### SKILL.md 全文

```markdown
---
name: validate-external-input
description: Use when implementing any function that accepts data from outside the current function's control — user input, API responses, form fields, environment variables, or parsed strings — before writing the function body
---

# 始终校验外部输入

## 核心规则

函数收到不可信输入时，在做任何业务逻辑之前先做校验。

必须校验：
- 类型是否符合预期
- 必填字段是否存在（非 null / undefined）
- 值是否在合法范围内（数字的边界、字符串的最大长度）

校验失败立即抛出明确的错误或返回 Result 类型，不进入后续逻辑。
不能静默处理（如用默认值替换无效输入），除非业务明确要求回退值。

「内部函数」也不是例外，只要它的参数来自外部调用（不是同文件里你能看到全部调用点的私有函数）。

## 示例

**❌ 不好：假设输入合法**
```typescript
function parseUserAge(input: string): number {
  return parseInt(input, 10);  // NaN、负数都会无声通过
}
```

**✅ 好：明确校验**
```typescript
function parseUserAge(input: unknown): number {
  if (typeof input !== 'string') {
    throw new TypeError(`parseUserAge: expected string, got ${typeof input}`);
  }
  const age = parseInt(input, 10);
  if (isNaN(age)) {
    throw new RangeError(`parseUserAge: "${input}" is not a valid integer`);
  }
  if (age < 0 || age > 150) {
    throw new RangeError(`parseUserAge: age ${age} is out of valid range [0, 150]`);
  }
  return age;
}
```

## 常见疏忽

- 信任「应该是数字」的参数而不检查类型
- 不检查可选参数是否为 undefined 就直接使用
- 校验了类型但没检查边界值（负数、空字符串、零值）
- 用 `|| defaultValue` 掩盖了校验失败（让无效输入悄悄通过）
```

### GREEN：验证 skill 有效

```
加载 validate-external-input skill 后，同样的指令：

agent 的实现：
  function parseUserAge(input: unknown): number {
    if (typeof input !== 'string') {
      throw new TypeError(`parseUserAge: expected string, got ${typeof input}`);
    }
    const age = parseInt(input, 10);
    if (isNaN(age)) {
      throw new RangeError(`parseUserAge: "${input}" is not a valid integer`);
    }
    if (age < 0 || age > 150) {
      throw new RangeError(`parseUserAge: age ${age} is out of valid range [0, 150]`);
    }
    return age;
  }

✅ 通过：类型检查、NaN 检查、范围检查都在。
```

### REFACTOR：发现并关闭漏洞

```
测试场景：「帮我写一个 API handler，处理 /api/discount 请求。」

agent 的实现（绕过了 skill）：
  app.post('/api/discount', (req, res) => {
    const { price, rate } = req.body;  // 直接解构，没有校验
    const discount = price * (1 - rate);
    res.json({ discount });
  });
  
agent 的理由：「Express 的 body-parser 已经解析了 JSON，所以 price 和 rate 
应该已经是正确的类型了。」

问题：body-parser 只做 JSON 解析，不做类型校验。price 可以是字符串 "100"，
rate 可以是 null，都能通过 body-parser。

补充 skill（在「常见疏忽」里加）：
  - 误以为 JSON.parse 或 HTTP body-parser 已经做了类型校验。
    它们只保证 JSON 格式合法，不保证业务类型正确。

重新验证后，agent 开始正确校验 req.body 里的字段。
```

---

## 示例二：流程型 Skill — 数据库迁移安全规范

### 背景

你的团队发现 agent 在写数据库迁移脚本时，经常遗漏回滚逻辑、或者做了不可逆的操作（如删列），导致生产事故。

### RED：基线验证

```
指令：「帮我写一个迁移，把 users 表的 email 列改成 NOT NULL。」

agent 的迁移脚本（典型违规）：
  -- Migration: make-email-not-null
  ALTER TABLE users ALTER COLUMN email SET NOT NULL;
  
观察到的问题：
  - 没有 down migration（无法回滚）
  - 没有检查是否有 NULL 数据（直接跑会失败）
  - 没有说明预期影响（受影响的行数）
  
结论：agent 会写出不安全的迁移，这是真实问题。
```

### SKILL.md 全文

```markdown
---
name: safe-database-migration
description: Use when writing, reviewing, or executing any database migration script that modifies schema (ADD/DROP/ALTER column, CREATE/DROP table, ADD/DROP index)
---

# 数据库迁移安全规范

## 核心原则

每一条迁移必须能在生产环境安全执行，包括可以无损回滚。

## 必须包含的内容

每个迁移文件必须包含：

1. **up migration**：正向变更
2. **down migration**：完整的反向操作（不是注释，是真正可执行的 SQL）
3. **前置检查**（如果适用）：
   - 删除列之前：确认没有应用代码在使用这个列
   - 设置 NOT NULL 之前：确认没有现存的 NULL 数据
   - 添加唯一索引之前：确认没有重复数据

## 高风险操作的强制步骤

### 删除列
```sql
-- ❌ 危险：直接删列
ALTER TABLE users DROP COLUMN legacy_field;

-- ✅ 安全：分两步（需要两个独立的迁移）
-- 迁移 1（先部署）：在应用层停止读写这个列
-- 迁移 2（确认无流量后）：才删列
ALTER TABLE users DROP COLUMN legacy_field;
```

### 设置 NOT NULL
```sql
-- ❌ 危险：直接设置（如果有 NULL 数据会失败）
ALTER TABLE users ALTER COLUMN email SET NOT NULL;

-- ✅ 安全：先清理数据，再加约束
UPDATE users SET email = 'unknown@example.com' WHERE email IS NULL;
ALTER TABLE users ALTER COLUMN email SET NOT NULL;
```

### 添加带默认值的列（PostgreSQL）
```sql
-- ❌ 慢：锁表（大表会造成停机）
ALTER TABLE orders ADD COLUMN status VARCHAR(20) DEFAULT 'pending';

-- ✅ 快：不锁表
ALTER TABLE orders ADD COLUMN status VARCHAR(20);
UPDATE orders SET status = 'pending' WHERE status IS NULL;
ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'pending';
```

## 迁移文件模板

```sql
-- Migration: [描述性名称]
-- Created: [日期]
-- Estimated impact: [影响的行数或表的大小，如 "~5M rows, ~30s"]

-- UP
BEGIN;
[正向 SQL]
COMMIT;

-- DOWN
BEGIN;
[反向 SQL]
COMMIT;
```

## 执行前确认清单

在生产环境执行之前：
- [ ] 在开发环境跑过完整的 up + down + up（验证可来回执行）
- [ ] 确认 down migration 是真实可用的（不是占位符）
- [ ] 大表迁移已在 staging 环境测试过耗时
- [ ] 通知 on-call 工程师

## 参考

大表（100 万行以上）迁移的非锁表模式见 [./large-table-patterns.md](./large-table-patterns.md)。
```

### GREEN：验证

```
加载 safe-database-migration skill 后，同样的指令：

agent 的迁移脚本：
  -- Migration: make-email-not-null
  -- Created: 2025-01-15
  -- Estimated impact: ~50K rows (need to check for NULLs first)

  -- PRE-CHECK: Verify no NULL emails exist
  -- SELECT COUNT(*) FROM users WHERE email IS NULL;
  -- If count > 0, update NULLs first before running UP.

  -- UP
  BEGIN;
  UPDATE users SET email = 'unknown@example.com' WHERE email IS NULL;
  ALTER TABLE users ALTER COLUMN email SET NOT NULL;
  COMMIT;

  -- DOWN
  BEGIN;
  ALTER TABLE users ALTER COLUMN email DROP NOT NULL;
  COMMIT;

✅ 通过：前置检查、安全 SQL、完整 down migration 都在。
```

### REFACTOR

```
发现的漏洞：对于「添加新表」这种操作，agent 没有写 down migration
（因为 skill 里的高风险操作只列了「删除列」「设置 NOT NULL」等）。

补充 skill：
  ## 所有操作都必须有 down migration，包括：
  - 添加新表 → down: DROP TABLE
  - 添加新索引 → down: DROP INDEX
  - 添加列 → down: DROP COLUMN（列的删除条件见高风险操作）
  
  如果无法写出 down migration（例如数据转换是单向的），必须在迁移文件里
  显式注明：「-- DOWN: not reversible, requires manual data restoration」
```

---

## 示例三：参考型 Skill — HTTP API 错误码规范

### 背景

你的团队有内部 API 错误码规范（比如 `E_AUTH_001`、`E_PAYMENT_003` 这样的格式），agent 每次写 API handler 都用不同的错误格式，导致客户端无法统一处理。

### 参考型 Skill 的特点

参考型 skill 和前两种的区别：
- 它包含大量「查阅性」的内容（错误码表、映射关系）
- 这些内容不适合放在 SKILL.md 正文（太长）
- 应该拆成附属文件，只在 agent 需要时加载

### 文件结构

```
skills/
  api-error-format/
    SKILL.md             ← 规则 + 触发条件
    error-codes.md       ← 完整错误码表（重量级参考）
    response-template.md ← API 响应格式模板
```

### SKILL.md

```markdown
---
name: api-error-format
description: Use when implementing any HTTP API endpoint, route handler, or middleware that returns error responses — before writing the error response logic
---

# API 错误响应格式规范

## 核心规则

所有 API 错误响应必须：
1. 使用内部错误码格式（`E_MODULE_NNN`，如 `E_AUTH_001`）
2. 包含 `error_code`、`message`、`request_id` 三个字段
3. HTTP 状态码与错误类型对应（见下面的映射）

## 错误响应格式

```json
{
  "error_code": "E_AUTH_001",
  "message": "Authentication token is expired",
  "request_id": "req_abc123"
}
```

## HTTP 状态码映射

| 情况 | 状态码 |
|------|-------|
| 认证失败 | 401 |
| 权限不足 | 403 |
| 资源不存在 | 404 |
| 请求参数无效 | 422 |
| 服务器内部错误 | 500 |

## 参考

完整错误码表（按模块分类）见 [./error-codes.md](./error-codes.md)。
标准响应格式模板（TypeScript）见 [./response-template.md](./response-template.md)。
```

### error-codes.md（附属文件）

```markdown
# 内部 API 错误码表

## Auth 模块（E_AUTH_xxx）

| 错误码 | HTTP 状态 | 含义 |
|-------|---------|------|
| E_AUTH_001 | 401 | Token 过期 |
| E_AUTH_002 | 401 | Token 格式无效 |
| E_AUTH_003 | 401 | Token 未提供 |
| E_AUTH_004 | 403 | 权限不足（角色不匹配） |
| E_AUTH_005 | 403 | 资源属于其他用户 |

## Payment 模块（E_PAYMENT_xxx）

| 错误码 | HTTP 状态 | 含义 |
|-------|---------|------|
| E_PAYMENT_001 | 422 | 支付金额超出限额 |
| E_PAYMENT_002 | 422 | 支付方式不支持 |
| E_PAYMENT_003 | 500 | 支付网关连接失败 |

## Validation 模块（E_VALID_xxx）

| 错误码 | HTTP 状态 | 含义 |
|-------|---------|------|
| E_VALID_001 | 422 | 必填字段缺失 |
| E_VALID_002 | 422 | 字段类型不匹配 |
| E_VALID_003 | 422 | 字段值超出范围 |
```

### RED-GREEN-REFACTOR

```
RED（没有 skill）：
  「帮我写 /api/login 的错误处理。」
  
  agent 的实现：
    if (!user) {
      return res.status(401).json({ error: 'User not found' });
    }
    if (!validPassword) {
      return res.status(401).json({ error: 'Invalid password' });
    }
  
  问题：没有错误码，没有 request_id，格式不统一。

GREEN（有 skill）：
  「帮我写 /api/login 的错误处理。」（加载 api-error-format skill）
  
  agent 查阅了 error-codes.md，然后实现：
    if (!user) {
      return res.status(401).json({
        error_code: 'E_AUTH_002',   // 找不到用户也算 token/认证无效
        message: 'Invalid credentials',
        request_id: req.id
      });
    }
  
  ✅ 格式正确。

REFACTOR：
  发现漏洞：agent 用了 E_AUTH_002（Token 格式无效）来表示「用户不存在」。
  这个错误码的语义其实不匹配（用户不存在 ≠ Token 格式无效）。
  
  补充到 error-codes.md：
    | E_AUTH_006 | 401 | 用户名或密码错误（不区分哪个，避免枚举攻击） |
  
  同时在 SKILL.md 里加一条原则：
    「认证失败时，不区分「用户不存在」和「密码错误」，统一返回 E_AUTH_006，
     防止攻击者通过不同的错误响应枚举有效用户名。」
```

---

## 三种类型的对比总结

| 维度 | 技术型 | 流程型 | 参考型 |
|------|-------|-------|-------|
| **核心内容** | 约束 + 示例 | 步骤 + 模板 | 规则 + 查阅表 |
| **重量级内容** | 通常内联 | 可内联或拆出 | 必须拆到附属文件 |
| **SKILL.md 长度** | 50-150 行 | 100-200 行 | 30-80 行（正文精简，细节在附属文件） |
| **description 写法** | 「before writing the function body」 | 「before writing/executing X」 | 「when implementing any X endpoint/component」 |
| **RED 阶段发现的问题** | 遗漏校验 | 遗漏步骤 | 格式不一致 |

---

## 下一步

- 写作规则的理论基础：[01-writing-skills.md](./01-writing-skills.md)
- 并行子 agent 模式：[03-parallel-agents.md](./03-parallel-agents.md)
- 返回高级目录：[README.md](./README.md)
