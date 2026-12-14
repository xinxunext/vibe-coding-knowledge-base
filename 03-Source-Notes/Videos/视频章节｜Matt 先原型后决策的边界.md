---
title: 视频章节｜Matt 先原型后决策的边界
source: Matt Pocock YouTube
source_id: W02
original_url: https://www.youtube.com/watch?v=n0VhIVtviC0
author: Matt Pocock
published_at: '2026-07-23'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- history-backfill
- creator-ops
verification_status: creator-description-checked
public_reproduction: link-only
---

# 视频章节｜Matt 先原型后决策的边界

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=n0VhIVtviC0)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核到作者公开说明或章节，未核到视频字幕；下面仅列出回看索引。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。

## 回看索引与证据范围

- 2:55｜Wayfinder 原型
- 3:57｜搜索栏；6:15｜迭代
- 8:00｜从原型到生产；8:53｜非前端原型

## 学习要点（我的提炼，不是字幕）

- 给原型定义一个待决问题，选择最低成本的工件得到切实反馈，结束时把决定写入规格。原型验证行为假设，不证明并发、权限、运维或真实设备满足要求。

## 独立实操例子（非视频案例）

- 扫码页先以合成数据验证重复扫提示；若现场物理扫码可靠性仍未知，再上两台真机验证。数据清单导入也可先写 CLI 原型，用重复编号和格式错误检验拒绝策略。

## 关联阅读

- [[Matt skills｜先原型与决策，再确定实现范围]]
- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **先指定单一未知数**：一个原型解决一个分歧，例如“撤回后是否保留草稿”。把延迟、权限和视觉风格都塞进去反而看不清。
- **保留对照方案与决定**：用同一组测试路径比较两种原型，记录为什么选 A、不选 B；实施任务只接收被确认的行为。
- **标注不可推断项**：原型演示能看见结果，不证明失败处理、数据安全或真实用户已经通过验收。
