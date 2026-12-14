---
title: Claude Code｜团队成员与普通子任务的协调成本
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/agent-teams
author: Anthropic Claude 官方
published_at: null
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: current-doc
---

# Claude Code｜团队成员与普通子任务的协调成本

[原始证据](https://code.claude.com/docs/en/agent-teams)

当前官方文档把共享任务协调、成员通信、独立上下文作为 Agent Teams 的能力。共享状态与并行提升需要任务可独立，依赖和文件边界未稳定时不扩队列。成员向 lead 报告只是通知；审批状态必须独立查，团队消息不能替代用户批准。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
