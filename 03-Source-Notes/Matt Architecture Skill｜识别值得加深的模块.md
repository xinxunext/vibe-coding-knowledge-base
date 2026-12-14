---
title: Matt Architecture Skill｜识别值得加深的模块
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/improve-codebase-architecture/SKILL.md
author: Matt Pocock
published_at: null
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- vibe-coding
- agent-architecture
verification_status: primary-source-checked
public_reproduction: mit-offline-original-and-translation
---

# Matt Architecture Skill｜识别值得加深的模块

## 英文原稿与中文译文

- [英文离线稿](Offline/matt-architecture-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](Offline/matt-architecture-zh.md)：非官方，供参考。

## 中文解读

优先考虑未来仍会经常改、而且改一处要理解太多文件的地方。候选是可以解释和比较的工程取舍，不应直接变成未经评审的打补丁任务。

## 中文要点

- **用摩擦识别热点**：拿近期提交和实际业务改动定位反复跳转的模块，避免从“文件太多”推导所有模块都要合并。
- **深度看调用者负担**：如果一个模块把调用顺序、异常恢复和状态时点都泄漏给外层，即使代码很多也浅。目标是让更小的接口承受更多稳定行为。
- **删除测试及局部性**：想象删除可疑封装后，复杂度是由清晰模块一次承担，还是分散到许多调用者。如果只转走复杂度，不能把“少一个文件”计为收益。
- **尽量通过接缝测试**：在纯函数层测试算式，在真实接口层测试调用时序和约束。接口测试要捕获以往分散在调用者里的错误。
- **设计取舍另开一步**：报告列涉及文件、证据、改前改后、会受影响的行为和 ADR 冲突。先让负责人选一个，之后才讨论接口方案。

## 应用示例

**应用例（自拟）**：三个界面各自组合保存、回滚和权限判断，导致不同入口对同一异常有不同结果。提议把保存契约加深，先设计外部可观测的回归测试，再决定内部怎么重排。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。

我会要求候选写三栏：调用方改前必须懂什么、改后只需懂什么、哪个外部断言证明旧行为不变。移动目录但调用方仍要理解同样内部规则，不算成功。与 [[大型工程 OpenAI · Harness engineering]] 对照：前者找值得做的重构，后者把选定约束写成执行门禁。未安装、未复现。
