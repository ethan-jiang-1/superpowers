# Q：如果不想让 Superpowers 对所有项目都强介入，今天到底有哪些控制方案？

这篇专门回答一个现实问题：

> 我并不是反对 Superpowers。  
> 我只是有些项目很需要它，有些项目不一定适合它。  
> 那现在到底怎么把“全局安装”变成“受控影响”？

这篇只讲**今天就能做的控制方案**，并区分：

- 哪些是仓库已经明确支持的
- 哪些依赖宿主平台能力
- 哪些要 fork / 改集成

---

## 先说结论

当前仓库里，最现实的控制方案有 4 类：

1. **项目级规则文件覆盖**  
   适合：已经全局安装，但想控制某个项目里的实际行为

2. **项目级 skill 覆盖**  
   适合：某个项目想局部改写某条 Superpowers 规则

3. **项目级安装 / 项目级 plugin 声明**  
   适合：宿主平台本身支持项目级接入  
   当前仓库里证据最明确的是 **OpenCode**

4. **宿主级禁用 / 不安装 / fork 改 bootstrap**  
   适合：不想让它对所有项目都形成默认强影响

---

## 一、最稳的方案：项目级规则文件覆盖

### 原理

[skills/using-superpowers/SKILL.md](../../skills/using-superpowers/SKILL.md) 写得很明确：

```text
1. User's explicit instructions (CLAUDE.md, GEMINI.md, AGENTS.md, direct requests)
2. Superpowers skills
3. Default system prompt
```

也就是说：

- `CLAUDE.md`
- `AGENTS.md`
- `GEMINI.md`
- 当前对话里的直接要求

都比 Superpowers skills 优先级更高。

### 这能控制什么？

你可以在某个项目里明确写：

```markdown
## Superpowers 使用边界

- Do NOT create git worktrees in this project.
- Skip brainstorming for tiny typo-only fixes.
- Only require TDD for business logic changes.
- Do NOT modify files under legacy/ or vendor/.
```

这并不是“卸载 Superpowers”，而是：

> **保留能力，但限制它在当前项目里的行为边界。**

### 优点

- 不需要改仓库
- 不需要 fork
- 不需要改宿主插件机制
- 是当前仓库里最明确、最普适、最安全的控制杆

### 缺点

- 它控制的是**行为层**，不是**安装层**
- 也就是说，Superpowers 仍然装着，某些 bootstrap 仍然可能发生，只是项目规则把最终行为拉回你想要的边界

### 适合谁

- 已经全局装了 Superpowers
- 不想折腾插件层
- 只想让某个项目“温和一点”

---

## 二、项目级 skill 覆盖

### 原理

[docs/README.opencode.md](../../docs/README.opencode.md) 明确写：

```text
Create project-specific skills in `.opencode/skills/` within your project.
Skill Priority: Project skills > Personal skills > Superpowers skills
```

仓库里还有一份直接验证优先级的测试：

[tests/opencode/test-priority.sh](../../tests/opencode/test-priority.sh)

```text
Verifies that skills are resolved with correct priority: project > personal > superpowers
```

### 这能控制什么？

如果你不是想“整体放宽”，而是想精确改某一条规则，例如：

- TDD 的力度
- worktree 的当前上游行为
- code review 的步骤

那么你可以：

- 在 `.opencode/skills/` 里放一个同名或更具体触发条件的 skill
- 让这个项目优先加载你的版本

### 优点

- 精细
- 可版本化
- 只影响当前项目

### 缺点

- 成本比写 `CLAUDE.md` 高
- 需要你自己维护 skill 文本质量
- 如果命名 / description 处理不好，可能出现“原 skill 和新 skill 都触发”的问题
- 当前仓库里，对这套“项目 skill 覆盖”机制的主证据最强的是 OpenCode；其他平台这里不展开写死

### 适合谁

- 团队已经很懂 skill 机制
- 某个项目确实需要系统性改写上游现有行为

---

## 三、从安装层缩小范围：OpenCode 最明确

### 原理

[docs/README.opencode.md](../../docs/README.opencode.md) 明确写：

```text
Add superpowers to the plugin array in your opencode.json (global or project-level)
```

也就是说，OpenCode 的 `opencode.json` 可以是：

- 全局配置
- 项目级配置

### 这意味着什么？

如果你最核心的诉求是：

> 我不是想全局禁用，我只是想“只有某些 repo 才启用 Superpowers”

那 OpenCode 是当前仓库里证据最充分支持这件事的平台。

### 优点

- 真正从**安装层**缩小范围
- 不是“全局装了再覆盖”，而是“某项目才装”

### 缺点

- 这是平台特性，不是 Superpowers 自己统一提供的能力
- 当前仓库里没有同等强度的 Cursor / Claude Code 对应方案说明

---

## 四、Codex：天然更接近“轻影响”

### 原理

Codex 的文档强调的是 native skill discovery：

```text
Codex has native skill discovery — it scans ~/.agents/skills/ at startup,
parses SKILL.md frontmatter, and loads skills on demand.
```

而不是仓库内 session hook 注入。

### 这意味着什么？

即便你全局装了 Superpowers，在 Codex 上，它更接近：

> skills 对所有项目都可见，但不是每个会话都被仓库内 hook 强注入。

### 优点

- 对不想要强 bootstrap 的用户更友好
- 更像 “skills-only / discovery-first”

### 缺点

- 这不等于“项目级关闭”
- 它仍然是全局可发现的，只是会话注入更弱

### 适合谁

- 想保留 Superpowers 的能力
- 但不想让每个项目的每个新会话都被强烈 bootstrap

---

## 五、宿主级禁用 / 不安装

### 原理

如果某个平台的安装入口本来就是用户级插件 / 用户级扩展，那最直接的隔离手段仍然是：

- 不安装
- 禁用
- 卸载

### 这能解决什么？

它解决的是最彻底的问题：

> 我不想让这个宿主对我任何项目都产生用户级持续影响。

### 缺点

- 太粗暴
- 不能实现“某些项目要，某些项目不要”的细粒度控制

### 适合谁

- 当前平台没有清晰的项目级隔离能力
- 你宁可完全关掉，也不想承担全局影响

---

## 六、想更细地控制 bootstrap，只能 fork / 改集成

### 原理

如果你的诉求已经不是：

- “这个项目里少用点”

而是：

- “我想弱化会话开头的注入强度”
- “我想只保留 skills，不要强 bootstrap”
- “我想给不同项目不同等级的注入强度”

那就已经超出普通配置了。

### 需要改哪里

典型位置包括：

- [hooks/session-start](../../hooks/session-start)
- [GEMINI.md](../../GEMINI.md)
- OpenCode 的 plugin 集成层

### 为什么这不算普通配置

因为你不是在调项目行为，而是在调：

- 宿主接入方式
- bootstrap 强度
- 平台集成策略

这属于**fork / 内部发行版**级别的问题。

---

## 七、按用户诉求来选方案

### 诉求 A：我想继续全局安装，但某些项目别那么强

优先方案：

1. 项目级 `CLAUDE.md` / `AGENTS.md` / `GEMINI.md`
2. 必要时加项目级 skill 覆盖

### 诉求 B：我想只有少数项目启用，别的项目完全不要

优先方案：

1. OpenCode：用 project-level `opencode.json`
2. 其他平台：宿主级禁用 / 分开使用不同宿主 / fork

### 诉求 C：我想保留 skill 能力，但去掉强 bootstrap

优先方案：

1. 用 Codex 这类 discovery-first 平台
2. 或 fork 掉 `session-start` / 等价装配层

### 诉求 D：我想组织级 rollout，但不想所有项目吃同一套强度

优先方案：

1. 全局装能力
2. 每个项目用规则文件定义边界
3. 只有真正需要的项目再加 project skill 或更强的 workflow 约束

---

## 八、最现实的建议

如果你今天就要做决策，不想陷入“设计一套完美模式”的陷阱，我建议这样：

### 对个人用户

- 如果主要用 Cursor / Claude Code：  
  全局安装可以保留，但要养成每个项目写短 `CLAUDE.md` 的习惯

- 如果你很怕全局强影响：  
  优先在 Codex 或 OpenCode 上试，因为它们更容易做轻量或项目级控制

### 对团队

- 不要一上来追求“统一强接管”
- 先统一一套最小边界文件模板：
  - 哪些项目必须 full workflow
  - 哪些项目只需要部分能力
  - 哪些目录 / 类型的改动要弱化流程

### 对内部平台 / 工具团队

- 真正想实现“强 / 中 / 弱”三档影响，最终还是得改集成层
- 仓库当前没有现成统一开关

---

## 九、一句话总结

```text
当前最靠谱的“受控影响”方案，
不是去找一个并不存在的总开关，
而是分层控制：

行为层：项目级规则文件覆盖
技能层：项目级 skill 覆盖
安装层：OpenCode 的 project-level plugin
集成层：fork / 改 bootstrap
```

---

返回：

- [Q&A 索引](./README.md)
- [全局安装范围](./01-installation-scope.md)
- [高级用户审查清单](./04-review-checklist-for-advanced-users.md)
