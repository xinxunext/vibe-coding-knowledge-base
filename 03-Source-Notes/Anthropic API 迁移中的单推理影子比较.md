---
title: Anthropic API 迁移中的单推理影子比较
source: Anthropic Engineering
original_url: https://www.anthropic.com/research/migrating-api-to-rust
source_urls:
- https://www.anthropic.com/research/migrating-api-to-rust
author: Anthropic Engineering
published_at: '2026-11-25'
collected_at: '2026-12-13T01:17:54Z'
updated_at: '2026-12-13T01:17:54Z'
content_type: source-note
tags:
- large-projects
- vibe-coding
- verification
verification_status: primary-source-checked
public_page_text_sha256: b2b474206b26271872df035f68c7615b7fa4bea21cbfd7b3fdbae73c343310dd
fingerprint_basis: 公开 HTML 限量抓取，优先 article/main 区域，去脚本、标签并规范空白；非原文归档
---

# Anthropic API 迁移中的单推理影子比较

旧 Python API 持续演进，另加测试无法作为唯一依据。初期 Rust 测试约 98% 通过、影子输入却约四分之一匹配，口径分母不同；只运行一次模型并向新实现回放结果，减少非确定性干扰和双重计费；按阶段和差异特征聚类，不向排查方公开用户正文。对生产模式只作案例记录，后续可尝试完全合成流量和无写入副本，不复用真实请求。关联 「大型迁移的独立验收」；区别于 Bun 固定测试套件和 Shopify 界面分层。
