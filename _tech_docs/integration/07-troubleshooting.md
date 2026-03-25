# 跨平台排查指南

本文是 integration 目录的综合参考，包含跨平台工具名映射完整表、各平台更新步骤，以及通用的验证和排查流程。

---

## 跨平台工具名映射完整表

Skills 文件以 **Claude Code 工具名**为基准编写。在其他平台上，相同功能有不同的工具名。

### 文件操作

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `Read` | 原生文件工具 | `read_file` | 原生文件工具 |
| `Write` | 原生文件工具 | `write_file` | 原生文件工具 |
| `Edit` | 原生文件工具 | `replace` | 原生文件工具 |
| `Glob` | 原生文件工具 | `glob` | 原生文件工具 |
| `Grep` | 原生文件工具 | `grep_search` | 原生文件工具 |

### 命令执行

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `Bash` | 原生 shell 工具 | `run_shell_command` | 原生 shell 工具 |

### 任务追踪

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `TodoWrite` | `update_plan` | `write_todos` | `todowrite` |

### Skill 调用

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `Skill` | Skills 原生加载（直接遵循） | `activate_skill` | 原生 `skill` 工具 |

### 子 Agent 调度

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `Task`（派遣子 agent） | `spawn_agent` | **不支持** | `@mention` 系统 |
| 多个并行 `Task` | 多个 `spawn_agent` | 降级为串行 | `@mention` |
| 等待结果 | `wait` | — | — |
| 清理 agent | `close_agent` | — | — |

### 网络访问

| Claude Code | Codex | Gemini CLI | OpenCode |
|-------------|-------|-----------|---------|
| `WebSearch` | 原生工具 | `google_web_search` | 原生工具 |
| `WebFetch` | 原生工具 | `web_fetch` | 原生工具 |

### 各平台独占工具

| 平台 | 独占工具 | 用途 |
|------|---------|------|
| Gemini CLI | `save_memory` | 持久化信息到 GEMINI.md，跨会话保留 |
| Gemini CLI | `enter_plan_mode` / `exit_plan_mode` | 切换只读研究模式 |
| Gemini CLI | `ask_user` | 向用户发起结构化问题 |
| Gemini CLI | `tracker_create_task` | 富文本任务管理 |
| Gemini CLI | `list_directory` | 列出文件和子目录 |

### 子 Agent 支持状态

| 平台 | 子 Agent | 需要配置 |
|------|---------|---------|
| Claude Code | ✅ 完整支持 | 无需额外配置 |
| Cursor | ✅ 完整支持 | 无需额外配置 |
| Codex | ✅ 支持（需开启） | `~/.codex/config.toml` → `multi_agent = true` |
| OpenCode | ⚠️ 部分支持 | 通过 `@mention` 系统 |
| Gemini CLI | ❌ 不支持 | 自动降级到 executing-plans |

---

## 各平台更新 Superpowers

### Cursor

```bash
# 方式 A：通过插件市场（推荐）
# Cursor → Settings → Plugins → Superpowers → Update

# 方式 B：本地克隆路径
cd ~/path/to/superpowers
git pull
# 然后在 Cursor 里重新加载插件：⌘⇧P → Reload Window
```

### Claude Code

```bash
# 通过 CLI 命令
/plugin update superpowers

# 或通过 marketplace 界面手动检查更新
```

### Codex

```bash
# 进入你 clone 的目录
cd ~/.codex/superpowers   # 或你实际 clone 的路径
git pull

# Symlink 是实时的，无需重新链接，git pull 后立即生效
# 验证：
ls -la ~/.agents/skills/superpowers
head -3 ~/.agents/skills/superpowers/brainstorming/SKILL.md
```

### OpenCode

```bash
# OpenCode 在每次重启时自动从 git 重新安装插件
# 只需重启 OpenCode

# 手动强制更新（如果支持）：
opencode plugin update superpowers

# 验证：重启后在会话里问：
# "What version of superpowers do you have?"
```

### Gemini CLI

```bash
# 通过 gemini 命令更新
gemini extensions update superpowers

# 或手动：进入 gemini extensions 的本地目录，git pull
```

### 更新后通用验证

任意平台更新后，开一个新会话，输入：

```
Tell me about your superpowers
```

如果 agent 能列出最新的 skill 列表（能描述 skills 的用途），说明更新成功。如果不能，检查宿主是否需要重启（某些平台会缓存旧版本直到完全重启）。

---

## 通用安装验证清单

**适用于所有平台的验证步骤（按顺序）**：

```
步骤 1：确认 skills 被加载
  在新会话里说：「Tell me about your superpowers」
  期望：agent 列出至少 5 个 skill 名字（brainstorming、test-driven-development 等）
  失败表现：「I don't know what superpowers are」或者只列出 1-2 个
  → 排查：skill 发现路径（symlink/plugin）是否正确

步骤 2：确认 brainstorming skill 能触发
  说：「我想给我的应用加一个用户登录功能」
  期望：agent 开始做 brainstorming（问你问题、分析需求），不会立刻写代码
  失败表现：agent 立刻开始写登录代码
  → 排查：session-start 注入是否正常（Cursor/Claude Code）；
           或者 AGENTS.md 是否有工作流提醒（Codex）

步骤 3：确认 TDD skill 能触发
  说：「帮我实现一个 calculateTotal 函数」
  期望：agent 先写测试，等你确认，再写实现
  失败表现：agent 直接写实现，没有先写测试
  → 排查：skill 描述匹配是否有问题；或者 CLAUDE.md/AGENTS.md 里有没有冲突的指令
```

---

## 分平台排查指南

### Cursor 和 Claude Code（共同问题）

**症状：Session hook 不执行**

```bash
# 手动验证 hook 输出
CURSOR_PLUGIN_ROOT=/path/to/superpowers bash hooks/session-start
# 期望：合法 JSON，包含 additional_context 字段
# 常见错误：
#   - 脚本没有执行权限 → chmod +x hooks/session-start
#   - using-superpowers/SKILL.md 不存在 → 检查 clone 是否完整
#   - JSON 转义错误 → 通常是 SKILL.md 内容里有特殊字符
```

**症状：插件版本和实际文件不同步**

```bash
# 确认插件指向的目录
ls -la /path/to/superpowers/skills/ | head -5

# 如果是通过 Marketplace 安装，插件可能缓存在内部目录
# 尝试：完全卸载插件 → 重新安装 → 开新会话
```

### Cursor 特有问题

**症状：`additional_context` 和 `hookSpecificOutput` 双重注入**

如果你在同时使用 Cursor 和 Claude Code（比如 Claude Code 嵌入在 Cursor 里），`session-start` 可能同时输出两个字段。

检查环境变量：

```bash
# 在 Cursor 会话里，session-start 应该看到 CURSOR_PLUGIN_ROOT
echo $CURSOR_PLUGIN_ROOT

# 如果两个变量都存在，脚本以 CURSOR_PLUGIN_ROOT 为优先（只输出 additional_context）
```

### Codex 特有问题

**症状：symlink 存在但 skills 不被发现**

```bash
# 确认 symlink 是有效的（不是断开的链接）
ls ~/.agents/skills/superpowers/brainstorming/SKILL.md
# 如果这个命令失败，说明 symlink 断开了

# 重新创建 symlink
rm ~/.agents/skills/superpowers
ln -s ~/.codex/superpowers/skills ~/.agents/skills/superpowers

# Windows：
cmd /c rmdir "%USERPROFILE%\.agents\skills\superpowers"
cmd /c mklink /J "%USERPROFILE%\.agents\skills\superpowers" "%USERPROFILE%\.codex\superpowers\skills"
```

**症状：subagent skill 不工作（Codex）**

```bash
# 检查 multi_agent 是否开启
cat ~/.codex/config.toml

# 如果没有这个文件，创建它
mkdir -p ~/.codex
cat >> ~/.codex/config.toml << 'EOF'
[features]
multi_agent = true
EOF

# 重启 Codex
```

### OpenCode 特有问题

**症状：bootstrap 没有注入（agent 不遵循工作流）**

```bash
# 检查 OpenCode 版本是否支持 experimental.chat.system.transform
opencode --version

# 检查插件加载日志
opencode run --print-logs "hello" 2>&1 | grep -i "error\|superpowers\|transform"
```

临时替代方案（如果 system.transform 不被支持）：在 `opencode.json` 里加 `instructions` 字段：

```json
{
  "plugin": ["superpowers@git+https://github.com/obra/superpowers.git"],
  "instructions": "Follow the Superpowers workflow for all development tasks. Check available skills before starting any task."
}
```

### Gemini CLI 特有问题

**症状：GEMINI.md @-引用不起作用**

```bash
# 确认 GEMINI.md 存在于正确位置
# 对于全局扩展：
cat ~/.gemini/GEMINI.md

# 对于项目扩展（gemini-extension.json 在项目根目录）：
cat ./GEMINI.md

# 确认 @-引用的文件路径正确
# 如果 GEMINI.md 在 ~/.gemini/，@-引用的相对路径相对于该文件位置
```

**症状：save_memory 数据没有持久化**

```bash
# 查看 save_memory 写入了哪里
# Gemini 通常把 memory 保存到 ~/.gemini/memories/ 或项目级 GEMINI.md
ls ~/.gemini/
cat ~/.gemini/GEMINI.md  # 如果存在
```

---

## 快速诊断脚本

如果你不确定哪里出了问题，可以运行这个诊断脚本（Unix / macOS）：

```bash
#!/bin/bash
echo "=== Superpowers 安装诊断 ==="
echo ""

# 检查各平台的安装状态
echo "--- Cursor / Claude Code ---"
if ls ~/.claude/skills/ 2>/dev/null | grep -q superpowers; then
  echo "✅ Claude Code 个人 skill 路径有 superpowers"
else
  echo "ℹ️  Claude Code 个人 skill 路径没有 superpowers（通过插件安装则正常）"
fi

echo ""
echo "--- Codex ---"
if [ -L ~/.agents/skills/superpowers ]; then
  target=$(readlink ~/.agents/skills/superpowers)
  echo "✅ Symlink 存在，指向：$target"
  if [ -f "$target/brainstorming/SKILL.md" ]; then
    echo "✅ SKILL.md 文件可读"
  else
    echo "❌ SKILL.md 文件不可读（symlink 断开？）"
  fi
elif [ -d ~/.agents/skills/superpowers ]; then
  echo "⚠️  目录存在但不是 symlink"
else
  echo "❌ ~/.agents/skills/superpowers 不存在（Codex 未安装）"
fi

echo ""
echo "--- OpenCode ---"
if [ -f ~/.config/opencode/opencode.json ]; then
  if grep -q superpowers ~/.config/opencode/opencode.json; then
    echo "✅ opencode.json 包含 superpowers 插件声明"
  else
    echo "❌ opencode.json 存在但没有 superpowers 声明"
  fi
else
  echo "ℹ️  ~/.config/opencode/opencode.json 不存在"
fi

echo ""
echo "--- Gemini CLI ---"
if [ -f ./gemini-extension.json ]; then
  echo "✅ gemini-extension.json 存在（在当前目录）"
  if [ -f ./GEMINI.md ]; then
    echo "✅ GEMINI.md 存在"
  else
    echo "❌ GEMINI.md 不存在"
  fi
else
  echo "ℹ️  当前目录没有 gemini-extension.json"
fi

echo ""
echo "=== 诊断完成 ==="
```

---

## 常见问题 FAQ

**Q：安装了多个 AI 工具，skills 行为不一致？**

不同平台的 session 注入机制不同。Claude Code 在 `/clear` 后重新注入，Cursor 只在新会话注入，Codex 没有注入。在同一天里用不同工具，确实会有行为差异，这是设计特性，不是 bug。统一方式：在项目的 `CLAUDE.md` / `AGENTS.md` 里写明工作流要求。

**Q：更新 Superpowers 后某个 skill 的行为改变了？**

查看 Superpowers 仓库的 [CHANGELOG](https://github.com/obra/superpowers/blob/main/CHANGELOG.md) 了解 skill 的变化。如果新行为不符合你的需求，在 `CLAUDE.md` / `AGENTS.md` 里覆盖相关规则，或者 fork 仓库 pin 到旧版本。

**Q：能同时安装 Superpowers 和其他 skill 包吗？**

可以。Superpowers 的 skill 存放在 `superpowers/` 命名空间下，其他 skill 包只要不使用相同的 skill name，就不会冲突。如果有 name 冲突，优先级是：项目 skill > 个人 skill > Superpowers skill > 其他包 skill（具体取决于平台的加载顺序）。

**Q：Windows 上的 Claude Code 安装有问题？**

确认安装了 [Git for Windows](https://gitforwindows.org/)，这提供了 `run-hook.cmd` 需要的 bash 环境。另外确认 `run-hook.cmd` 的换行符是 CRLF（可以用记事本或 VS Code 检查）。

---

## 下一步

- 返回 integration 目录：[README.md](./README.md)
- 高级 Fork/内网化配置：[../advanced/05-fork-internalization.md](../advanced/05-fork-internalization.md)
- 返回 _tech_docs 总索引：[../README.md](../README.md)
