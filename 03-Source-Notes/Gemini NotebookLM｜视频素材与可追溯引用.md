---
title: Gemini NotebookLM｜视频素材与可追溯引用
source: Google Gemini 官方
original_url: https://blog.google/innovation-and-ai/products/notebooklm-audio-video-sources/
author: Raiza Martin
published_at: '2024-09-26'
collected_at: '2026-12-14T06:06:40Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- creator-ops
- source-grounding
verification_status: primary-source-checked
public_reproduction: link-and-original-notes-only
---

# Gemini NotebookLM｜视频素材与可追溯引用

## 英文原稿与中文译文

- 英文原稿：[NotebookLM adds audio and YouTube support, plus easier sharing of Audio Overviews](https://blog.google/innovation-and-ai/products/notebooklm-audio-video-sources/)。
- 公开版不收录英文全文或中文全文译文。未在原文页面确认允许公开全文转载及翻译的授权。下文是中文原创解读。

## 中文解读

来源导入让视频和音频进入检索，但可打开引用只是第一步。真正可复核的素材卡还需要知道引用指向的是字幕、音轨，还是画面。

## 详细笔记

- **入口能力有原始范围。** 2024 年公告新增公开 YouTube URL 与音频文件；不要从 URL 支持推断任何视频平台、私密链接或无字幕视频都可用。
- **引用落在转录而非画面。** 工具给出的内联引用可定位文本；演示中的界面步骤、图表和无对白片段仍需人工看原视频确认。
- **保留可复查的锚点。** 素材卡记录视频 ID、语言、时间段与事实类型。自动转录数字、产品名和原话须回听，不确定的内容标缺失。
- **同一事实可有多个稿件。** 文章可给详细证据，口语稿先讲结论，但两者都读取同一组事实卡。Audio Overview 是派生输出，不是其自身观点的证据。
- **分享与导入是不同权限。** 能够导入、生成摘要或生成链接，不等于有再分发或公开上传的许可。历史公告中的 Workspace 分享限制不是现状确认。

## 应用例子（合成）

技术访谈中出现「构建从 6 分钟降到 4 分钟」。先在字幕查秒数，再回听，并检查这是不是一次缓存命中的样本；文章写清本次测量范围，播客不改写成通用提升。

## 核验边界

已阅读官方原文。未上传资料，也未实测字幕兼容性、分享开关或当前账户限制。
