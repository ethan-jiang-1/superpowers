# Systematic Debugging：根因调查指南

`systematic-debugging` skill 覆盖所有「有 bug、测试失败、意外行为」的场景。本文包含四阶段流程详解，以及异步 bug、竞争条件、性能问题这三类常见但难以调试的场景的具体方法。

---

## 核心铁律

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
（没有完成根因调查，不得提出任何修复方案）
```

这条规则在以下情况最难遵守——也最需要遵守：

- **「原因很明显」时**：越觉得明显越要走流程，「明显」可能只是错误假设
- **时间紧时**：系统化比反复猜改更快，因为不会引入新问题
- **已经试了很多次没成功时**：这时候最应该回到阶段 1 重新开始，不是继续试第 N+1 种猜法

---

## 四个阶段

### 阶段 1：根因调查（必须先于阶段 2 完成）

**1. 仔细读错误信息**

不要跳过 warning，不要只看最后一行。堆栈里的行号、文件路径通常直接指向根因。

```
❌ 只看最后一行：
   "Error: connection refused"
   → 直接猜「数据库挂了」

✅ 读完整堆栈：
   Error: connect ECONNREFUSED 127.0.0.1:5432
     at TCPConnectWrap.afterConnect [as oncomplete] (net.js:1141:16)
   
   → 5432 是 PostgreSQL 默认端口，本地没有在跑 PostgreSQL
   → 根因：开发环境没有启动数据库，或数据库 URL 配置错误
```

**2. 能稳定复现吗？**

如果不能稳定复现，先收集数据（加日志、监控特定输入），不要猜。偶发性 bug 通常有特定的触发条件，找到触发条件比猜更快。

**3. 最近改了什么？**

```bash
git log --oneline -10     # 最近 10 个 commit
git diff HEAD~1           # 和上一个 commit 的差异
git diff main..HEAD       # 和主分支的差异
```

Bug 几乎总是和最近的变化有关。

**4. 多组件系统：加诊断插桩**

如果系统有多个组件（前端→API→数据库、CI→build→sign），在**每个组件边界**加临时日志，跑一次，看数据在哪个边界断了。

```
❌ 猜：「应该是 API 的问题」→ 改 API → 还是有问题
   → 猜：「可能是数据库」→ 改数据库 → ……

✅ 插桩：
   - 前端：console.log('Request sent:', requestBody)
   - API 入口：console.log('Request received:', req.body)
   - 数据库调用前：console.log('DB query:', query, params)
   - 数据库调用后：console.log('DB result:', result)
   
   跑一次，看哪个边界的输出不对 → 缩小到那个组件
```

---

### 阶段 2：假设形成

列出 2-3 个可能的根因假设，按可能性排序，每个假设要有明确的「如果是这个，期望看到 Y」的验证逻辑。

```
假设 1（最可能，60%）：createUser 收到的 user 对象没有 email 字段
  验证：加日志打印 user 对象，看 email 是否存在

假设 2（次可能，30%）：email validation 库对某些输入 throw 而不是 return false
  验证：在测试环境构造边界输入（空字符串、undefined、emoji 等）直接调用

假设 3（不太可能，10%）：数据库 null constraint 比预期更严格
  验证：查看数据库 schema，确认 email 列的约束
```

---

### 阶段 3：最小验证

为最可能的假设设计**最小验证步骤**：

- **加一行日志**（而不是全面重写）
- **构造一个特定输入**（而不是「跑完整测试套件看哪个失败」）
- **查一条数据库记录**（而不是分析整个数据模式）

最小验证的目的是：**用最少的代价确认或否定一个假设**，然后推进到下一个假设，或者确认根因。

---

### 阶段 4：修复 + 回归测试

确认根因之后：

1. 写一个专门**测试这个根因场景**的测试
2. 运行它，确认**它先失败**（RED：测试描述了 bug）
3. 修复代码
4. 运行测试，确认**它通过**（GREEN：bug 修了）
5. 运行完整测试套件，确认没有回归

**为什么要先写测试再修复**：这不是 TDD 的仪式感，而是确认「这个修复真的修了我以为的东西」的唯一方法。如果你直接修代码，你不知道修复是否真的触及了根因，还是只修了症状。

---

## 场景：异步 bug（Race Condition）

### 特征

- 结果不稳定：有时对，有时错
- 并发请求时才出问题
- 本地单测通过，但集成环境失败

### 调查方法

**步骤 1：确认竞争条件存在**

在相关代码里加时间戳日志，观察事件顺序：

```javascript
// 在所有异步操作入口和出口加日志
async function processOrder(orderId) {
  console.log(`[${Date.now()}] processOrder START: ${orderId}`);
  
  const order = await getOrder(orderId);
  console.log(`[${Date.now()}] getOrder DONE: ${orderId}`);
  
  await updateInventory(order.items);
  console.log(`[${Date.now()}] updateInventory DONE: ${orderId}`);
  
  await chargePayment(order.total);
  console.log(`[${Date.now()}] chargePayment DONE: ${orderId}`);
}
```

如果并发调用时，日志显示两个 `processOrder` 的事件交错，就确认了竞争条件。

**步骤 2：找到共享状态**

竞争条件总是和「多个操作修改同一个共享状态」有关。检查：

- 全局变量或模块级变量
- 数据库中的行（两个请求同时读然后写）
- 文件系统（两个进程写同一文件）
- 缓存（读-改-写序列不是原子的）

**步骤 3：构造最小可复现测试**

```javascript
test('concurrent orders do not cause inventory corruption', async () => {
  // 初始库存：10 个
  await db.inventory.update({ productId: '123', quantity: 10 });
  
  // 并发下 3 个订单，每个买 4 个
  await Promise.all([
    processOrder({ productId: '123', quantity: 4 }),
    processOrder({ productId: '123', quantity: 4 }),
    processOrder({ productId: '123', quantity: 4 }),
  ]);
  
  // 期望：第 3 个订单失败（库存不够），库存应该是 2 或 6
  const inventory = await db.inventory.findOne({ productId: '123' });
  expect(inventory.quantity).toBeGreaterThanOrEqual(0); // 不能变成负数
  expect(inventory.quantity).toBeLessThanOrEqual(10);   // 不能超过初始值
});
```

---

## 场景：异步 Bug（Promise 状态不对）

### 特征

- 函数返回了值，但调用方拿到的是 `undefined` 或 `Promise {pending}`
- 测试里 `expect` 的值和预期不符，但代码逻辑看起来对

### 常见原因和调查方法

**原因 1：忘记 return Promise**

```javascript
// ❌ 函数没有 return，实际返回 undefined
async function getUserEmail(userId) {
  const user = await db.findUser(userId);
  user.email; // 没有 return！
}

// 调试：在每个分支加 console.log 打印实际返回值
async function getUserEmail(userId) {
  const user = await db.findUser(userId);
  console.log('About to return:', user.email);
  return user.email;
}
```

**原因 2：Promise 链中间丢失了 await**

```javascript
// ❌ 中间某步没有 await，后续拿到 Promise 对象不是值
async function processUser(userId) {
  const user = db.findUser(userId); // 忘记 await！
  console.log(user); // 打印的是 Promise {pending}，不是 user 对象
  return user.email; // undefined，因为 Promise 对象没有 .email
}
```

**调查**：在每个 `await` 前后加日志，确认每步的实际值类型：

```javascript
async function processUser(userId) {
  console.log('Step 1: calling db.findUser');
  const userPromise = db.findUser(userId);
  console.log('Step 1 result type:', typeof userPromise, userPromise instanceof Promise);
  
  const user = await userPromise;
  console.log('Step 2 user:', user);
  
  return user.email;
}
```

---

## 场景：性能问题

### 特征

- 特定操作明显比预期慢
- 在某些数据量或负载下才出现
- CPU 或内存使用率异常

### 调查方法

**步骤 1：先测量，再优化**

```
❌ 直觉优化：「这个循环可能慢，加个缓存」
   → 优化了错误的地方，性能没改善

✅ 先测量：用 console.time / performance.now / profiler 找热点
```

```javascript
// 粗粒度测量：找最慢的操作
console.time('getUserList');
const users = await UserService.getAll();
console.timeEnd('getUserList');

console.time('renderUsers');
const html = renderUserList(users);
console.timeEnd('renderUsers');

// 输出：
// getUserList: 2300ms  ← 这里是瓶颈
// renderUsers: 12ms
```

**步骤 2：数据库慢查询检查**

```sql
-- PostgreSQL：找执行时间 > 1 秒的查询
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 1000
ORDER BY mean_exec_time DESC;

-- EXPLAIN ANALYZE：看查询计划
EXPLAIN ANALYZE
SELECT * FROM users WHERE email LIKE '%@example.com';
-- 如果看到 Seq Scan（全表扫描），说明缺少索引
```

**步骤 3：N+1 查询问题**

```javascript
// ❌ N+1：每个 user 都发一个查询
const users = await User.findAll();
for (const user of users) {
  user.orders = await Order.findByUserId(user.id); // N 次查询
}

// 调查方式：在 ORM 日志里看 SQL 条数
// 如果 100 个用户产生了 101 个 SQL，就是 N+1

// ✅ 修复：JOIN 或 eager loading
const users = await User.findAll({ include: [Order] }); // 1 次查询
```

**步骤 4：内存泄漏检查**

```javascript
// 检查：内存是否随请求数增长而不释放
const used = process.memoryUsage();
console.log(`Heap used: ${used.heapUsed / 1024 / 1024} MB`);

// 如果持续增长（每次请求后内存没有恢复），可能有泄漏
// 常见原因：
// - 全局数组/Map 不断 push 但没有清理
// - 事件监听器没有 removeListener
// - 闭包持有大对象的引用
```

---

## 调试工具箱

| 工具 | 适用场景 |
|------|---------|
| `console.log` + 时间戳 | 异步顺序问题、值追踪 |
| `console.time` / `console.timeEnd` | 粗粒度性能测量 |
| `git bisect` | 回归：找到是哪个 commit 引入的 bug |
| `EXPLAIN ANALYZE` | 数据库慢查询 |
| Node.js `--inspect` + Chrome DevTools | CPU profiling、内存堆快照 |
| `jest --verbose` | 找到具体失败的测试 |
| `jest --runInBand` | 排除测试并发引起的问题 |

### git bisect 用法（找到引入 bug 的 commit）

```bash
# 开始 bisect
git bisect start

# 标记当前版本（有 bug）
git bisect bad

# 标记已知好的版本（比如上次发版的 tag）
git bisect good v1.2.3

# git 自动切换到中间的 commit
# 测试是否有 bug，然后告诉 git：
git bisect good  # 这个版本没问题
# 或
git bisect bad   # 这个版本有问题

# git 继续二分，直到找到引入 bug 的具体 commit
# 找到后：
git bisect reset  # 回到原来的状态
```

---

## 下一步

- 验证清单模板：[06-verification.md](./06-verification.md)
- 完整示例（含 bug fix）：[04-worked-examples.md](./04-worked-examples.md)
- 返回中级目录：[README.md](./README.md)
