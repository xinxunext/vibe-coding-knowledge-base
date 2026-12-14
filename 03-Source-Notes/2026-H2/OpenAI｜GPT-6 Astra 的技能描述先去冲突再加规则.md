---
title: OpenAI｜GPT-6 Astra 的技能描述先去冲突再加规则
source: OpenAI 官方
source_id: W05
original_url: https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra
author: OpenAI 官方
published_at: '2026-09-11'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14T06:22:38Z'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-primary
---

# OpenAI｜GPT-6 Astra 的技能描述先去冲突再加规则

[原始证据](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)

官方指出技能名称与描述本身占模型上下文，数量与长度过大可能触发截短，重叠描述让路由走错。将常驻规则、任务要求、按需技能分离。试点同一仓库同一验收比较旧/新描述下的实际触发与结果，先验证加载证据再加流程。

**核验边界：** 原始正文已核对，未独立运行；技术建议不等同发布时的所有功能。

关联：「半年回溯｜工程架构与自媒体」
