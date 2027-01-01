---
id: symplect3d
title: tuzuminami/symplect3d — 纯 Rust 离线物理与岩岸潮池白波引擎（含水体算法配方）
kind: water-vfx
tags: [water, vfx, physics, mit-apache]
license: MIT
stage: [engine-water, release-marketing]
sources:
  - https://github.com/tuzuminami/symplect3d
updated: 2027-01-01
summary: 零 CUDA 纯 Rust 离线物理与光线步进渲染器（MIT），在纯 CPU 即可渲染带折射鹅卵石、柔边焦散、三态白波与湿岩记忆的岩岸潮池（960×540 约 3.5 秒/帧）；不适合直接做 60fps 实时运行，但其白波/湿岩/焦散/防闪烁公式与离线宣传背景渲染极有价值。
---

## 核心能力与算法拆解
- **定位区分**：属于**离线物理与路径/光线步进渲染器**（纯 CPU `rayon` 并行，可选 `wgpu` 后端，零 NVIDIA/CUDA 依赖；Mac Studio 纯 CPU 渲 960×540×60 帧耗时约 3.5 分钟，即约 3.5 秒/帧），**不能直接塞入浏览器做实时 60 FPS 渲染**。
- **4 条可直接迁移到 WebGPU / TSL 实时水体的轻量数学配方**：
  1. **非流体解算的三态白波状态机（`src/shore.rs`）**：不跑重型 SPH/FLIP，而是在外部波浪高度场 + 静态岩体 SDF 上，仅当水流对岩石法向撞击速度 `I = max(0, -v · n)` 超阈值时发射无质量 Tracer 粒子，在 `Bubble`（水下上浮）↔ `Foam`（水面漂移，带 `1x/2x` 频带迟滞防闪烁）↔ `Spray`（弹道飞沫）三态切换。
  2. **湿岩指数记忆（Wet Rock Memory）**：岸边/礁石表面按 `exp(-dt / dry_time)` 指数衰减晾干；被波峰或飞沫命中时湿润度置高，水下恒为 `1`，实时驱动反照率变暗与 Roughness 降低，是消除“水岸干巴巴像贴塑料膜”的关键细节。
  3. **正向柔边焦散除平水面基准（`src/caustics.rs`）**：用 4 点微偏太阳光模拟真实太阳角半径（`0.004652 rad`），单次折射后以 3×3 二次 B 样条沉积能量，并**除以平水面参照图**消除池底坡度与网格拉伸导致的机械条纹。
  4. **远景按像素足迹剔除高频波纹（`src/sea.rs`）**：在 Tessendorf FFT 波浪谱上按像素足迹过滤超采样频率的微小波纹，从根源缓解低角度/黄昏水面高光闪烁（Specular Aliasing）。

## 适用场景与排雷边界
- **立即可用**：
  - 抽取其白波撞击阈值、湿岩指数晾干、焦散柔边除基准与像素足迹高频滤波公式，直接补强实时 WebGPU/TSL 水体引擎；
  - 需要无 GPU 离线渲染高清写实潮池/海浪视频作背景素材或宣传片参考帧时可直接调用（跨 x86-64/ARM64 位级确定性输出，自带 Beauty + Clay 双输出）。
- **排雷提示**：
  - 浪花属解析式驱动，无真实碰撞流体解（如玩家丢物体激起真实水波需另叠加浅水方程 SWE / ripple heightfield）。
  - 项目迭代极快，接入 Rust 离线管线时务必锁定具体 Git tag。
  - 仓库含可选 `--features adult-motion` 模块，常规独立游戏与全年龄项目保持默认关闭即可。
