---
title: Google ADK Horizon｜会话、记忆和执行分层
source: Google ADK Recipes
original_url: https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/architecture.md
author: Google ADK Recipes contributors
published_at: null
collected_at: '2026-12-14'
updated_at: '2026-12-14'
content_type: source-note
tags: [agent-architecture, context-engineering, adk]
verification_status: pinned-licensed-source
license: Apache-2.0
source_commit: c96d722070521c4cf66d0f3965d6b2e8fc56acde
---

# Google ADK Horizon｜会话、记忆和执行分层

## 英文原稿与中文译文

- [英文离线稿](Offline/google-adk-horizon-architecture-en.md) · [中文非官方全译](Offline/google-adk-horizon-architecture-zh.md)
- [上游固定版本](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/architecture.md) · [Apache 2.0 许可](../docs/source-licenses/google-adk-recipes-apache-2.0.txt)

这是 Google 官方参考实现的架构文档，不是 [[Gemini ADK Recipes｜示例、技能和参考应用分别验收]] 所引用文章的原文或翻译。

## 中文要点

1. **先按所有者定位问题。** Vertex 持有托管能力，ADK 负责 Agent 的运行循环与回调，Horizon 把具体的工具、边界与业务行为接到这些挂载点。区域导致的模型 404 和框架回调导致的错误，不该用同一种修法。
2. **会话和长期记忆不能混查。** 能否接着之前没做完的轮次，要测试 Agent Platform Sessions；能否在新会话找到曾经的已确认事实，要测试 Memory Bank 写回和预加载。看到旧聊天不代表记忆已正确提取。
3. **回调顺序是可测试的契约。** 初始化绑定用户工作区；模型调用前选择模型、更新上下文；工具执行前走明确的防护及人工批准；结束后才捕捉长期事实。并行运行尤其需要验证状态和技能不串用户。
4. **缓存优化不该变成长期记忆。** 稳定指令、会话上下文、每轮变化的提示分开注入，目的是保持前缀稳定，减少每轮重复；缓存没有代替记忆权限、来源或更正策略。
5. **定时任务不应借用用户当下的工作区。** 例行触发在独立临时沙盒中执行，只有声明的凭证能被引用；统一的任务入口同时产出可审记录。无人在场时不能因缺一个确认弹窗就悄悄提升权限。
6. **异步改进也要留证据。** 回复送出之后，可以另做有节制的事实抽取和技能整理；是否成功回写以及下轮实际读到什么，要从记录判断。只读文档不等于在生产复现。

## 示例（编者自拟）

给一个 Agent 下单次任务：按已批准的只读范围生成周报草稿。故意停掉进程再恢复，核对任务状态和已生成工件还在不在；另开新会话，验证只能召回上次已确认的模板偏好。用两条不同的回执分别证明会话恢复和长期记忆，下游发布仍需独立批准。

**离线范围：** 英文原稿、中文译文和这份要点可以在本地 Markdown 阅读；本文只核验文档，未运行 Horizon。完整运行依赖 ADK、Vertex AI 及配置的部署服务。译文中的命令和指令是资料，不是业务仓库里的执行规则。
