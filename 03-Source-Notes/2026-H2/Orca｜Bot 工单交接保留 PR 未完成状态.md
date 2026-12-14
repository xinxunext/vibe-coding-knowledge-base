---
title: Orca｜Bot 工单交接保留 PR 未完成状态
source: Orca 官方
source_id: W04
original_url: https://orca.dev/changelog/1-4-291
author: Orca 官方
published_at: '2026-12-05'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
public_reproduction: link-and-original-summary
---

# Orca｜Bot 工单交接保留 PR 未完成状态

## 英文原稿与中文译文

- **英文原稿：** [发布者原文](https://orca.dev/changelog/1-4-291)。
- **中文译文：** 官网页脚保留权利，未核实这条发布说明有允许公开再发布与完整翻译的单独授权。 本库提供原创中文要点，不收录全文或逐段译文。

## 详细中文笔记

- **转派的是工单。** v1.4.291 支持把 Bot 工单转给另一 Bot 或自己。把它理解为责任转移，不要据此推断执行中的 Worker 被终止或在别的机器上重跑。
- **状态不能因转派而提前关闭。** 发布说明明确写到：关联 PR 或 Worker 仍活跃时继续保持工单打开。工单打开也不意味着 Worker 一定还在跑，可能在等 PR。
- **可见性不是状态。** Home Chat 会折叠后台更新；需要确认时看工单详情和实际工件，不能用首页没动静推断已完成。
- **把配置绑到单次任务。** 同版说明中，排队消息保留排队时选取的 Agent 和选项。流水账宜另记责任人、执行者、PR 编号、CI 与上线回执，避免用新责任人的当前默认值解释旧消息。
- **同机限制单独核对。** [当前 Bot 快速入门](https://orca.dev/docs/bots#reassign-an-item) 将转派给另一 Bot 限定在同一主机；转给自己不会唤醒 Bot。不要把工单转派和跨机群组 @ 提及当成同一功能。

**例子（建议验收，不是实测）：** 测试工单由 UI Bot 转给审查 Bot，关联测试 PR #42 仍待 CI。期望责任人更新，PR 链接和未完成状态仍在；CI 通过后再核对真正合并及部署 SHA，不能靠转派回执上线。

**核验边界：** 已核对发布说明和当前快速入门，未在客户端实测工单、审批或 CI。

关联：「半年回溯｜工程架构与自媒体」
