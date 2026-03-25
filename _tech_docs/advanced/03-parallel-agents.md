# 并行子 Agent：深入指南

Superpowers 的 `dispatching-parallel-agents` skill 提供了调度多个独立子 agent 并行工作的能力。本文深入讲解判断依据、精确指令写法、具体案例，以及如何整合并行结果。

---

## 核心判断：什么时候并行是对的

### 依赖性检验

```
任务 A 和任务 B 可以并行，当且仅当：

  B 的「最优做法」不依赖 A 的输出
  AND
  A 和 B 不写同一个文件 / 共享状态
```

**实际判断步骤**：

1. 写下任务 A 和任务 B
2. 问：「如果 A 先完成了，B 的做法会改变吗？」
   - 是 → 串行（B 依赖 A）
   - 否 → 继续下一步
3. 问：「A 和 B 会写同一个文件吗？会操作同一个数据库表的 migration 吗？」
   - 是 → 串行（写冲突）
   - 否 → 可以并行

### 典型可并行场景

```
场景 1：独立模块的 bug 修复
  - Agent A：修复 auth 模块里的 token 过期处理 bug
  - Agent B：修复 payment 模块里的重试逻辑 bug
  判断：不同模块、不同文件 → ✅ 并行

场景 2：并行文档编写
  - Agent A：编写 UserService 的 API 文档
  - Agent B：编写 OrderService 的 API 文档
  - Agent C：编写 PaymentService 的 API 文档
  判断：互不影响 → ✅ 并行，且可以 3 个同时

场景 3：技术调研
  - Agent A：调查 Redis 作为缓存方案的优缺点
  - Agent B：调查 Memcached 作为缓存方案的优缺点
  判断：独立研究，只输出报告 → ✅ 并行

场景 4：同时修复多个 lint 错误
  - Agent A：修复 src/api/ 里的所有 any 类型警告
  - Agent B：修复 src/utils/ 里的所有 any 类型警告
  判断：不同目录 → ✅ 并行（前提：utils 和 api 没有共享文件）
```

### 典型不可并行场景

```
场景 1：任务有输出依赖
  - Agent A：分析当前数据库结构，决定最优的索引策略
  - Agent B：实现 Agent A 决定的索引（migration 脚本）
  判断：B 依赖 A 的输出 → ❌ 串行

场景 2：共享文件
  - Agent A：重构 src/config.ts，简化配置管理
  - Agent B：在 src/config.ts 里添加新的环境变量
  判断：同一个文件 → ❌ 串行（merge 冲突 + 逻辑冲突）

场景 3：一个任务的发现可能推翻另一个的假设
  - Agent A：调查 auth bug，发现根因可能在 session 管理
  - Agent B：同时修复 auth 表现
  判断：A 的发现可能让 B 的修复方向完全错误 → ❌ 先让 A 完成调查

场景 4：共享的 migration 文件
  - Agent A：给 users 表加列
  - Agent B：给 users 表添加索引
  判断：都在操作 users 表 migration → ❌ 串行（migration 有序执行要求）
```

---

## 子 Agent 指令模板

### 子 agent 的信息隔离特性

每个子 agent 在**全新的上下文**里启动。它不知道：
- 你们之间的对话历史
- 其他子 agent 在做什么
- 主 agent 的思考过程

这是设计特性，不是 bug。优点：子 agent 不受错误决定的影响，专注于它的任务。代价：你必须在指令里提供所有必要上下文。

### 精确指令的六要素

```
[1] 目标：这个 agent 要完成什么（具体、可验证的结果）
[2] 范围边界：只做什么，不做什么（防止 agent 过度扩张）
[3] 必要上下文：相关文件路径、接口定义、约束条件
[4] 已知信息：你已经调查过的内容（避免 agent 重复踩坑）
[5] 成功标准：怎么知道任务完成了（可以是「测试全过」「生成了文件 X」）
[6] 汇报格式：返回什么格式的结果
```

### 指令模板（通用）

```
任务：[一句话描述目标]

范围：
- 只修改 [指定目录/文件]
- 不要修改 [排除的文件]
- 不要做 [超出范围的操作]

上下文：
- 相关文件：[路径列表]
- 接口定义：[关键接口或类型，内联或引用文件]
- 已知情况：[你已经确认的事实]

成功标准：
- [可验证的条件 1]
- [可验证的条件 2]

完成后返回：
- [结果摘要格式]
- [如果遇到问题，具体说明什么阻止了你]
```

---

## 具体案例：完整指令示例

### 案例 1：并行修复三个独立 bug

**背景**：CI 报告三个测试失败，分析后确认根因不同。

**主 agent 的任务分配**：

```
# Agent A 的指令
任务：修复 src/auth/token.ts 里的 token 刷新 bug。

范围：
- 只修改 src/auth/ 目录下的文件
- 不要修改认证流程的其他部分
- 不要修改测试文件（只修复实现）

上下文：
- 失败的测试：src/auth/__tests__/token.test.ts，测试名「should refresh expired token」
- 错误信息：「TypeError: Cannot read property 'exp' of undefined」
- 相关文件：src/auth/token.ts（L45-L78，刷新逻辑）
- 已知情况：token.decode() 在 token 格式不标准时返回 null，但刷新函数没有处理这个 case

成功标准：
- src/auth/__tests__/token.test.ts 里的所有测试通过
- 不引入新的 TypeScript 错误

完成后返回：
- 修改了哪些文件（文件路径 + 简述改动）
- 修复策略（用一句话描述根因和解决方式）
```

```
# Agent B 的指令
任务：修复 src/payment/retry.ts 里的无限重试 bug。

范围：
- 只修改 src/payment/ 目录下的文件
- 不要修改支付流程的其他部分（provider 调用、webhook 处理）

上下文：
- 失败的测试：src/payment/__tests__/retry.test.ts，测试名「should stop after max retries」
- 错误信息：测试超时（无限循环）
- 相关文件：src/payment/retry.ts（L12-L34，重试逻辑）
- 已知情况：retryCount 变量在异步路径里没有正确递增，导致永远不触发停止条件

成功标准：
- src/payment/__tests__/retry.test.ts 里的所有测试通过
- 重试次数确实被 MAX_RETRIES 限制（3 次）

完成后返回：
- 修改了哪些文件
- 修复策略
```

```
# Agent C 的指令
任务：修复 src/notifications/email.ts 里的模板渲染 bug。

范围：
- 只修改 src/notifications/ 目录下的文件

上下文：
- 失败的测试：src/notifications/__tests__/email.test.ts，测试名「should render user name in subject」
- 错误信息：期望 "Hello, Alice"，实际得到 "Hello, {{user.name}}"
- 相关文件：src/notifications/email.ts（L67-L89，模板渲染）
- 已知情况：模板变量替换只处理了 body，没有处理 subject

成功标准：
- src/notifications/__tests__/email.test.ts 里的所有测试通过

完成后返回：
- 修改了哪些文件
- 修复策略
```

### 案例 2：并行技术调研

**背景**：需要决定选用哪个状态管理方案，先并行调研再决定。

```
# Agent A：Redux Toolkit 调研
任务：评估 Redux Toolkit 是否适合我们的 React 应用。

范围：
- 只做调研，不写任何实现代码
- 只针对我们当前的技术栈（React 18, TypeScript 5）

上下文：
- 当前应用规模：~50 个组件，5 个主要功能模块
- 主要状态需求：用户认证状态、购物车、搜索过滤条件
- 团队规模：4 人，都熟悉 React hooks 但没有 Redux 经验
- 相关约束：bundle size 敏感，目标 < 150KB gzipped

成功标准：
- 回答以下问题：学习曲线、bundle size 影响、适合的规模、典型 boilerplate 量

返回格式（Markdown）：
## Redux Toolkit 评估
### 学习曲线（1-10，10 最难）
### Bundle size 影响
### 我们的规模下的适用性
### 典型 boilerplate 示例（一个简单 slice）
### 推荐/不推荐及理由
```

```
# Agent B：Zustand 调研
任务：评估 Zustand 是否适合我们的 React 应用。

[上下文与 Agent A 相同...]

返回格式：
## Zustand 评估
### 学习曲线
### Bundle size 影响
### 我们的规模下的适用性
### 典型用法示例（一个简单 store）
### 推荐/不推荐及理由
```

**整合两份报告**（主 agent 完成）：

```
收到 Agent A 和 Agent B 的报告后：

1. 对比关键维度（学习曲线、bundle size、适用性）
2. 结合我们的实际约束（团队没有 Redux 经验 + bundle size 敏感）
3. 做出决定，写一份 <100 行的决策文档保存到 docs/decisions/state-management.md
```

---

## 汇总并行结果的检查清单

子 agent 返回结果后，在整合之前必须做这些检查：

### 1. 检查冲突

```
□ 两个 agent 是否都修改了某个共享文件？
  → 如果是，需要手动 merge，不能直接用其中一个的结果

□ 两个 agent 的修改是否在逻辑上互相矛盾？
  （例如：A 假设函数 X 存在，B 删除了函数 X）
  → 如果是，串行化处理，让 B 知道 A 的修改

□ 两个 agent 使用了相同的变量名/函数名但含义不同？
  → 检查命名冲突
```

### 2. 独立验证每个结果

```
□ 每个 agent 的修改是否通过了它负责的测试？
  → 分别运行：npm test src/auth/  和  npm test src/payment/

□ 如果 agent 汇报「成功」，是否真的通过了验证？
  → 不要只看 agent 的汇报，自己运行测试确认
```

### 3. 集成验证

```
□ 所有 agent 的修改合并后，全量测试仍然通过？
  → 运行完整的测试套件（npm test）

□ 类型检查仍然通过？
  → 运行 tsc --noEmit

□ Lint 没有新错误？
  → 运行 eslint --max-warnings 0
```

---

## 常见错误模式

### 错误 1：指令太模糊

```
❌ 差的指令：
  「修复 auth 相关的 bug」
  
  问题：什么叫「auth 相关」？agent 可能修改了超出范围的文件，也可能遗漏了关键文件。

✅ 好的指令：
  「修复 src/auth/token.ts 里的 token 刷新 bug。
   失败的测试是 token.test.ts 里的 "should refresh expired token"。
   只修改 src/auth/ 目录下的文件。」
```

### 错误 2：遗漏关键上下文

```
❌ 差的指令：
  「给 UserService 写文档。」
  
  问题：UserService 在哪里？接口是什么？文档放哪里？格式是什么？
  agent 会做出一堆假设，结果可能完全不符合你的期望。

✅ 好的指令：
  「给 src/services/UserService.ts 写 JSDoc 文档。
   接口定义见该文件的导出类型。
   格式参考 src/services/OrderService.ts 的现有文档风格。
   直接修改 UserService.ts 文件，不需要生成单独的文档文件。」
```

### 错误 3：把有依赖的任务强行并行

```
❌ 错误的并行：
  「Agent A 分析当前 DB 结构，决定最优索引；
   Agent B 同时写 migration 来添加索引。」
  
  问题：A 还没决定加什么索引，B 怎么写？B 只能做假设，很可能做错。

✅ 正确做法：
  先让 A 完成，产出「建议添加的索引列表」。
  然后把这个列表作为上下文，让 B 写 migration。
```

### 错误 4：不验证就整合

```
❌ 错误做法：
  「三个 agent 都说完成了，直接 commit。」
  
  问题：agent 可能汇报「完成」但实际上遗漏了边缘情况，或者修改引入了新 bug。

✅ 正确做法：
  每个 agent 完成后，先分别跑各自负责的测试；
  全部通过后，跑全量测试；
  全量测试通过才算真正完成。
```

---

## 并行的收益分析

并行子 agent 的实际提速效果取决于任务类型：

| 场景 | 串行时间估计 | 并行时间估计 | 加速比 |
|------|-----------|-----------|------|
| 3 个独立 bug 修复（每个 5 分钟） | 15 分钟 | ~7 分钟（含整合） | ~2x |
| 5 个模块文档（每个 3 分钟） | 15 分钟 | ~5 分钟 | ~3x |
| 2 个技术方案调研（每个 10 分钟） | 20 分钟 | ~12 分钟（含决策） | ~1.7x |

注意：并行有「协调成本」（写指令、检查冲突、整合），通常 15-30% 的额外时间。并行任务越多、每个任务越独立，收益越大。

---

## 下一步

- 团队治理中的子 agent 策略：[04-team-governance.md](./04-team-governance.md)
- 演进设计中的子 agent 用法：[07-advanced-patterns.md](./07-advanced-patterns.md)
- 返回高级目录：[README.md](./README.md)
