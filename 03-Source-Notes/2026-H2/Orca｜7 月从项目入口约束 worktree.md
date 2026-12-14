---
title: Orca｜7 月从项目入口约束 worktree
source: Orca 官方
source_id: W04
original_url: https://github.com/stablyai/orca/releases/tag/v1.4.156-rc.1
author: Orca 官方
published_at: '2026-07-25'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
---

# Orca｜7 月从项目入口约束 worktree

[原始证据](https://github.com/stablyai/orca/releases/tag/v1.4.156-rc.1)

候选版本公开记录支持项目级 .worktreeinclude 的字面路径，控制要复制到新工作树的被忽略文件。这是 RC 版本证据，不等于每个平台已发布。把项目绑定、实际工作路径和本机配置注入分开验证；对只读路由测试只用虚构配置，不把凭据复制进每个 Worker。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
