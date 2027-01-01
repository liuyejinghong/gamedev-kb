---
id: intertidal-webgpu
title: jeantimex/Intertidal — 实时 WebGPU/WGSL 潮间带水体、三态白波与湿岩模拟
kind: water-vfx
tags: [webgpu, water, vfx, mit-apache]
license: MIT
stage: [engine-water]
sources:
  - https://github.com/jeantimex/Intertidal
  - https://jeantimex.github.io/Intertidal/
updated: 2027-01-01
summary: 纯 WGSL/WebGPU 实时潮间带水体模拟开源仓（MIT），实现岩岸浅水折射、焦散、Bubble/Foam/Spray 三态拍岸白波与岩石湿润度渐变记忆，也是 symplect3d 潮池白波设计的直接灵感来源。
---

## 核心能力
- **真·实时 WebGPU（WGSL）水体**：直接在浏览器实时运行，自带在线 Demo（`jeantimex.github.io/Intertidal/`），相比离线渲染器更直接对口 Web/Three.js WebGPU 实时引擎研发。
- **潮间带核心视觉闭环**：整合浅水折射透视、水面波纹、拍岩三态白波（气泡/表层泡沫/飞沫）以及岸岩湿润变暗与逐步变干的材质联动，让水与硬岸接缝浑然一体。

## 适用场景与集成建议
- 适合做海岸微缩箱、岩岸潮池、礁石溪流等需要高拟真湿岸衔接与浪花飞沫的 WebGPU 实时项目。
- 可直接作为 Three.js WebGPU/TSL 水体引擎（如 `cozywater` + `caustic-volume` 管线）升级“拍岩白沫 + 湿岩记忆”模块的 WGSL/算法对照真值与 MIT 参考源。
