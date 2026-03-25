# 七步工作流：从想法到可合并分支

Superpowers 的核心工作流有七步，是**强制流程**（mandatory workflows），而不是建议。每步都有对应的 skill，agent 在每个步骤之前检查 skill，按规则行事。

本文包含每步的详解、两种执行模式的选择、常见错误，以及每步的耗时参考。

---

## 七步总览

```
1. brainstorming          → 澄清设计，写 spec
2. using-git-worktrees    → 创建隔离工作区，确认测试基线
3. writing-plans          → 把 spec 拆成细粒度任务
4a. executing-plans       → 逐批执行，你全程陪着看（或）
4b. subagent-driven-dev   → 每任务子 agent，自主执行
5. test-driven-development → 执行期间内置纪律（RED→GREEN→REFACTOR）
6. requesting-code-review  → 每批任务完成后评审
7. finishing-a-development-branch → 收尾：merge/PR/保留/丢弃
```

---

## 步骤 1：brainstorming（澄清设计）

### 在做什么

Agent 收到你的想法后，不直接写代码。它先读你的项目上下文（文件、文档、最近 commit），然后**一次问一个问题**，逐步理解目的、约束和成功标准。

**HARD-GATE 规则**：在你确认设计之前，agent **不能**写任何代码，哪怕任务看起来再简单。

问完问题后，agent 提出 2-3 个方案（带权衡和推荐），把设计分段展示给你确认，然后：
1. 把确认过的设计写成 spec 文档（`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`）
2. 派一个子 agent 做 spec 评审，检查完整性（有无遗漏的 edge case、错误处理等）

### 验收标准

✅ 你看到了一份写好的 spec 文件，读过它，认可了内容，agent 问过你「spec 没问题，开始写计划了吗？」

### 耗时参考

| 任务复杂度 | brainstorming 耗时 |
|-----------|-------------------|
| 真正简单（一行修复、无设计决策） | 1-2 分钟，可能只有一句确认 |
| 中等（新 UI 组件，有 2-3 个设计问题） | 5-10 分钟 |
| 复杂（跨多个服务的新功能） | 15-30 分钟 |

### 常见错误

**错误 1：说「跳过设计，直接写代码」然后后悔**  
看起来简单的任务最容易有隐藏假设。「帮我加个缓存」——是哪层缓存？失效策略？并发写怎么处理？这些问题在 brainstorming 里问是 5 分钟，在实现后发现是 2 小时返工。

**错误 2：没有更新 spec 就直接改设计**  
Brainstorming 完成后，如果你在对话里说「等等，方案换一下，用 Redis 而不是内存缓存」，一定要让 agent 更新 spec 文件。子 agent 只看 spec，不看对话历史。

**错误 3：Spec 太模糊（「实现搜索功能」）**  
好的 spec 包含：成功标准（用户能按 X 字段过滤，支持 Y 关键字）、不在范围内的事项（不需要支持正则表达式）、错误处理（输入为空时返回全部结果）。

---

## 步骤 2：using-git-worktrees（创建隔离工作区）

### 在做什么

Agent 创建一个 git worktree——指向新分支的独立目录。所有实施工作在这个目录里进行，不影响你的主工作目录。

然后在新 worktree 里跑你项目的测试套件，确认**基线干净**（clean test baseline）。如果基线本来就有失败，先记录下来，避免后续误判：「这个测试失败是我造成的还是本来就有的？」

### Worktree vs 普通 checkout

| | git checkout | git worktree add |
|--|-------------|-----------------|
| 目录 | 同一目录切换 | 新目录，两套文件并存 |
| 切换代价 | 需要先 stash | 无需 stash |
| 并发工作 | 只能在一个分支上工作 | 主目录和 worktree 同时可用 |
| agent 隔离 | brainstorming 和实施在同一套文件上 | 实施在独立目录，不影响主目录 |

### 验收标准

✅ 你有一个新分支，新目录，测试基线已确认（干净或已记录已有失败）。

### 耗时参考

通常 1-3 分钟：创建 worktree + 跑一次测试套件。

### 常见错误

**错误 1：不想用 worktree，但没告诉 agent**  
如果你的 CI 环境不支持 worktree 目录（比如某些 monorepo 配置），在 `CLAUDE.md` 里写 `Do NOT create git worktrees`。否则 agent 会每次都创建。

**错误 2：Worktree 目录意外被 git 追踪**  
Agent 会自动检查 `.gitignore`，但如果你手动创建了 worktree，记得把目录加到 `.gitignore`（通常是 `.worktrees/`）。

---

## 步骤 3：writing-plans（写实现计划）

### 在做什么

Agent 根据已确认的 spec，写出一份任务级别的实现计划。

**粒度标准：每个任务 2-5 分钟**

具体说：
- 「写 `validateEmail` 的测试」是一个任务
- 「运行测试确认它失败（RED）」是一个任务
- 「写 `validateEmail` 最小实现」是一个任务
- 「运行测试确认通过（GREEN）」是一个任务
- 「Commit」是一个任务

这不是过度拆解——粒度越细，偏差越早被发现，你也越容易在任意步骤暂停和恢复。

### 计划格式

```markdown
## Task 3: 添加邮件格式校验

- [ ] 在 `src/validators/email.test.ts` 写测试：
      `validateEmail('not-an-email')` 应返回 false
- [ ] 运行 `npm test -- email` 确认测试失败（RED）
- [ ] 在 `src/validators/email.ts` 实现：
      ```typescript
      export function validateEmail(email: string): boolean {
        return /^[^@]+@[^@]+\.[^@]+$/.test(email);
      }
      ```
- [ ] 运行 `npm test -- email` 确认测试通过（GREEN）
- [ ] Commit: `feat: add email format validator`
```

计划存到 `docs/superpowers/plans/YYYY-MM-DD-<topic>-plan.md`。

### 验收标准

✅ 你读完计划，每个任务你都知道它在做什么，不需要问 agent「这步是什么意思」。

### 耗时参考

| 功能大小 | 计划条数 | writing-plans 耗时 |
|---------|---------|-------------------|
| 小功能（一个函数 + 测试） | 5-10 个任务 | 3-5 分钟 |
| 中等功能（一个新组件） | 15-25 个任务 | 8-15 分钟 |
| 大功能（跨多层的新特性） | 30-50 个任务 | 20-30 分钟 |

### 常见错误

**错误 1：让 agent 写「实现搜索功能」这种粗粒度任务**  
这种任务执行时 agent 会做一大堆事，你没有机会在中途检查。把它拆成：写测试 → 看失败 → 写实现 → 看通过 → 重构 → commit。

**错误 2：计划里缺少「运行测试确认失败」步骤**  
RED 阶段的「看到失败」和 GREEN 阶段的「看到通过」都必须是独立的任务，否则很容易跳过。

**错误 3：计划写了伪代码而不是完整代码**  
「实现 validate 函数，用正则校验」这种描述会让子 agent 自己发挥。要写出实际的实现代码，消除歧义。

---

## 步骤 4a / 4b：执行计划（两种模式）

### 模式 A：executing-plans（你全程陪着）

**适合**：
- 平台没有多 agent 支持（Codex 未开 `multi_agent = true`）
- 任务之间有强依赖，前一步的结果影响后一步的做法
- 你想逐批审阅，随时可以打断

**工作方式**：Agent 在同一个会话里，按 checkbox 顺序执行，每隔几个任务停下来汇报进度，等你确认后继续。

**耗时**：几乎和任务本身一样长，因为你全程参与。

---

### 模式 B：subagent-driven-development（自主执行）

**适合**：
- Claude Code、OpenCode 等支持多 agent 的平台
- 任务大部分相互独立（完成 A 不依赖 B 的实现细节）
- 你信任流程，想最大化自主执行时间

**工作方式**：对计划里每个任务，主 agent 派出一个全新的子 agent 实施。子 agent 只有「这个任务做什么」的精确指令，没有历史对话包袱。

任务完成后，**两个**审查子 agent 依次工作：
1. **Spec compliance reviewer**：代码是否符合 spec 要求？
2. **Code quality reviewer**：代码质量、测试覆盖、边界处理是否达标？

两个都通过，才推进下一个任务。

**耗时**：比 executing-plans 短，因为多个子 agent 并行工作，你不需要全程盯着。

---

### 选择决策

| 场景 | 推荐模式 |
|------|---------|
| 平台没有多 agent 支持 | executing-plans |
| 任务之间有强依赖 | executing-plans |
| 第一次用 Superpowers | executing-plans（便于理解流程） |
| 你想全程看着 | executing-plans |
| 平台支持多 agent，任务独立 | subagent-driven-development |
| 你信任流程，想去做别的 | subagent-driven-development |

### 常见错误

**错误 1：subagent 模式下口头改了设计但没更新 spec**  
子 agent 只看 spec，不看你们的对话。「等等，这个 API 路径改成 /v2 吧」——必须更新 spec，否则审查子 agent 会把这标记为「不符合 spec 的变更」。

**错误 2：executing-plans 模式下让 agent 一次执行太多任务**  
「把整个计划全部执行完」会让你失去检查点。建议每批 3-5 个任务，停下来确认一次。

---

## 步骤 5：TDD（内置纪律，贯穿执行全程）

TDD 不是独立的步骤，而是步骤 4 执行过程中的内置纪律。详细说明见 [02-tdd-in-depth.md](./02-tdd-in-depth.md)。

**在这里需要知道的核心点**：
- 每个实施任务必须先写测试，看它失败，再写实现
- 如果 agent 发现先写了实现代码，它会删掉实现代码重来（无例外）
- REFACTOR 阶段在所有测试绿的前提下整理代码

---

## 步骤 6：requesting-code-review（任务间评审）

每批任务完成后，agent 派独立评审子 agent，对照 spec 和代码质量审查。

评审结果三级：
- **Critical**（阻塞）：必须修复，否则不能推进
- **Important**（重要）：进入下一批任务前修复
- **Minor**（轻微）：记录下来，可以稍后处理

详细说明见 [03-code-review.md](./03-code-review.md)。

**在这里需要知道的核心点**：
- 评审子 agent 不知道你们的对话历史，只看代码和 spec——视角是新鲜的
- Critical 和 Important 需要你确认处理方式，Minor 可以自动推进
- 「推回」评审是正常的——如果评审建议加一个 YAGNI 的功能，agent 应该拒绝并说明理由

---

## 步骤 7：finishing-a-development-branch（收尾）

所有任务完成后，agent 汇总：

1. **测试状态**：多少通过，多少失败，基线对比（本次新增了多少测试）
2. **选项**：
   - Merge 到主分支（如果项目流程允许直接 merge）
   - 开 Pull Request（给你预填好标题 + 描述）
   - 保留分支不合并（稍后再决定）
   - 丢弃这次变更（删除分支）

### 验收标准

✅ 你知道这次工作的结果去了哪里，worktree 已清理，分支状态明确。

### 耗时参考

1-5 分钟，取决于是否开 PR（需要填写 PR 描述）。

### 常见错误

**错误 1：直接说「merge 吧」但没有看测试汇总**  
在 agent 提供测试汇总之前，先看一眼：有没有失败的测试，有没有跳过的测试，基线对比是否合理。

**错误 2：Worktree 没清理**  
如果你说「保留分支，稍后决定」，记得最终还是要回来清理 worktree 目录（手动或让 agent 清理）。积累太多未清理的 worktree 会让 `git worktree list` 变得混乱。

---

## 七步耗时总览（中等大小功能的参考值）

| 步骤 | 参考耗时 | 主要变量 |
|------|---------|---------|
| brainstorming | 10-20 分钟 | 功能复杂度、需要问几个问题 |
| worktrees | 2-5 分钟 | 测试套件跑多久 |
| writing-plans | 10-15 分钟 | 功能大小、计划条数 |
| 执行（executing-plans） | 与代码工作量相当 | 任务数量、是否有阻塞 |
| 执行（subagent-driven） | 比 executing-plans 短 20-40% | 并行度、平台速度 |
| code-review | 5-10 分钟/批 | 代码量、评审发现问题数 |
| finishing | 2-5 分钟 | 是否开 PR |

**一个中等大小功能（一个新组件 + 后端 API）的完整流程，通常是 2-4 小时**（其中你主动参与的时间约 30-60 分钟，其余是 agent 自主工作的时间）。

---

## 下一步

- TDD 深入：[02-tdd-in-depth.md](./02-tdd-in-depth.md)
- Code Review 循环：[03-code-review.md](./03-code-review.md)
- 完整端到端示例：[04-worked-examples.md](./04-worked-examples.md)
- 返回中级目录：[README.md](./README.md)
