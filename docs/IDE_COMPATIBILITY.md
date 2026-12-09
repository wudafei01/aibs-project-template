# 多 IDE 兼容说明

> 路径和行为可能随 IDE 版本变化，使用前需在实际安装版本验证。

## 指令入口
| IDE | 入口 | AIBS 方案 |
|---|---|---|
| Codex | AGENTS.md | 根目录 AGENTS.md |
| Claude Code | CLAUDE.md | @AGENTS.md 导入 |
| Cursor | AGENTS.md / .cursor/rules/*.mdc | AGENTS.md 加薄适配规则 |

## Skills 路径
| IDE | 全局 | 项目 |
|---|---|---|
| Codex | ~/.agents/skills/ | .agents/skills/ |
| Claude Code | ~/.claude/skills/ | .claude/skills/ |
| Cursor | ~/.agents/skills/、~/.cursor/skills/ | .agents/skills/、.cursor/skills/ |

不同 IDE 的技能列表、显式调用语法和自动发现行为可能变化，以当前版本文档和界面为准。

## 验证
检查项目指令加载、Claude 导入、Cursor 规则生效、全局/项目 Skills 可见、匹配任务能读取 SKILL.md、同名技能来源正确、Git 审批流程遵守。

## 官方文档
- https://developers.openai.com/codex/agents-md
- https://developers.openai.com/codex/skills
- https://code.claude.com/docs/en/memory
- https://code.claude.com/docs/en/skills
- https://cursor.com/docs/rules
- https://cursor.com/docs/skills
