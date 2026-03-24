# 中级：如何日常用来交付

阅读前请先完成安装与验证，见 [README.md](../../README.md) 的 **Installation** 与 **Verify Installation**。  
**平台差异**（例如 Codex 没有 Cursor 的 session 注入）：[integration/README.md](../integration/README.md)。

---

**听众**：愿意把 Superpowers 当作默认协作方式的开发者或小团队。  
**目标**：能重复跑通「从想法到可合并分支」，并处理 debug / review 分支。  
**必读参考**：[README.md](../../README.md) **The Basic Workflow**、**Philosophy**。

## 章节目录

1. **端到端地图：七步（How-to + Explanation）**  
   - 顺序与含义与 README 一致：  
     brainstorming → using-git-worktrees → writing-plans →（subagent-driven-development **或** executing-plans）→ test-driven-development → requesting-code-review → finishing-a-development-branch。  
   - **Mandatory workflows**：agent 在任务前应检查相关 skill；是流程纪律而非「建议」。见 README **The Basic Workflow** 段末。

2. **两种执行风格（How-to）**  
   - **executing-plans**：批量执行 + **人类检查点**，适合你想控节奏、批阅后再继续。  
   - **subagent-driven-development**：每任务新子 agent + **两阶段审查**（对齐 spec → 代码质量），适合平台支持多 agent、希望高并行与隔离上下文。  
   - **选型提示**：平台能力（如 Codex 的 multi_agent，见 [docs/README.codex.md](../../docs/README.codex.md)）、信任度、成本与延迟。

3. **修 bug 路径（How-to）**  
   - **systematic-debugging**：分阶段根因分析，避免猜改。  
   - **verification-before-completion**：修复需可验证，再结束。  
   - 与 [README.md](../../README.md) **Philosophy**（Evidence over claims 等）一致。

4. **平台现实（Reference）**  
   - **Codex**：部分 skills 依赖 multi_agent；**无** Cursor/Claude 同款 `session-start` 注入，见 [integration/README.md](../integration/README.md)。配置见 [docs/README.codex.md](../../docs/README.codex.md)。  
   - **OpenCode**：见 [docs/README.opencode.md](../../docs/README.opencode.md)。  
   - 其他平台以根 README 安装节与各 `INSTALL` 为准。

5. **团队协作最小集（How-to）**  
   - 仓库内约定：如 `AGENTS.md` / `CLAUDE.md` 写明测试框架、分支策略、是否与 TDD 强制对齐。  
   - Code review：可要求「变更对照已批准的 plan / design 文档」。

## 端到端示例（话术与预期行为）

以下示例用于培训或自我检查：**你不需点名 skill**；预期是 agent 按流程激活对应能力（具体以当前 skills 描述为准）。

### 示例 A：小功能交付（从想法到可合并分支）

**场景**：在现有 Web 应用里给表单增加前端校验（必填 + 邮箱格式）。

**建议话术（可分段在同一会话或多会话完成）**

1. 「我想给登录表单加必填和邮箱格式校验，先别写代码，帮我理清设计和边界。」  
   - **预期**：追问场景、错误展示、是否与后端已有校验重复；输出分块、可阅读的设计说明，而非直接贴补丁。

2. 「设计我认可了，按我们仓库习惯用独立分支/worktree 开干。」  
   - **预期**：创建或切换到隔离工作区、基线测试可运行（与 **using-git-worktrees** 一致）。

3. 「根据刚确认的设计写实现计划，任务要小到能逐步提交。」  
   - **预期**：任务带路径、验证方式；粒度适合 **writing-plans** 风格。

4. 「按计划执行；实现里测试先行。」  
   - **预期**：红-绿-重构节奏、关键行为有测试；执行方式可能是批处理检查点或子 agent（取决于平台与对话走向）。

5. 「对照 plan 做一次审查，有严重问题先停。」  
   - **预期**：按严重度列问题；关键问题阻塞继续堆功能。

6. 「任务做完了，总结合并选项和测试状态。」  
   - **预期**：测试状态、merge/PR/保留或丢弃 worktree 等选项（**finishing-a-development-branch**）。

**培训检查点**：参与者能说出七步中自己卡在的一步，并能打开 [README.md](../../README.md) 对应条对照。

### 示例 B：修 Bug（系统化 + 验证再收工）

**场景**：生产环境偶现 500，日志只有堆栈片段，本地难复现。

**建议话术**

1. 「我们先别改代码。这个报错在日志里是 [摘录]，帮我用系统化步骤缩小根因范围。」  
   - **预期**：分阶段提问（复现条件、最近变更、假设与验证顺序），而非直接改一处试一下。

2. 「当前最可能的假设是 X，列出最小验证步骤，再决定改哪里。」  
   - **预期**：可执行的验证（加日志、开关、缩小输入等）与「若验证失败则下一步」。

3. 「修复已经贴上，在宣称解决之前列出验证清单。」  
   - **预期**：**verification-before-completion** 类检查：哪些测试/手工步骤证明修复有效且无回归。

**培训检查点**：强调「证据先于结论」；与 README **Philosophy** 对齐。

## 下一步

- 入门叙事：[初级](../beginner/README.md)  
- 扩展与治理：[高级](../advanced/README.md)  
- 挂接原理：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
