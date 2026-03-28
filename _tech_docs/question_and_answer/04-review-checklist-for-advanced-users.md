# Q：一个很懂 AI Coding / SDD 的用户，在审查 Superpowers 时最容易漏掉哪些问题？

这篇不是回答一个具体功能点，而是给**高阶用户**一份审查清单。

适用人群大概是这样：

- 已经熟悉 AI Coding、agent workflow、prompt / tool / hook 这套机制
- 能看懂 plugin、bootstrap、subagent、TDD、review loop 这些概念
- 不需要“教程”，而需要“快速识别风险点和盲点”
- 没时间把整个仓库从头到尾认真读完

这种用户通常不会漏掉“怎么安装”，却很容易漏掉那些**需要跨多个文件拼起来才看得出来的问题**。

---

## 先判断自己是不是这类用户

如果你已经天然会问这些问题，那你就是目标读者：

- 这套东西到底是 prompt discipline，还是机制级约束？
- 全局安装后的 blast radius 有多大？
- 子 agent 会不会失去主 agent 的纪律？
- 不同宿主平台行为是不是会分裂？
- 这套 workflow 的 token / latency / review 成本到底多大？
- 组织落地后，升级、回滚、审计怎么做？

---

## 主题一：强制力到底来自哪里？

### 为什么这是高优先级问题

Superpowers 在 README 和 skill 里大量使用“必须”“hard gate”“iron law”这类措辞。  
高阶用户最容易漏掉的一点是：

> 这些“必须”到底是**真正的机制强制**，还是**主要靠 prompt discipline 和 bootstrap 注入**？

### 你应该继续问的问题

1. “Mandatory workflow” 到底由什么保证？是 hook、plugin、宿主 contract，还是 skill 正文里的要求？
2. 如果 agent 偏离了流程，仓库里有没有真正的纠偏机制，还是只能依赖 prompt discipline？
3. README 的主张、skill 的主张、subagent prompt 的主张，是否完全一致？

### 为什么容易漏

因为表面上看，“有 plugin + 有 hooks + 有 skills”很像一套完整系统；但认真审查时，要区分：

- **能力被接进宿主**
- **纪律被注入会话**
- **流程真的被执行到位**

这三者不是一回事。

### 先看哪些文件

- [README.md](../../README.md)
- [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md)
- [hooks/session-start](../../hooks/session-start)
- [skills/test-driven-development/SKILL.md](../../skills/test-driven-development/SKILL.md)

---

## 主题二：全局安装后的 blast radius

### 为什么这是高优先级问题

这正是你已经敏感意识到的问题：

> 一旦它装在用户级 / 工具级，它会不会对任何打开的项目都产生影响？

高阶用户容易漏掉的，不是“是不是全局安装”，而是：

> **全局影响到底发生在哪一层？**

### 你应该继续问的问题

1. 安装层是全局，是否等于行为层也全局？
2. 不同平台里，到底是“skills 可见”，还是“上下文已被强注入”？
3. 对一个完全不想用 Superpowers 的项目，它最小的残余影响是什么？
4. 当前仓库里，哪些平台允许把影响缩到项目级，哪些不允许？

### 为什么容易漏

因为很多人一看到 `~/.codex/`、plugin marketplace、extensions install，就直接下结论“全局了”；但真正有价值的是进一步拆成：

- 安装层
- 能力层
- 会话层
- 行为层

### 先看哪些文件

- [01-installation-scope.md](./01-installation-scope.md)
- [../integration/01-architecture.md](../integration/01-architecture.md)
- [.codex/INSTALL.md](../../.codex/INSTALL.md)
- [docs/README.opencode.md](../../docs/README.opencode.md)

---

## 主题三：项目级控制到底够不够硬？

### 为什么这是高优先级问题

Superpowers 一直强调：

> `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` 优先级高于 Superpowers skills。

高阶用户最容易漏掉的问题是：

> 这是不是足够强的控制杆，还是只是“建议 agent 尽量听话”？

### 你应该继续问的问题

1. 项目级规则文件到底能覆盖到哪些行为？
2. 项目级 skill 覆盖是否在各平台上都同等成立？
3. 当 bootstrap 已经把 `using-superpowers` 注入时，项目级规则是否仍然稳定生效？
4. “受控影响”到底是行为层可控，还是安装层可控？

### 为什么容易漏

因为“优先级规则写在文档里”很容易让人误以为问题解决了，但对专业用户来说，还要再追问：

- 这是不是宿主硬约束？
- 这是不是所有平台一致？
- 这是不是足够可审计？

### 先看哪些文件

- [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md)
- [../beginner/03-controllability.md](../beginner/03-controllability.md)
- [../advanced/01-writing-skills.md](../advanced/01-writing-skills.md)
- [05-global-impact-control-options.md](./05-global-impact-control-options.md)

---

## 主题四：子 agent 和 SDD 路径真的继承了这些纪律吗？

### 为什么这是高优先级问题

一个很懂 SDD 的用户，天然会关心：

> 主 agent 看起来很“守纪律”，那 subagent 呢？

这是最容易漏掉、但实际上很关键的问题之一。

### 你应该继续问的问题

1. 子 agent 是否真的同等吃到了 `using-superpowers` 的纪律？
2. implementer prompt、reviewer prompt、主 skill 之间是否有漂移？
3. 当 subagent 被刻意做上下文隔离时，会不会反过来让 skill 投资失效？
4. 哪些 skill 只在主会话可靠，到了 subagent 就会弱化？

### 为什么容易漏

因为很多人一看到“subagent-driven-development”就默认它会继承主流程，但实际上你必须认真审：

- skill 层怎么写
- implementer prompt 怎么写
- reviewer prompt 怎么写
- 有没有 release notes / plan 文档暴露过这方面问题

### 先看哪些文件

- [skills/subagent-driven-development/SKILL.md](../../skills/subagent-driven-development/SKILL.md)
- [skills/subagent-driven-development/implementer-prompt.md](../../skills/subagent-driven-development/implementer-prompt.md)
- [skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md)
- [RELEASE-NOTES.md](../../RELEASE-NOTES.md)

---

## 主题五：宿主差异会不会让团队行为分裂？

### 为什么这是高优先级问题

一个专业团队很少只用一个宿主工具。  
一旦有人用 Cursor，有人用 Codex，有人用 Gemini，你就必须问：

> 他们“装的是同一套 Superpowers”，还是“看起来名字一样，行为却差很多”？

### 你应该继续问的问题

1. 哪些平台有 session bootstrap，哪些没有？
2. 哪些平台只是 skill discovery，不是会话注入？
3. 同一个团队混用多宿主，会不会形成行为分裂？
4. 组织规范应该以最强平台为基准，还是以最弱平台为基准？

### 为什么容易漏

因为单平台用户通常只看到自己那一侧，不容易自然想到：

- Cursor 上“很守纪律”的体验，是否在 Codex 上也存在？
- Gemini 的 static context 装配和 Claude Code 的 hook 注入，本质是不是一回事？

### 先看哪些文件

- [../integration/01-architecture.md](../integration/01-architecture.md)
- [../integration/02-cursor.md](../integration/02-cursor.md)
- [../integration/03-claude-code.md](../integration/03-claude-code.md)
- [../integration/04-codex.md](../integration/04-codex.md)
- [../integration/06-gemini-cli.md](../integration/06-gemini-cli.md)

---

## 主题六：成本和效率是不是被低估了？

### 为什么这是高优先级问题

高阶用户不会只问“流程对不对”，还会问：

> 代价有多大？token 呢？review loops 呢？subagent 数量呢？测试成本呢？

### 你应该继续问的问题

1. 完整 workflow 的 token / latency 成本有多高？
2. 哪些流程是对复杂任务有价值，但对小任务过重？
3. review loop、TDD、verification、worktree baseline 测试，会不会把简单改动搞得太重？
4. 当前仓库有没有地方已经开始“软化”这些铁律？

### 为什么容易漏

因为一开始大家都会先被理念吸引：更严谨、更有纪律、更像工程系统。  
但真正落地时，成本问题才会决定团队是否长期采用。

### 先看哪些文件

- [skills/test-driven-development/SKILL.md](../../skills/test-driven-development/SKILL.md)
- [skills/verification-before-completion/SKILL.md](../../skills/verification-before-completion/SKILL.md)
- [skills/subagent-driven-development/SKILL.md](../../skills/subagent-driven-development/SKILL.md)
- [RELEASE-NOTES.md](../../RELEASE-NOTES.md)

---

## 主题七：升级、回滚、fork 成本

### 为什么这是高优先级问题

真正的审查不会停在“今天能不能用”，而会继续问：

> 一旦组织真的采用了，之后怎么升级？怎么回滚？怎么 fork？成本大不大？

### 你应该继续问的问题

1. 宿主升级和 Superpowers 升级叠加时，谁负责回归验证？
2. 如果内部 fork 了，哪些文件最容易跟上游冲突？
3. 如果只是想弱化 bootstrap，而不是改 skills，最小 fork 面积是什么？
4. 什么时候应该用项目级覆盖，什么时候应该 fork 集成层？

### 为什么容易漏

因为“可 adoption”不等于“可运维”。  
专业用户最容易因为时间有限，只看功能，不看升级面。

### 先看哪些文件

- [../advanced/05-fork-internalization.md](../advanced/05-fork-internalization.md)
- [RELEASE-NOTES.md](../../RELEASE-NOTES.md)
- [CHANGELOG.md](../../CHANGELOG.md)

---

## 主题八：审计与可观测性够不够？

### 为什么这是高优先级问题

如果你不是个人玩具式使用，而是认真审查一套 agent workflow，你迟早会问：

> 如果 skill 没触发、hook 没跑、bootstrap 弱化了，我怎么知道？

### 你应该继续问的问题

1. skill 为什么没触发，有没有可靠的排查路径？
2. hook 是否真的跑了，有没有足够清晰的证据？
3. 有没有跨平台统一的观测方式，还是只能看各自日志？
4. 组织是否需要额外的 CI / log / audit 机制来补齐这块？

### 为什么容易漏

因为这类问题只有在系统进入真实生产使用后才会爆出来；初看仓库很容易忽略。

### 先看哪些文件

- [../integration/07-troubleshooting.md](../integration/07-troubleshooting.md)
- [hooks/session-start](../../hooks/session-start)
- [docs/windows/polyglot-hooks.md](../../docs/windows/polyglot-hooks.md)

---

## 你下一步最值得问的问题

如果你现在只想继续追 3 个问题，我建议优先这三个：

1. **Superpowers 的“强制力”到底来自 prompt discipline 还是机制约束？**
2. **如果我不想让它对所有项目都强介入，今天各平台最现实的控制方案是什么？**
3. **子 agent / SDD 路径会不会削弱这套纪律和方法论？**

如果你继续问下去，我建议就按这个顺序开新文件。

---

返回：

- [Q&A 索引](./README.md)
- [全局安装范围](./01-installation-scope.md)
