---
id: mv-adapter
title: huanngzh/MV-Adapter — 开源多视角一致 3D 手绘风格化纹理重绘（Colab T4 可跑）
kind: asset
tags: [ai-3d, stylized, blender, mit-apache]
license: Apache-2.0
stage: [asset-production]
sources:
  - https://github.com/huanngzh/MV-Adapter
updated: 2027-01-01
summary: ICCV 2025 开源多视角一致 3D 贴图生成与重绘管线（Apache-2.0，1.3k★），10–14GB 显存可跑免费 Colab T4，配 RealESRGAN + LaMa 补洞，适合将干净白模重绘为统一手绘风格 Albedo。
---

## 适用场景
- 当 AI 3D 原生直出贴图出现“糊汤、脏噪或接缝”时，将干净几何白模送入 `MV-Adapter` 做多视角一致性手绘重绘，再进 Blender 过风格化统一烘焙。
- 使用时同步留意所挂载底模（如 SDXL OpenRAIL++）的自身条款。
