---
title: Matt Wayfinder｜决策票先于实施票
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md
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

# Matt Wayfinder｜决策票先于实施票

## 英文原稿与中文译文

- [英文离线稿](Offline/matt-wayfinder-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](Offline/matt-wayfinder-zh.md)：非官方，供参考。

## 中文解读

大型任务卡住有时不是人手不够，而是尚未决定到底要做什么。Wayfinder 先找出决定的先后关系，让人和 Agent 只处理当前能解决的问题。

## 中文要点

- **目的地写验收状态**：用能判断是否抵达的结果描述目标，不把澄清、原型和实现混作一个“完成”。
- **地图只索引、票装细节**：一张地图给全局局面；每项决定只落在一处。人读标题而不是一串裸工单号；上下文通过链接访问。
- **未知要分流**：尚不能准确表述的留在“尚未具体化”；确定不做的显式排除；能在一次会话裁决的问题才升成决策票。
- **票型决定参与者**：外部事实可交 Agent 独立研究，影响操作方式的原型要人参与，操作权不足的任务给清单。提前认领可避免并行重复劳动。
- **结论解锁下一组题**：结票记录答案、原型或权威证据，更新依赖和地图；路线清楚时交给规格与实施，不把所有票自动改成开发工单。

## 应用示例

**应用例（自拟）**：为旧 ERP 增加离线报工。先决定断网期间哪类信息可写，再原型测冲突是否看得懂；“如何做双端冲突测试”在写权限未决定前保持阻塞。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。

先开「谁拥有共享状态」「如何回退旧客户端」「现有行为怎么测」三张决策票。未关的上游票不转实施。两个新会话能否凭同一个索引拿到同一份批准结论，是比提示词长度更好的交接指标。协作工具的认领和冲突仍需自身保证；未实测。见 [[大型工程｜决策、执行和验收三层]]。
