---
title: OpenAI｜GPT-6 Astra 的技能描述先去冲突再加规则
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra
author: OpenAI 官方
published_at: '2026-09-11'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
public_reproduction: link-only
official_translation_url: https://developers.openai.com/zh-Hans/blog/rethinking-skills-and-prompts-for-gpt-6-astra
---

# OpenAI｜GPT-6 Astra 的技能描述先去冲突再加规则

## 英文原稿与中文译文

- **英文原稿：** [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)（Eric Provencher）。
- **中文译文：** [OpenAI 官方简体中文版](https://developers.openai.com/zh-Hans/blog/rethinking-skills-and-prompts-for-gpt-6-astra)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

删掉无法帮助路由的文字，保留能帮 Agent 在这一刻选择正确资料或动作的边界。

- 把所有技能当一张候选目录看：名字和描述要短、有区分度。太多或太长可能导致描述被缩短，重叠触发条件会争抢同一个请求。
- 常驻 `AGENTS.md` 说长期约束和查找入口，技能说专项工作流，任务提示说这次目标与验收。不要三处重复同一流程。
- 将读取规则与变更类型绑定：改表结构才读数据规范，准备发布才读发布规范；修错别字无需读齐整套项目文档。
- 把允许做什么写具体，如可以在无生产连接的夹具库跑受影响的测试；对真实外写与发布继续保留审批。
- 用成功、含混和不触发案例一起评估。记录实际加载、是否用对证据和任务结果，避免把提示变短视为成功本身。

## 落地例子

用同一个合成项目跑三条请求：改按钮字号、改扫码权限、修错别字。预期只有首条加载样式技能；第二条找权限契约，第三条不加载设计工作流。再用旧描述重跑对照。

## 核验边界

原文针对特定模型与版本。未在真实项目测触发效果，不能据此取消权限保障或业务验收。

关联：「半年回溯｜工程架构与自媒体」
