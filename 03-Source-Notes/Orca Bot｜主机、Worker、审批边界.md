---
title: Orca Bot｜主机、Worker、审批边界
source: Orca 官方
original_url: https://orca.dev/docs/bots
author: Orca 官方
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14T06:06:40Z'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
---

# Orca Bot｜主机、Worker、审批边界

[官方 Bot 文档](https://orca.dev/docs/bots)：Bot 固定运行在所选电脑，代码修改可交给独立 worktree 的 Worker。设备是否在线清醒影响任务能否启动；Bot 的消息入口和真正执行的主机是两件事。[安全文档](https://orca.dev/docs/bots/security) 区分强制约束与模型规则；Look around 只读，请求他人可用 Bot 不意味着请求人持有独立权限。

验证建议：对一个虚构任务先记录接收时间、实际启动时间、主机、模型、worktree 和审批状态，再核对回执 SHA。事后分别看「Worker 自报完成」「PR 出现」「可合并」「线上已部署」。未改 Orca 设置或执行实测。
