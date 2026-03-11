---
name: git-workflow
description: >
  Git 工作流自动化助手。支持规范化 Commit（Conventional Commits）、
  自动生成 Changelog、智能分支管理、Release 发布流程、PR 描述生成。
  适用于任何 Git 项目。
  关键词：git、commit、changelog、release、branch、PR、merge、版本、发布
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - AskUserQuestion
---

# Git 工作流自动化助手

通用的 Git 工作流工具，适用于任何 Git 项目。

## 功能列表

用户调用此 skill 时，先确认要执行哪个功能：

1. **smart-commit** - 智能提交：分析变更自动生成规范化 commit message
2. **changelog** - 生成 Changelog：基于 commit 历史生成版本变更日志
3. **release** - 发布流程：创建 release 分支/tag，生成 release notes
4. **branch** - 分支管理：创建/清理/同步分支
5. **pr** - PR 生成：分析分支差异，生成 PR 标题和描述
6. **squash** - 整理提交：将多个零散 commit 合并为有意义的提交

---

## 1. smart-commit - 智能提交

### 流程

1. 运行 `git status` 和 `git diff --staged` 查看暂存区变更
2. 如果没有暂存的变更，运行 `git diff` 查看未暂存变更，提示用户先 stage
3. 分析变更内容，判断变更类型
4. 检查项目是否有 commit 规范配置（.commitlintrc, .czrc, package.json 中的 commitlint 配置）
5. 生成符合 Conventional Commits 规范的 commit message
6. 让用户确认或修改后执行 commit

### Conventional Commits 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

**type 类型：**
| type | 说明 | 示例 |
|------|------|------|
| feat | 新功能 | feat(auth): add OAuth2 login |
| fix | Bug 修复 | fix(api): handle null response |
| docs | 文档变更 | docs: update API reference |
| style | 代码格式（不影响逻辑） | style: fix indentation |
| refactor | 重构（非新功能/非修复） | refactor(db): extract connection pool |
| perf | 性能优化 | perf(query): add index hint |
| test | 测试相关 | test: add user service tests |
| build | 构建/依赖变更 | build: upgrade Go to 1.24 |
| ci | CI/CD 配置 | ci: add GitHub Actions workflow |
| chore | 其他杂项 | chore: update .gitignore |
| revert | 回退 | revert: revert "feat(auth): ..." |

**scope 推断规则：**
- 根据变更文件路径推断模块名
- 如果变更跨多个模块，可省略 scope
- 常见 scope: api, ui, db, auth, config, docs, test

**subject 规则：**
- 使用祈使语气（add, fix, update, remove）
- 不超过 50 字符
- 首字母小写，结尾不加句号
- 如果项目主要使用中文 commit，则用中文

**body 规则：**
- 简单变更可省略
- 复杂变更说明 what 和 why（不说 how）
- 每行不超过 72 字符

**footer 规则：**
- Breaking Change: `BREAKING CHANGE: <description>`
- 关联 Issue: `Closes #123` 或 `Refs #456`

### 语言检测

检查最近 10 条 commit message 的语言：
```bash
git log --oneline -10
```
- 如果多数为中文，则生成中文 commit message
- 如果多数为英文，则生成英文 commit message
- 混合使用时，询问用户偏好

---

## 2. changelog - 生成 Changelog

### 流程

1. 获取最近的 tag：`git describe --tags --abbrev=0`
2. 获取从上个 tag 到 HEAD 的所有 commit：`git log <tag>..HEAD --oneline`
3. 按 type 分类整理 commit
4. 生成 Markdown 格式的 Changelog
5. 询问用户是否写入 CHANGELOG.md

### Changelog 格式

```markdown
## [版本号] - YYYY-MM-DD

### 新功能 (Features)
- **scope**: description (#PR)

### Bug 修复 (Bug Fixes)
- **scope**: description (#PR)

### 性能优化 (Performance)
- description

### 重构 (Refactoring)
- description

### 其他变更
- description
```

### 版本号推断

根据 commit 类型推断版本号变更（遵循 SemVer）：
- 有 `BREAKING CHANGE` → major 版本 +1
- 有 `feat` → minor 版本 +1
- 只有 `fix`/`perf`/`refactor` → patch 版本 +1

---

## 3. release - 发布流程

### 流程

1. 确认当前分支状态：`git status`
2. 确认发布版本号（自动推断或用户指定）
3. 生成 Release Notes（复用 changelog 逻辑）
4. 询问用户选择发布方式：
   - **Tag only**: 创建 annotated tag
   - **GitHub Release**: 使用 `gh release create`
   - **Release branch**: 创建 release/vX.Y.Z 分支

### Tag 创建

```bash
git tag -a vX.Y.Z -m "Release vX.Y.Z

<release notes>"
```

### GitHub Release

```bash
gh release create vX.Y.Z --title "vX.Y.Z" --notes "<release notes>"
```

---

## 4. branch - 分支管理

### 功能

**创建功能分支：**
```bash
# 从主分支创建
git checkout -b <type>/<description>
```

分支命名规范：
- `feat/<description>` - 新功能
- `fix/<description>` - Bug 修复
- `hotfix/<description>` - 紧急修复
- `refactor/<description>` - 重构
- `release/<version>` - 发布

**清理已合并分支：**
```bash
# 列出已合并到主分支的本地分支
git branch --merged main | grep -v "main\|master\|develop"
```
确认后批量删除。

**同步远程：**
```bash
git fetch --prune
```
清理已删除的远程跟踪分支。

---

## 5. pr - PR 描述生成

### 流程

1. 确认目标分支（默认 main/master）
2. 获取分支差异：
   ```bash
   git log main..HEAD --oneline
   git diff main..HEAD --stat
   ```
3. 分析所有 commit 和文件变更
4. 生成 PR 标题和描述
5. 如果安装了 `gh`，可直接创建 PR

### PR 描述模板

```markdown
## 概述
<一句话描述这个 PR 做了什么>

## 变更内容
- <变更点 1>
- <变更点 2>

## 变更类型
- [ ] 新功能 (feat)
- [ ] Bug 修复 (fix)
- [ ] 重构 (refactor)
- [ ] 文档 (docs)
- [ ] 其他

## 测试
<如何验证这些变更>

## 关联 Issue
Closes #<issue-number>
```

---

## 6. squash - 整理提交

### 流程

1. 显示最近 N 条 commit：`git log --oneline -N`
2. 让用户选择要合并的 commit 范围
3. 使用 `git reset --soft` + 重新 commit 的方式合并
4. 生成新的规范化 commit message

### 安全措施

- 操作前先创建备份 tag：`git tag backup/squash-<timestamp>`
- 只在本地分支操作，不影响远程
- 操作前确认用户同意

---

## 通用规则

### 安全原则
- **永远不自动 push**，所有推送操作需用户确认
- **永远不 force push 到 main/master**
- 破坏性操作前创建备份 tag
- 操作前显示将要执行的命令，让用户确认

### 主分支检测
自动检测项目的主分支名称：
```bash
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@'
```
如果失败，检查 main 或 master 是否存在。

### 项目规范检测
检查项目是否有以下配置，有则遵循：
- `.commitlintrc` / `.commitlintrc.yml` / `.commitlintrc.json`
- `commitlint.config.js`
- `.czrc` / `.cz.json`
- `package.json` 中的 `commitlint` 或 `config.commitizen`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `CONTRIBUTING.md` 中的 commit 规范
