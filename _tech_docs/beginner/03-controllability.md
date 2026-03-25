# 你说了算：如何覆盖默认行为

Superpowers 的所有流程都**可以被用户指令覆盖**。这是设计，不是妥协。本文说明覆盖的方式和常见场景，并附一份初学者用的 `CLAUDE.md` 模板。

---

## 优先级规则

```
1. 你的显式规则（CLAUDE.md、GEMINI.md、AGENTS.md，或对话里直接说）
         ↓ 高于
2. Superpowers skills
         ↓ 高于
3. Agent 的默认系统行为
```

这意味着：如果某个流程对你的项目不合适，你**不需要卸载或修改 Superpowers**，只需在你的配置文件里说明。Agent 遇到冲突时，遵从你的规则。

---

## 覆盖方式 A：配置文件（持久有效）

在项目根目录创建 `CLAUDE.md`（Cursor / Claude Code 用）或 `AGENTS.md`（Codex 用）。文件里写的规则，在整个项目的每次会话里都有效。

### 场景 1：不使用 TDD（或遗留代码先补测试）

```markdown
## Testing

We do not use test-driven development. Write implementation code first,
add tests after if required. Do NOT delete existing implementation code
to force TDD ordering.
```

Agent 看到这条规则，会跳过「先写测试看失败、再写实现」的强制顺序，按你的方式工作。

### 场景 2：不使用 git worktrees

```markdown
## Development Workflow

Do NOT create git worktrees. Work directly on the current branch.
Our CI environment does not support worktree directories.
```

### 场景 3：自定义 spec 和 plan 文件路径

```markdown
## Document Locations

- Design specs go in `internal/specs/`, not `docs/superpowers/specs/`
- Implementation plans go in `internal/plans/`, not `docs/superpowers/plans/`
```

### 场景 4：自定义 commit 格式

```markdown
## Commit Messages

All commits must start with a Jira ticket ID.
Format: `PROJ-123: <type>: <description>`
Examples:
- `PROJ-456: feat: add email validation`
- `PROJ-789: fix: handle null email in createUser`
```

### 场景 5：指定测试框架和命令

```markdown
## Testing

Test framework: Vitest (not Jest).
Run tests with: `npm run test`
Run single file: `npx vitest run src/validators/email.test.ts`
```

Agent 写测试时会用 Vitest 语法，运行命令也用你指定的。

### 场景 6：禁用特定 skill 的某个行为

```markdown
## Code Review

Skip the spec-compliance review step. Only run code quality review.
```

### 场景 7：限制 agent 能操作的目录

```markdown
## File Access

Do NOT modify files under `legacy/` or `vendor/` directories.
Those are read-only for reference purposes.
```

---

## 覆盖方式 B：对话里直接说（当次有效）

在对话里直接告诉 agent，这条指令对当前这次交互有效，不影响以后的会话（除非你在 `CLAUDE.md` 里写进去）。

### 跳过 brainstorming

```
「这是一个很小的拼写修复，跳过设计讨论，直接改。」
「变量名重命名而已，不需要问问题，直接做。」
```

### 指定实施方式

```
「不要用子 agent，在当前会话里直接按计划一步步执行。」
「用 executing-plans 模式，每步完成后给我看一下。」
```

### 限制本次范围

```
「只改 UserService，不要动其他文件。」
「只写测试，还不要写实现代码。」
```

### 切换语言

```
「接下来用英文交流，把所有注释也写成英文。」
```

---

## 覆盖方式 C：临时注释（特定代码块）

如果你只想让某个文件或函数免于某项检查，可以在代码注释里说：

```typescript
// DO NOT add tests for this function — it's a pure passthrough,
// tested by the integration tests in tests/integration/
export function passthrough(data: unknown): unknown {
  return data;
}
```

Agent 读到这个注释，会把它当作你的显式指令，跳过对这个函数的 TDD 要求。

---

## 初学者 `CLAUDE.md` 模板

以下是一份适合刚开始使用 Superpowers 的项目的 `CLAUDE.md` 模板。**把它放到项目根目录**，根据你的实际情况调整或删除不需要的部分。

```markdown
# Project Instructions

## Project Overview
[一句话描述这个项目是什么]

## Tech Stack
- Backend: [e.g. Node.js + Express]
- Frontend: [e.g. React + TypeScript]
- Database: [e.g. PostgreSQL]
- Testing: [e.g. Jest + Supertest]

## Testing
Run tests with: `npm test`
Run single file: `npx jest <file>`

[如果不用 TDD，加这行：]
<!-- We do not use TDD. Write implementation first, tests after. -->

## Document Locations
[如果想用自定义路径，取消注释并修改：]
<!-- Design specs: internal/specs/ -->
<!-- Implementation plans: internal/plans/ -->

## Conventions
[列出你的项目约定，例如：]
<!-- - Commit format: `type(scope): description` -->
<!-- - API routes follow RESTful conventions -->
<!-- - All public functions must have JSDoc -->

## Constraints
[列出 agent 不能改的地方，例如：]
<!-- - Do NOT modify files under `vendor/` -->
<!-- - Do NOT change the database schema without explicit instruction -->
```

> **建议**：不要一次把所有内容都填满。先用最小的配置开始，遇到 agent 行为不符合你期望的时候，再加对应的规则。配置文件是按需增长的。

---

## 常见误解

**「覆盖规则是不是意味着 Superpowers 没用了？」**

不。覆盖的是**默认行为的具体细节**（如 TDD 顺序、文档路径），不是核心价值（brainstorming 的对齐思路、verification 的证据要求等）。即使你说「不用 TDD」，agent 在完成任务时仍然会先确认设计，仍然会在说「完成了」之前运行验证命令。

**「每次项目都要写一份 CLAUDE.md 吗？」**

不是必须的。如果你的项目完全符合 Superpowers 的默认行为，什么都不用写。只有当你想调整某个默认值时，才需要在文件里写对应的规则。

**「对话里说的覆盖，和 CLAUDE.md 里写的哪个优先？」**

对话里说的是「临时覆盖」，仅对当次有效；`CLAUDE.md` 里写的是「持久覆盖」，每次会话都有效。如果两者冲突，**对话里当次说的优先**（因为更新鲜）。

---

## 下一步

- 查看 14 个 skill 的完整说明：[04-skills-reference.md](./04-skills-reference.md)
- 理解 Superpowers 的设计哲学：[05-design-philosophy.md](./05-design-philosophy.md)
- 返回初级目录：[README.md](./README.md)
