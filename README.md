# Kjiwoo-enmikseu

**少一点，但每一件都是必要的。**

做给 AI Agent 的五件小工具。同一套判据：先删掉没用的，再让剩下的东西各自可验证。

## 项目

| 项目 | 是什么 | 入口 |
| --- | --- | --- |
| **[skill-tuner](https://github.com/Kjiwoo-enmikseu/skill-tuner)** | Agent Skill 目录体检：路由基准、描述冲突矩阵、常驻 token 预算。零依赖、默认离线、可进 CI。 | [在线报告](https://kjiwoo-enmikseu.github.io/skill-tuner/) |
| **[unwish](https://github.com/Kjiwoo-enmikseu/unwish)** | 把「许愿式」的一句话想法，问成可验收的规格、分阶段任务与可直接复制的提示词。纯 Markdown Skill。 | [仓库](https://github.com/Kjiwoo-enmikseu/unwish) |
| **[web-design-craft](https://github.com/Kjiwoo-enmikseu/web-design-craft)** | 减法与母题驱动的网页设计指南，以 2021–2026 真实获奖作品为参照。 | [在线示范](https://kjiwoo-enmikseu.github.io/web-design-craft/) |
| **[context-budget](https://github.com/Kjiwoo-enmikseu/context-budget)** | 算出 agent 每轮对话先付掉多少上下文：AGENTS.md / CLAUDE.md / Cursor 规则 / 已装技能元信息，附带 6 条审计规则。 | [实测报告](https://kjiwoo-enmikseu.github.io/context-budget/benchmark.html) |
| **[mcp-doctor](https://github.com/Kjiwoo-enmikseu/mcp-doctor)** | MCP 配置体检：15 条规则查出服务器为什么起不来——命令找不到、`${VAR}` 没值、密钥明文、同名被覆盖、Windows 缺 `cmd /c`。 | [样例报告](https://kjiwoo-enmikseu.github.io/mcp-doctor/sample-report.html) |

五个项目均为 MIT 许可。

## 关于

一个 Skill 目录装了几十个技能之后，会发生三件事：技能互相抢触发、每轮对话先付掉一笔上下文开销、做出来的界面越来越像模板。这几个仓库各管一件——`skill-tuner` 管技能之间，`context-budget` 管每轮固定成本，`mcp-doctor` 在服务器起不来时告诉你为什么，`unwish` 在动手前把需求问清，`web-design-craft` 在动手后把多余的东西删掉。

## 联系

- 开 [Issue](https://github.com/Kjiwoo-enmikseu/skill-tuner/issues) 最快，五个仓库都收
- 所有仓库：[github.com/Kjiwoo-enmikseu](https://github.com/Kjiwoo-enmikseu?tab=repositories)
