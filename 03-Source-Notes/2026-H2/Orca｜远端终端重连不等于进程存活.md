---
title: Orca｜远端终端重连不等于进程存活
source: Orca 官方
source_id: W04
original_url: https://github.com/stablyai/orca/releases/tag/v1.4.173
author: Orca 官方
published_at: '2026-08-05'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
---

# Orca｜远端终端重连不等于进程存活

[原始证据](https://github.com/stablyai/orca/releases/tag/v1.4.173)

官方标签把 SSH/远端服务可靠性归纳为重新附着、活性判断、重连后工作界面和超时/清理等不同环节。验收用四栏记录主机进程活着、代理可达、UI 恢复、任务工件仍可用。不要在只有 UI 断线时启动第二份写入任务。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
