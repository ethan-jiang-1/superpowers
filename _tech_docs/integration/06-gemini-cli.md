# Gemini CLI 深度集成指南

Gemini CLI 是 Google 的命令行 AI 编程工具。Superpowers 通过 Gemini 的**扩展系统**接入，使用 `GEMINI.md` 的 `@-引用` 机制做「静态上下文装配」，替代了其他平台的 bash hook。

---

## 安装方式：扩展系统

```bash
# 在仓库根目录运行
gemini extensions install
```

或者手动配置 `~/.gemini/settings.json`：

```json
{
  "extensions": ["/path/to/superpowers"]
}
```

Gemini 扩展系统读取仓库根目录的 `gemini-extension.json` 来识别插件：

```json
{
  "name": "superpowers",
  "description": "Core skills library: TDD, debugging, collaboration patterns, and proven techniques",
  "version": "5.0.0",
  "contextFileName": "GEMINI.md"
}
```

**关键字段**：`contextFileName: "GEMINI.md"` 告诉 Gemini「这个扩展的上下文文件是 `GEMINI.md`」。

---

## GEMINI.md：静态上下文装配

`GEMINI.md` 是 Gemini CLI 扩展的上下文文件，内容如下：

```markdown
@./skills/using-superpowers/SKILL.md
@./skills/using-superpowers/references/gemini-tools.md
```

这两行 `@` 引用是 Gemini 的**文件包含语法**：

1. `@./skills/using-superpowers/SKILL.md`：把 `using-superpowers` skill 的全文静态装配进每次会话的上下文
2. `@./skills/using-superpowers/references/gemini-tools.md`：把工具名映射表也装配进来

**效果**：每次 Gemini CLI 会话开始时，这两个文件的内容都会自动出现在上下文里，相当于一种「静态的 session-start 注入」。

### 与 Bash Hook 的本质区别

| 方面 | Cursor/Claude Code（bash hook） | Gemini CLI（GEMINI.md @-引用） |
|------|-------------------------------|-------------------------------|
| 执行机制 | 运行 bash 脚本，动态生成 JSON | 静态文件包含，不执行代码 |
| 动态性 | 可以检查文件系统状态（如遗留 skill 目录检查）| 纯静态，不能做条件判断 |
| 跨平台 | 需要 bash（Windows 需要 Git for Windows）| 无运行时依赖 |
| 调试难度 | 需要检查脚本执行结果 | 直接读文件，透明度高 |

---

## `activate_skill` 工具：Skill 激活机制

Gemini CLI 使用 `activate_skill` 工具加载 skill 内容（对应 Claude Code 的 `Skill` 工具）：

```
# 在会话里手动加载某个 skill
use activate_skill tool to load superpowers/brainstorming
```

**自动触发**：和其他平台一样，Gemini 的 agent 也会根据 skill 的 `description` 自动判断是否需要加载某个 skill。你不需要每次都手动 `activate_skill`。

---

## Gemini CLI 独占工具

Gemini CLI 提供了一些 Claude Code 里没有的工具，可以与 Superpowers 工作流结合使用：

| 工具 | 用途 | 与 Superpowers 的结合点 |
|------|------|----------------------|
| `save_memory` | 把信息持久化到 `GEMINI.md`，跨会话保留 | 把 spec 文档、项目约定保存在 GEMINI.md，下次会话自动载入 |
| `enter_plan_mode` / `exit_plan_mode` | 切换到只读计划模式 | brainstorming 阶段用 plan_mode，防止 agent 在研究时误改文件 |
| `ask_user` | 向用户发起结构化问题 | brainstorming 阶段向用户澄清需求时使用 |
| `tracker_create_task` | 富文本任务管理 | 替代 `TodoWrite`，在 writing-plans 阶段创建可视化的任务列表 |
| `list_directory` | 列出文件和子目录 | 了解项目结构时使用 |

### `save_memory` 与跨会话持久化

这是 Gemini CLI 独有的强大功能：

```
# 保存 spec 到下次会话
在会话里说：「把我们刚才讨论的 spec 用 save_memory 保存下来，
这样下次会话开始时我就不需要重新解释背景了。」

# Gemini 会把关键信息追加到 GEMINI.md
# 下次启动时，GEMINI.md 里的内容自动进入上下文
```

**注意**：`save_memory` 写入的是项目目录下的 `GEMINI.md`（或 `~/.gemini/GEMINI.md` 取决于配置）。如果你把项目 `GEMINI.md` 加入 `.gitignore`，个人记忆不会进入代码仓库。

### `enter_plan_mode`：防止误操作

```
# brainstorming 阶段推荐的工作流
1. 用 enter_plan_mode 切换到只读模式
2. 和 agent 一起研究需求、分析代码
3. 确认计划后用 exit_plan_mode 退出
4. 开始实施
```

Plan mode 下，agent 不能写文件、运行命令，只能读取和分析。这与 Superpowers 的「对齐后再动手」原则高度匹配。

---

## 工具名映射

Skills 文件以 Claude Code 工具名为基准。在 Gemini CLI 里使用时，工具名不同：

**核心映射（`gemini-tools.md` 的摘要）**：

| Skills 里写的（Claude Code） | Gemini CLI 等价 |
|-----------------------------|----------------|
| `Read` | `read_file` |
| `Write` | `write_file` |
| `Edit` | `replace` |
| `Bash` | `run_shell_command` |
| `Grep` | `grep_search` |
| `Glob` | `glob` |
| `TodoWrite` | `write_todos` |
| `Skill` | `activate_skill` |
| `WebSearch` | `google_web_search` |
| `WebFetch` | `web_fetch` |
| `Task`（子 agent） | **不支持** |

这个映射表通过 `GEMINI.md` 里的 `@./skills/using-superpowers/references/gemini-tools.md` 引用，已经在每次会话开头被自动装配进上下文——agent 会自动做工具名转换，不需要你手动提醒。

### 子 Agent 的降级处理

Gemini CLI **没有** `Task` 工具的等价物，不支持派遣子 agent。涉及子 agent 的 skill 会自动降级：

| Skill | Gemini CLI 的行为 |
|-------|-----------------|
| `subagent-driven-development` | 自动退回到 `executing-plans`（单会话串行） |
| `dispatching-parallel-agents` | 自动退回到串行执行 |
| `requesting-code-review` | 评审者行为由主 agent 内联执行 |

降级不是错误，只是少了「上下文隔离」的好处（子 agent 用独立会话的好处）。

---

## 个人 Skill 管理

个人 skill 放在 `~/.gemini/skills/`（如果 Gemini CLI 支持这个路径）或者通过 GEMINI.md @-引用：

**通过 GEMINI.md 添加个人 skill（推荐）**：

```markdown
# ~/.gemini/GEMINI.md 或项目 GEMINI.md

# 自动装配的 Superpowers 内容（由扩展管理）
@./skills/using-superpowers/SKILL.md
@./skills/using-superpowers/references/gemini-tools.md

# 你的个人 skill
@./my-skills/validate-input/SKILL.md
@./my-skills/api-error-format/SKILL.md
```

---

## 安装验证

```bash
# 1. 确认扩展已安装
gemini extensions list
# 应该看到 superpowers

# 2. 验证 GEMINI.md 能被读取
cat GEMINI.md
# 应该看到两行 @-引用

# 3. 在会话里验证
gemini "tell me about your superpowers skills"
# 期望：agent 能列出 skill 列表
```

---

## 调试排查清单

### 问题：「agent 不知道 Superpowers」

```
□ 扩展是否安装？
  → gemini extensions list

□ GEMINI.md 是否存在于正确位置？
  → 如果是项目扩展：cat GEMINI.md（项目根目录）
  → 如果是全局扩展：cat ~/.gemini/GEMINI.md

□ @-引用的文件是否存在？
  → cat skills/using-superpowers/SKILL.md
  → 如果扩展安装在 ~/.gemini/extensions/superpowers/，路径可能不同

□ 重启 Gemini CLI（扩展在启动时加载）
```

### 问题：「skill 没有自动触发」

```
□ 确认 GEMINI.md 里包含了 using-superpowers 的 @-引用
  → using-superpowers skill 里有「先查 skill 再行动」的纪律
  → 如果没有被装配，agent 不会主动查 skill

□ 尝试手动触发：
  → 在会话里说：use activate_skill to load superpowers/brainstorming
  → 观察 agent 是否按 skill 行事
```

### 问题：「save_memory 保存的内容丢失了」

```
□ save_memory 写入的是哪个 GEMINI.md？
  → 取决于 Gemini 的配置，可能是项目级或全局级
  → 确认你打开的项目目录里有 GEMINI.md，且最近修改时间是刚才

□ GEMINI.md 是否被 .gitignore 忽略了？
  → cat .gitignore | grep GEMINI
```

---

## 下一步

- 跨平台排查与工具名映射完整表：[07-troubleshooting.md](./07-troubleshooting.md)
- 返回目录：[README.md](./README.md)
