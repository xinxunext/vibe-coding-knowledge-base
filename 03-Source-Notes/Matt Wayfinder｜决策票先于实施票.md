---
title: Matt Wayfinder｜决策票先于实施票
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md
author: Matt Pocock
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14T06:06:40Z'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
---

# Matt Wayfinder｜决策票先于实施票

## 上游可核
[Wayfinder 定义](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md) 把跨会话规划存成母 issue 和决策子 issue：母项只写目标和决策索引；真实细节在子票。用依赖关系划定现在能做的事；会话先认领无阻塞的票。默认回答决策问题，不在这条流程中自动实现。

## 迁移到大项目
先开「谁拥有共享状态」「如何回退旧客户端」「现有行为怎么测」三张决策票。未关的上游票不转实施。两个新会话能否凭同一个索引拿到同一份批准结论，是比提示词长度更好的交接指标。协作工具的认领和冲突仍需自身保证；未实测。见 [[大型工程｜决策、执行和验收三层]]。
