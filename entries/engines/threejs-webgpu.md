---
id: threejs-webgpu
title: mrdoob/three.js (r185+ WebGPURenderer + TSL RenderPipeline)
kind: engine
tags: [threejs, webgpu, mit-apache]
license: MIT
stage: [engine-core]
sources:
  - https://github.com/mrdoob/three.js
updated: 2027-01-01
summary: Web3D 主力引擎，r185+ 原生 WebGPURenderer 与 TSL 节点管线自带 AgX、GTAO、DoF、Bloom、TRAA 并支持平滑回退 WebGL2。
---

## 选型要点
- 现代 Look-Dev 推荐 `AgX` 色调映射 + 3D LUT + `TRAA`，避免旧式 `NeutralToneMapping` 压平暗部色彩层次。
- 实测兼容提示（来自 `procedural-island-skills`）：Safari WebGPU 在部分设备上存在启动/帧耗偏高或残缺 HDR AA，发版前应校验设备 features 并支持平滑回退 WebGL2 + `pipeline.prepare` 离屏预编译。
