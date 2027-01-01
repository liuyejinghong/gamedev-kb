---
id: pom-self-shadow-terrain-webgpu
title: 6+4 步轻量化视差遮挡映射（POM）+ 模糊高度图动态自阴影（地表零几何立体化）
kind: pipeline
tags: [webgpu, terrain, optimization, pipeline]
license: Public-Algorithm-Concept-Only
stage: [engine-terrain, engine-lighting]
sources:
  - https://guillerming.es/blog/flat-cobbles
updated: 2027-01-01
summary: 拆解 WebGPU 地表低开销立体化配方：零新增三角形，仅靠 Albedo + Height 图做 6 步视线 POM + 4 步太阳方向模糊高度图软自阴影，实测 M1 Pro 平视 +0.2ms / 满屏俯视 +0.7ms；原项目闭源，仅按公有经典图形学算法在 TSL 中独立实现，并须做好距离衰减与未开 TAA 时的防闪烁替代。
---

## 核心技术配方（公有经典算法 · 可在 TSL 独立实现）
- **6 步视线步进（POM 主体）**：片元着色器沿视线方向对高度图步进 6 步，命中后以偏移 UV 采样反照率，让纯平面石板路、砖墙、木栈道、浅滩卵石呈现近景立体厚度与互相遮挡。
- **4 步太阳方向自阴影（Self-Shadowing）**：从命中点朝太阳光方向步进 4 步采样高度图，遇更高凸起即压暗，形成随昼夜太阳角实时移动的微尺度石缝阴影。
- **两条实战修伪影技巧**：
  1. **消黑线断层**：硬阈值自阴影容易在石块边缘拉出锯齿黑线，改为采样**模糊/高 Mip 高度图**并做软衰减；
  2. **消超近景切片分层（Stepping）**：命中后补 **1 次细化插值（Linear/Secant Refinement）**；在已开启 TAA/TRAA 的管线中可叠加微小逐帧随机抖动（Temporal Jitter）打散阶梯。
- **零额外采样槽的贴图打包**：烘焙材质时顺手将 Height 灰度图塞入 ORM/Packed 贴图的空闲 Alpha 通道即可。

## 适用场景与排雷红线
- **适合**：石板路、砖墙、木栈道、树皮、浅滩卵石等需要近景微体积又不想堆百万三角形的平铺地表；另可参考其“单云层破洞聚光”与“单风场统一驱动旗/帆/烟”的氛围联动思路。
- **4 条排雷点**：
  1. **原项目闭源**：仅借鉴经典 POM + 高度自阴影图形学原理，在 Three.js WebGPU/TSL 中从零独立实现，绝不搬运闭源项目源码；
  2. **未开 TAA/TRAA 时禁用逐帧随机抖动**：无时域抗锯齿时逐帧抖动会变成明显颗粒闪烁，改用 Linear/Secant 插值细化或静态屏幕空间蓝噪声（Blue Noise）；
  3. **俯视微缩视角别迷信 +0.2ms**：+0.2ms 是第一人称平视广场（地面占屏低）的数据，满屏看地面会涨 3.5 倍至 **+0.7ms（M1 Pro）**，移动端必配**距离衰减（Distance Fade）+ 中/低档直接关 POM**；
  4. **风格化振幅克制 + 不改外剪影**：迪士尼/风格化场景只用浅浮雕级振幅（防止物体脚底接触面飘浮拉扯），且主体台阶/檐口/大礁石仍须靠真实几何体撑起外轮廓剪影。
