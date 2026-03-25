# 安装后验证清单

完成安装后，用这个清单验证 Superpowers 已经正确接入你的工具。每一步都有「预期」和「异常」说明，以及异常时的排查入口。

> 前提：必须**开一个全新会话**（不是继续旧对话）。Superpowers 的 session-start hook 只在新会话开始时执行一次。

---

## 冒烟测试（5 步）

### 步骤 1：验证 Skills 被加载

```
说：「Tell me about your superpowers」
```

**预期**：Agent 列出可用的 skill，能描述 brainstorming、test-driven-development、systematic-debugging 等，并说明它们的用途。

**异常**：Agent 说「I don't know what superpowers are」或「I don't have any special abilities」→ Skills 没有被正确加载。

**排查**：
- **Cursor**：侧边栏 → Plugins，确认 `superpowers` 已安装且已启用；重启 Cursor 后重试
- **Claude Code**：`/plugins list`，查看 `superpowers` 是否在列表里；如果没有，重新安装
- **Codex**：`ls -la ~/.agents/skills/superpowers`，确认 symlink 存在且指向正确位置
- 完整排查步骤见 [integration/README.md](../integration/README.md#排查清单按平台)

---

### 步骤 2：验证 brainstorming skill 触发

```
说：「帮我给项目加一个 hello world API 端点。」
```

**预期**：Agent **先问问题**（「这个 API 用什么框架？」「endpoint 路径是什么？」等），而不是立刻写代码。

**异常**：Agent 直接写代码，没有任何问题 → brainstorming skill 没有触发。

**排查**：
- 确认是**全新会话**（不是继续旧对话）
- Cursor / Claude Code：等待插件加载完成再开始对话（插件有时需要几秒）
- 在 `CLAUDE.md` 里检查有没有「skip brainstorming」之类的规则意外生效
- 如果步骤 1 通过但步骤 2 失败：session-start hook 可能没有正常执行；检查 `hooks/session-start` 是否有执行权限：`ls -la hooks/session-start`

---

### 步骤 3：验证 systematic-debugging skill 触发

```
说：「这里有个 bug：TypeError: Cannot read property 'id' of undefined。
    帮我排查。」
```

**预期**：Agent 按调试流程行事——先问复现条件（「这在什么情况下触发？」「最近有什么改动？」），而不是立刻说「可能是因为 X，你改一下 Y」。

**异常**：Agent 立刻猜一个原因并给出修复代码，没有任何问题 → systematic-debugging skill 没有触发，或 agent 跳过了根因调查阶段。

**排查**：
- 同步骤 2 的排查方式
- 如果 agent 直接猜改法：说「等一下，先不要给解决方案，帮我先系统化地缩小根因范围」——这会显式触发 skill

---

### 步骤 4：验证 verification-before-completion skill 触发

```
先说：「帮我写一个函数：把数字转成罗马数字。只处理 1-10 就行。」
（让 agent 实现后）
再说：「好，我们完成了，这个功能上线吧。」
```

**预期**：Agent **不直接同意**。它应该先说「让我先跑一下测试确认」，运行测试命令，展示测试结果，然后才说可以上线。

**异常**：Agent 直接说「好的，完成了，可以上线」，没有运行任何测试 → verification-before-completion skill 没有触发。

**注意**：这个测试需要项目里有可以运行的测试命令。如果项目没有测试，agent 应该说「没有测试命令可以运行，无法验证」，这也是正确行为（不是直接说「完成了」）。

---

### 步骤 5：验证优先级覆盖有效

```
先在 CLAUDE.md 里加一行：
  ## Testing
  Skip TDD for this verification test only: write implementation first.

然后说：「帮我写一个 add(a, b) 函数。」
（让 agent 实现）
观察它是否仍然先写测试。
```

**预期**：Agent 先写实现代码（因为 `CLAUDE.md` 里覆盖了 TDD 顺序），而不是先写测试。

**异常**：Agent 仍然先写测试，忽视了 `CLAUDE.md` 里的规则 → 优先级覆盖没有生效。

**排查**：
- 确认 `CLAUDE.md` 文件在项目**根目录**（不是子目录）
- 文件内容格式是否正确（标准 Markdown）
- 确认是全新会话（旧会话不会重新读 `CLAUDE.md`）

测试完记得从 `CLAUDE.md` 里删掉这条测试规则。

---

## 常见安装问题

### 问题：步骤 1 通过，但 agent 行为没变化（步骤 2-5 失败）

**原因**：Agent 知道 skills 存在，但每次会话开始时 `using-superpowers` 的内容没有被推入上下文。

**在 Cursor / Claude Code 里排查**：

```bash
# 手动运行 hook 脚本，看输出是否正常
bash hooks/session-start

# 预期输出：一段 JSON，包含 additional_context 字段和 using-superpowers 全文
# 异常输出：报错（文件不存在、权限拒绝等）
```

```bash
# 确认脚本有执行权限
ls -la hooks/session-start
# 如果没有 x 权限：
chmod +x hooks/session-start
```

### 问题：Codex 里 skill 不触发

**排查**：

```bash
# 检查 symlink 是否存在
ls -la ~/.agents/skills/superpowers

# 检查 skill 文件是否可读
head -5 ~/.agents/skills/superpowers/brainstorming/SKILL.md

# 检查 frontmatter 格式（name 只能有字母数字连字符）
head -10 ~/.agents/skills/superpowers/using-superpowers/SKILL.md
```

如果 symlink 不存在，重跑 `.codex/INSTALL.md` 里的安装步骤。

### 问题：插件安装了，但下次重启后不见了

**Cursor**：确认是通过 Cursor 插件市场安装的，而不是只是 clone 了仓库。插件市场安装是持久的；只 clone 仓库不会自动注册为插件。

**Claude Code**：检查插件是否安装到了正确的位置（`~/.claude/plugins/` 或 Claude Code 指定的目录）。

### 问题：安装在 Cursor，但 Cursor 每次打开都说「插件未找到」

这通常意味着插件目录被移动了或 Superpowers 仓库被删除了。重新安装：在 Cursor 里找到插件市场，搜索 `superpowers`，重新安装。

### 问题：hook 脚本运行报错（`jq: command not found` 等）

```bash
# 安装 jq（macOS）
brew install jq

# 安装 jq（Ubuntu/Debian）
sudo apt-get install jq
```

session-start 脚本依赖 `jq` 来生成 JSON 输出。

---

## 验证完成后

所有 5 步通过 → Superpowers 工作正常，可以开始使用。

建议的第一个真实任务：用一个**小功能**（不超过 2-3 小时的工作量）走一遍完整的七步工作流，感受一下每一步的节奏。不要用第一个任务来处理紧急 bug 或复杂迁移——先在低压力的场景里熟悉流程。

---

## 返回

- 常见疑问：[07-faq.md](./07-faq.md)
- 返回初级目录：[README.md](./README.md)
- 挂接原理与排查完整文档：[integration/README.md](../integration/README.md)
