---
id: raysynapse-water-primitives
title: georgevibing/raysynapse — MIT C++23/Slang 渲染器及其 95 行无状态水体着色原语
kind: water-vfx
tags: [water, vfx, webgpu, physics, mit-apache]
license: MIT
stage: [engine-water, engine-weather]
sources:
  - https://github.com/georgevibing/raysynapse
  - https://raysynapse.com/
updated: 2027-01-01
summary: 活跃的 MIT 开源 C++23 + Slang 跨端渲染器（DX12/Vulkan/WebGPU，368★，0.1.0-alpha）；虽不宜直接替换 Three.js 运行时，但其 95 行无状态 water-detail.slang（斜率方差 Specular AA、Voronoi 双近邻泡沫网）、零 FBO 雨滴涟漪 ringSlope()、远景法线压平与阵风碎光可直接翻译进 TSL/GLSL。
---

## 最具高 ROI 的 4 项可直接翻译数学原语（MIT，零引擎耦合）
1. **95 行无状态解析波浪与 Specular AA（`engine/device/shaders/water-detail.slang`）**：
   - `waveSlopes()`：12 层毛细/重力波色散叠加 + 整数晶格 Hash 噪声（大坐标零精度抖动），**同时输出未解析斜率方差（`variance`）供高光粗糙度积分**，并按像素足迹与时间带宽平滑衰减，根治远景/运动水体闪噪。
   - `waveCells()`：用 Voronoi 双近邻距离差 `sqrt(second) - sqrt(first)` 生成连续闭合的蕾丝泡沫细丝与透明天窗。
2. **零 FBO 极省性能雨滴涟漪（`examples/last-coal/water.slang`）**：
   - `ringSlope()` 解析毛细波包公式（带阻尼与 `1/sqrt(1+22r)` 衰减），无需离屏流体 FBO 即可做出精致雨天水洼与微缩水面落雨涟漪。
3. **远景防镜面穿帮 + 阵风太阳碎光（`clear-water.md` / `orbit/shaders/water.slang`）**：
   - 远景法线压平 `normalize(up - look * max(0, dot(up, look) - 0.6 * look.y))` 防止远方波纹误反射岸底；
   - 低频阵风包络 `gust` 调制高光碎斑，赋予水面呼吸感。
4. **纯数据水体浮力与飞溅事件（`engine/physics/water.hpp`）**：基于 Jolt Physics 的轻量密度/水流/阻尼/波高回调 + 入水飞溅事件架构，适合未来原生/Steam 项目参考。

## 排雷与边界
- **不建议直接替换 Web 运行时**：处于 `0.1.0-alpha` 高频变动期、C++23/Slang 栈重、浏览器仅支持 WebGPU（无 WebGL2 兜底）且无移动端性能保证。
- **Demo 差异**：爆款高山急流渲染视频尚未作为独立示例合入 `main` 分支（当前在线 Demo 为 `choir` 淹没教堂、`tidal-relay` 浅海、`last-coal` 水洼）。
- **合规**：内核为 MIT（移植算法片段请保留 `georgevibing` MIT 声明）；`examples/first-words/` 单独含 CC BY 音视频素材，勿混入内核。
