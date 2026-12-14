---
title: Gemini ADK｜编排权与最小状态
source: Google Gemini 官方
original_url: https://developers.googleblog.com/en/why-we-built-adk-20/
author: Google Developers Blog
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
public_reproduction: link-and-original-notes-only
---

# Gemini ADK｜编排权与最小状态

## 英文原稿与中文译文

- 英文原稿：[Why we built ADK 2.0（2026-07-01）](https://developers.googleblog.com/en/why-we-built-adk-20/)。
- 公开版不收录英文全文或中文全文译文。Google 开发者文档的 [站点政策](https://developers.google.com/terms/site-policies) 要求查看具体页面的许可声明；未在这篇开发者博客确认许可。下文是中文原创解读。

## 中文解读

ADK 2.0 的退款示例展示了如何把模型放进工作流而不是让模型负责整套工作流。它适合用来讨论谁有权推动业务动作，以及每一步需要知道多少。

## 详细笔记

- **路径交给流程。** 已确定的业务顺序由工作流规定，代码负责分支、失败和恢复。模型只读懂投诉等非结构化信息，或起草确认内容。
- **确定的图不代表确定的判断。** 官方示例仍用模型判断政策例外。生产实现应检查输出格式、证据是否齐全，并让无法判定的事项回到人工，而不是用关键词当作授权。
- **节点按需读取。** 草稿 Agent 只需结果和允许引用的来源，不必读整段工单、退款接口响应和聊天记录。需要回溯时按来源 ID 查询。
- **恢复与幂等是独立要求。** 单独保存待审状态、流程版本和已执行动作的唯一键。同一审批重新送达，不应再次触发退款或发布。
- **量化结果需要另测。** 官方报告来自特定 Gemini 模型和模拟 API 的示例，说明减少模型路由调用有潜力，不代表实际项目一定获得同等节省。

## 应用例子（合成）

假设素材审核输出 `source_ids`、`draft_version`、`review_status`。没有可验证证据进入 `needs_evidence`；版本号不匹配的旧批准不得驱动发布；重复批准只返回原发布回执。先用三份合成夹具核对状态迁移。

## 核验边界

已阅读官方原文。未运行 ADK、未调用真实退款或发布接口。见 [[自媒体内容工厂｜素材、证据与发布闸门]]。
