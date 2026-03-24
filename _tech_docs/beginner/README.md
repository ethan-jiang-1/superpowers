# 初级：为什么要采纳 + 第一次成功

阅读前请先完成安装与验证，见仓库根目录 [README.md](../../README.md) 的 **Installation** 与 **Verify Installation**。本文不重复安装命令。

**各平台的「安装」具体指什么、是否只有 skills**，见 [integration/README.md](../integration/README.md)（第四个子目录：挂入不同 coding agent 的原理）。

---

**听众**：刚装插件，疑惑 agent 为何不直接写代码。  
**目标**：装上了、能触发 skill、知道接下来大致会发生什么。  
**记忆策略**：少记 skill 英文名，多记**场景与问法**（例如「帮我规划」「一起 debug」）。

## 章节目录

1. **定位（Explanation）**  
   - Superpowers 不是应用库，而是 **编码 agent 的工作流 + 纪律**：可组合 skills + 启动时引导，使 agent 在动手前先对齐目标与流程。  
   - 对照 [README.md](../../README.md) 开篇与 **How it works**。

2. **与「默认聊天写代码」的差异（Explanation）**  
   - 先澄清要做什么 → 分块呈现设计供你确认 → 再出可实现计划 → 再实现与审查。  
   - 目的：可读、可签核、可交给「无上下文执行者」按计划推进。

3. **不必背 skill 列表（Explanation + 最小 Tutorial）**  
   - Skills **按场景自动触发**；验证方式见 [README.md](../../README.md) **Verify Installation**（例如「help me plan this feature」「let's debug this issue」）。  
   - **刻意练习**：新开会话，用自然语言提出一个小需求（如「帮我规划给登录按钮加 loading 状态」），观察是否出现结构化追问或分块设计，而非直接大段改码。

4. **可控性：谁说了算（Explanation）**  
   - 指令优先级见 [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md) **Instruction Priority**：用户显式规则（如 `CLAUDE.md` / `GEMINI.md` / `AGENTS.md`）高于 Superpowers skills，高于默认系统行为。  
   - 降低「被流程绑架」的顾虑：团队可在项目内写明例外。

5. **初级刻意不讲**（避免过载）  
   - Git worktrees、子 agent、并行、自定义 skill 仅点到「后面级别再学」即可。  
   - **想先搞清「装上了工具里多了什么」**：读 [integration/README.md](../integration/README.md) 前半「仓库由哪些部分组成」与各平台对照表。

## 下一步

- 日常交付与工作流：[中级](../intermediate/README.md)  
- 扩展与治理：[高级](../advanced/README.md)  
- 挂接原理（Cursor / Claude / Codex / OpenCode / Gemini）：[integration](../integration/README.md)

返回 [_tech_docs 总索引](../README.md)。
