---
id: splishsplash
title: SPlisHSPlasH + blender-sequence-loader — 离线 SPH 粒子流体解算器
kind: water-vfx
tags: [water, blender, vfx, mit-apache]
license: MIT
stage: [offline-vfx]
sources:
  - https://github.com/InteractiveComputerGraphics/SPlisHSPlasH
  - https://github.com/InteractiveComputerGraphics/blender-sequence-loader
updated: 2027-01-01
summary: C++/Python 离线 2D/3D SPH 粒子流体模拟引擎（含 6 种不可压缩求解器与液固耦合），配 MIT Blender 懒加载插件，仅作离线烘焙/宣发参考，不支持 Web 实时运行。
---

## 核心能力
- 内置 WCSPH/PCISPH/PBF/IISPH/DFSPH/PF 求解器，支持黏度、表面张力、涡流与刚体液固耦合。
- 导出 `Partio`/`VTK` 序列后可用配套 `blender-sequence-loader`（MIT）在 Blender 中按帧懒加载。

## 边界与注意事项
- **非 Web 实时引擎**：不支持 WebGPU/WebGL2/Three.js 运行时，不替代 `cozywater`。
- 分发二进制前需顺查 `extern/` 目录下的第三方子依赖许可。
