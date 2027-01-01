---
id: three-waterworks
title: voyager-so/three-waterworks：对齐 three@0.188 的双协议 MIT/Apache-2.0 WGSL 开放海域、湿沙与浮力水体库
kind: water-vfx
tags: [threejs, webgpu, water, physics, mit-apache]
license: MIT OR Apache-2.0
stage: [engine-rendering]
sources:
  - https://github.com/voyager-so/three-waterworks
  - https://www.npmjs.com/package/three-waterworks
  - https://voyager-so.github.io/three-waterworks/
updated: 2027-01-02
summary: 面向 three@0.188 的双协议（MIT OR Apache-2.0）WebGPU/WGSL 写实水体库，支持卷浪破碎、湿沙压暗、船体浮力、4 层光子焦散与河流瀑布；但主解算强绑原生 WGSL 且无微缩玻璃切壁，当前微缩盒场景建议保留 cozywater 并按 MIT 抽用其浮力/湿沙/冲刷模块，开放海域写实项目可直接整套复用。
---

## 许可证与版本实核
- **协议**：双许可 **`MIT OR Apache-2.0`**（含完整 `LICENSE-MIT` 与 `LICENSE-APACHE`，商用完全安全）。
- **版本匹配**：npm `three-waterworks@0.4.1`，`peerDependencies.three: "0.188.x"`，与 `three@0.188` `WebGPURenderer` 原生对齐。

## 核心能力与架构边界
- **主入口（`three-waterworks`）**：基于 `three/webgpu` + `three/tsl` + 原生 WGSL Compute Shader（`wgslFn`/`storage`/`atomicAdd`/`textureStore`），提供 `createCoast`（碎浪/冲刷白沫/湿沙/潮汐）、`createOcean`/`createBluewater`（3 频段 FFT 开放海）、`createBuoyancy`（浮力与船体接触）、`src/caustics.ts`（4 深度光子焦散图集）与 `createRiverField`/`createBasinField`。
- **关键限制（选型必读）**：
  1. **WebGL2 回退严重缩水**：主求解器在 `forceWebGL: true` 下无法运行；独立的 `three-waterworks/webgl` 子包仅保留解析涌浪、基础深度着色与岸线泡沫，**移除了交互尾迹、溅水、碎浪、场景反射、折射与河流解算**。
  2. **无微缩立方盒切面侧壁（Cutaway Wall）**：面向开放世界（自带 ~700m 远海裙边），且仅提供写实 PBR 预设，无风格化/手绘水色。
  3. **跨端测试边界**：官方实测覆盖 Chrome WebGPU（M5 Max 1080p p95 `3.60–14.87 ms`）与新款 iPhone，尚未完成桌面 Safari、Android 与 Firefox 全量实测。

## 推荐复用策略
- **微缩立方盒 / 强跨端回退项目**：继续保留 `cozywater` 作为核心水体底座，按 MIT 署名抽用 `three-waterworks` 同版本 `three@0.188` 中的 **`src/float.ts`（浮力）**、**`src/wetness.ts`（湿沙压暗）**、**`src/swash.ts`（拍岸冲刷）**与 **`src/carried-foam.ts`**。
- **开放海域写实桌面 WebGPU 项目**：直接 `npm install three-waterworks` 原生整套复用。
