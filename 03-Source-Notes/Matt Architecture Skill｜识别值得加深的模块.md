---
title: Matt Architecture Skill｜识别值得加深的模块
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md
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

# Matt Architecture Skill｜识别值得加深的模块

[上游 Skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md) 先查架构摩擦、给改造候选，再选一项深挖；不要全仓照着报告改。目标是让更有意义的接口封装复杂规则，测试从边界验证，而非增加一层转发。
 
我会要求候选写三栏：调用方改前必须懂什么、改后只需懂什么、哪个外部断言证明旧行为不变。移动目录但调用方仍要理解同样内部规则，不算成功。与 [[大型工程 OpenAI · Harness engineering]] 对照：前者找值得做的重构，后者把选定约束写成执行门禁。未安装、未复现。
