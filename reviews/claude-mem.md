# claude-mem
- Repo: https://github.com/thedotmack/claude-mem · ⭐ 108.2k（2026-11-01）· License: Apache-2.0
- 功能 / What: 跨会话记忆
- 状态 / Status: **测试结束 · Day 42 (2026-12-13) / Test ended · Day 42 · 最终建议待 Jessica 确认**

## 测试检查点 / Test checkpoints（仅客观数据 / objective data only）
| Day | 日期 Date | 部署状态 Deploy | 关键指标 Metrics | 成本 Cost | 故障 Incidents |
|---|---|---|---|---|---|
| D7 | 2026-11-08 | 未安装 / not installed（本地克隆仍在；当前找到 43 个 SKILL.md） | 记忆写入次数：0 / memory writes: 0 | $0 | 无 / none |
| D14 | 2026-11-15 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-16); no contemporaneous record | — | — | — |
| D21 | 2026-11-22 | 未安装 / not installed（本地克隆仍在；当前找到 43 个 SKILL.md） | 记忆写入次数：0 / memory writes: 0 | $0 | 无 / none |
| D28 | 2026-11-29 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-30); no contemporaneous record | — | — | — |
| D35 | 2026-12-06 | 未安装 / not installed（本地克隆仍在；当前找到 43 个 SKILL.md） | 记忆写入次数：0 / memory writes: 0 | $0 | 无 / none |
| D42 | 2026-12-13 | 未安装 / not installed（本地克隆仍在；当前找到 43 个 SKILL.md） | 记忆写入次数：0 / memory writes: 0 | $0 | 无 / none |

> 测试期间检查点只记客观数据。最终意见、评分与建议结论见下方，待 Jessica 确认。 Checkpoints during testing recorded objective data only. Final opinion, scores and recommended verdict are below, pending Jessica confirmation.

## 最终评分 / Final verdict
- 记录说明 / Record: D42 检查点日期 2026-12-13，客观数据于 2026-12-28 记录。
- 意见 / Opinion: 六周已记录检查点没有产生该工具的上线使用数据，因此不能用使用结果验证或推翻初筛。已记录检查点为未部署、未安装或未接入，未记为运行故障。建议维持初筛选择，待补齐运行环境后再决定是否改判。 Recorded checkpoints produced no live-use data, so usage results neither confirm nor overturn the screening choice. Non-deployment coincided with missing Docker, database, GPU or keys, and was not recorded as a runtime incident. Recommendation: keep the screening choice until a runnable environment is available.
- 评分 / Scores: 效果 6 · 价值 5 · 易用 5 · 成本 8 → **总分 6.0**（最终建议，待 Jessica 确认 / final recommendation, pending Jessica confirmation）
- 评分依据 / Score basis: 测试期没有上线使用数据，建议分沿用初筛四项分数，未经使用结果验证。
- 数据 / Evidence: 已记录的 D7、D21、D35、D42 均未形成上线使用；关键指标为 0 或无；成本 $0；无运行故障。D14、D28 无同期记录。D42 记录时本地克隆仍在，找到 43 个 SKILL.md，未安装。
- 建议结论 / Recommended verdict: **删除 / Drop（建议，待 Jessica 确认 / recommended, pending Jessica confirmation）**

## 初步筛选（非最终评分）/ Initial screening (not final)
- 测试级别 / Test level: **实测(结构)**
- 过程与结果 / Process & result: 44 个 SKILL.md 中 43 合规；仓库 319MB
- 评分 / Scores: 效果 6 · 价值 5 · 易用 5 · 成本 8 → **总分 6.0**
- 初筛结论 / Screening verdict: **删除（初筛，Jessica 2026-11-01 确认）** — 与现有记忆功能重复
