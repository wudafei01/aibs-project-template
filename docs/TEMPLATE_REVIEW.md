# AIBS 模板内容审查记录

- 版本：0.1.0
- 日期：2026-12-09
- 结论：结构与文档初稿通过；多 IDE 实测待完成。

## 已检查
根目录入口、公共规则、Claude 导入、Cursor 适配、项目背景、PRD、架构、编码、开发流程、Git、Skills、测试、安全、验收、ADR、PR 和 Issue 模板。

## 关键限制
1. 自动 Skill 匹配属于模型行为，需实测。
2. Claude Code 全局 Skills 兼容链接工具尚未实现。
3. 初始化脚本、Skills 扫描/同步工具和 CI 尚未实现。
4. GitHub main 分支保护尚未配置。
5. 许可证尚未选择。

## 下一步
逐份复审规范、验证 Codex/Claude Code/Cursor，完成用户本地验收并取得批准后再合并 main。
