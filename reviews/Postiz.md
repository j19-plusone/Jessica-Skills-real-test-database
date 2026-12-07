# Postiz
- Repo: https://github.com/gitroomhq/postiz-app · ⭐ 40.4k（2026-11-01）· License: AGPL-3.0
- 功能 / What: 社媒排程 28+ 平台
- 状态 / Status: **测试中 · Day 35 (2026-12-06) / Testing · Day 35**

## 测试检查点 / Test checkpoints（仅客观数据 / objective data only）
| Day | 日期 Date | 部署状态 Deploy | 关键指标 Metrics | 成本 Cost | 故障 Incidents |
|---|---|---|---|---|---|
| D7 | 2026-11-08 | 自建未启动 / self-hosted not running（需 Docker+PostgreSQL+Redis；无 Docker，PostgreSQL :5432 无响应）。已安装的 Postiz 连接器未授权（needsAuth，可用工具 0） | 排程发送数：0 / scheduled posts: 0 | $0 | 无运行故障 / no runtime incidents |
| D14 | 2026-11-15 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-16); no contemporaneous record | — | — | — |
| D21 | 2026-11-22 | 自建未启动 / self-hosted not running（需 Docker+PostgreSQL+Redis；无 docker CLI，无相关容器在运行，PostgreSQL :5432 无响应）。已安装的 Postiz 连接器未授权（needsAuth，可用工具 0） | 排程发送数：0 / scheduled posts: 0 | $0 | 无运行故障 / no runtime incidents |
| D28 | 2026-11-29 | 例程未完成，无同期记录 / scheduled run did not complete (2026-11-30); no contemporaneous record | — | — | — |
| D35 | 2026-12-06 | 自建未启动 / self-hosted not running（需 Docker+PostgreSQL+Redis；无 docker CLI，无相关容器在运行，PostgreSQL :5432 无响应）。已安装的 Postiz 连接器未授权（needsAuth，可用工具 0） | 排程发送数：0 / scheduled posts: 0 | $0 | 无运行故障 / no runtime incidents |
| D42 | | | | | |

> 测试期间不写意见；最终评分与结论在测试结束后填写。 No opinions during testing; final scores and verdict after the test ends.

## 最终评分 / Final verdict
_待测试结束 / After test ends_

## 初步筛选（非最终评分）/ Initial screening (not final)
- 测试级别 / Test level: **仅评审**
- 过程与结果 / Process & result: 需 Docker+PostgreSQL+Redis，本机不具备，未启动
- 评分 / Scores: 效果 8 · 价值 8 · 易用 5 · 成本 7 → **总分 7.0**
- 初筛结论 / Screening verdict: **保留（初筛，Jessica 2026-11-01 确认）** — 多平台排程；领英仍由单一负责 Bot 发布
