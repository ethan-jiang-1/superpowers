# 中级常见卡点 FAQ

---

## 工作流类

**Q1：计划粒度太粗，agent 执行到一半跑偏了，怎么办？**

停下来（告诉 agent「先停一下」），重新看计划文件，找到粒度不够细的任务，让 agent 把它拆得更细。

判断标准：一个「实现 X 功能」类型的任务，通常需要被拆成：
- 写测试（RED）→ 运行确认失败 → 写最小实现（GREEN）→ 运行确认通过 → 重构 → commit

一旦发现 agent 开始在一个任务里做很多事，就是粒度太粗的信号。

---

**Q2：Brainstorming 问了很多问题，但有些问题我也不确定答案，怎么办？**

正常的做法：告诉 agent「这个我不确定，给我两个方案和各自的权衡，我来选」。

Brainstorming skill 的设计是帮你**暴露不确定性**，不是要求你在开始之前就知道所有答案。不确定的地方在 spec 里记录「这个决定待定，先用方案 A，后续可以调整」，也是有效的。

---

**Q3：可以跳过某步吗？比如已经有 spec 文件，可以直接从 writing-plans 开始吗？**

可以。七步流程是按序触发的，但你可以从任何一步开始：

```
「我有一份 spec，帮我直接写实现计划。」
「我有计划文件，帮我直接执行。」
「代码已经写好了，帮我做一次代码评审。」
```

Agent 不会强制你从头来一遍 brainstorming。

---

**Q4：七步流程跑一遍要多久？我的团队习惯了快速迭代，这个流程会不会太慢？**

参考值（中等大小功能）：
- Brainstorming：10-20 分钟（你主动参与）
- Worktree + 计划：15-20 分钟（主要是 agent 在写）
- 执行：最长的部分，取决于功能大小，subagent 模式下你可以去做别的
- 评审 + 收尾：10-15 分钟

关键视角：流程节省的时间（不返工、不重做）通常远超流程本身的开销。如果你的团队真的需要更快，可以：
- 对小功能跳过 worktree（在 `CLAUDE.md` 里写 `skip worktrees for minor changes`）
- 用 subagent 模式最大化 agent 自主执行时间

---

**Q5：Spec 文件写到了 `docs/superpowers/specs/`，我的项目不想用这个路径，怎么改？**

在 `CLAUDE.md` 里加：
```markdown
## Document Locations
- Design specs: internal/specs/
- Implementation plans: internal/plans/
```

Agent 会按你的路径存，不用改任何 skill 文件。

---

## TDD 类

**Q6：TDD 和遗留代码怎么协作？**

见 [04-worked-examples.md](./04-worked-examples.md) 的示例 C。核心思路：

在 `CLAUDE.md` 里加：
```markdown
## Testing Legacy Code
Write characterization tests for existing code.
Do NOT delete existing implementation to force TDD order.
```

然后说「给 X 函数写表征测试，目的是记录现有行为，不是驱动新实现」。

---

**Q7：我能跳过 RED 阶段（直接写实现，再补测试）吗？**

可以，但需要在 `CLAUDE.md` 里明确说明：
```markdown
## Testing Approach
Write implementation first, then tests. Skip TDD RED-GREEN order.
```

如果不在配置里说明，agent 会按 TDD 规则来，发现先写了实现代码会删掉重来。

不推荐跳过 RED 的理由：见 [02-tdd-in-depth.md](./02-tdd-in-depth.md) 的「为什么看到测试失败是必须的」。

---

**Q8：TDD 在「探索性编程」（不确定最终设计）时怎么用？**

探索性阶段可以跳过 TDD：先写一些「草稿」代码，探索方案的可行性。但在把草稿变成正式实现之前，**删掉草稿，用 TDD 重写**。

常见误区：「草稿代码写得差不多了，加上测试不就行了」——这绕过了 TDD 的核心价值（让测试驱动设计，而不是让实现驱动测试）。

---

## 子 Agent 类

**Q9：子 agent 上下文隔离是什么意思？我需要担心什么？**

在 `subagent-driven-development` 模式下，每个任务的子 agent 是全新启动的，它只收到「这个任务做什么、依赖哪些文件、spec 是什么」的精确指令，**没有**你们之前对话的历史。

好处：子 agent 不受之前会话里错误判断的影响。

代价：你在对话里说「等等，方案改一下」，**如果没有更新 spec**，子 agent 不会知道。它会按旧 spec 评审代码，把你「正确」的实现标记为「不符合 spec」。

解决方式：每次对话里做了设计决定，立刻让 agent 更新 spec 文件：
```
「OK，决定了用 Redis 而不是内存缓存。帮我更新 spec，然后继续执行计划。」
```

---

**Q10：评审子 agent 说的 Critical，但我觉得它说错了，怎么办？**

按「推回」流程处理——agent 有权利拒绝不合理的评审意见：

```
Agent：「评审子 agent 说 Critical：代码直接用 process.env，但实际上项目里
        CLAUDE.md 明确说允许这样做（见 CLAUDE.md 第 8 行）。
        
        我认为这条 Critical 不成立，因为这是项目的约定做法。
        你是否同意我标记这条为 Not Applicable？」
```

子 agent 看不到 `CLAUDE.md` 里的规则（它只看代码和 spec）。如果你的项目约定和 Superpowers 默认规则不同，把约定写进 spec 文档，这样评审子 agent 就能看到。

---

**Q11：子 agent 执行了一个任务，但结果不对，怎么重试？**

在 `subagent-driven-development` 模式下，如果一个任务的结果有问题：

1. 告诉主 agent：「Task 3 的结果不对，[描述问题]」
2. 主 agent 可以重新派一个子 agent 只执行 Task 3，这次带上更精确的指令
3. 或者切换到 `executing-plans` 模式，在当前会话里你直接看着 agent 重做这个任务

---

## Code Review 类

**Q12：评审总是说 Minor 的东西，我不想每次都处理，怎么调整？**

在 `CLAUDE.md` 里调整评审标准：
```markdown
## Code Review Calibration
Mark as Minor only naming/style issues.
Important requires: missing error handling, insufficient test coverage, or spec non-compliance.
Critical requires: security issues or missing core functionality.
Do NOT flag style preferences or refactoring suggestions as Important.
```

---

**Q13：两个评审子 agent（Spec + Quality）意见冲突了怎么办？**

Agent 识别冲突后会来问你：「Spec 说要包含 X，但 Quality 说 X 不应该暴露给公共 API，你的选择是？」

你决定后，agent 更新 spec（让你的决定成为「真相文档」），以后就不会再有这类冲突。

详见 [03-code-review.md](./03-code-review.md) 的「当多条评审意见互相冲突」。

---

## Debugging 类

**Q14：Systematic Debugging 走了很久还没找到根因，应该继续还是换方向？**

判断标准：

- 如果每个阶段都有**新证据**出现，继续——说明调查在收敛
- 如果在同一个假设上反复，没有新证据，停下来重新看阶段 1——可能需要更多诊断插桩

常见的「卡住」原因：假设形成太快，证据还不够充分就开始验证假设了。回到阶段 1，再加一层插桩，收集更多原始数据。

---

**Q15：Bug 修好了，但没有时间写回归测试，可以跳过吗？**

不推荐，但如果真的无法立刻写，在 `CLAUDE.md` 里加一条 TODO 记录，让下次接触这个代码的人知道：

```markdown
## Technical Debt
- [ ] Add regression test for createUser null email bug (fixed 2026-03-25)
      See: docs/superpowers/bugs/2026-03-25-null-email.md
```

如果没有回归测试，同样的 bug 可能以不同形式再次出现，而你没有防护网。

---

**Q16：能不能让 agent 先给我一个快速解决方案，然后再补流程？**

可以，这是有效的工作方式。说：
```
「先给我一个快速 patch，解决最紧迫的问题。
 然后我们再用标准流程做一个干净的修复。」
```

Agent 会按两个阶段处理：快速 patch 解决眼前问题，后续标准流程确保代码质量。

注意：快速 patch 不应该进主分支（除非是紧急情况）。在 Git 里标记为临时分支，等标准修复完成后替换。

---

## 下一步

- 返回中级目录：[README.md](./README.md)
- 学习自定义 skill 和团队治理：[高级](../advanced/README.md)
