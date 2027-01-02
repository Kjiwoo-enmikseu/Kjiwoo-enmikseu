# Kjiwoo-enmikseu

**少一点，但每一件都是必要的。**

做给开发者和 AI Agent 的十八件小工具。同一套判据：先删掉没用的，再让剩下的东西各自可验证。

## 项目

| 项目 | 是什么 | 入口 |
| --- | --- | --- |
| **[skill-tuner](https://github.com/Kjiwoo-enmikseu/skill-tuner)** | Agent Skill 目录体检：路由基准、描述冲突矩阵、常驻 token 预算。零依赖、默认离线、可进 CI。 | [在线报告](https://kjiwoo-enmikseu.github.io/skill-tuner/) |
| **[unwish](https://github.com/Kjiwoo-enmikseu/unwish)** | 把「许愿式」的一句话想法，问成可验收的规格、分阶段任务与可直接复制的提示词。纯 Markdown Skill。 | [仓库](https://github.com/Kjiwoo-enmikseu/unwish) |
| **[web-design-craft](https://github.com/Kjiwoo-enmikseu/web-design-craft)** | 减法与母题驱动的网页设计指南，以 2021–2026 真实获奖作品为参照。 | [在线示范](https://kjiwoo-enmikseu.github.io/web-design-craft/) |
| **[context-budget](https://github.com/Kjiwoo-enmikseu/context-budget)** | 算出 agent 每轮对话先付掉多少上下文：AGENTS.md / CLAUDE.md / Cursor 规则 / 已装技能元信息，附带 6 条审计规则。 | [实测报告](https://kjiwoo-enmikseu.github.io/context-budget/benchmark.html) |
| **[mcp-doctor](https://github.com/Kjiwoo-enmikseu/mcp-doctor)** | MCP 配置体检：15 条规则查出服务器为什么起不来——命令找不到、`${VAR}` 没值、密钥明文、同名被覆盖、Windows 缺 `cmd /c`。 | [样例报告](https://kjiwoo-enmikseu.github.io/mcp-doctor/sample-report.html) |
| **[env-doctor](https://github.com/Kjiwoo-enmikseu/env-doctor)** | 环境变量体检：代码里读了却没人定义、`.env` 没被 `.gitignore` 挡住或已被 git 跟踪、`.env.example` 漂移、空值、示例文件里的真密钥。 | [样例报告](https://kjiwoo-enmikseu.github.io/env-doctor/sample-report.html) |
| **[perm-audit](https://github.com/Kjiwoo-enmikseu/perm-audit)** | AI 助手权限体检：15 条规则查出 `Bash(*)`、`rm`/`sudo` 白名单、写整个磁盘、能读 `.env` 与 `~/.ssh`、跳过确认、仓库自带的钩子。 | [样例报告](https://kjiwoo-enmikseu.github.io/perm-audit/sample-report.html) |
| **[actions-doctor](https://github.com/Kjiwoo-enmikseu/actions-doctor)** | GitHub Actions 工作流体检：11 条规则查出 `pull_request_target` 里 checkout PR 代码、`run:` 里的脚本注入、没锁版本的 action、`write-all` 令牌、写死在文件里的密钥。 | [实测 12 个仓库](https://kjiwoo-enmikseu.github.io/actions-doctor/benchmark.html) |
| **[fresh-clone](https://github.com/Kjiwoo-enmikseu/fresh-clone)** | 干净克隆验收：只把 git 跟踪的文件复制到临时目录，真跑安装和测试，指出那个「本机有、git 没有」的文件；不跑代码时先做静态扫描。 | [实测 12 个仓库](https://kjiwoo-enmikseu.github.io/fresh-clone/benchmark.html) |
| **[skill-cost](https://github.com/Kjiwoo-enmikseu/skill-cost)** | 安装前试算技能成本：每轮常驻 token、触发时的正文 token、附带文件体积，以及与已装技能的触发重叠；只下 tarball，不安装、不执行技能代码。 | [真实目录实测](https://kjiwoo-enmikseu.github.io/skill-cost/catalog.html) |
| **[agent-guard](https://github.com/Kjiwoo-enmikseu/agent-guard)** | AI 自检入口（Agent Skill）：看一眼项目结构，挑出该跑哪几项体检，逐条跑完再分三级汇报。 | [样例计划](https://kjiwoo-enmikseu.github.io/agent-guard/sample-plan.html) |
| **[vibe-intake](https://github.com/Kjiwoo-enmikseu/vibe-intake)** | 想法接诊（Agent Skill + 检查器）：把说不清楚的口语想法整理成一页开工简报——缺什么、只问 3–5 个带选项的问题、第一版裁到一条主线。 | [样例报告](https://kjiwoo-enmikseu.github.io/vibe-intake/sample-report.html) |
| **[skill-checkup](https://github.com/Kjiwoo-enmikseu/skill-checkup)** | Skill 装完之后的四问体检：真的够了吗、真的合适吗、真的安全吗、真的有用吗；只读本机会话与技能文件，不执行代码、不上传内容。 | [在线说明](https://kjiwoo-enmikseu.github.io/skill-checkup/) |
| **[slop-guard](https://github.com/Kjiwoo-enmikseu/slop-guard)** | AI 偷懒检测器：吃一份 git diff，揪出 8 类走捷径手法——删断言、吞异常、弱化断言、硬编码用例、空壳实现、跳过测试、注释代码、危险参数；只读分析，可挂 pre-commit/CI。 | [样例报告](https://kjiwoo-enmikseu.github.io/slop-guard/sample-report.md) |
| **[rules-check](https://github.com/Kjiwoo-enmikseu/rules-check)** | AI 说明书体检：扫 CLAUDE.md / AGENTS.md / .cursorrules，查指令冲突、失效路径与命令、过宽授权、超预算、模糊要求和隐藏指令。 | [样例报告](https://kjiwoo-enmikseu.github.io/rules-check/sample-report.md) |
| **[say-clear](https://github.com/Kjiwoo-enmikseu/say-clear)** | 发给 AI 之前先扫一遍它有多少地方要靠猜：标出 10 类歧义，给一句话补死的改写与带选项问题，并算「可判定度」。 | [样例报告](https://kjiwoo-enmikseu.github.io/say-clear/sample-report.md) |
| **[first-mile](https://github.com/Kjiwoo-enmikseu/first-mile)** | 用户第一英里体检：AI 交货 ≠ 能用。查快速上手缺失、配置没文档、入口断裂、空壳、断链、缺依赖，并生成「像第一个用户那样试一遍」的清单。 | [样例报告](https://kjiwoo-enmikseu.github.io/first-mile/sample-report.md) |
| **[expect-gap](https://github.com/Kjiwoo-enmikseu/expect-gap)** | 预期差对账：开工前把口语原话钉成预期清单，交付时逐条对账「做到 / 没做到 / 做偏了」，揪出 AI 自作主张多做的东西，并生成返工指令。 | [样例报告](https://kjiwoo-enmikseu.github.io/expect-gap/sample-report.md) |

十八个项目均为 MIT 许可。

## 关于

每个仓库都对着一个真会被绊到的地方：`skill-tuner` 管技能之间抢触发，`context-budget` 管每轮对话的固定开销，`mcp-doctor` 在 MCP 服务器起不来时告诉你为什么，`env-doctor` 在部署之前找出环境变量的坑，`perm-audit` 检查 AI 助手被给了多大的权限，`actions-doctor` 在合并工作流之前找出会泄密钥的那几行，`fresh-clone` 在别人克隆之前找出只在你自己机器上存在的文件，`skill-cost` 在装技能之前算出它会占掉多少上下文，`agent-guard` 在交付之前把这八项检查按需挑出来、跑完说清楚，`vibe-intake` 在只有一团想法时先把它问成一页能开工的简报，`skill-checkup` 在装完技能之后回答「够吗、合适吗、安全吗、有用吗」，`slop-guard` 在 AI 交货之后查它有没有删断言、吞异常、写空壳，`rules-check` 在开工之前先体检给 AI 的长期说明书有没有自相矛盾和过期路径，`say-clear` 在每次发消息之前扫出「好看 / 几个 / 太笨 / 别做太复杂」这类 AI 只能靠猜的地方，`first-mile` 在交给真人之前替第一个用户把装不起来、断链、空壳这些闹心事提前找出来，`expect-gap` 在开工前钉死预期、交付时逐条对账「做出来的 ≠ 你要的」，`unwish` 在动手前把需求问清，`web-design-craft` 在动手后把多余的东西删掉。共同的做法是零依赖、默认离线、能进 CI。

## 联系

- 开 [Issue](https://github.com/Kjiwoo-enmikseu/skill-tuner/issues) 最快，所有仓库都收
- 所有仓库：[github.com/Kjiwoo-enmikseu](https://github.com/Kjiwoo-enmikseu?tab=repositories)
