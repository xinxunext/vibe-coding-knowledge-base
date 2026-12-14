---
title: Orca｜Bot 工单交接保留 PR 未完成状态
source: Orca 官方
source_id: W04
original_url: https://orca.dev/changelog/1-4-291
author: Orca 官方
published_at: '2026-12-05'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
---

# Orca｜Bot 工单交接保留 PR 未完成状态

[原始证据](https://orca.dev/changelog/1-4-291)

官方记录工单可转给另一 Bot 或自己；关联 PR 或 Worker 仍活跃时保持工单打开。业务看板应保留责任人、执行者、PR、实际发布四个字段。转派成功不等于已有 CI 回执；正式写权限仍按项目和主机核实。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
