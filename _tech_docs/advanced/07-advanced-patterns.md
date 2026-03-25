# 演进中的高级设计模式

本文讲解 Superpowers 工作流里更深层的设计模式：spec/plan 双重评审环、在 skill 里调度子 agent、以及自定义 hook 模式。这些模式更接近 Superpowers 本身的实现原理。

---

## 一、Spec/Plan 双重评审环

### 为什么需要评审环？

Superpowers 工作流里最昂贵的错误是：**实施了一个设计有缺陷的方案**。

修复一行代码的 bug：几分钟。  
推翻一个已经实施到 80% 的错误架构：几小时甚至几天。

双重评审环的目标：**在实施之前就发现设计缺陷**。

### Spec 评审（brainstorming 阶段之后）

在 `brainstorming` skill 产出 spec 文档后，Superpowers 会用一个独立的子 agent 来审查这个 spec。

**评审 agent 检查的维度**（来自 `skills/brainstorming/spec-document-reviewer-prompt.md`）：

```
1. 完整性检查
   □ 是否有 TODO 或「待定」的占位符？（说明设计没有完成）
   □ 所有成功标准是否都是可验证的（可以运行测试或操作来确认）？
   □ 错误情况是否都被覆盖（每个操作失败的时候会发生什么）？

2. 一致性检查
   □ 需求之间有没有矛盾？
   □ 成功标准和需求之间有没有矛盾？

3. 范围检查
   □ 是否有「顺便做一下」的内容，实际上超出了本次任务的边界？
   □ 是否遗漏了明显需要的边缘情况处理？
```

**如何手动触发 spec 评审**：

```
你：「我已经完成了 user-profile-feature 的 spec 文档，
     路径是 docs/specs/user-profile-feature.md。
     请以 spec reviewer 的身份审查这个文档，
     重点检查：完整性（有无 TODO）、成功标准是否可验证、
     错误处理是否覆盖。」

评审 agent 会：
  - 独立读取 spec 文档（不受你和主 agent 对话的影响）
  - 给出分类反馈：[Critical] / [Important] / [Minor]
  - 不会自动修改 spec，只给出建议
```

### Plan 评审（writing-plans 阶段之后）

类似地，实现计划也有一个评审 agent（来自 `skills/writing-plans/plan-document-reviewer-prompt.md`）。

**Plan 评审 agent 检查的维度**：

```
1. 可行性
   □ 每个步骤是否都明确、可执行（agent 能看懂要做什么）？
   □ 步骤的顺序是否正确（有没有先用了还没创建的东西）？

2. 测试覆盖
   □ 每个步骤完成后，有没有对应的验证方式？
   □ 关键路径（happy path）是否都有测试步骤？

3. 风险
   □ 有没有「删除数据」「修改生产配置」这类高风险操作？
     （这类操作应该有对应的回滚步骤）
   □ 有没有对外部依赖（API、数据库）做假设，但没有验证这些假设？
```

### 在自定义 workflow 里使用评审环

如果你在写自己的 skill 并且想引入「评审」模式，可以参考 Superpowers 的实现方式：

```markdown
# 在你的 skill 里的评审步骤模板

## 步骤 N：评审 [文档类型]

当 [文档] 完成后，派一个独立的评审 agent，指令如下：

---
你的角色是一个 [领域] 专家评审者。
你的任务是审查以下文档：[文档路径]

审查时只看：
1. [检查维度 1]
2. [检查维度 2]
3. [检查维度 3]

输出格式：
- [Critical]：必须修复才能继续的问题
- [Important]：应该修复但不阻塞的问题
- [Minor]：可选改进

不要修改文档，只给出审查意见。
---

主 agent 根据评审意见：
- [Critical] → 修改文档后再重新评审
- [Important] → 修改文档后继续（不需要重新评审）
- [Minor] → 记录，由人工决定是否修复
```

---

## 二、在 Skill 里调度子 Agent

### 什么时候 skill 里需要子 agent？

通常，skill 只是告诉 agent「该怎么做」，由主 agent 自己执行。但有些场景需要子 agent：

```
场景 1：需要独立视角
  评审类 skill（code review、spec review）需要一个「不受之前决策影响」的 agent
  才能做到真正独立的评审。

场景 2：并行加速
  多个独立任务可以同时进行（参见 03-parallel-agents.md）。

场景 3：「沙盒」测试
  验证某个假设时（如「这个 skill 有没有效？」），在隔离环境里测试，
  不影响当前会话的上下文。
```

### Skill 里的子 agent 指令结构

在 skill 里描述需要调度子 agent 时，遵循以下结构：

```markdown
## 步骤 N：[步骤名]

派一个子 agent 完成以下任务：

**目标**：[具体、可验证的目标]

**上下文**（子 agent 需要知道的所有信息）：
- 相关文件：[路径列表]
- 相关约束：[不超过 5 条关键约束]
- 当前状态：[当前已知的事实]

**成功标准**：
- [条件 1]
- [条件 2]

**返回格式**：
[具体的返回格式，如 JSON 结构或 Markdown 段落]

子 agent 完成后，[主 agent 如何处理返回结果的指令]。
```

### 具体示例：代码评审 skill 里的子 agent

来自 `requesting-code-review` skill 的实现模式（简化版）：

```markdown
## 评审步骤

召唤**两个独立的评审 agent**，并行执行，各自独立工作：

**评审 Agent 1（功能正确性）**

目标：验证实现是否满足 spec 里的所有成功标准。

上下文：
- Spec 文档：[spec 路径]
- 修改的文件：[通过 git diff 获取]
- 测试文件：[测试文件路径]

成功标准：
- 列出 spec 里的每一条成功标准，注明「已验证」或「未验证」
- 如果有未验证的，说明原因

返回格式：
## 功能正确性评审
### ✅ 已满足的成功标准
### ❌ 未满足的成功标准（如有）
### 疑问（需要人工确认的）

---

**评审 Agent 2（代码质量）**

目标：评审代码质量（不重复评审功能正确性）。

上下文：
- 修改的文件：[通过 git diff 获取]
- 团队规范：[CLAUDE.md 里的代码规范部分]

评审维度：
- 可读性
- 错误处理
- 边缘情况
- 安全考虑（如适用）

返回格式：
## 代码质量评审
### [Critical] 必须修复
### [Important] 应该修复
### [Minor] 可选改进
```

---

## 三、自定义 Hook 模式

### 什么是 Hook？

Superpowers 的 hook 机制允许在特定时机（如会话开始）自动执行脚本，把 Superpowers 的 skills 注入到 agent 的工具列表里。

目前 Superpowers 使用两种 hook：

| Hook 类型 | 触发时机 | 支持的平台 |
|----------|---------|----------|
| `session-start` | 每次新会话开始时 | Claude Code、Cursor |
| `experimental.chat.system.transform` | 每次请求发送前 | OpenCode |

### session-start Hook 的工作原理

```bash
# hooks/session-start 的核心逻辑（简化）

#!/bin/bash
# 这个脚本在每次 Claude Code / Cursor 会话开始时运行

# 1. 找到 Superpowers 的 skills 目录
SKILLS_DIR="$(dirname "$0")/../skills"

# 2. 读取所有 skill 的 frontmatter（name + description）
for skill_dir in "$SKILLS_DIR"/*/; do
    skill_md="$skill_dir/SKILL.md"
    if [ -f "$skill_md" ]; then
        # 提取 name 和 description
        name=$(awk '/^name:/{print $2}' "$skill_md")
        description=$(awk '/^description:/{print substr($0, index($0,$2))}' "$skill_md")
        # 输出到系统提示词
        echo "Skill: $name - $description"
    fi
done
```

效果：每次会话开始时，所有 skill 的 name 和 description 都被注入到系统提示词里，让 agent 知道哪些 skill 可用。

### 自定义 session-start Hook

你可以在 session-start hook 里加入自己的逻辑：

```bash
#!/bin/bash
# 示例：自定义 session-start hook

# 1. 运行 Superpowers 的默认逻辑
"$(dirname "$0")/../hooks/session-start.original"

# 2. 注入额外的上下文
echo ""
echo "== 项目特定信息 =="
echo "当前分支：$(git branch --show-current 2>/dev/null || echo 'unknown')"
echo "最近修改的文件："
git diff --name-only HEAD~1 2>/dev/null | head -5

# 3. 提醒当天的关注点（如果有）
if [ -f ".ai-context.md" ]; then
    echo ""
    echo "== 今日上下文 =="
    cat .ai-context.md
fi
```

这样每次开新会话，agent 就能自动知道当前的 git 状态和今日上下文。

### OpenCode 的 transform Hook

OpenCode 使用 `experimental.chat.system.transform`，在每次请求前修改系统提示词：

```json
// opencode.json
{
  "experimental": {
    "chat": {
      "system": {
        "transform": "path/to/your/transform-script.js"
      }
    }
  }
}
```

```javascript
// transform-script.js
// 接收当前系统提示词，返回修改后的版本

module.exports = function transform(systemPrompt) {
  // 注入额外的上下文
  const additionalContext = `
== 团队约定提醒 ==
- 所有 API 错误使用 E_MODULE_NNN 格式
- 数据库查询只在 repositories/ 里写
`;
  return systemPrompt + additionalContext;
};
```

### Cursor 的 Hook 配置

Cursor 通过 `hooks/hooks-cursor.json` 配置 hook：

```json
{
  "hooks": [
    {
      "event": "onProjectLoad",
      "command": "./hooks/session-start"
    }
  ]
}
```

---

## 四、Skill 组合模式

### 什么是 Skill 组合？

高级 skill 可以「引用」其他 skill，形成组合。这不是正式的语法，而是在 skill 的正文里明确说「这一步使用 X skill 的规则」。

**示例：feature-delivery skill（组合多个 skill）**

```markdown
---
name: feature-delivery
description: Use when starting work on any new feature or significant change that will take more than one session to complete
---

# 完整功能交付流程

本 skill 组合了多个核心 skill，确保功能从需求到上线的完整质量。

## 第 1 阶段：设计对齐

使用 brainstorming skill 完成设计文档。
关键要求（来自 brainstorming skill）：设计文档必须通过 spec reviewer 评审，
无 [Critical] 问题才能进入下一阶段。

## 第 2 阶段：实施环境

使用 using-git-worktrees skill 创建独立的工作树。

## 第 3 阶段：计划

使用 writing-plans skill 创建实施计划。
关键要求：计划必须通过 plan reviewer 评审，
无 [Critical] 问题才能进入下一阶段。

## 第 4 阶段：实施

使用 subagent-driven-development skill 或 executing-plans skill。
选择标准：
  - 任务之间互相独立 → subagent-driven-development（并行，更快）
  - 任务之间有依赖 → executing-plans（串行，更可控）

## 第 5 阶段：验证与上线

按顺序：
1. 使用 verification-before-completion skill 做最终验证
2. 使用 requesting-code-review skill 做代码评审
3. 使用 finishing-a-development-branch skill 完成分支
```

这种组合 skill 的好处：让 agent 在整个功能交付过程中都有一个完整的「地图」，不会在中途迷失或跳过步骤。

---

## 五、演进方向：值得关注的模式

### 多层 spec 审查

Superpowers 的 spec 审查目前是单轮（一个评审 agent）。一个更健壮的变体是**多轮审查**：

```
轮次 1：技术可行性评审（「这个设计技术上可以实现吗？」）
轮次 2：需求完整性评审（「所有业务需求都被覆盖了吗？」）
轮次 3：集成风险评审（「这个修改会影响哪些现有功能？」）
```

每轮评审专注一个维度，减少单个评审 agent 需要覆盖的范围（从而提高评审质量）。

### Skill 内置测试

类似 TDD 测试代码，skill 可以内置「测试场景」，方便随时验证 skill 是否仍然有效：

```markdown
## 测试场景（用于验证 skill 有效性）

### 场景 1（应该触发）
触发消息：「帮我实现一个接受用户年龄的函数。」
期望行为：agent 在写实现前先做输入校验

### 场景 2（应该触发）
触发消息：「给 /api/user endpoint 添加请求参数校验。」
期望行为：agent 校验了类型、必填字段和范围

### 场景 3（不应该触发）
触发消息：「帮我写一个纯内部的 calculateTotal(items) 函数，items 来自数据库查询。」
期望行为：agent 认识到这不是「外部输入」，不强制校验
```

这些测试场景让你可以快速验证 skill 在不同情况下的行为，特别是在修改 skill 之后。

### 渐进式 Context 加载

目前 Superpowers 的 skill 加载是「全或无」：要么 skill 完整加载，要么不加载。

一个更高级的模式是**渐进式加载**：

```
Level 1（始终在线）：frontmatter（name + description）
Level 2（匹配时加载）：SKILL.md 正文的「核心规则」部分
Level 3（按需加载）：SKILL.md 里的「示例」和「附属文件」
```

实现方式（目前需要手动结构化 SKILL.md）：

```markdown
---
name: safe-database-migration
description: Use when writing or reviewing any database migration script
---

# 数据库迁移安全规范

## 核心规则（始终读取）

[精简的规则，~200 token 以内]

## 高风险操作指南（复杂场景时读取）

[详细的高风险操作说明，可以较长]

## 完整示例（需要示例时读取）

[完整的 SQL 示例，可以很长]

## 参考

大表迁移模式：[./large-table-patterns.md](./large-table-patterns.md)
```

注意：「始终读取」「复杂场景时读取」「需要示例时读取」是给 agent 看的提示，不是硬件机制。Agent 会根据这些标注决定是否需要读取后面的部分。

---

## 下一步

- 回顾 Skill 写作基础：[01-writing-skills.md](./01-writing-skills.md)
- 回顾并行子 agent：[03-parallel-agents.md](./03-parallel-agents.md)
- 返回高级目录：[README.md](./README.md)
- 挂接原理：[integration/README.md](../integration/README.md)
