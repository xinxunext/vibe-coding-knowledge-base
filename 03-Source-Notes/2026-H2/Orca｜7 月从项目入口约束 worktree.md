---
title: Orca｜7 月从项目入口约束 worktree
source: Orca 官方
source_id: W04
original_url: https://github.com/stablyai/orca/releases/tag/v1.4.156-rc.1
author: Orca 官方
published_at: '2026-07-25'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- history-backfill
- agent-architecture
verification_status: release-primary
public_reproduction: link-and-original-summary
---

# Orca｜7 月从项目入口约束 worktree

## 英文原稿与中文译文

- **英文原稿：** [发布者原文](https://github.com/stablyai/orca/releases/tag/v1.4.156-rc.1)。
- **中文译文：** 未核实 GitHub Release 说明文字有单独再发布授权；不把源代码许可证自动套给发布页文字。 本库提供原创中文要点，不收录全文或逐段译文。

## 详细中文笔记

- **这是一种复制清单，不是整个 checkout 的同步器。** v1.4.156-rc.1 记录了项目级 `.worktreeinclude` 支持，用字面路径选择要复制进新 worktree 的 Git 忽略文件。
- **字面路径不是通配承诺。** 这条历史证据能支持检查精确列出的路径，不能单凭标题判定 glob、变量插值、同名文件覆盖或优先级行为。
- **把三个问题分开验收。** 项目是否选对、运行目录是否是目标 worktree、被忽略的本机配置是否按清单复制，应各自有证据。Agent 告知「找对项目」不等于其进程已在预期路径启动。
- **Git ignore 不负责保密。** 被忽略的文件依旧可能被复制；因此测试清单不要列真实凭据，先验证能复制一份必须的无密配置，同时不会带入未列出的文件。这个设计建议与功能说明不是一回事。
- **这是有标记的候选版。** 发行页明确为 Pre-release。核对现用平台行为时，应重新查看[现行配置文档](https://orca.dev/docs/model/orca-yaml)或在实际客户端验收，不能把这一条 RC 当作所有平台的发布证据。

**例子（建议验收，不是实测）：** 在临时仓库把 `demo.local.json` 和 `private-placeholder.txt` 都设为 Git 忽略，仅在项目清单列前者。新建测试 worktree 后核对实际路径，并检查前者的虚构测试数据存在、后者不在新目录。原 checkout 保持不变。

**核验边界：** 核对了候选版 Release 对项目级复制能力的记录，未实测继承、覆盖、远程或 Windows 行为。

关联：「半年回溯｜工程架构与自媒体」
