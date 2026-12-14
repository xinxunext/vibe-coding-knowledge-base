---
title: Orca｜一次运行的模型和审批不应靠聊天名判断
source: Orca 官方
source_id: W04
original_url: https://orca.dev/changelog/1-4-304
author: Orca 官方
published_at: '2026-12-10'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
---

# Orca｜一次运行的模型和审批不应靠聊天名判断

[原始证据](https://orca.dev/changelog/1-4-304)

这版允许会话切换 Agent、Bot 另设模型/推理力度；切换等待正在进行的回复，保留审批设置。安静侧聊自动收起但保留历史。建议每次有效执行落下 Agent/模型/effort/主机/确认模式/工件，避免用收起的 UI 推断任务已结束。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
