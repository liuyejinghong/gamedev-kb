---
id: hunyuan3d-open-weights-geo-ban
title: [拉黑] Hunyuan3D-2 / 2.1 自托管开源权重 — EU/UK/KR 地域与产物商业禁令
kind: blacklist
tags: [license-risk, ai-3d]
license: Tencent-Community-Restricted
stage: [compliance]
sources:
  - https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1/blob/main/LICENSE
updated: 2027-01-01
summary: 开源权重版 Hunyuan3D-2/2.1（含 Paint）原版协议明确排除欧盟、英国与韩国，并禁止在排除地域分发其生成产物（Output）；面向全球发行禁用自托管开源权重，须改用云端商用 API 或 MIT/Apache-2.0 方案。
---

## 合规替代
- 面向 Steam/iOS 全球发行时，优先走腾讯云/平台商用 API（遵循云端商用 ToS），或开源无地域限制的 `microsoft/TRELLIS.2`（MIT，需 ≥24GB VRAM）与 `huanngzh/MV-Adapter`（Apache-2.0）。
