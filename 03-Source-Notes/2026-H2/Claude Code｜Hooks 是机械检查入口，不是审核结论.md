---
title: Claude Code｜Hooks 是机械检查入口，不是审核结论
source: Anthropic Claude 官方
source_id: W07
original_url: https://code.claude.com/docs/en/hooks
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

# Claude Code｜Hooks 是机械检查入口，不是审核结论

[原始证据](https://code.claude.com/docs/en/hooks)

当前文档区分工具执行前后等生命周期位置，PreToolUse 可阻断。适合把“是否有固定试验输入/是否在目标路径”“是否附验收工件”做固定规则；质量判断仍需测试与独立评审。笔记未验证环境或运行 Hook。

**核验边界：** 当前可核官方文档，不推断最初发布日期，不计为已发表的半年历史条目。

关联：「半年回溯｜工程架构与自媒体」
