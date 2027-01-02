# Kjiwoo-enmikseu

Building small, sharp tools for AI agents — 少一点，但每一件都是必要的。

## 我在做什么

我在重度使用 AI 编程 Agent（Claude Code / Cursor / Codex）的过程中，反复被同一批问题绊倒：技能之间抢触发、上下文被元信息吃掉、MCP 服务器起不来、权限给得太大、工作流泄密钥。于是把这些坑逐个做成体检工具，同一套判据：**零依赖、默认离线、可进 CI、每条结论可验证**。

## 旗舰工具

### agent-guard

AI 交付前的自检入口：看一眼项目结构，挑出该跑哪几项体检（fresh-clone / Actions / 环境变量 / MCP / 权限 / 上下文预算 / 技能路由 / 技能成本），逐条跑完再分三级汇报。

- 仓库：https://github.com/Kjiwoo-enmikseu/agent-guard
- 样例计划：https://kjiwoo-enmikseu.github.io/agent-guard/sample-plan.html

### skill-tuner

Agent Skill 目录体检：路由基准、描述冲突矩阵、常驻 token 预算。已发布到 npm，零依赖、默认离线。

- 仓库：https://github.com/Kjiwoo-enmikseu/skill-tuner
- 在线报告：https://kjiwoo-enmikseu.github.io/skill-tuner/
- 快速上手：`npx skill-tuner@latest`

## 实测报告

带着真实数据说话，工具只是报告的可运行附件：

| 报告 | 内容 | 入口 |
|---|---|---|
| actions-doctor | 实测 12 个仓库的工作流风险 | https://kjiwoo-enmikseu.github.io/actions-doctor/benchmark.html |
| fresh-clone | 实测 12 个仓库的干净克隆验收 | https://kjiwoo-enmikseu.github.io/fresh-clone/benchmark.html |
| context-budget | Agent 每轮固定上下文开销实测 | https://kjiwoo-enmikseu.github.io/context-budget/benchmark.html |
| skill-cost | 真实 Skill 目录成本实测 | https://kjiwoo-enmikseu.github.io/skill-cost/catalog.html |
| skill-tuner | 三个公开 Skill 仓库的目录基准 | https://kjiwoo-enmikseu.github.io/skill-tuner/benchmark.html |

## 全部工具（按使用时机）

| 时机 | 工具 |
|---|---|
| 动手前把需求问清 | [unwish](https://github.com/Kjiwoo-enmikseu/unwish) · [vibe-intake](https://github.com/Kjiwoo-enmikseu/vibe-intake) |
| 安装技能前算成本 | [skill-cost](https://github.com/Kjiwoo-enmikseu/skill-cost) |
| 日常运行体检 | [mcp-doctor](https://github.com/Kjiwoo-enmikseu/mcp-doctor) · [env-doctor](https://github.com/Kjiwoo-enmikseu/env-doctor) · [context-budget](https://github.com/Kjiwoo-enmikseu/context-budget) · [perm-audit](https://github.com/Kjiwoo-enmikseu/perm-audit) · [actions-doctor](https://github.com/Kjiwoo-enmikseu/actions-doctor) |
| 交付前验收 | [fresh-clone](https://github.com/Kjiwoo-enmikseu/fresh-clone) · [agent-guard](https://github.com/Kjiwoo-enmikseu/agent-guard) |
| 装完技能后回看 | [skill-checkup](https://github.com/Kjiwoo-enmikseu/skill-checkup) |
| 设计做减法 | [web-design-craft](https://github.com/Kjiwoo-enmikseu/web-design-craft) |

另有 [phone-pilot](https://github.com/Kjiwoo-enmikseu/phone-pilot)：安卓本地 BYOK 手机操作智能体（无障碍读屏 + 视觉模型 + 敏感确认闸门）。

所有项目均为 MIT 许可。

## 联系

开 [Issue](https://github.com/Kjiwoo-enmikseu/agent-guard/issues) 最快，所有仓库都收。
