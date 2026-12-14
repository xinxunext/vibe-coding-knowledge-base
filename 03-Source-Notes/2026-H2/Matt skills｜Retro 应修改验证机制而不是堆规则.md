---
title: Matt skills｜Retro 应修改验证机制而不是堆规则
source: Matt Pocock GitHub
source_id: W03
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md
author: Matt Pocock
published_at: '2026-09-15'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-version-plus-current-source
public_reproduction: mit-offline-original-and-translation
---

# Matt skills｜Retro 应修改验证机制而不是堆规则

## 英文原稿与中文译文

- [英文离线稿](../Offline/matt-retro-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](../Offline/matt-retro-zh.md)：非官方，供参考。

## 中文解读

先重建失败链，再决定问题该放在哪一层解决。机械错误应进入可运行的检查；跨文件判断进入评审；导航问题留短指针；权限和信息缺口则改善输入条件。

## 中文要点

- **先找证据**：从一次具体会话的日志、工具回执或失败 diff 找到出错的时间和触发条件。不能只凭 Agent 最后的自述，把配置焦虑误诊成能力不足。
- **检查是否已存在**：在新增 lint/测试前找 package 脚本、CI 与提交前 Hook。已有但未接入，修接线；已接入却不覆盖该行为，再加最小夹具。
- **把规则放在能执行的一层**：禁止调用某固定 API 由 lint 精确拦截；跨文件是否遵循领域命名交给 review。全局规则只保留必须处处生效的导航和约束。
- **工具和信息成本也算**：记录最贵或最频繁的调用是否可通过索引、短查询和只读日志替代。只授予缺失的信息，不为省调用扩大写权限。
- **让建议可回测**：按严重性列候选，明确下一次任务以前后什么信号判断有效。机械错误至少应出现一次挡住错误、一次放过正确行为。

## 应用示例

**应用例（自拟）**：三次 Agent 把领域判断写在 UI 层。不要追加三条全局禁令：先给旧错误造一个 linter 夹具；另外把“何时复用后端校验”写进评审标准，用下一份相似 PR 回测。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。
