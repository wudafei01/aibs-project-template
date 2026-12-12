# Git 分支与交付规范

> Git 写操作由用户本人统一管理。AI 智能体只允许只读检查，不得通过终端、GitHub API、GitHub CLI、IDE GUI、脚本或自动化改变本地或远程 Git 状态。

## 分支模型
- `main`：稳定生产分支，禁止直接开发。
- `dev`：开发集成与本地验收主线。
- `feature/<name>`：新功能任务分支，从 dev 派生并回到 dev。
- `fix/<name>`：缺陷修复任务分支，从 dev 派生并回到 dev。
- `docs/<name>`：文档任务分支，从 dev 派生并回到 dev。
- `hotfix/<name>`：生产紧急修复，必须由用户明确指定。

## 标准流程
```text
用户从 dev 创建任务分支
  -> Codex 分析需求、制定方案
  -> 用户确认方案
  -> WorkBuddy / CodeBuddy 等执行开发和测试
  -> 用户本人提交阶段成果并交接
  -> Codex 审查代码、给出验收建议
  -> 用户本人提交、推送并通过 PR 合并至 dev
  -> 用户在 dev 本地测试和人工验收
  -> 用户明确批准后，用户本人通过 PR 合并至 main
  -> 用户按单独授权的发布流程上线
```

一个任务使用一个任务分支，多个 AI 按阶段接力，不因更换 AI 而创建新分支。默认不允许多个 AI 同时修改同一个工作目录。并行任务由用户自行准备不同分支和独立工作区（例如 Git Worktree）。

## AI 允许的只读检查
按需使用：
```bash
git rev-parse --show-toplevel
git status --short --branch
git branch --show-current
git branch --list
git log -5 --oneline
git diff --stat
git diff
git diff --cached
git show HEAD
```

只读权限不等于可以读取、复制或披露与任务无关的敏感信息。

## AI 禁止的 Git 写操作
以下操作仅由用户本人执行：
- 分支操作：创建、切换、重命名、删除分支（包括 `switch`、`checkout`、`branch -d/-D/-m`）。
- 文件暂存与提交：`add`、`commit`。
- 远程同步：`fetch`、`pull`、`push`、`remote update`。
- 历史变更：`merge`、`rebase`、`cherry-pick`、`reset`、`restore`、`revert`、`clean`、`stash`。
- 修改 Git 配置、remote、tag、hook、submodule、worktree。
- 通过 GitHub API 或其他平台创建/修改/合并 PR、更新分支引用或触发发布。
- 运行包含上述操作的脚本、快捷指令、IDE 自动化或 GUI 操作。

用户要求 AI 编写代码、测试、审查或生成交接文档，不构成 Git 写操作授权。AI 可以给出建议命令、commit message、PR 标题和说明，由用户亲自执行。

## 工作区保护
- 开始前查看当前分支和工作区状态。
- 有未提交改动时先检查 diff，识别是否属于用户或其他任务。
- 不得擅自 stash、reset、restore、checkout 覆盖或清理用户改动。
- 分支错误、detached HEAD、合并冲突、改动归属不明或可能覆盖其他任务时，停止写入并向用户报告。

## 明确审批
- “验收通过，可以合并到 main”等明确指向当前变更和目标分支的表达，才构成用户审批。
- “继续”“看起来不错”“测试通过”不构成合并或发布批准。
- 自动化测试通过不等于人工验收；合并 main 与生产部署是两个独立审批点。

## 提交约定（供用户执行）
推荐 Conventional Commits：`feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`security`。逐项暂存，避免不加审查地执行 `git add .`。

## 平台保护
提示词不是访问控制。建议由仓库管理员在 GitHub 设置 main 分支保护：禁止直接 push/force push，要求 PR 和必要的 CI 检查。分支保护配置由用户本人决定和操作。
