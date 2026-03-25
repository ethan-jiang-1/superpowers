# 向上游贡献

本文覆盖向 Superpowers 上游仓库提 PR 的完整流程，包括 Anthropic 官方 skill 写作资源、贡献前的自检清单，以及好 skill 与差 skill 的对比分析。

---

## Anthropic 官方资源

Superpowers 仓库自带了从 Anthropic 官方文档提取的 skill 写作参考：

```
skills/writing-skills/
  SKILL.md                           ← 触发条件：writing a new skill
  anthropic-best-practices.md        ← 官方最佳实践汇总
  testing-skills-with-subagents.md   ← 用子 agent 测试 skill 的方法
  persuasion-principles.md           ← 让 agent 更可能遵循规则的写法
```

**在写自定义 skill 或准备上游贡献之前，建议先读这三个附属文件**。

### anthropic-best-practices.md 的核心内容

**自由度选择（三层）**：

```
1. Text guidelines（高自由度）
   适合：多种实现方式都合理的情况
   例子：「保持函数短小，专注单一职责」
   
2. Structured steps（中自由度）
   适合：有固定顺序，但每步有弹性
   例子：「1. 先写测试 2. 让测试失败 3. 写最小实现」
   
3. Exact code/scripts（低自由度）
   适合：必须精确执行，一字不差
   例子：「运行命令：npm test -- --coverage --threshold=80」
```

**验证 skill 有效性的核心方法**（来自 testing-skills-with-subagents.md）：

```
不要只测试「有 skill 时 agent 做对了」。
必须同时测试「没有 skill 时 agent 做错了」。

如果没有 skill，agent 也做对了 → 这个 skill 不需要存在。
如果有 skill，agent 仍然做错了 → skill 的 description 或内容有问题。
```

**让 agent 更可能遵循规则**（来自 persuasion-principles.md）：

```
1. 解释「为什么」，不只是「是什么」
   ❌「必须先写失败的测试。」
   ✅「必须先写失败的测试。原因：如果不看到测试失败，你无法区分
      『测试通过因为实现正确』和『测试通过因为测试本身有bug』。」

2. 用具体的违规后果代替抽象规则
   ❌「不要直接修改第三方 API 的数据。」
   ✅「不要直接修改第三方 API 返回的数据。如果你修改了原始数据，
      下次调用 API 会返回未修改的原始数据，造成不一致的状态。」

3. 提供正例和反例（比只有规则更有效）
   给出 ❌ 和 ✅ 的代码示例，让 agent 看到具体的「对」和「错」。
```

---

## 什么样的 skill 适合上游贡献

上游 Superpowers 面向**所有项目**，所以对贡献的 skill 有更高的通用性要求。

### 适合上游贡献的特征

```
✅ 解决了真实的、普遍的问题
   「agent 在没有 skill 时，95% 的情况下会犯这个错误」
   不是「agent 偶尔会忘记」

✅ 技术中立，不依赖特定框架或工具
   ❌「始终用 Jest 的 beforeEach 清理 mock」（Jest 特定）
   ✅「始终在测试后清理所有副作用（外部状态、mock、timer）」（通用）

✅ 经过实战验证
   「我在 3 个以上的项目里用了这个 skill，每次都有效」
   不是「我觉得这会有用」

✅ 满足写作质量标准
   - description 只写触发条件
   - 正文精简（不解释 agent 已知的内容）
   - 有具体的正例和反例
   - 经过 RED-GREEN-REFACTOR 验证
```

### 不适合上游贡献的特征

```
❌ 依赖特定技术栈
   「始终用 Prisma ORM 的 transaction API」
   → 应该放在团队 skill 或项目 CLAUDE.md

❌ 解决的问题可以用工具自动化
   「始终在 import 语句后加一个空行」
   → 应该用 prettier / eslint 规则，不需要 skill

❌ 太具体，只有你的项目有这个约定
   「database migration 文件放在 db/migrations/ 不是 migrations/」
   → 项目约定，放 CLAUDE.md

❌ 还没有经过实战验证
   「我刚想到这个技巧，理论上应该有效」
   → 先在自己的项目里用一段时间再考虑贡献
```

---

## 好 Skill 与差 Skill：对比分析

### 对比 1：description 的写法

```yaml
# ❌ 差：总结了 skill 的内容
name: handle-async-errors
description: Handles async errors by wrapping promises in try-catch and logging failures

# 为什么差：
# agent 读了 description 后，会按「用 try-catch 包裹，然后 log」来行事，
# 根本不会去读完整的 SKILL.md（里面有更精确的规则，如「区分业务错误和系统错误」）

# ✅ 好：只有触发条件
name: handle-async-errors
description: Use when implementing any async function, before writing the function body
```

```yaml
# ❌ 差：太泛，会错误触发（几乎所有场景都匹配）
name: write-good-code
description: Use when writing any code

# 为什么差：
# 这个 description 匹配任何场景，会被每次任务都触发，
# 浪费 token，且内容太通用以至于没有实际约束效果

# ✅ 好：有足够的上下文限定触发范围
name: prevent-n-plus-one
description: Use when implementing any query or data fetching inside a loop, or when reviewing code that fetches related entities
```

### 对比 2：正文的精简度

```markdown
# ❌ 差：大量解释 agent 已知的内容

## N+1 查询问题

在 Web 开发中，N+1 查询是一个常见的性能问题。当我们需要加载一批数据，
然后对每一条数据都发起一个额外的查询时，就会发生 N+1 问题。例如，
如果你有 100 个用户，然后对每个用户都查询一次他们的订单，那么你就会
发起 101 次数据库查询（1 次查用户列表 + 100 次查订单）。这会导致
严重的性能问题……

# 字数：~120 tokens，大量是 agent 本来就知道的内容
```

```markdown
# ✅ 好：只写 agent 不知道的约束

## N+1 查询

**检测**：在循环里看到数据库调用 → 立即标记为 N+1 风险。

**必须修复的方式**：
- ORM（Prisma/TypeORM）：用 include/eager loading
- 原生 SQL：改为 JOIN 或 IN 子句
- 外部 API：批量接口（如果有）或缓存

**不接受的「修复」**：把循环里的查询改成循环外的多次查询——这仍然是 N+1。

# 字数：~60 tokens，全是 agent 需要知道的约束
```

### 对比 3：验证是否充分

```
# ❌ 差的验证：只测试了「正常路径」

测试场景：「查询用户列表并显示每个用户的订单数。」

有 skill 时，agent 正确用了 include。
✓「通过！」

# 问题：没有测试边缘情况：
# - 嵌套循环（循环里还有循环）怎么处理？
# - 动态查询条件（不知道要查哪些关联）怎么处理？
# - 第三方 API（没有 include 选项）怎么处理？
```

```
# ✅ 好的验证：测试了多个场景，包括 agent 可能绕过规则的方式

场景 1（正常路径）：查询用户 + 订单 → agent 用了 include ✓
场景 2（嵌套）：查询订单，每个订单查商品列表 → agent 用了嵌套 include ✓
场景 3（动态）：根据 filter 条件动态决定加载哪些关联 → 
  agent 的方案：分别查询，在内存里 join → ❌（仍然是 N+1）
  发现漏洞：skill 没有覆盖「动态加载」的场景
  补充规则：「对于动态关联，使用 DataLoader 模式（批处理 + 缓存）」
场景 4（外部 API）：查询用户，每个用户调用外部 API 获取头像 → 
  agent 使用了批量 API 接口（如果存在）或内存缓存 ✓
```

---

## 贡献前的自检清单

```
□ 功能性：这个 skill 解决的问题，是 agent 在没有 skill 时会犯的真实错误？
  （跑了 RED 阶段，看到了具体的违规行为）

□ 通用性：这个 skill 适用于多个不同的项目/技术栈？
  （不依赖特定框架、工具或项目约定）

□ 验证：跑了完整的 RED-GREEN-REFACTOR，包括边缘情况？

□ Description：只写触发条件，不写 skill 的内容或流程？

□ 精简度：正文没有解释 agent 早就知道的常识？

□ 附属文件：重量级参考（100行以上）已拆成附属文件，用相对路径引用？

□ 格式：
  - name 只用字母、数字、连字符
  - frontmatter 不超过 1024 字符
  - 有正例（✅）和反例（❌）

□ 实战：在自己的实际项目里用过至少一次，确认有效？

□ 上游协议：读过 github.com/obra/superpowers 的 CONTRIBUTING.md？
```

---

## 完整 PR 流程

上游仓库使用 Superpowers 自己的七步工作流，所以贡献的过程就是 Superpowers 的最佳演示。

### 第 1 步：Fork 上游

```bash
# 在 GitHub 上 fork github.com/obra/superpowers
# 然后 clone 你的 fork
git clone https://github.com/your-username/superpowers.git
cd superpowers
git remote add upstream https://github.com/obra/superpowers.git
```

### 第 2 步：Brainstorming（设计你的 skill）

```
在开始写之前，先用 brainstorming skill 设计：

你：「我想为 Superpowers 贡献一个 prevent-n-plus-one skill。
     这个 skill 解决的问题是 agent 在循环里写数据库查询。
     帮我设计这个 skill 的结构：触发条件、核心规则、示例。」

agent 会帮你：
  - 明确 description（触发条件）
  - 列出核心规则
  - 想出反例和正例
  - 识别边缘情况
  
保存设计文档到 docs/superpowers/specs/prevent-n-plus-one-skill.md
```

### 第 3 步：创建 worktree

```bash
git worktree add ../superpowers-n-plus-one feat/prevent-n-plus-one
cd ../superpowers-n-plus-one
```

### 第 4 步：实施

```bash
# 创建 skill 目录
mkdir skills/prevent-n-plus-one

# 写 SKILL.md（遵循上面的写作规范）
# 如果需要，创建附属文件
```

### 第 5 步：TDD 验证（对 skill 本身）

```
跑 RED-GREEN-REFACTOR（前文已讲，确保有完整记录）。

在 PR 描述里，你需要展示：
  - RED 阶段：agent 在没有 skill 时的具体违规截图/日志
  - GREEN 阶段：agent 有 skill 时的正确行为
  - REFACTOR：发现并关闭了哪些漏洞
```

### 第 6 步：Code Review

```
在提交 PR 之前，自己用 requesting-code-review skill 做一遍评审：

你：「帮我 review skills/prevent-n-plus-one/SKILL.md。
     重点检查：description 是否只有触发条件、正文是否精简、
     示例是否有说服力。」
```

### 第 7 步：提交 PR

**PR 标题格式**：`feat: add prevent-n-plus-one skill`

**PR 描述模板**：

```markdown
## 解决的问题

Agent 在没有这个 skill 的情况下，会在循环里直接写数据库查询，导致 N+1 问题。
在我测试的 3 个项目里，这是最常见的性能 bug 来源之一。

## 验证过程

### RED（没有 skill）

[截图或代码块：agent 在没有 skill 时的错误实现]

### GREEN（有 skill）

[截图或代码块：agent 在有 skill 时的正确实现]

### REFACTOR（发现的漏洞）

发现 agent 会在「动态加载场景」下绕过规则（理由：「这种情况没办法用 include」）。
在 skill 里加了「使用 DataLoader 模式」作为动态加载场景的解决方案。

## 通用性说明

这个 skill 适用于任何使用 ORM 或原生 SQL 的项目，不依赖特定框架。
对于外部 API 场景也提供了指导（批量接口 / 缓存）。
```

---

## 上游贡献的常见反馈

根据上游维护者的偏好，这些是常见的 review 意见：

**description 问题**（最常见）：
```
Review：「description 里的 '...by checking type and range' 是在描述做法，
不是触发条件。改为只描述何时该触发。」

修复：把 description 里的做法部分删掉，只保留触发情境。
```

**正文太长**：
```
Review：「skill 正文里解释了很多 agent 本来就知道的内容。
第 3-8 段是通用的软件工程常识，可以删掉。」

修复：删除解释性内容，只保留约束和示例。
```

**缺少反例**：
```
Review：「只有 ✅ 好的做法，没有 ❌ 差的做法。
加上反例会让 agent 更清楚边界在哪里。」

修复：加一到两个具体的反例，说明 agent 容易犯的错误。
```

**通用性不够**：
```
Review：「这个 skill 的规则只适用于 React，不适用于 Vue 或 Angular。
要么把 skill 改成通用的（不提框架），要么把标题改成 react-xxx，
让 description 里说清楚是 React 专用的。」
```

---

## 下一步

- 演进中的高级设计模式：[07-advanced-patterns.md](./07-advanced-patterns.md)
- 返回高级目录：[README.md](./README.md)
