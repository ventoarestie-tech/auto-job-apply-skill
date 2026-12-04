# 自动求职技能（Auto Job Apply Skill）

> 一个通用求职投递技能：加载后先让使用者提供自己的简历，使用者自己登录求职网站，剩下交给 Agent。

## 它怎么用（三步）
1. 加载技能，Agent 会先问你要简历、目标平台、岗位偏好、本次投递上限。
2. 你自己在浏览器登录目标网站（BOSS、猎聘、前程无忧、拉勾、LinkedIn 都行）。
3. 告诉 Agent 开始，它按你的简历筛岗、写定制招呼、投递、回读状态、出清单。

## 重要
- 本技能不内置任何人的求职方向，方向由你当场提供。
- Agent 不代填密码、不代收验证码。
- 单批默认 5 个，硬上限 10 个；一天建议不超过 30 个。
- 请遵守目标平台的服务条款，风控与封号风险由使用者自担。

## 目录

| 文件 | 作用 |
|---|---|
| SKILL.md | 技能主体，Agent 的执行手册 |
| references/greeting-and-filters.md | 招呼语模板、排除词表、匹配分 |
| references/channel-and-pitfalls.md | 通道阶梯与实测踩坑 |
| references/platform-notes.md | 各平台动作入口台账 |
| LICENSE | MIT |

## 安装

把 SKILL.md 放进 Agent 的技能目录即可（Obsidian 记忆库的技能目录，或 dsh 的 skills 目录）。

## 许可与免责

MIT，见 LICENSE。本项目为技术演示与个人提效工具，不对账号风险与投递结果负责。
