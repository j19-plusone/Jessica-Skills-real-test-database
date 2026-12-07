# listmonk
- Repo: https://github.com/knadh/listmonk · ⭐ 24.1k（2026-11-01）· License: AGPL-3.0
- 功能 / What: 自建群发邮件/Newsletter
- 状态 / Status: **测试中 · Day 35 (2026-12-06) / Testing · Day 35**

## 测试检查点 / Test checkpoints（仅客观数据 / objective data only）
| Day | 日期 Date | 部署状态 Deploy | 关键指标 Metrics | 成本 Cost | 故障 Incidents |
|---|---|---|---|---|---|
| D7 | 2026-11-08 | 未完成安装 / install not completed（PostgreSQL :5432 无响应；D0 的 v5.1.0 二进制本检查点未找到） | 邮件发送数：0 / emails sent: 0 | $0 | 无 / none |
| D14 | 2026-11-15 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-16); no contemporaneous record | — | — | — |
| D21 | 2026-11-22 | 未完成安装 / install not completed（PostgreSQL :5432 无响应；本检查点未找到可运行的二进制） | 邮件发送数：0 / emails sent: 0 | $0 | 无 / none |
| D28 | 2026-11-29 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-30); no contemporaneous record | — | — | — |
| D35 | 2026-12-06 | 未完成安装 / install not completed（PostgreSQL :5432 无响应；本检查点未找到可运行的二进制） | 邮件发送数：0 / emails sent: 0 | $0 | 无 / none |
| D42 | | | | | |

> 测试期间不写意见；最终评分与结论在测试结束后填写。 No opinions during testing; final scores and verdict after the test ends.

## 最终评分 / Final verdict
_待测试结束 / After test ends_

## 初步筛选（非最终评分）/ Initial screening (not final)
- 测试级别 / Test level: **部分实测**
- 过程与结果 / Process & result: 下载 v5.1.0 单文件二进制：`--version` 正常，`--new-config` 成功生成 config.toml；未装 PostgreSQL，未完成 `--install`
- 评分 / Scores: 效果 8 · 价值 8 · 易用 8 · 成本 9 → **总分 8.2**
- 初筛结论 / Screening verdict: **保留（初筛，Jessica 2026-11-01 确认）** — 单二进制、低成本，替代付费邮件营销
