---
title: OpenAI｜Codex app-server 与业务审批职责拆分
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/codex-as-a-platform
author: OpenAI 官方
published_at: '2026-08-19'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
official_translation_url: https://developers.openai.com/zh-Hans/blog/codex-as-a-platform
---

# OpenAI｜Codex app-server 与业务审批职责拆分

## 英文原稿与中文译文

- **英文原稿：** [Codex as a platform: build on the open agent harness](https://developers.openai.com/blog/codex-as-a-platform)（Nicolas Bonamy、Derrick Choi）。
- **中文译文：** [OpenAI 官方简体中文版](https://developers.openai.com/zh-Hans/blog/codex-as-a-platform)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

复用的是 Agent 如何持续执行和反馈，而不是把业务数据、授权与对用户的解释全交给它。

- 应用拥有界面、业务上下文、权限规则和持久化数据。用户从选中的业务对象进入任务，而非每次重写全量背景。
- App-server 为嵌入式交互提供会话与执行事件。业务状态变更仍以数据库事件或业务工具回执为准。
- 读和写走不同业务工具。把具体对象、动作、影响展示给审批者，审批结果要由业务服务验证，不能只由对话文字决定。
- 选接口先看生命周期：单步非交互可评估 `codex exec`，程序内控制考虑 SDK，有可视进度和长会话的嵌入式界面再看 app-server。
- 工具执行成功后刷新应用视图；拒绝、超时和重复提交也要成为可见状态。

## 落地例子

官方 Relay 使用虚构货运数据，用户选中货单后可比较处置选项，重新预订须经审批。自己的试点可先用合成采购单验证：只读建议不落库、拒批不写入、批准后一次提交并显示回执。

## 核验边界

未安装或运行 Relay。示例是架构演示，不能证明应用的合规、授权或并发保障。

关联：「半年回溯｜工程架构与自媒体」
