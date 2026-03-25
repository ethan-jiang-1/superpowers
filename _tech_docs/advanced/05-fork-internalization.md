# Fork 与内网化

本文针对需要把 Superpowers 托管在内部基础设施上的场景，例如：无法访问 github.com 的企业内网、需要对 skill 内容做安全审查的组织、或者需要 pin 到稳定版本的生产环境。

---

## 什么时候需要 Fork？

**需要 fork 的场景**：
- 组织网络无法访问 github.com（内网环境）
- 需要修改核心 skill 内容（例如：把所有文档改成中文、调整工作流步骤）
- 需要版本锁定（pin 到审查过的特定版本，不跟随上游滚动更新）
- 安全要求：需要扫描 skill 内容，确认没有敏感信息

**不需要 fork 的场景**：
- 只是想添加团队自定义 skill → 用 [04-team-governance.md](./04-team-governance.md) 里的团队 skill 仓库
- 只是想覆盖个别默认行为 → 用 CLAUDE.md / AGENTS.md
- 只是想 pin 到某个版本 → 直接 clone + checkout 到指定 tag，不需要维护完整 fork

---

## Fork 后需要修改的文件

从 github.com/obra/superpowers fork 后，以下文件可能需要调整：

| 文件 | 需要改什么 | 影响 |
|------|-----------|------|
| `.claude-plugin/plugin.json` | `homepage`、`repository` 改为内部 URL | Claude Code / Cursor plugin 的来源显示 |
| `.cursor-plugin/plugin.json` | 同上 | Cursor plugin 的来源显示 |
| `.codex/INSTALL.md` | clone 命令改为内部 git URL | Codex 安装说明 |
| `gemini-extension.json` | `name` 可保留或改成内部名字 | Gemini CLI 扩展名称 |
| `README.md` | 可选：改为内部文档链接 | 新人看到的说明 |

**不需要修改的文件**：
- `skills/` 目录里的所有内容（不依赖外部服务）
- `hooks/` 里的 hook 脚本（通用 bash 逻辑）
- `GEMINI.md`、`AGENTS.md`（平台指令，与 URL 无关）

### `.claude-plugin/plugin.json` 修改示例

```json
{
  "name": "Superpowers",
  "version": "5.0.5",
  "description": "Complete software development workflow for coding agents",
  "homepage": "https://your-internal-git/devtools/superpowers",
  "repository": "https://your-internal-git/devtools/superpowers",
  "skills": "./skills"
}
```

---

## Fork 后验证：Skills 仍然能被发现

每个平台的验证方式：

### Claude Code / Cursor

```bash
# 1. 安装 fork 后的 plugin（使用内部 URL）

# 2. 开一个新会话，验证
> Tell me about your superpowers

# 期望输出：agent 能描述 skills 列表，包括 brainstorming、
# test-driven-development 等。如果只是说「I don't have superpowers」，
# 说明 plugin 安装失败。
```

### Codex

```bash
# 验证 symlink 指向正确
ls -la ~/.agents/skills/superpowers
# 应该看到：~/.agents/skills/superpowers -> /path/to/your-internal-clone/skills/

# 验证 skills 可被发现
codex "list your available superpowers skills"
```

### OpenCode

```bash
# 检查 opencode.json 里的 plugin URL 已改为内部地址
cat ~/.config/opencode/opencode.json

# 重启 OpenCode，观察启动日志
# 应该看到类似：「installing plugin: superpowers」
```

### Gemini CLI

```bash
# 验证扩展被加载
cat ~/.gemini/settings.json
# 确认 extensions 里有指向内部克隆的 gemini-extension.json

gemini "tell me about your superpowers skills"
```

---

## CI 验证流水线

在每次更新内部 fork 后（或定期）跑一个集成测试，确认 skills 仍然正常工作。

### 基本验证脚本

```yaml
# .github/workflows/verify-superpowers.yml（或你们的内部 CI 配置）

name: Verify Superpowers Skills

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 9 * * 1'  # 每周一早上验证一次

jobs:
  verify-skills:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Verify skill file structure
        run: |
          # 验证每个 skill 目录都有 SKILL.md
          for skill_dir in skills/*/; do
            skill_name=$(basename "$skill_dir")
            if [ ! -f "$skill_dir/SKILL.md" ]; then
              echo "❌ Missing SKILL.md in $skill_dir"
              exit 1
            fi
            echo "✅ $skill_name"
          done
          
      - name: Verify SKILL.md frontmatter
        run: |
          # 验证每个 SKILL.md 都有有效的 frontmatter
          python3 - <<'EOF'
          import os, sys
          
          errors = []
          for skill_dir in os.listdir('skills'):
              skill_md = f'skills/{skill_dir}/SKILL.md'
              if not os.path.exists(skill_md):
                  continue
              with open(skill_md) as f:
                  content = f.read()
              if not content.startswith('---'):
                  errors.append(f'{skill_md}: missing frontmatter')
                  continue
              # 简单检查 name 和 description 字段
              if 'name:' not in content[:500]:
                  errors.append(f'{skill_md}: missing name field')
              if 'description:' not in content[:500]:
                  errors.append(f'{skill_md}: missing description field')
          
          if errors:
              for e in errors:
                  print(f'❌ {e}')
              sys.exit(1)
          else:
              print(f'✅ All {len(os.listdir("skills"))} skills have valid frontmatter')
          EOF
          
      - name: Check frontmatter length
        run: |
          # 验证 frontmatter 不超过 1024 字符
          python3 - <<'EOF'
          import os, sys
          
          errors = []
          for skill_dir in os.listdir('skills'):
              skill_md = f'skills/{skill_dir}/SKILL.md'
              if not os.path.exists(skill_md):
                  continue
              with open(skill_md) as f:
                  content = f.read()
              if content.startswith('---'):
                  end = content.find('---', 3)
                  if end > 0:
                      frontmatter = content[:end+3]
                      if len(frontmatter) > 1024:
                          errors.append(f'{skill_md}: frontmatter is {len(frontmatter)} chars (max 1024)')
          
          if errors:
              for e in errors:
                  print(f'❌ {e}')
              sys.exit(1)
          else:
              print('✅ All frontmatter within size limit')
          EOF
```

### 集成测试（可选，需要 API key）

```yaml
      - name: Smoke test with real agent
        if: ${{ secrets.ANTHROPIC_API_KEY != '' }}
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # 让 agent 执行一个简单任务，验证 skills 被正确加载
          # 这需要你有一个 headless agent 测试框架
          # 例如使用 claude-code-action 或 anthropic-sdk
          
          python3 - <<'EOF'
          import anthropic
          import os
          
          client = anthropic.Anthropic()
          
          # 读取 using-superpowers skill 的内容
          with open('skills/using-superpowers/SKILL.md') as f:
              superpowers_skill = f.read()
          
          response = client.messages.create(
              model="claude-opus-4-5",
              max_tokens=500,
              system=f"You have access to Superpowers skills.\n\n{superpowers_skill}",
              messages=[{
                  "role": "user",
                  "content": "List the Superpowers skills available to you."
              }]
          )
          
          text = response.content[0].text
          # 验证关键 skill 名字出现在响应里
          expected_skills = ['brainstorming', 'test-driven-development', 'requesting-code-review']
          for skill in expected_skills:
              if skill not in text.lower():
                  print(f'❌ Skill "{skill}" not found in agent response')
                  print(f'Response was: {text[:500]}')
                  exit(1)
          
          print('✅ Smoke test passed: all expected skills mentioned')
          EOF
```

---

## 自定义 Skill 与上游共存

Fork 之后，你可能同时维护：
- 上游的核心 skill（从上游 merge 更新）
- 内部自定义 skill（只在你这里存在）

**推荐目录结构**：

```
skills/
  # 上游核心 skill（不要在这里改）
  brainstorming/
  test-driven-development/
  requesting-code-review/
  ...
  
  # 内部自定义 skill（在这里添加）
  internal-error-format/     ← 内部约定
  deploy-to-staging/         ← 内部流程
  use-internal-libs/         ← 内部库的使用规范
```

**核心原则：不要修改上游 skill 文件**。

理由：修改了上游文件之后，从上游 cherry-pick 更新时会产生 merge 冲突，维护成本很高。

如果你需要「覆盖」某个上游 skill 的行为，有两种方式：

**方式 1：用 CLAUDE.md 覆盖**（推荐）

```markdown
# 在 CLAUDE.md 里
## Superpowers 配置覆盖

### test-driven-development
我们的测试框架是 pytest，不是默认的 Jest/Vitest。
TDD 的 RED-GREEN-REFACTOR 流程不变，但所有测试命令改为：
  pytest -x              ← 跑到第一个失败就停
  pytest --tb=short      ← 精简错误输出
```

**方式 2：在同一个 skills/ 目录里创建覆盖 skill**（针对精确的行为修改）

```
skills/
  test-driven-development/          ← 上游 skill（不改）
  test-driven-development-override/ ← 你的覆盖（新目录名，不同名）
    SKILL.md                        ← description 比上游更具体，优先触发
```

注意：如果覆盖 skill 的 description 不够精确，可能导致两个 skill 都被触发，造成混乱。

---

## 内部版本更新策略

### 版本命名

```
上游版本：v5.0.5
内部版本：v5.0.5-internal.1（加内部修订号）
```

### 更新流程

```bash
# 1. 把上游加为 remote
git remote add upstream https://github.com/obra/superpowers.git

# 2. 定期拉取上游变更（但不合并）
git fetch upstream

# 3. 查看上游有什么新内容
git log upstream/main --not HEAD --oneline

# 4. 选择性地 cherry-pick（推荐，避免全量 merge 引入你不想要的改动）
git cherry-pick <commit-hash>

# 或者对于大版本更新，先在分支上合并再测试
git checkout -b merge-upstream-v5.1
git merge upstream/main
# 解决冲突（重点：你的内部 skill 文件 vs 上游的同名文件）
# 运行 CI 验证
git checkout main && git merge merge-upstream-v5.1
```

### 更新后验证

```bash
# 1. 运行上面的 CI 验证流水线
./scripts/verify-skills.sh

# 2. 在 staging 环境跑一个完整的 Superpowers 工作流
# （brainstorming → worktree → plan → 实施 → review → finish）

# 3. 确认内部自定义 skill 仍然存在（cherry-pick 不会删除它们）
ls skills/internal-*/

# 4. 打 tag 发布
git tag v5.1.0-internal.1
git push origin v5.1.0-internal.1
```

### 给各项目的更新通知

```markdown
# 内部更新公告模板（Slack / 邮件）

主题：Superpowers 内部版本更新至 v5.1.0-internal.1

**主要变更**：
- 同步上游 v5.1.0：[x] 新增 systematic-debugging skill 的 async 调试指南
- 内部修改：[y] api-error-format skill 添加了 E_PAYMENT_004 错误码

**更新方式**：
```bash
cd ~/.team-skills && git pull  # 个人 symlink 方式
# 或
cd your-project && git submodule update --remote .team-skills  # submodule 方式
```

**验证**：重新开一个 agent 会话，说「list available skills」，确认能看到更新的内容。
```

---

## 故障排除

### Skills 更新后 agent 仍然使用旧内容

```
可能原因：Claude Code / Cursor 缓存了 skill 内容。

解决方法：
  - 关闭并重开 agent 会话（不是重启应用，是新建对话）
  - 如果还是旧的，重启 Claude Code / Cursor 应用
  - 确认安装路径（symlink 或 plugin）指向的是更新后的版本
```

### Cherry-pick 后出现 merge 冲突

```
最常见的冲突：上游修改了 skills/using-superpowers/SKILL.md，
你也在这个文件里加了内部说明。

解决策略：
  - 保留上游的核心内容不变
  - 把你的内部说明移到 CLAUDE.md / AGENTS.md
  - 或者创建一个独立的 internal-using-superpowers skill，
    让它的 description 比 using-superpowers 更具体
```

### 内部 fork 和上游版本差距太大

```
情况：你 6 个月没有同步上游，现在上游有 50 个 commit，
merge 非常痛苦。

预防：
  - 每月同步一次上游，每次改动不大
  - 用 cherry-pick 而不是 merge，每次只取你需要的改动
  
已经发生时的处理：
  - 先读上游的 CHANGELOG（如果有）或 git log --oneline
  - 把上游的改动分成「skill 内容更新」和「平台配置更新」两类
  - skill 内容更新通常可以直接 cherry-pick
  - 平台配置更新（plugin.json 等）需要仔细检查是否与你的内部配置冲突
```

---

## 下一步

- 向上游贡献：[06-upstream-contribution.md](./06-upstream-contribution.md)
- 返回高级目录：[README.md](./README.md)
