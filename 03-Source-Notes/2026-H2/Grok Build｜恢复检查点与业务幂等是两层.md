---
title: Grok Build｜恢复检查点与业务幂等是两层
source: Grok 官方
source_id: W06
original_url: https://docs.grok.com/build/agents-window/sdk/changelog
author: Grok 官方
published_at: '2026-12-03'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
---

# Grok Build｜恢复检查点与业务幂等是两层

[原始证据](https://docs.grok.com/build/agents-window/sdk/changelog)

发布记录写明当地执行副作用工具前保存该步检查点，内建工具续接复用原结果；还区分部分续接能力适用范围。应用自己的发布、外部写入仍用业务幂等键和读取结果核对，不能把 SDK 检查点宣传成所有外部工具的 exactly-once 保证。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
