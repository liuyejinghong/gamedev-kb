---
id: anywater
title: apekshik/anywater — UE/Blender/Three.js 跨引擎四级联 FFT 海面、水下焦散与退潮泡沫
kind: water-vfx
tags: [threejs, water, vfx, blender, mit-apache]
license: MIT
stage: [engine-water]
sources:
  - https://github.com/apekshik/anywater
updated: 2027-01-01
summary: MIT 开源跨引擎海面项目（UE 5.8 + Blender 5.2 + Three.js r180 WebGL2/GLSL3），实现四级联 GPU FFT 开阔海面、Harbor 微浪预设、水下 Snell 窗与体积光、以及基于 Web Worker 的退潮沙地湿度与泡沫残留模型；偏重桌面 WebGL2（22 RTT pass），适合作为算法/参数参考与跨品类储备。
---

## 核心能力与光学原理
- **四级联 GPU FFT 海面（`web/vendor/sea.js`）**：`N=256`，4 尺度波段 `[600, 85, 12, 2.1]m`（末级专出细微涟漪坡度），`300s` 无缝循环，JONSWAP 风浪谱 + 涌浪双谱叠加。
- **微浪/平静海面配方（`Harbor` 预设）**：压低涌浪/泡沫/水花，结合**坡度方差粗糙度 + 粗糙度感知 Fresnel + 限幅 GGX 太阳高光（`uSpecCap`）+ 逆光浪峰次表面透光（`uSSS`）+ 随距离衰减的细涟漪法线**，有效避免远景高频噪点闪烁。
- **水下光学（`web/dive.js`）**：`eta=1.333` Snell 窗配合 `fwidth` 像素级临界角平滑防闪烁；`320×320` 网格投射 `512×512` 加性焦散图；14 步 raymarching 体积光柱 + RGB 分通道 Beer-Lambert 衰减（`0.365, 0.112, 0.074`）。
- **海岸线退潮泡沫（`shoreline/`）**：Python 浅水求解 + 沙地排水湿度 + Web Worker 动态计算 8 周期退潮泡沫残留/冲刷/寿命。

## 适用场景与排雷边界
- **可借鉴部分（需转写为 TSL）**：`Harbor` 微浪参数配比、限幅 GGX 与粗糙度感知 Fresnel、`fwidth` 抗闪烁思路、9 探针异步浮力采样、以及 `shoreline/` 的退潮湿沙与泡沫残留寿命模型。
- **4 条排雷点**：
  1. **管线不匹配**：仅实现 Three.js `0.180` + **WebGL 2 / GLSL 3**（无 WebGPU / TSL / WGSL），不可直接拷贝进 WebGPU/TSL 节点管线；
  2. **移动端性能过重**：每帧 22 个浮点 RTT pass + `readRenderTargetPixelsAsync` + 14 步体积光积分，不适合默认移动低配；
  3. **功能拆分**：开阔海面为保性能去掉了平面反射、岸线碎浪与浅水海底折射（分散在独立 `Dive.html` 与需预烘焙的 `shoreline/` 中）；电影感对比页 `Matched.html` 依赖约 1 GB 离线烘焙包；
  4. **MIT 叠加署名**：若移植代码或公式实现，须同时保留 `AnyWater`、`Humpalumps/Ultra-Water` 与 Dave Hoskins `Hash without Sine` 三份 MIT 版权声明。
