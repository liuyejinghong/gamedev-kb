---
id: cloud-lab
title: lovisdotio/cloud-lab — MIT 零依赖实时体积云引擎（椭球 SDF 侵蚀 + 3D 光照缓存 + 多瓣散射）
kind: water-vfx
tags: [vfx, weather, webgpu, mit-apache]
license: MIT
stage: [engine-weather, release-marketing]
sources:
  - https://github.com/lovisdotio/cloud-lab
  - https://cloud-lab-lovis.vercel.app/
updated: 2027-01-01
summary: 零构建/零依赖 MIT 开源 WebGL2 实时体积云渲染器（1,078★），8 种云形 × 7 种光照预设；采用椭球 Smooth Union SDF 骨架 + 3D Worley 侵蚀 + 3D 光照缓存 + 多瓣 HG 银边 + Wrenninge 三阶多重散射 + Direct/Sky/Bounce 光谱分离，可抽取约 15 行核心 TSL 公式打造微缩悬停天气云。
---

## 五阶段实时体积云拆解（非离线 VDB / 非重型流体解算）
1. **宏观骨架（CPU 椭球 SDF）**：多颗带种子椭球做 Smooth Union 生成 `112×80×112` 粗距离场，保证云朵整体大块面剪影可控。
2. **体积雕刻（GPU 3D 密度场）**：在 `160×112×160` 3D 纹理中叠加多八度 cellular/Worley 噪声做 domain-warp 侵蚀边缘与孔隙，云底由冷凝高度压平。
3. **3D 光照缓存（`bake.glsl`，`96×72×96`）**：一次性预烘焙 4 通道——沿太阳 15 步指数光锥光学深度 `tau`、顶部天空 AO、已照亮质量（供低级 Mip 模拟邻近云团互照）、底部/侧面半球可见度（防止厚云底死黑）。
4. **Ray March + 多重散射（`trace.glsl`）**：
   - **无流体解算动态**：靠有界坐标场扭曲（风切变 + 对流抬升 + 涡旋 + 3 尺度噪声滚动）做出云团呼吸翻涌；
   - **多瓣 Henyey-Greenstein 相位函数（锋利银边）**：`0.22 + 0.335*HG(0.64) + 0.043*HG(0.89) + 0.13*HG(-0.28)`；
   - **Wrenninge 三阶多重散射**：直射走 `exp(-tau)`，多重散射叠加 `exp(-0.32*tau)` / `exp(-0.094*tau)` / `exp(-0.034*tau)`；
   - **暖顶冷底光谱分离**：`direct`（主光）、`sky`（冷色天光）、`bounce`（地面反弹）三路独立配色，夕阳极红时暗部仍保冷蓝灰通透层次。
5. **后处理**：空气光束（God rays）+ 大气透视雾 + `0.88` 时域累积去噪 + Filmic 色调映射。

## 适用场景与排雷边界
- **立即可落地（Three.js WebGPU/TSL 移植）**：仅需抽出约 15 行核心数学（3 瓣 HG 银边 + 3 阶多重散射 + `direct/sky/bounce` 光谱分离 + 椭球 Smooth Union 骨架），挂在紧凑包围盒内做 **24–48 步轻量 Raymarching**，即可低成本做出极高质感的单朵悬停晴云/雨云/雪云。
- **排雷提示**：
  1. **不可直接套原版 Canvas**：原版独占 WebGL 2 canvas 且输出已含天空/雾效/ToneMapping 的不透明 RGB，不能直接透明叠在 Three.js 场景上方，必须按原理移植进 TSL/WGSL；
  2. **绝不照搬 1024 步循环与双大 3D 纹理**：全屏 1024 步 + 双 3D 贴图对单朵微缩小云算力严重过剩，仅适合天空盒/宣传大片；
  3. **拖拽交互慎用高权重时域累积**：`history=0.88` 在快速旋转微缩盒时会产生拖影或清历史闪噪；
  4. **MIT 署名**：如参考源码片段，按规范保留 `Copyright (c) 2026 Lovis Odin` 及 MIT 许可声明。
