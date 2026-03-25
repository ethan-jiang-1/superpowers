# 14 个 Skill 全览：参考手册

本文是初学者参考手册。每个 skill 说明：触发时机、做什么、初学者需要知道什么。按需查找，不需要背。

---

## 工作流主干 Skill（七步工作流顺序）

### 1. `brainstorming`

**触发时机**：任何新功能、新需求、对现有行为的修改之前。

**做什么**：
- 一次一个地问问题，逐步理解目的、约束和成功标准
- 提出 2-3 个实现方案（带权衡对比和推荐），而不是直接选一个
- 把确认后的设计写成 spec 文档（存到 `docs/superpowers/specs/`）
- 派一个子 agent 评审 spec 的完整性（有没有遗漏 edge case、错误处理等）

**初学者需要知道的**：
- brainstorming **不是聊天**，是一个工程步骤。spec 文档是后面写计划、执行、评审的基础。
- 「任务看起来很简单」时，brainstorming 通常只有 1-2 个问题，甚至不需要问。但 agent 仍然会把设计展示给你确认，再开始实施。
- 如果你已经很清楚要做什么，可以直接说：「设计已经明确了：[描述你的设计]，帮我写计划。」Agent 会跳过问问题，直接用你给的设计写 spec 和计划。

---

### 2. `using-git-worktrees`

**触发时机**：开始实施任何计划之前（需要文件隔离时）。

**做什么**：
- 创建一个 git worktree——指向新分支的独立目录，与你的主工作目录完全隔离
- 在新 worktree 里跑测试套件，确认基线干净（记录有没有已有的失败）
- 确认你的 IDE 或工具指向了正确的目录

**初学者需要知道的**：
- Worktree 和 `git checkout -b` 的区别：checkout 是在同一目录切换分支，worktree 是创建一个新目录。你可以在主目录继续做其他事，实施工作在新目录里独立进行。
- 如果你不想用 worktree（比如 CI 环境不支持），在 `CLAUDE.md` 里写 `Do NOT create git worktrees`，agent 会直接在当前分支工作。
- Worktree 目录（通常是 `.worktrees/`）会被自动加到 `.gitignore`，不会被 git 追踪。

---

### 3. `writing-plans`

**触发时机**：brainstorming 确认 spec 之后，开始实施之前。

**做什么**：
- 把 spec 里的需求拆成每个 2-5 分钟的具体任务
- 每个任务带：文件路径、完整代码（不是伪代码）、验证命令
- 使用 `- [ ]` checkbox 格式，方便追踪进度
- 存到 `docs/superpowers/plans/` 目录
- 可选：派子 agent 评审计划是否完整、可执行

**初学者需要知道的**：
- 计划文件是「实施的合同」。如果计划写得不清楚（比如「实现用户搜索」这种大任务），agent 在执行时容易走偏。最好的计划是：看到每个 checkbox，你自己就知道要做什么，不需要问 agent。
- 粒度标准：「写 `validateEmail` 函数的测试」是一个任务；「写 `validateEmail` 函数的实现」是另一个任务；「运行测试确认通过」是又一个任务。这不是过度拆解——这是为了让偏差在最小粒度就被发现。

---

### 4. `executing-plans`

**触发时机**：有计划文件，且你想逐批执行、逐批检查时；或平台不支持子 agent。

**做什么**：
- 在同一个会话里，按 checkbox 顺序执行计划
- 每批任务完成后停下来，汇报进度，等你确认再继续
- 遇到任何阻塞（发现计划有问题、需要你做决定）立刻停下来问你

**初学者需要知道的**：
- 这是最容易上手的执行模式，因为你全程可见：每一步 agent 做什么，你都看到了。
- 如果 agent 在某步停下来问你一个设计问题，这是正常的，不是 bug。说明计划里有一个地方没有覆盖这个边界情况。你决定之后，让 agent 继续。
- 和 `subagent-driven-development` 的区别：`executing-plans` 是你全程陪着 agent 走；`subagent-driven-development` 是 agent 自主执行，完成后汇报给你。

---

### 5. `subagent-driven-development`

**触发时机**：有计划文件，平台支持多 agent（Claude Code、OpenCode），任务大部分独立时。

**做什么**：
- 对计划里的每个任务，派出一个全新的子 agent 来实施
- 子 agent 只收到「这个任务要做什么」的精确指令，没有历史对话包袱
- 每个任务完成后，两个审查子 agent 依次工作：先审 spec 合规性，再审代码质量
- 两个审查都通过，才推进下一个任务

**初学者需要知道的**：
- 初次使用 Superpowers，建议先用 `executing-plans`，理解流程之后再切换到这个模式。
- 子 agent 是「上下文隔离」的——它不知道你们之前对话里说了什么。如果你在对话里临时做了一个决定，必须把它更新到 spec 文件里，否则子 agent 不会知道。
- 这个 skill 需要平台支持多 agent。Codex 默认关闭多 agent，需要在配置里开启 `multi_agent = true`。Gemini CLI 目前不支持子 agent。

---

### 6. `test-driven-development`

**触发时机**：执行任何实施任务时（内置纪律，自动存在，不需要手动触发）。

**做什么**：
- 强制「红-绿-重构」顺序：先写测试 → 运行确认失败 → 写最小代码通过 → 整理代码
- 检查「测试是否真的在测正确的东西」——必须看到测试失败，才能确认测试有意义
- 如果发现实现代码写在测试之前，**删掉实现代码**，从测试重新开始

**初学者需要知道的**：
- TDD 不是让你写更多测试，而是让你**先明确「什么叫做正确」**再写代码。先写测试，是在逼你想清楚：这个功能的成功标准是什么？
- 遗留代码（已有代码没有测试）处理方式不同，见 [03-controllability.md](./03-controllability.md) 的场景 1，以及[中级文档](../intermediate/README.md)的示例 C。
- 「最小代码」原则：GREEN 阶段只写让当前测试通过的代码，不顺手加其他功能。加其他功能要先加对应的测试。

---

### 7. `requesting-code-review`

**触发时机**：每批实施任务完成后。

**做什么**：
- 组装精确的评审上下文（做了什么、spec 要求是什么、变更了哪些文件）
- 派出一个独立的评审子 agent，它**不知道你们对话的历史**，只看代码和 spec
- 评审结果按三级分类：Critical（阻塞）/ Important（重要）/ Minor（轻微）

**初学者需要知道的**：
- **Critical**：必须修复才能继续。例如：功能方向完全错了、安全漏洞。
- **Important**：进入下一批任务之前修复。例如：边界情况没处理、测试覆盖不够。
- **Minor**：记录下来，不阻塞。例如：变量名不够清晰、可以抽一个辅助函数。
- 如果没有 Critical 和 Important，agent 会自动继续。有的话，agent 停下来等你确认处理方式。

---

### 8. `receiving-code-review`

**触发时机**：agent 收到任何形式的代码评审反馈时。

**做什么**：
- 先完整读完所有反馈，不立刻开始改
- 把理解到的要求复述一遍（或对不清楚的地方先问清楚）
- 对照代码库验证反馈是否准确（评审者可能误解了某个依赖关系）
- 如果某条反馈在技术上不正确，说明理由推回，而不是无条件接受
- 按顺序修复：阻塞类 → 简单类 → 复杂类

**初学者需要知道的**：
- 这个 skill 让 agent 的评审处理更有条理，防止「看到一条反馈就立刻改，改着改着忘了还有别的反馈」的情况。
- 推回评审是**正常且允许**的。如果评审建议加一个代码库里根本没有调用点的功能，agent 应该说「按 YAGNI 原则不加，理由是…」而不是直接加上。

---

### 9. `finishing-a-development-branch`

**触发时机**：所有计划任务完成、测试通过之后。

**做什么**：
- 汇总本次工作的测试状态（多少通过、多少跳过、基线对比）
- 给出四个选项：Merge 到主分支 / 开 Pull Request / 保留分支不合并 / 丢弃变更
- 按你的选择执行（合并、创建 PR、或清理 worktree）

**初学者需要知道的**：
- 不需要手动触发这个 skill——当所有计划 checkbox 都打完，agent 自动进入收尾流程。
- 「保留分支不合并」适合「做完了但还需要 review」的情况；「丢弃变更」适合「这个方向不对，重来」的情况。
- 如果用了 worktree，清理时 agent 会删除 worktree 目录，但分支本身仍然在 git 历史里。

---

## 两个铁律 Skill（随时自动激活）

### 10. `systematic-debugging`

**触发时机**：遇到任何 bug、测试失败、意外行为之前提出修复方案。

**做什么**：
四阶段根因调查：
1. 仔细读错误信息（不跳过 warning，读完堆栈）
2. 尝试稳定复现（无法复现时，先加日志收集数据）
3. 检查最近变更（bug 几乎总和最近的改动有关）
4. 多组件系统：在每个组件边界加诊断日志，找到断点再缩小范围

**核心铁律**：没有完成根因调查，不得提出任何修复方案。

**初学者需要知道的**：
- 这个 skill 在「时间紧」时最容易被跳过，但跳过它的代价是：修了一个症状，根因还在，下次以另一种形式爆出来。
- 「看起来很明显的原因」是最危险的——越觉得明显越要走流程，因为「明显」可能只是错误假设在引导你。
- 详细流程见[中级文档的 Systematic Debugging 专节](../intermediate/README.md#八systematic-debugging四阶段根因调查)。

---

### 11. `verification-before-completion`

**触发时机**：agent 准备说任何形式的「完成」「通过」「修好了」之前。

**做什么**：
- 强制先运行验证命令（测试、构建、lint 等），看真实输出
- 验证通过后才做完成声明，并附上输出证据
- 「应该没问题了」「看起来对的」这类措辞是被明确禁止的

**核心铁律**：没有当下运行的验证证据，不得声称完成。

**初学者需要知道的**：
- 你会看到的表现：agent 不会直接说「好了」，而是先说「让我先跑一下测试确认」，给你看输出，然后才说完成。
- 这不是 agent 在「表演」——它是在兑现「证据先于断言」的承诺。
- 详细说明见[中级文档的 Verification Before Completion 专节](../intermediate/README.md#九verification-before-completion完成前的证据要求)。

---

## 元 Skill（管理 Skill 本身）

### 12. `using-superpowers`

**触发时机**：每次会话开始（在 Cursor / Claude Code / OpenCode 上由 session-start hook 自动注入）。

**做什么**：
- 建立「先查 skill，再行动」的纪律
- 声明优先级规则（用户指令 > Superpowers skills > 默认行为）
- 说明各平台的 skill 调用方式（Claude Code 用 `Skill` 工具，Gemini 用 `activate_skill`）

**初学者需要知道的**：
- 这是让其他所有 skill 生效的「底座」skill。它在你发第一条消息之前就已经注入到上下文里了（在 Cursor / Claude Code 上），所以其他 skill 的纪律要求对当次会话全程有效。
- 在 Codex 上，这个 skill 是「按需发现」而不是会话预注入，效果略有不同（详见 [integration/README.md](../integration/README.md)）。

---

### 13. `writing-skills`

**触发时机**：需要创建新 skill 时。

**做什么**：
- 用 TDD 方式写 skill：先跑「没有 skill 时 agent 会怎么做」的基线（RED），再写 skill（GREEN），再验证 agent 遵循 skill（确认通过），再关闭漏洞（REFACTOR）
- 提供 `SKILL.md` 格式规范、frontmatter 要求、CSO（Claude Search Optimization）原则

**初学者需要知道的**：
- 初学者阶段不需要写新 skill。Superpowers 自带的 14 个 skill 覆盖了大多数场景。
- 如果你发现一个反复出现、Superpowers 没有覆盖的问题，可以参考[高级文档](../advanced/README.md)学习如何写新 skill。

---

### 14. `dispatching-parallel-agents`

**触发时机**：需要并行分配多个相互独立的任务时。

**做什么**：
- 分析任务之间是否有状态依赖（有依赖的不能并行）
- 为每个子 agent 精确构建指令（目标、必要上下文、预期输出格式）
- 汇总所有子 agent 的结果，检查有没有冲突或需要整合的地方

**初学者需要知道的**：
- 并行 agent 适用场景：三个不相关的 bug 各自修、给四个独立模块写文档、同时研究两个技术选型。
- 不适用场景：任务之间有依赖、要写同一个文件、需要前一步的输出作为后一步的输入。
- 详细说明见[高级文档的并行子 Agent 专节](../advanced/README.md#二并行子-agent适用模式与边界)。

---

## 快速查找：「我遇到了 X，哪个 skill 负责？」

| 我的情况 | 应该看哪个 skill |
|---------|---------------|
| 想加一个新功能 | `brainstorming` |
| 有 bug 要修 | `systematic-debugging` |
| 要写测试 | `test-driven-development` |
| 要执行计划（逐批检查）| `executing-plans` |
| 要执行计划（自主执行）| `subagent-driven-development` |
| 刚完成一批实现，要评审 | `requesting-code-review` |
| 收到评审意见，要处理 | `receiving-code-review` |
| 所有任务完成，要收尾 | `finishing-a-development-branch` |
| Agent 说「完成了」但我不确定 | `verification-before-completion`（应该已触发） |
| 想在多个独立任务上并行 | `dispatching-parallel-agents` |

---

## 返回

- 初级目录：[README.md](./README.md)
- 下一篇：[05-design-philosophy.md](./05-design-philosophy.md)
