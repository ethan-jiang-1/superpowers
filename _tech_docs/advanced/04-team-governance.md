# 团队治理：在组织内统一 Superpowers

本文针对需要在多人团队里部署和统一 Superpowers 用法的工程效能团队或技术负责人。核心问题：**如何让团队里每个人的 AI agent 都遵循相同的约定、质量标准和工作流？**

---

## 治理的三个层次

```
层次 1：项目级约定（AGENTS.md / CLAUDE.md）
  ↓ 覆盖 Superpowers 的默认行为，对所有使用这个仓库的人生效

层次 2：团队级 Skill（内部 skill 仓库）
  ↓ 团队特有的技术栈规范、流程规范，通过 git 分发

层次 3：个人配置（个人 ~/.claude/ 或 ~/.agents/）
  ↓ 个人偏好，不影响他人
```

大多数团队只需要层次 1 和层次 2。层次 3 是个人的事，不应该强制管理。

---

## 层次 1：项目级 AGENTS.md / CLAUDE.md 完整模板

把这个文件放在项目根目录（Codex 用 `AGENTS.md`，Claude Code / Cursor 用 `CLAUDE.md`）。

```markdown
# [项目名] — Agent 配置

本文件覆盖 Superpowers 的默认行为，定义本项目的约定。

---

## 技术栈

- 语言：TypeScript 5.x（严格模式）
- 前端：React 18 + Vite
- 后端：Node.js 20 + Fastify
- 数据库：PostgreSQL 16（ORM: Drizzle）
- 测试：Vitest + @testing-library/react
- CI：GitHub Actions

---

## Superpowers 工作流配置

### 测试框架
使用 Vitest（不是 Jest）。TDD 的所有规则不变，只是测试运行命令是：
  npx vitest run      ← 跑一次
  npx vitest          ← watch 模式

### Spec 文档位置
设计文档存到 `docs/specs/` 而不是 `docs/superpowers/specs/`。

### 计划文档位置
实现计划存到 `docs/plans/` 而不是 `docs/superpowers/plans/`。

### Commit 格式
所有 commit 必须以 Linear 任务 ID 开头：
  ENG-123: feat: add user profile page
  ENG-456: fix: resolve token refresh race condition

### Git Worktrees
✅ 启用（推荐用于所有新功能）。
Worktree 存放位置：`../[project-name]-worktrees/`

### PR 流程
PR 必须通过 GitHub Actions CI 才能合并（不允许 bypass）。
PR 描述里必须包含：
1. 指向 docs/specs/ 对应设计文档的链接
2. 测试覆盖的截图或日志

---

## 代码规范

### 目录约定
- API handlers → `src/routes/`（每个路由一个文件）
- 业务逻辑 → `src/services/`
- 数据访问 → `src/repositories/`（所有数据库查询在这里，其他地方不能直接写 SQL）
- 共享类型 → `src/types/`

### 禁止事项
- 禁止直接调用 `process.env`，只能通过 `src/config.ts` 访问环境变量
- 禁止在 `src/routes/` 里写业务逻辑（handler 只做参数解析和响应格式化）
- 禁止在 `src/repositories/` 外写数据库查询

### 公共 API
所有 `src/routes/` 下的 handler 必须写 JSDoc 注释，说明：
- 请求参数（@param）
- 响应格式（@returns）
- 可能的错误码

### 错误处理
使用内部错误码格式：`E_MODULE_NNN`（见 .team-skills/api-error-format/）

---

## Code Review 要求

PR 提交前，agent 和人工都必须确认：
1. `docs/specs/` 里有对应的设计文档
2. 实现与设计文档的成功标准一致
3. 所有测试通过（包括新增的测试）
4. 没有引入 TypeScript 错误（tsc --noEmit 通过）
5. 没有引入 lint 错误（eslint --max-warnings 0 通过）

---

## 额外技能

项目内的 `.team-skills/` 目录包含团队级技能：
- `api-error-format`：API 错误响应格式规范（见上文「错误处理」）
- `database-migration-safety`：数据库迁移安全规范
- `component-testing-pattern`：React 组件测试模式

在相关场景下请优先使用这些团队技能。

---

## 禁用的 Superpowers 默认行为

（如果你们有特殊情况需要禁用某些 Superpowers 的默认行为，在这里说明）

例：
  我们的 CI 环境不支持 git worktrees，跳过 using-git-worktrees 步骤，
  直接在当前分支工作。
```

---

## 层次 2：团队级 Skill 仓库

### 仓库结构

```
team-skills/
  README.md                    ← 说明这是什么，怎么安装
  skills/
    api-error-format/
      SKILL.md
      error-codes.md
    database-migration-safety/
      SKILL.md
      large-table-patterns.md
    component-testing-pattern/
      SKILL.md
      testing-templates.md
  INSTALL.md                   ← 安装说明
```

### INSTALL.md 模板

```markdown
# 安装团队技能

## Claude Code / Cursor

```bash
# 克隆到个人目录
git clone https://your-internal-git/team-skills ~/.team-skills

# 链接到 Claude Code skill 发现路径
ln -s ~/.team-skills/skills ~/.claude/skills/team

# 验证
ls ~/.claude/skills/team/
# 应该看到：api-error-format/  database-migration-safety/  component-testing-pattern/
```

## Codex

```bash
git clone https://your-internal-git/team-skills ~/.team-skills
ln -s ~/.team-skills/skills ~/.agents/skills/team
```

## 更新

```bash
cd ~/.team-skills && git pull
```
（Skill 在下次会话时自动生效，不需要重启。）

## 验证安装

在 agent 会话里说：「list your available skills」
应该能看到 api-error-format、database-migration-safety 等团队 skill。
```

### 分发方式选择

| 方式 | 优点 | 缺点 | 适合场景 |
|------|------|------|---------|
| **个人 symlink**（上面的方式） | 简单，立即生效 | 每人手动安装，更新需要手动 git pull | 小团队（< 10 人） |
| **Git Submodule**（放在项目里） | 版本锁定，CI 可验证 | 项目仓库体积增大，每个项目都要加 | 需要版本控制的场景 |
| **dotfiles 脚本** | 自动化安装，新人友好 | 需要维护安装脚本 | 有统一 dotfiles 管理的团队 |
| **Homebrew 包 / 公司包管理** | 完全自动化 | 需要维护包，有发布流程 | 大型组织（100+ 人） |

### Git Submodule 方式（项目内团队 skill）

```bash
# 在项目根目录
git submodule add https://your-internal-git/team-skills .team-skills

# 其他人 clone 项目时
git clone --recurse-submodules https://your-internal-git/your-project

# 更新子模块
git submodule update --remote .team-skills
git add .team-skills && git commit -m "chore: update team skills"
```

项目的 `CLAUDE.md` / `AGENTS.md` 里引用这个目录：
```markdown
## 额外技能
项目内的 `.team-skills/skills/` 包含团队技能，在相关场景下请加载使用。
```

---

## 新人入职流程

### 入职检查清单（针对 AI 辅助开发）

发给新人的入职文档里，增加这一节：

```markdown
## AI 开发环境配置

### 1. 安装 Superpowers（根据你使用的 agent）

**Claude Code**：
打开 Claude Code，运行：
  /install-github-app

然后在设置里启用 Superpowers plugin。

**Cursor**：
去 Cursor Settings → MCP → 添加 Superpowers plugin URL。

**Codex**：
  mkdir -p ~/.agents/skills
  ln -s ~/workspace/superpowers/skills ~/.agents/skills/superpowers

### 2. 安装团队 skill

  git clone https://your-internal-git/team-skills ~/.team-skills
  ln -s ~/.team-skills/skills ~/.claude/skills/team  # 或者 ~/.agents/skills/team

### 3. 验证

在 agent 里说：「Tell me about your superpowers and list available team skills。」
你应该能看到 Superpowers 核心 skill 列表，以及 api-error-format 等团队 skill。

### 4. 读 CLAUDE.md（或 AGENTS.md）

阅读项目根目录的 CLAUDE.md，了解项目级约定。
重点关注：测试框架、目录约定、commit 格式。

### 5. 跑一个小任务验证

让 agent 完成一个小任务（比如「帮我写一个简单的 util 函数的测试」），
确认它遵循了 TDD 流程（先写失败的测试），使用了 Vitest 而不是 Jest。
```

### 入职后第一周的观察点

新人使用 Superpowers 时，技术负责人注意观察：

```
□ agent 是否在写代码前先建了 spec 文档？（brainstorming skill）
□ agent 是否先写了测试再写实现？（TDD skill）
□ agent 是否在完成后做了代码评审？（requesting-code-review skill）
□ agent 是否使用了团队 skill（api-error-format 等）？
□ commit 格式是否符合要求？

如果有偏差，帮新人检查 CLAUDE.md 里对应的配置是否正确。
```

---

## 治理陷阱与对策

### 陷阱 1：CLAUDE.md 太长，agent 忽略靠后的内容

```
问题：Context window 有限，CLAUDE.md 超过 2000 行时，靠后的规则可能被忽略。

对策：
  1. CLAUDE.md 只写高频使用的约定（20 条以内）
  2. 详细规范放在团队 skill 里（按需加载）
  3. 写完后测试：让 agent 复述 CLAUDE.md 的关键约定，看它能否准确说出
```

### 陷阱 2：团队 skill 和 Superpowers 核心 skill 冲突

```
问题：团队 skill validate-input 和 Superpowers 的 validate-external-input 规则矛盾。

对策：
  1. 团队 skill 的 name 不要与 Superpowers 核心 skill 相同（除非你明确想覆盖）
  2. 如果需要覆盖，明确在 CLAUDE.md 里写：「使用 .team-skills/ 里的同名 skill，忽略 Superpowers 的对应 skill」
  3. 定期比对团队 skill 和上游的相同主题 skill，看是否可以合并
```

### 陷阱 3：技能漂移（各人的 skill 版本不同步）

```
问题：A 更新了团队 skill，B 的本地版本还是旧的，导致 agent 行为不一致。

对策（根据分发方式）：
  - Symlink 方式：在周会提醒大家 cd ~/.team-skills && git pull
  - Git Submodule 方式：在 CI 里检查 .team-skills 是否是最新的 commit
  - Dotfiles 方式：在自动化脚本里加入更新逻辑
```

### 陷阱 4：把不该写成 skill 的东西写成了 skill

```
问题：把项目级约定（如「我们的数据库名是 prod_db」）写成了团队 skill，
     结果 skill 在其他项目里也生效，造成混乱。

对策：
  - 项目级约定 → CLAUDE.md（只对当前项目生效）
  - 跨项目的技术规范 → 团队 skill
  - 个人偏好 → 个人 CLAUDE.md 或个人 skill
  
  判断标准：「这个约定放到另一个项目里还适用吗？」
    是 → 团队 skill
    否 → CLAUDE.md
```

---

## 衡量治理效果

每季度检查一次：

```
定量指标：
□ Code review 里发现的「违反团队约定」反馈数量（希望下降）
□ CI 失败中「lint / type error」的比例（希望下降）
□ PR 里「缺少 spec 文档」的情况（希望为零）

定性指标：
□ 新人入职后第一周是否遵循了工作流？
□ Agent 在没有额外提示的情况下，是否自动使用团队 skill？
□ 团队成员是否还需要频繁提醒 agent「按照我们的规范来」？
```

---

## 下一步

- Fork 与内网化：[05-fork-internalization.md](./05-fork-internalization.md)
- 返回高级目录：[README.md](./README.md)
