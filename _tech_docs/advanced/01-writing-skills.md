# Skill 全程写作指南

本文覆盖从「判断是否该写 skill」到「skill 上线可用」的完整流程，包含文件结构、frontmatter 规则、CSO（Claude Search Optimization）、token 效率和存放位置。具体的完整示例见 [02-skill-examples.md](./02-skill-examples.md)。

---

## 什么时候该写 skill？

Skill 是「可复用的流程或技术的参考文档」。判断依据：

**该写 skill 的三个条件（需要同时满足）**：
1. 这个技巧对你来说**不是显而易见的**，你花时间才搞清楚
2. 你**会在多个项目里重复用到**它
3. 它**可以泛化**，不是某个项目的特定约定

**不该写 skill 的情况**：

| 情况 | 正确做法 |
|------|---------|
| 一次性解决方案 | 直接在代码注释里记录 |
| 标准做法，文档很多（如 REST API 设计） | 引用外部文档，不用 skill |
| 可以用代码自动化的约束（如命名规范） | 用 lint 规则，不用 skill |
| 项目级的特定约定 | 放 `AGENTS.md` / `CLAUDE.md`，不用 skill |
| 你刚学会的东西，还没在实际场景里验证 | 先用几次，确认有效再写 skill |

---

## Skill 文件结构

```
skills/
  your-skill-name/
    SKILL.md              ← 主文件（必须）
    supporting-file.md    ← 可选，重量级参考资料（100+ 行）
    api-reference.md      ← 可选，详细 API 文档
    template.md           ← 可选，可复用模板
```

**命名规范**：
- 全部小写，单词之间用连字符
- 只用字母、数字、连字符（不能有括号、空格、特殊字符）
- 描述「做什么」，不是「是什么」：`validate-input-first`，不是 `input-validator`
- 所有 skill 平铺在同一层命名空间，不要嵌套子目录

---

## SKILL.md 结构

### Frontmatter（必须，最多 1024 字符）

```yaml
---
name: your-skill-name
description: Use when [具体触发条件和场景，不描述 skill 的做法]
---
```

**只有两个字段**：`name` 和 `description`。没有其他字段。

### 正文结构（推荐模板）

```markdown
---
name: your-skill-name
description: Use when [触发条件]
---

# Skill 标题

## 概述

这个 skill 解决什么问题。核心原则用一两句话说清楚。

## 核心规则

[具体要做什么，用 bullet list 或编号列表]

## 示例

**❌ 不好的做法**
[反例代码]

**✅ 好的做法**
[正例代码]

## 常见疏忽

[容易忘记或容易绕过的点]
```

---

## Frontmatter 规则详解

### `name` 字段

```yaml
# ✅ 合法
name: validate-input-first
name: use-repository-pattern
name: always-add-error-boundary

# ❌ 不合法（含特殊字符）
name: validate_input_first     # 下划线
name: validate input first     # 空格
name: always-add-error-boundary(react)  # 括号
```

### `description` 字段：CSO（Claude Search Optimization）

**description 的唯一职责**：告诉 agent「我现在该加载这个 skill 吗？」

**核心规则：只写触发条件，不写 skill 的内容或流程。**

原因（来自实测）：如果 description 总结了 skill 的工作流，agent 会**按 description 行事而不读完整 skill 文件**。结果是 agent 遵循了一个简化版本，跳过了完整 skill 里更精确的规则。

```yaml
# ❌ 错：描述了 skill 的内容
description: Validates input by checking type, required fields, and range before processing

# ❌ 错：描述了 skill 的流程
description: Use to validate input - check type first, then required fields, then range

# ❌ 错：描述了 skill 的名字
description: Input validation skill for functions with external data

# ✅ 正确：描述触发条件（什么情况下该用这个 skill）
description: Use when implementing any function that accepts user input or external data, before writing the function body

# ✅ 正确：包含症状/场景，不包含做法
description: Use when about to implement a function without validating its parameters first
```

**其他 description 规则**：
- 第三人称（description 会被注入系统提示词，不是写给人看的）
- 技术中立，除非 skill 本身是平台相关的
- 描述**症状和情境**（「implementing a function that accepts user input」），而不是 skill 的方法
- 500 字符以内效果最好（frontmatter 总长度不超过 1024）

---

## Token 效率：写得小才加载得快

### 加载时机

| 时机 | 加载内容 |
|------|---------|
| 启动时 | 只有 frontmatter（name + description） |
| 任务匹配时 | 加载 SKILL.md 正文 |
| agent 显式需要时 | 加载附属文件（supporting-file.md 等） |

这意味着：
- frontmatter 永远在线，越精简越好
- SKILL.md 正文按需加载，精简能减少每次加载的 token 消耗
- 附属文件真正懒加载，适合放重量级参考资料

### 精简原则

**默认假设：agent 已经很聪明了，只写它不知道的东西。**

问自己：「这段话，agent 从通用知识里能推断出来吗？」

```markdown
# ❌ 过于啰嗦（~150 tokens，大量 agent 已知的内容）
## 输入校验

在软件开发中，输入校验是一个重要的实践。当函数接收来自用户的参数时，
这些参数可能包含无效数据、恶意数据或格式不正确的数据。为了防止这些问题，
我们应该在函数的入口处对参数进行验证。以下是应该验证的内容：类型是否
符合预期、必填字段是否存在、值是否在合法范围内……

# ✅ 精简（~30 tokens，只有 agent 不知道的约束）
## 输入校验

校验所有参数：类型、必填、范围。失败立即抛出明确错误，不进入业务逻辑。
```

### 什么时候拆成附属文件

把这些内容拆出去，用相对路径引用：
- API 文档（100+ 行的参数列表）
- 可复用的代码模板（用户直接复制粘贴的模板）
- 大型示例（50+ 行的完整代码示例）

```markdown
## 参考

完整参数列表见 [./api-reference.md](./api-reference.md)（仅在需要具体参数时读取）。
错误处理模板见 [./error-template.md](./error-template.md)。
```

### 自由度的选择

Anthropic 官方文档把 skill 内容分三种自由度：

| 自由度 | 形式 | 适用场景 |
|-------|------|---------|
| 高 | 文字说明（guidelines） | 多种方式都合理，由 agent 判断 |
| 中 | 结构化步骤（numbered steps） | 固定顺序，但每步有灵活性 |
| 低 | 代码/精确指令 | 必须精确执行，不能有偏差 |

示例：

```markdown
# 高自由度（guideline）
## 错误处理原则
在适当的层级捕获错误，提供有用的错误信息，不暴露内部实现细节。

# 中自由度（structured steps）
## API 响应格式
1. 成功：返回 { data: T, status: 'success' }
2. 错误：返回 { error: string, status: 'error', code: number }
3. 分页：在 data 里包含 { items: T[], total: number, page: number }

# 低自由度（精确约束）
## Commit 格式
必须使用：`<type>(<scope>): <description>`
type 只能是：feat | fix | docs | refactor | test | chore
不允许其他格式，不允许省略 scope。
```

选错自由度的代价：用高自由度写了「必须精确执行」的规则，agent 会自由发挥；用低自由度写了「可以灵活判断」的规则，agent 会机械执行不合适的场景。

---

## 用 TDD 验证你的 Skill

写完 skill 不等于 skill 有效。验证方法（RED-GREEN-REFACTOR 用于 skill 本身）：

### RED：先跑无 skill 的基线

让一个子 agent **在没有你的新 skill** 的情况下处理一个应该触发该 skill 的场景，**记录它具体是怎么违规的**。

```
你：「帮我实现一个 calculateDiscount(price, rate) 函数。」
（不加载你的 validate-input-first skill）

子 agent 的实现（记录违规行为）：
  function calculateDiscount(price, rate) {
    return price * rate;  // 直接用，没有任何校验
  }
  
记录：agent 在没有 skill 的情况下，直接写了没有校验的实现。
这证实了 skill 要解决的问题是真实存在的。
```

**如果子 agent 在没有 skill 的情况下也做对了，说明这个 skill 不需要存在**——agent 已经有这个能力了。

### GREEN：有 skill 时的行为

让子 agent 在**有你的新 skill** 的情况下处理同一个场景，观察它是否遵循了 skill 的要求：

```
加载 validate-input-first skill 后：

子 agent 的实现：
  function calculateDiscount(price, rate) {
    if (typeof price !== 'number' || price < 0) {
      throw new Error('price must be a non-negative number');
    }
    if (typeof rate !== 'number' || rate < 0 || rate > 1) {
      throw new Error('rate must be a number between 0 and 1');
    }
    return price * rate;
  }

✅ 通过：skill 有效，agent 在有 skill 时正确校验了输入。
```

### REFACTOR：关闭漏洞

如果子 agent 找到了「合理化」的方式绕过你的规则，你就发现了 skill 的漏洞：

```
可能的绕过方式：
「这是一个内部 helper function，调用方保证传入正确的类型，所以不需要校验。」

如果 skill 文件里没有覆盖「内部函数」的情况，agent 会认为它的推理是合理的。

关闭漏洞：在 skill 里加一行：
  不论是公共 API 还是内部函数，只要接受来自调用方（非硬编码）的参数，都必须校验。
  唯一例外：调用方是同一文件里的私有函数，且你能看到所有调用点都是类型安全的。
```

重新验证（再跑一次 GREEN），确认 agent 不再使用之前的合理化理由。

---

## Skill 存放位置

### 个人 Skill（跨项目复用）

| 平台 | 存放位置 |
|------|---------|
| Claude Code | `~/.claude/skills/your-skill-name/SKILL.md` |
| Codex | `~/.agents/skills/your-skill-name/SKILL.md` |
| OpenCode | `~/.config/opencode/skills/your-skill-name/SKILL.md` |

### 项目级 Skill（只在这个仓库里使用）

| 平台 | 存放位置 |
|------|---------|
| Claude Code / Cursor | `.claude/skills/your-skill-name/SKILL.md`（项目根目录下） |
| OpenCode | `.opencode/skills/your-skill-name/SKILL.md` |

### 优先级

```
项目 skill > 个人 skill > Superpowers 核心 skill
```

如果一个项目需要覆盖 Superpowers 的某个核心 skill（比如修改 TDD 的某个规则），创建一个同名的项目 skill，它会自动优先于核心 skill。

### 团队 Skill（分发给多人）

见 [04-team-governance.md](./04-team-governance.md) 的「分发团队级 Skill」章节。

---

## 写作流程清单

```
□ 1. 判断：满足「不显而易见 + 跨项目复用 + 可泛化」三个条件？
□ 2. 先跑 RED：子 agent 在没有 skill 时真的违反了你要解决的问题？
□ 3. 起名：字母数字连字符，描述「做什么」
□ 4. 写 description：只有触发条件，不包含做法或流程
□ 5. 写正文：只写 agent 不知道的东西，精简
□ 6. 选自由度：guideline / structured steps / 精确约束
□ 7. 重量级参考拆成附属文件
□ 8. 跑 GREEN：子 agent 有 skill 时遵循了规则？
□ 9. 跑 REFACTOR：找漏洞，补漏洞，再验证
□ 10. 存放到正确位置（个人/项目/团队）
```

---

## 下一步

- 查看完整 skill 示例：[02-skill-examples.md](./02-skill-examples.md)
- 返回高级目录：[README.md](./README.md)
