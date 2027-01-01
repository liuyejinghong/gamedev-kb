---
id: heightfield-hiz-gi-probes-webgl2
title: 顶视高度图 Hi-Z 步进 + 慢速更新 L1 SH 探针低开销实时 GI 思路（无 RTX）
kind: pipeline
tags: [optimization, pipeline, terrain, water, license-risk]
license: All-Rights-Reserved-Concept-Only
stage: [engine-lighting, release-optimization]
sources:
  - https://x.com/davidb_mt/status/2138601497424445843
  - https://island.davidbalzan.com/?seed=5
updated: 2027-01-01
summary: 拆解无 RTX 浏览器实时 GI 的低开销原理：非硬件三角形光追，而是 2.5D 高度图 Max-Height 金字塔 DDA 步进 + 慢速更新 L1 SH 探针 + 半分辨率 À-Trous 时域降噪；原 Demo 无开源许可，严禁拷源码，仅借鉴图形学架构与 Tile GPU 帧率降级策略。
---

## 版权红线
- 原 Demo（`island.davidbalzan.com`）无公开 GitHub 仓与开源许可，默认 **All Rights Reserved**，**严禁复制源码商用**；仅作为经典图形学思路学习与独立自研参考。

## 低开销实现的核心 3 招
1. **顶视 2.5D 高度图 Hi-Z 金字塔（DDA 跳过空区）**：适合海岛/开放地形快速光线步进，但**不适合多层室内、拱桥或精细毛发树叶**（细结构仍需补 Shadow Map 与屏幕空间短步进 SSAO）。
2. **慢速更新 L1 球谐（SH）探针网格**：用稀疏 3D 探针（如 `64×64×4`）分帧投射少量射线做二次彩色反弹；光照稳定后将射线数降至 `0.4×` 并拉长时域混合权重，极低开销换出柔和彩色反弹光（适合微缩盒暖窗与水面二次反弹）。
3. **半分辨率单射线 + 时域重投影/À-Trous 降噪 + Tile GPU 降级**：在 Apple Silicon / Adreno / Mali 等 Tile GPU 上跳过不可靠的 GPU Timer Query，直接按真实帧率阶梯降级分辨率与射线数。
