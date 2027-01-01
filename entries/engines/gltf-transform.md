---
id: gltf-transform
title: donmccurdy/glTF-Transform — glTF/GLB 体积与移动端显存（VRAM）优化管线
kind: engine
tags: [threejs, optimization, mit-apache]
license: MIT
stage: [release-optimization]
sources:
  - https://github.com/donmccurdy/glTF-Transform
updated: 2027-01-01
summary: MIT 开源 glTF 2.0 读写与优化 CLI/SDK（v4.5.1），支持去重、Meshopt/Draco、WebP 与 KTX2(UASTC/ETC1S)；注意 WebP 仅压下载体积，降移动端显存必须用 KTX2。
---

## 关键实测结论
- AI 生成 3D 模型体积过大的主因通常是贴图而非三角面数。
- **区分下载体积 vs GPU 显存（VRAM）**：`EXT_texture_webp` 可将 GLB 压小 ~80%，但进 GPU 仍解压为 RGBA，**不降显存**；要同时压小移动端 VRAM 与带宽，应使用 **KTX2 + Basis Universal**（法线/AO/ORM 用 `UASTC`，颜色贴图用 `ETC1S`）+ `Meshopt`。
