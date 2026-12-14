---
title: 视频｜Matt Home Repo 的职责是定位而不是吞并业务仓
source: Matt Pocock YouTube
source_id: W02
original_url: https://www.youtube.com/watch?v=hWe-j78vNpc
author: Matt Pocock
published_at: '2026-11-12'
collected_at: '2026-12-14T06:22:38Z'
updated_at: '2026-12-14'
content_type: video-note
tags:
- history-backfill
- creator-ops
verification_status: video-caption-checked
public_reproduction: link-only
---

# 视频｜Matt Home Repo 的职责是定位而不是吞并业务仓

## 英文原稿与中文译文

- **英文原始资料**：[YouTube 原视频](https://www.youtube.com/watch?v=hWe-j78vNpc)。如原页提供 CC 或“显示文字稿”，可在原页查看。
- **收录状态**：已核对公开字幕的部分时间段，不代表逐字核验全片。 未确认全文转载或翻译授权，不收录英文逐字稿或完整译文。以下是中文导读和独立练习，不是译文。

## 回看索引与证据范围

- 2:28–3:29｜Home Repo 存共享技能、约束、wiki 和工具，配置纳入版本控制
- 3:45–4:21｜路由指向独立仓，缺仓才拉取，并发用分立 worktree
- 4:38–5:01｜规模增大后按需呈现相关线索而非给出全量列表

## 学习要点（我的提炼，不是字幕）

- 入口提供定位信息，不替代目标仓的事实。将仓库、目录、规则版本和验收人写入交接；切换执行器时实测其规则发现范围和写权限。

## 独立实操例子（非视频案例）

- 两个产品使用同样的短编号时路由器拒绝猜测；填写产品和版本后，在目标仓独立 worktree 修改指定工件，不能写回 Home Repo。

## 关联阅读

- 「半年回溯｜工程架构与自媒体」

## 可复用的检查清单（编者建议，不是视频陈述）

- **集中索引，不集中秘密**：主仓可以放规则、wiki 路由和工具说明，不把业务数据、所有源码和密钥无限复制到每个项目。
- **把项目路由当契约**：根据项目名/版本和允许目录解析；不唯一时请求澄清，不能凭相似名称选一个修改。
- **实测渐进披露**：把同一工作交给精简索引和全量上下文两种流程，记录找错仓库次数和读到的文件；讲者的经验数字不是外部通用基准。
