---
title: OpenAI · Harness engineering
source: OpenAI
original_url: https://openai.com/index/harness-engineering/
source_urls:
- https://openai.com/index/harness-engineering/
- https://openai.com/zh-Hans-CN/index/harness-engineering/
author: OpenAI
published_at: '2026-02-11'
collected_at: '2026-12-11T03:36:01Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- vibe-coding
- large-projects
verification_status: primary-source-checked
public_reproduction: link-only
official_translation_url: https://openai.com/zh-Hans-CN/index/harness-engineering/
---

# OpenAI · Harness engineering

## 英文原稿与中文译文

- **英文原稿：** [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)（Ryan Lopopolo）。
- **中文译文：** [OpenAI 官方简体中文版](https://openai.com/zh-Hans-CN/index/harness-engineering/)。本页不转载英文或中文全文；以下为原创中文解读。

## 中文解读

真正要交付的是让 Agent 能独立确认自己做对了的工程环境。相比追加提示词，先问：规则在哪、会不会过时、不符合时哪道检查能指出问题？

- 先定位缺的能力。如果 Agent 不知道用哪个规范，补版本入口；如果能找到规范但没法运行页面，补可重复的启动与测试，而不是继续要求它更认真。
- 仓库内把导航和事实拆开。短 `AGENTS.md` 用来指路，架构、产品规则和计划分别存放。复杂变更需要可交接的进度与决策记录，别只留在会话里。
- 让 Agent 可以观察运行结果。启动实例、定位界面状态、查询日志和指标都应有清晰入口；这样开发者可以复查同一条反馈链。
- 对依赖方向、数据边界或不允许的跨层调用做自动检查。报错要指出改在哪里，而不只写违规；涉及产品取舍的判断仍由人决定。
- 把质量退化当作需要持续清理的问题。定期查失效链接或重复模式，提出小改动；不要将清理任务与用户功能一起变成不可审的大改。

## 落地例子

给一个订单服务建立试点：导航文件指向订单状态机与契约测试；提交 PR 时附上取消订单的结构化测试结果。故意加入一条从 UI 直达持久层的调用，确认依赖检查会失败并指出正确入口。

## 核验边界

原文是从空仓开始的单个内部 Beta 项目；作者关于用时的估计没有独立对照，不代表老系统能照搬。本文未复跑其工程。

「2026-12-11 大型工程信源补充」 · 「主题地图」
