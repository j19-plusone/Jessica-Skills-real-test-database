# Mautic
- Repo: https://github.com/mautic/mautic · ⭐ 10.9k（2026-11-01）· License: GPL-3.0(NOASSERTION)
- 功能 / What: 营销自动化、线索打分
- 状态 / Status: **测试中 · Day 35 (2026-12-06) / Testing · Day 35**

## 测试检查点 / Test checkpoints（仅客观数据 / objective data only）
| Day | 日期 Date | 部署状态 Deploy | 关键指标 Metrics | 成本 Cost | 故障 Incidents |
|---|---|---|---|---|---|
| D7 | 2026-11-08 | 未部署 / not deployed（需 PHP+MySQL；本机无 php、无 mysql、无 Docker） | 营销发送数：0 / campaign sends: 0 | $0 | 无 / none |
| D14 | 2026-11-15 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-16); no contemporaneous record | — | — | — |
| D21 | 2026-11-22 | 未部署 / not deployed（需 PHP+MySQL；本机无 php、无 mysql、无 docker CLI） | 营销发送数：0 / campaign sends: 0 | $0 | 无 / none |
| D28 | 2026-11-29 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-30); no contemporaneous record | — | — | — |
| D35 | 2026-12-06 | 未部署 / not deployed（需 PHP+MySQL；本机无 php、无 mysql、无 docker CLI） | 营销发送数：0 / campaign sends: 0 | $0 | 无 / none |
| D42 | | | | | |

> 测试期间不写意见；最终评分与结论在测试结束后填写。 No opinions during testing; final scores and verdict after the test ends.

## 最终评分 / Final verdict
_待测试结束 / After test ends_

## 初步筛选（非最终评分）/ Initial screening (not final)
- 测试级别 / Test level: **仅评审**
- 过程与结果 / Process & result: 需 PHP+MySQL，未部署
- 评分 / Scores: 效果 7 · 价值 6 · 易用 3 · 成本 6 → **总分 5.5**
- 初筛结论 / Screening verdict: **删除（初筛，Jessica 2026-11-01 确认）** — 配置复杂，当前规模用 listmonk+PostHog 足够
