---
title: OpenAI｜Codex app-server 与业务审批职责拆分
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/codex-as-a-platform
author: OpenAI 官方
published_at: '2026-08-19'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
---

# OpenAI｜Codex app-server 与业务审批职责拆分

[原始证据](https://developers.openai.com/blog/codex-as-a-platform)

官方协议让客户端管理 thread/turn，收执行事件和审批请求；应用仍拥有业务数据、规则、工具和界面。示例 Relay 在重订货运前需审批。后台非交互、程序内编排、嵌入长会话分别评估 exec、SDK、app-server；本笔记没有安装或运行。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
