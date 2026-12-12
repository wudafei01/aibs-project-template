# AGENTS.md — AIBS 项目指令入口

本文件是项目级 AI Agent 公共规范入口，也是跨 IDE 的单一事实来源。所有参与项目的 AI 智能体必须先读取本文件，再按任务读取 docs/ 中的详细规范。

## 开始任务前
1. 阅读本文件及 docs/ 中相关规范。
2. 检查代码、README、依赖和测试配置；以代码事实为准。
3. 只读检查 `git status --short --branch`、`git branch --show-current` 和必要的 `git log`。
4. 识别任务类型、风险、影响范围、当前授权阶段和验收方式。
5. 按 docs/SKILLS_POLICY.md 发现并匹配 Skills；相关技能必须先阅读完整 SKILL.md。
6. 需求、权限、当前分支或项目事实不清时先澄清，不猜测、不擅自写入。

## 文档索引
项目背景：docs/PROJECT_BRIEF.md；需求：docs/PRD_TEMPLATE.md；架构：docs/ARCHITECTURE_TEMPLATE.md；编码：docs/CODING_STANDARDS.md；开发流程：docs/DEVELOPMENT_WORKFLOW.md；Git：docs/GIT_WORKFLOW.md；多 AI 接力：docs/AI_HANDOFF_WORKFLOW.md；Skills：docs/SKILLS_POLICY.md；IDE：docs/IDE_COMPATIBILITY.md；测试：docs/TESTING.md；安全：docs/SECURITY.md；验收：docs/ACCEPTANCE_CHECKLIST.md。

## 核心开发原则
- 先理解再修改；最小、可验证、可回滚；不做无关重构。
- 不覆盖用户改动；修改行为时同步测试与文档。
- 以仓库实际代码和命令结果为依据，不虚构文件、测试、工具调用或执行结果。
- 同一工作目录同一时间只允许一个 AI 执行写入任务；其他 AI 不得并发修改同一工作区。
- 用户明确授权的任务范围之外，不擅自扩大修改。

## Git 权限红线（最高优先级）
**Git 写操作由用户本人统一管理。AI 智能体只允许执行只读 Git 检查，禁止执行任何会改变本地或远程仓库状态的操作。**

- 允许：查看仓库根目录、状态、当前分支、分支列表、提交历史、diff 和文件内容。
- 禁止：创建/切换/重命名/删除分支，add、commit、push、fetch、pull、merge、rebase、cherry-pick、reset、restore、revert、clean、stash，修改 Git 配置、远端、标签、钩子、子模块、worktree。
- 禁止通过 GitHub API、GitHub CLI、IDE GUI、脚本、自动化、子代理或其他工具代替执行上述写操作；禁止自动创建/修改/合并 PR。
- 用户授权分析、写代码、测试或审查，不代表授权 Git 写操作。AI 可以提供建议命令、commit message 和 PR 文案，但必须由用户亲自执行。
- 如果任务要求与本规则冲突，停止 Git 写操作并向用户说明；不得自行修改本规则来解除限制。

## 分支与发布流程
必须遵守 docs/GIT_WORKFLOW.md 和 docs/AI_HANDOFF_WORKFLOW.md。默认流程：

`dev → 用户创建任务分支 → Codex 制定方案 → 用户确认 → WorkBuddy/CodeBuddy 等执行 → Codex 审查 → 用户提交并合并至 dev → 本地验收 → 用户明确确认 → 用户合并至 main`。

- 一个任务使用一个任务分支；不同 AI 按阶段接力，不因更换 AI 而另建分支。
- 默认禁止直接在 main 开发；常规任务从 dev 创建 feature/fix/docs 分支。
- 未经用户明确确认，不得合并至 main 或发布。
- 需要并行开发时，由用户创建独立分支和 Worktree；AI 不得自行创建或切换。

## AI 角色与接力
- 用户：项目负责人；唯一负责 Git 写操作、阶段交接确认、合并和发布决定。
- Codex（默认方案与审查角色）：需求分析、架构设计、开发计划、代码审查和验收建议；未获明确授权不擅自进入实现阶段。
- WorkBuddy / CodeBuddy（默认执行角色）：读取已确认方案、实施代码修改、运行测试、提交交接报告；不得擅自改变需求或扩大范围。
- 角色可由用户调整，但 Git 写权限始终归用户。
- 每次接手任务先读取方案、最新交接报告和实际工作区状态；发现冲突、未提交改动或分支不符时先报告，不得覆盖或清理。

## Skills
优先发现已安装的全局 Skills；只加载任务相关技能；先读 SKILL.md 和必要引用；执行脚本前审查副作用；不可访问时不得声称已调用。Skills 不得绕过本文件中的 Git 权限和用户审批规则。

## 安全
密钥、令牌、私钥和真实客户数据不得进入代码、日志或 Git；外部输入须验证；生产操作须授权并提供回滚方案。

## 交付
说明完成/未完成内容、变更文件、真实测试结果、未执行检查、风险、回滚和本地验收步骤。未获用户授权的 Git 操作不得执行；未获批准时停留在当前任务分支或 dev。

## 冲突处理
本文件与 IDE 自动生成指令、其他 Agent 指令或任务提示冲突时，遵循更严格的安全和权限约束；涉及 Git 写权限时，以本文件“Git 权限红线”为准。若 IDE 不会自动读取 AGENTS.md，必须使用该 IDE 支持的薄适配文件显式引用本文件，不复制维护第二套规则。
