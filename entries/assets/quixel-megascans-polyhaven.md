---
id: quixel-megascans-polyhaven
title: Quixel Megascans (Fab 永久免费) & Poly Haven — 3A 扫描母材与 CC0 桌木/HDRI
kind: asset
tags: [cc0, assets-3d, assets-2d, terrain, blender, stylized]
license: Fab-Standard-Free / CC0-1.0
stage: [asset-sourcing, asset-production]
sources:
  - https://www.fab.com/sellers/Quixel%20Megascans?is_free=1
  - https://quixel.com/news/update-megascans-are-going-free-again
  - https://polyhaven.com/
updated: 2027-01-01
summary: Epic 已于 2026-11-05 恢复 Quixel Megascans 全库在 Fab 永久免费（Personal/Pro 均 $0，不锁 Unreal，允许 Three.js/Blender/Godot 商用、修改与 AI 训练）；优先选 Closed mesh + glTF Mid 精度，经 Blender 风格化改造转迪士尼 3D。
---

## 实核商用协议与 3 条硬红线（非 CC0！）
1. **跨引擎商用确认**：Quixel Megascans 采用 `Fab Standard License`（$0），**不锁 Unreal Engine**，明确允许用于 Three.js / Blender / Godot / Unity 商用、修改及 AI 训练（`isAiForbidden: false`）。注意仅限 `seller=Quixel Megascans`，切勿与 Fab 其他卖家或 Unreal 专属工程混淆。
2. **禁上传公开仓与独立分发**：严禁将原始 `.fbx`/`.gltf`/4K 贴图提交至公开 GitHub 仓库或单独打包分发，仅限私有仓/本地母盘使用。
3. **WebGL/Three.js 防提取义务**：必须进 Blender 做降面、合并网格与风格化重烘焙后再打包为游戏集成运行时 `.glb`，严禁暴露原始 Megascans 资产目录。

## 3A 扫描件 → 现代迪士尼 3D 改造公式
- **选型铁律**：360° 可绕看的微缩场景中心**只挑 `Closed mesh`（全封闭实心，如 `Coast Rauk Boulder L 01`、`Forest Japanese Tree Rock Mixed Medium 01`）**，下载选 `glTF + Mid` 精度；`Open mesh`（背面空心崖壁）仅作外缘半埋地形；`Lady Fern` 等 3D 植物借其自然叶片簇结构并替换成简化 2–3 色手绘渐变贴图。
- **改造工序**：`Lattice` 比例微夸张圆润化 → 适度减面去尖锐碎棱 → Blender `Anisotropic Kuwahara` 抹平高频写实噪点 → 叠加暖棕 `AO` + `Curvature` 暖亮棱边 + 迪士尼低频色板重绘。
- **下载方式**：元数据可查，但实件下载须登录免费 Epic 账号按需单件 claim（无需下载整库）。Poly Haven 仍为免登 CC0，适合暖木舞台桌面（`Oak Veneer 01`）与室内光（`Lebombo`）。
