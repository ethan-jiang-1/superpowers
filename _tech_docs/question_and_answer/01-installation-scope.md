# Q：Superpowers 是针对某一个项目安装的吗？每个项目都要装一遍吗？

**结论：一次安装，全局生效。不需要每个项目都装。**

---

## 为什么是全局的？

安装位置是**用户级别**，不是项目级别。不同平台的安装目的地：

| 平台 | 安装位置 | 作用范围 |
|------|---------|---------|
| Claude Code | 用户级插件市场 | 这台机器上你所有的项目 |
| Cursor | 用户级插件市场 | 同上 |
| Codex | `~/.codex/superpowers/` + symlink `~/.agents/skills/superpowers` | 同上（`~` 是你的主目录） |
| OpenCode | `~/.config/opencode/opencode.json`（全局配置文件） | 同上 |

所有路径都在用户主目录（`~`）下，和具体哪个项目无关。装完之后，无论你打开哪个项目，agent 都自动带着 Superpowers 的 skills。

---

## 那项目里有没有需要做的事？

有，但那不叫「安装 Superpowers」，叫**配置**。

**可选：在项目根目录放一个 `CLAUDE.md`（或 `AGENTS.md`）**，告诉 agent 这个项目的特殊约定：

```markdown
# 项目级配置（CLAUDE.md）

## 测试框架
我们用 pytest，不是默认的 Jest/Vitest。

## Commit 格式
必须以 Jira ticket ID 开头：PROJ-123: feat: ...

## Spec 文档位置
设计文档存到 docs/specs/，不是默认路径。
```

这个文件的优先级高于 Superpowers 的默认 skill 规则，所以你可以用它覆盖任何默认行为。但这是可选的——不放这个文件，Superpowers 也正常工作，只是用默认配置。

---

## 还有一层：项目级 Skill（也是可选的）

如果你的项目有非常特定的技术约定，可以在项目里放自定义 skill：

| 平台 | 路径 |
|------|------|
| Claude Code / Cursor | `.claude/skills/your-skill/SKILL.md`（项目根目录下） |
| OpenCode | `.opencode/skills/your-skill/SKILL.md` |

这些 skill 只对当前项目生效，其他项目看不到。

**优先级**：项目 skill > 个人 skill > Superpowers 核心 skill

---

## 一句话总结

```
安装 Superpowers：做一次，全局有效
配置项目约定：可选，按需在项目里加 CLAUDE.md / AGENTS.md
添加项目专属 skill：可选，只在需要时做
```

---

相关阅读：
- 安装步骤：[仓库根 README.md](../../README.md)
- 项目配置详解：[beginner/03-controllability.md](../beginner/03-controllability.md)
- 团队级治理：[advanced/04-team-governance.md](../advanced/04-team-governance.md)
