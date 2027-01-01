---
id: groundsjs-suite
title: maxliebscher/GroundsJS 生态（含 AllWeatherJS / WateryJS / WeedsJS / KonstruktJS）
kind: water-vfx
tags: [threejs, webgpu, terrain, weather, water, mit-apache]
license: Apache-2.0 / MIT
stage: [engine-terrain, engine-weather]
sources:
  - https://github.com/maxliebscher/GroundsJS
  - https://github.com/maxliebscher/AllWeatherJS
  - https://github.com/maxliebscher/WateryJS
  - https://github.com/maxliebscher/KonstruktJS
updated: 2027-01-01
summary: Three.js r185–r188 WebGPU/WebGL2 地表与天气工具集：GroundsJS reactive 支持实时脚印与雪道压痕，AllWeatherJS 覆盖晴雨雪风暴与声景，WateryJS 覆盖河湖冰面，KonstruktJS 可导出木结构 GLB 白盒。
---

## 重点借鉴精华
- `GroundsJS`（Apache-2.0）：`reactive` 脚印/雪痕动态变形场、`src/nodes/moss.js` Compute+WeakMap 缓存范式、`docs/NODES.md` WebGPU/WebGL2 回退避坑（`Float32Array`/UV Y 翻转）、`tools/compare-nodes.mjs` 双后端回归测试。
- 同作者 MIT 生态：`AllWeatherJS`（四天气+声景）、`WateryJS`（冰面与溪湖）、`WeedsJS`（草花）、`GeoloJS`（岩石悬崖）、`KonstruktJS`（101 种木结构可导 GLB）。
