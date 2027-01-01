---
id: instanced-grass-lod-wind
title: 60fps 零 Alpha-Discard 三档 LOD 草海配方（csdjk/GameDev-AI instanced-grass）
kind: water-vfx
tags: [threejs, webgpu, terrain, vfx, stylized, optimization]
license: Reference-Math-Port-to-TSL
stage: [engine-rendering]
sources:
  - https://github.com/csdjk/GameDev-AI
  - https://x.com/lichanglong6/status/2138965050505498746
updated: 2027-01-02
summary: 面向移动与桌面 60fps 的实例化草海渲染配方：3 档共享草根前缀 LOD + 远景 fwidth 抗锯齿程序条纹（零 alpha discard）、根锚定弧长守恒二次风浪、斜旋双层风场防排队闪烁、地表吸色与树荫冷天光/叶尖暖逆光分离；原仓为 WebGL GLSL，建议将核心 ~50 行数学原生移植为 three@0.188 TSL 模块。
---

## 为什么这套草海能在手机稳跑 60fps 且不显假？
1. **3 档共享根锚点 LOD + 零 Alpha Discard**：
   - 近景 5 顶点 3 三角弧形叶片、中景 3 顶点单三角、远景宽三角草簇；3 档共享完全相同的草根前缀序列，切换前先将额外草叶高度渐缩至 `0` 并在顶点着色器直接裁出视锥。
   - 远景草簇不用透贴 `discard`，改用 `fwidth(u)` 抗锯齿程序正弦草丝条纹（`resolved = 1 - smoothstep(0.24, 0.86, fwidth(u))`），彻底消除移动端过绘与远处像素闪烁。
2. **根锚定弧长守恒弯曲（不拉橡皮筋）**：
   - 弯曲权重 `curve = h * (0.22 + 0.78 * h)` 锁死草根；
   - 弧长补偿 `lengthScale = inversesqrt(1 + dot(lean, lean) * 0.86)` 同步压缩水平/垂直投影，大风压弯不拉长变形。
3. **双层斜旋风场防平行波排队**：
   - 在**草根世界坐标 XZ** 采样单张可平铺噪声图（慢速天气层打破平行阵面 + 经斜旋 `mat2(0.847, 0.532, -0.532, 0.847)` 并在固定 `mip=2` 采样的阵风层），叠加入风回弹相位差与叶尖微颤。
4. **风格化光色层次（手绘/吉卜力草坡直接可用）**：
   - 草根向地表同色系融合（`mix(rootColor, tipColor, h*h)`）杜绝“贴片浮空感”；
   - 树荫与云影自动压低叶尖高光与暖逆光，但保留偏冷天光（`skyFill`）区分草簇前后层次；向阳薄叶边缘给暖黄绿透光。
5. **黄金角簇群散布（`2.39996 rad`）**：
   - 按 137.5° 黄金角成簇散布并叠加抖动，近小路/沙滩/岩石自动降低高度与密度，避免规则网格排队或草穿石头。

## 移植到 Three.js r188 WebGPU/TSL 注意事项
- 原仓为 Three.js 0.187 **WebGL GLSL `ShaderMaterial`**，不可直接拷贝进 `WebGPURenderer`；
- 仅移植 ~50 行核心几何/风场/光照数学至原生 `three/tsl` 节点材质，暴露 `windSpeed`、`bendStrength`、`translucency`、`rootColor`、`tipColor` 统一受 `1/60s` 固定步长驱动；
- 验收沿用固定三段对照录屏：**贴地看草根融合 → 升高看风浪推过坡面 → 走进树荫看冷暖叶尖**。
