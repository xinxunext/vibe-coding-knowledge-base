---
title: Matt skills｜先原型与决策，再确定实现范围
source: Matt Pocock GitHub
source_id: W03
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/prototype/SKILL.md
author: Matt Pocock
published_at: '2026-07-10'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-version-plus-current-source
public_reproduction: mit-offline-original-and-translation
---

# Matt skills｜先原型与决策，再确定实现范围

## 英文原稿与中文译文

- [英文离线稿](../Offline/matt-prototype-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](../Offline/matt-prototype-zh.md)：非官方，供参考。

## 中文解读

决定原型形态的是一个具体未知数，而不是“我们下一步应该做原型”的流程规定。原型要足以把这个未知数看清，结论才值得成为实施输入。

## 中文要点

- **先写一句决策题**：规则或状态模型是否站得住，和布局、导航是否顺手，需要不同的原型。真有歧义又无法问人，先留下选择假设。
- **隔离生命周期**：原型贴近实际模块以便理解上下文，但命名醒目，采用现有路由约定，完成后留在临时分支。不要把演示入口混进正式导航。
- **可起、可见、可扔**：一个启动入口；默认内存状态；每次动作显示相关状态。只有未知数确实是持久化才用临时存储。
- **别把原型当验收工具**：演示的最小错误处理、缺少测试和不抽象是速度取舍，不能成为生产实现的理由，更不能据此声称端到端验收通过。
- **留下决定和反例**：实施票带上问题、当时的判断和临时分支，说明原型证实了哪些行为、哪些没验证。正式代码重建契约与测试。

## 应用示例

**应用例（自拟）**：先验证工单能否“撤回并继续编辑”。让纯 HTML 打印状态迁移；验证撤回不会覆盖他人新版本后，用正式接口实现冲突检测，不部署演示。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。
