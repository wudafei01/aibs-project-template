# AGENTS.md — AIBS 项目指令入口

本文件是项目级 AI Agent 公共规范入口。

## 开始任务前
1. 阅读本文件及 docs/ 中相关规范。
2. 检查代码、README、依赖和测试配置；以代码事实为准。
3. 只读检查 `git status --short --branch`、`git branch --show-current` 和必要的 `git log`。
4. 识别任务类型、风险、影响范围和验收方式。
5. 按 docs/SKILLS_POLICY.md 发现并匹配 Skills；相关技能必须先阅读完整 SKILL.md。
6. 需求、权限或项目事实不清时先澄清，不猜测。

## 文档索引
项目背景：docs/PROJECT_BRIEF.md；需求：docs/PRD_TEMPLATE.md；架构：docs/ARCHITECTURE_TEMPLATE.md；编码：docs/CODING_STANDARDS.md；开发流程：docs/DEVELOPMENT_WORKFLOW.md；Git：docs/GIT_WORKFLOW.md；Skills：docs/SKILLS_POLICY.md；IDE：docs/IDE_COMPATIBILITY.md；测试：docs/TESTING.md；安全：docs/SECURITY.md；验收：docs/ACCEPTANCE_CHECKLIST.md。

## 开发原则
先理解再修改；最小、可验证、可回滚；不做无关重构；不覆盖用户改动；修改行为时同步测试与文档；不虚构命令、测试、文件或工具调用结果。

## Skills
优先发现已安装的全局 Skills；只加载任务相关技能；先读 SKILL.md 和必要引用；执行脚本前审查副作用；不可访问时不得声称已调用。

## Git 红线
必须遵守 docs/GIT_WORKFLOW.md：`dev → 自动化验证 → 本地验收 → 用户明确确认 → main`。禁止在 main 直接开发；未经明确批准不得合并 main；未经授权不得部署、强推、删除远程分支或执行破坏性数据操作。

## 安全
密钥、令牌、私钥和真实客户数据不得进入代码、日志或 Git；外部输入须验证；生产操作须授权和回滚方案。

## 交付
说明完成/未完成内容、变更文件、真实测试结果、未执行检查、风险、回滚和本地验收步骤。未获批准时停留在 dev。
