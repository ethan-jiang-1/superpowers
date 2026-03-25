# 挂入原理：Superpowers 如何接入不同 Coding Agent？

本目录说明 **「安装」在各工具里具体指什么**、Superpowers **如何与宿主融合**（不仅是 skills）。命令与逐步安装仍以仓库根目录 [README.md](../../README.md) 为权威来源；此处侧重**语义、架构与仓库里实际有哪些构件**。

---

## 本目录内容

| 文件 | 内容 | 建议阅读顺序 |
|------|------|------------|
| [01-architecture.md](./01-architecture.md) | 仓库构成全景、三类"安装"语义、平台对照表、数据流 Mermaid 图、两种 skill 加载机制深析 | **第 1 篇**（所有人） |
| [02-cursor.md](./02-cursor.md) | Cursor 插件结构（plugin.json）、hooks-cursor.json、session-start 机制、调试排查清单 | 第 2 篇（Cursor 用户） |
| [03-claude-code.md](./03-claude-code.md) | Claude Code 插件系统、SessionStart hook、hooks.json、run-hook.cmd 跨平台支持 | 第 3 篇（Claude Code 用户） |
| [04-codex.md](./04-codex.md) | Codex symlink 安装机制、skill 发现原理、multi_agent 配置、AGENTS.md 补偿策略、工具名映射 | 第 4 篇（Codex 用户） |
| [05-opencode.md](./05-opencode.md) | OpenCode 插件声明、system.transform hook、config hook、工具名适配 | 第 5 篇（OpenCode 用户） |
| [06-gemini-cli.md](./06-gemini-cli.md) | Gemini CLI 扩展结构、GEMINI.md @-引用机制、activate_skill 工具、Gemini 独占工具 | 第 6 篇（Gemini CLI 用户） |
| [07-troubleshooting.md](./07-troubleshooting.md) | 跨平台工具名映射完整表、各平台更新步骤、验证清单、排查指南 | 按需查阅 |

---

## 快速定位

**我是新用户，想理解「安装」是什么意思** → [01-architecture.md](./01-architecture.md)

**我在用某个平台，想深入了解它的接入细节** → 对应的 02-06 篇

**Skills 在我的平台上不生效，想排查** → [07-troubleshooting.md](./07-troubleshooting.md)

**我想了解工具名在不同平台上怎么对应** → [07-troubleshooting.md#跨平台工具名映射](./07-troubleshooting.md)

---

## 相关阅读

- 采纳分层阅读：[初级](../beginner/README.md) · [中级](../intermediate/README.md) · [高级](../advanced/README.md)
- 返回 [_tech_docs 总索引](../README.md)
