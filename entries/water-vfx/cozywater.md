---
id: cozywater
title: LeanEntropy/cozywater — WebGPU/TSL & WebGL2 风格化水体引擎
kind: water-vfx
tags: [threejs, webgpu, water, stylized, mit-apache]
license: MIT
stage: [engine-water]
sources:
  - https://github.com/LeanEntropy/cozywater
updated: 2027-01-01
summary: Three.js r187+ 开源风格化水体核心，内置 Web Worker 2D 岸线 SDF、上冲回落拍浪、Voronoi 蕾丝泡沫、湿沙变暗变干、平面反射与浮力查询，自带海/湖/河/池 4 预设。
---

## 核心能力
- 仅依赖 `three`，同时支持 Three.js WebGPU/TSL 与 WebGL2 渲染路径。
- 内置 2D 岸线 SDF 计算、拍岸上冲/回落节奏、多层破碎 Voronoi 蕾丝白沫、湿沙变暗与间歇变干、礁石周围泡沫环、柔和平面反射与浮力/水流查询 API。

## 适用场景与集成原则
- 适合微缩造景、海岛、溪流、湖泊等跨场景水体引擎底座。
- **硬原则**：直接原版零魔改集成核心代码，先跑平官方 Demo 视觉，再做薄封装与参数预设；严禁读完源码后手写简化版 Shader。
