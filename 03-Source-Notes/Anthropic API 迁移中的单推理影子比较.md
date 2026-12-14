---
title: Anthropic API 迁移中的单推理影子比较
source: Anthropic Engineering
original_url: https://www.anthropic.com/research/migrating-api-to-rust
source_urls:
- https://www.anthropic.com/research/migrating-api-to-rust
author: Anthropic Engineering
published_at: '2026-11-25'
collected_at: '2026-12-13T01:17:54Z'
updated_at: '2026-12-14'
content_type: source-note
tags:
- large-projects
- vibe-coding
- verification
verification_status: primary-source-checked
public_page_text_sha256: b2b474206b26271872df035f68c7615b7fa4bea21cbfd7b3fdbae73c343310dd
fingerprint_basis: 公开 HTML 限量抓取，优先 article/main 区域，去脚本、标签并规范空白；非原文归档
public_reproduction: link-only
---

# Anthropic API 迁移中的单推理影子比较

## 英文原稿与中文译文

- 英文原稿：[官方来源](https://www.anthropic.com/research/migrating-api-to-rust)。
- 中文全文译文：未核实到允许在本公开库转载全文及公开完整译文的授权，因此不收录。下文是独立中文解读，不是逐段翻译。

## 中文解读

这个案例的验收基准是旧服务的可观察行为，而不只是新服务测试通过。焦点是隔离随机推理，让外围 API 的输入构造和输出加工可以分别对比。

- 旧 Python 服务持续迭代；静态测试集既漏生产边角，也跟不上最新行为。
- 近 98% 的测试通过率按测试用例计，约四分之一输入匹配按生产影子流量计；两个分母不同，不能拿来相减当故障率。
- 比较推理前的新老输入；推理只走一次，将同一模型结果提供给另一侧执行输出链路，避免随机生成不同和重复模型调用。
- 逐阶段记录差异可缩小查找空间；比较结果可按特征归类，排查侧不必接触客户请求正文。
- 示例中的 JSON 转义差异可能只变动少量字节，仍有必要核对序列化契约，不能通过宽泛归一化掩盖未知语义差异。

## 接入示例（自拟）

用合成工具调用请求模拟含 emoji 的 JSON 参数；旧实现生成一次固定事件流，将其回放给新版，分别断言 prompt、事件次序与终止条件。新版使用临时目录，禁用外部写入。

## 证据及适用边界

不要复制客户流量来验证这个方法。影子对比只覆盖采样所触达的路径；保持兼容也不意味着旧行为正确或新版已达到生产回滚要求。

关联：「大型迁移的独立验收」；区别于 Bun 固定测试套件和 Shopify 界面分层。
