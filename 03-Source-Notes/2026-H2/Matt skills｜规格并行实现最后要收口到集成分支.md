---
title: Matt skills｜规格并行实现最后要收口到集成分支
source: Matt Pocock GitHub
source_id: W03
original_url: https://github.com/mattpocock/skills/blob/main/skills/engineering/implement-spec/SKILL.md
author: Matt Pocock
published_at: '2026-09-24'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: dated-version-plus-current-source
public_reproduction: mit-offline-original-and-translation
---

# Matt skills｜规格并行实现最后要收口到集成分支

## 英文原稿与中文译文

- [英文离线稿](../Offline/matt-implement-spec-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](../Offline/matt-implement-spec-zh.md)：非官方，供参考。

## 中文解读

并行的是独立工单，版本与验收的收口点只有一个。Agent 要共享工件与基线，不需要共享整段会话。

## 中文要点

- **先问什么能开工**：用依赖图描述工单；数据契约未冻结前，后续迁移不能因为队列排到它就启动。解除阻塞才加入可领取前沿。
- **用独立 worktree 保持工作面**：每票有新上下文和独立分支，并确认基于集成分支；工单、规格、研究笔记用引用传递。不同 Worker 不应相互覆盖同一工作目录。
- **完成还需跟上最新基线**：Worker 把集成分支新进度合入自身分支再报完成，合并方核查冲突和行为；不是只交一条“测试已绿”。
- **草稿 PR 负责可见性**：首次合入后开草稿 PR 并保留结单引用；最终对集成差异做一次整体验收，评审问题用独立上下文修复。
- **清理与发布分开**：关工单、撤 worktree 与上线是不同动作；发布前还要走真实环境门槛。实施 Agent 不从能写分支推导出部署权限。

## 应用示例

**应用例（自拟）**：升级订单号时先定旧单查询兼容契约，再并行改界面和导入器；在集成分支同跑旧查询、异常导入和新单生成测试。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。
