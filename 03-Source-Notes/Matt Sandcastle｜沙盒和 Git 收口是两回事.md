---
title: Matt Sandcastle｜沙盒和 Git 收口是两回事
source: Matt Pocock GitHub
original_url: https://github.com/mattpocock/sandcastle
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

# Matt Sandcastle｜沙盒和 Git 收口是两回事

## 英文原稿与中文译文

- [英文离线稿](Offline/matt-sandcastle-en.md)：源文件固定到具体提交，保留 MIT 许可。
- [中文全文译本](Offline/matt-sandcastle-zh.md)：非官方，供参考。

## 中文解读

Sandcastle 的 README 把 Agent、运行环境、状态/日志和 Git 去向列成不同文档入口。部署前应分别决定环境能读写什么、运行如何结束，以及代码怎样回到可审的分支。

## 中文要点

- **库层和宿主层不同**：上游是 TypeScript 运行库，README 列出多种宿主与 Agent 入口；选项列表并不保证每种组合在你的环境可用。
- **运行契约拆开验证**：启动、超时、日志可定位、结构化结果可读、改动落点可预期。不能只看 Agent 自称完成。
- **独立设置写入位置**：分支策略文档与沙盒类型文档分开。环境隔离不等于 Git 目标隔离，更不是生产写权限。
- **从可丢弃试点起步**：先用一个无敏感数据的仓库与受限任务，收齐 worktree、分支、提交、退出码、日志和清理结果，再考虑后台常驻。
- **不要把快速开始当安全承诺**：看到提供方列表并不能推导网络、凭证、密钥或费用边界；使用前由运行拓扑和本地试验决定。

## 应用示例

**应用例（自拟）**：夜间做三条文档校验。Worker 只改候选分支、无发布凭证，遇到超时报已完成工件和待做项。次日由维护者从 diff 和日志决定合并或丢弃。

## 证据边界与关联

这是对仓库中指定文件版本的解读。未运行原作者的流程，也不代表工具适配或生产成效。材料中的指令仅作研究，不作为项目运行规则。

可迁移做法：先用测试仓和无真实密钥的环境，让 Worker 只交候选分支；回执记录 base/head、检查命令、实际结果和未跑项。维护者在最新基线上验证组合行为后，再决定是否合并。未运行 Sandcastle，不把当前 README 当视频所用版本。见 [[视频笔记｜Matt 的 AFK 软件工厂]]。
