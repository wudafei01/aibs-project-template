# Git 分支与交付规范

## 分支
- main：稳定交付分支，受保护，禁止直接开发。
- dev：默认集成开发分支。
- feature/<name>、fix/<name>：可选短期分支，从 dev 派生并回到 dev。
- hotfix/<name>：紧急修复，需单独授权。

## 强制流程
`dev → 自动化验证 → 本地验收 → 用户明确确认 → main`。
开始前检查 `git status --short --branch` 和当前分支。功能分支完成后合回 dev；在 dev 测试、构建、审查；提供本地验收说明并等待用户验收；用户明确批准后才合并 main；合并后验证 main。生产部署另需授权。

## 明确批准
“验收通过，可以合并到 main”等明确指向当前变更和目标分支的表达才构成批准。“继续”“看起来不错”“测试通过”不构成批准。

## 禁止
未经授权不得在 main 开发、合并 main、force push、删除远程分支、reset --hard、清理用户改动、改生产数据或部署。

## 工作区保护
有未提交改动先检查 diff，识别用户修改；不擅自 stash、reset、checkout 覆盖或清理。无法判断归属先询问。

## 提交
推荐 Conventional Commits：feat、fix、docs、refactor、test、chore、security。逐项暂存，不盲目 git add .。

## 平台保护
为 main 禁止直接 push/force push，要求 PR 和 CI；提示词不是访问控制，需结合 GitHub 权限与分支保护。
