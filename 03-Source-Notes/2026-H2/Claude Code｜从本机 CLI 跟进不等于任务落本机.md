---
title: Claude Code｜从本机 CLI 跟进不等于任务落本机
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/claude-code-on-the-web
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

# Claude Code｜从本机 CLI 跟进不等于任务落本机

[原始证据](https://code.claude.com/docs/en/claude-code-on-the-web)

当前文档说明通过登录 CLI 可给已经运行的云会话发补充；这一步不会带本地会话状态。选择运行环境与访问入口要分开，云/本地文件路径和权限不自动相同。用虚拟任务回执核对执行环境、输入和输出，不把接收到消息当恢复了所有工作。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
