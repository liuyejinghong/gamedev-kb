---
id: tier0-zero-local-storage
title: 大体积资产库 Tier 0 零本地占盘与渐进式 Agent 检索策略
kind: pipeline
tags: [pipeline, optimization]
license: MIT
stage: [asset-sourcing]
sources:
  - https://github.com/open-era/OpenAssets
updated: 2027-01-01
summary: 面对数十 GB 的外部资产库，采用“Tier 0 云端元数据目录 + 单件直链按需拉取 + 派单前强制 query 查库”，实现本机 0 B 冗余占盘且绝不遗忘已收藏资源。
---

## 三层存储与检索闭环
- **Tier 0（本机占 0 B）**：仅在知识库记录元数据、精确 `LICENSE`、标签与单件直链，绝不盲目下载整包。
- **Tier 1（按需单件拉取）**：立项真用到某 1–2 个文件时按直链精准提取，用完导出轻量成品即清理缓存。
- **防遗忘卡点**：每次开新任务前强制执行 `kb.py query "<关键词>"`，将命中条目写入任务书第一行。
