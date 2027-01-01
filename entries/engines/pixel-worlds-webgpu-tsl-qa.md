---
id: pixel-worlds-webgpu-tsl-qa
title: aimrdy/pixel-worlds — Three.js 0.188 WebGPU/TSL 动态合批与闪烁热力图 QA 工具链
kind: engine
tags: [threejs, webgpu, terrain, stylized, optimization, desktop-native, pipeline, mit-apache]
license: MIT
stage: [engine-core, qa-gate, release-optimization]
sources:
  - https://github.com/aimrdy/pixel-worlds
updated: 2027-01-01
summary: MIT 协议 Three.js 0.188 WebGPU/TSL 微缩浮岛模板（配 Tauri v2 壳）；视觉属代码拼积木不照抄，但 cel/rig.js GPU 矩阵数组动态合批、固定 6 灯零重编译及 jitter.mjs 40 帧闪烁热力图 QA 极值借鉴。
---

## 美术边界（为什么视觉像积木）
- 100% 用 `box/cyl/ball/tube` 代码硬拼且无雕刻网格与 PBR 细节，视觉路线不适用于迪士尼/皮克斯电影级资产标杆。

## 最值得抽取复用的 3 个工程与 QA 亮点（MIT 商用安全）
1. **`cel/rig.js` 动态多零件合批**：JS 层保留普通 `THREE.Group` 方便编排位移/旋转，渲染时合并几何并每帧把矩阵灌入 `uniformArray(mats, 'mat4')` 由 GPU 驱动，可将数百个活动小部件压成极少 Draw Calls。
2. **固定光源槽位防重编译**：多个微缩场景共享固定数量的 `PointLight`（如 6 盏），切换场景与天气时彻底避免 WebGPU pipeline 重编译掉帧。
3. **闭环自动化 QA 脚本（`tools/`）**：
   - `tools/jitter.mjs`：连跑 40 帧统计像素亮度符号翻转次数，把高频闪烁/锯齿像素标红输出热力图（极适合客观验水体波光噪点与植被走样）；
   - `tools/profile.mjs`：轮流隐藏子组取最快帧拆出 GPU/CPU 真实耗时账单；
   - `tools/analyze.mjs`：检查灯数超标、剪影 Jaccard 相似度去重（防多场景构图雷同）。
