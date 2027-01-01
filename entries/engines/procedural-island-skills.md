---
id: procedural-island-skills
title: proyecto26/procedural-island-skills — Three.js 0.188 WebGPU 跨端避坑与确定性种子架构
kind: engine
tags: [threejs, webgpu, terrain, optimization, mit-apache]
license: MIT
stage: [release-optimization]
sources:
  - https://github.com/proyecto26/procedural-island-skills
updated: 2027-01-01
summary: MIT 种子化岛屿引擎，核心可复用价值在于 recipe+seed 确定性解耦、Safari WebGPU 性能与 HDR AA 特性检测回退 WebGL2，以及 pipeline.prepare 离屏预编译防首帧卡顿。
---

## 避坑提醒
- 不要照搬其 2–5M 三角面重网格；直接复用其 Safari WebGPU features 检测回退策略与离屏预编译工程实践。
