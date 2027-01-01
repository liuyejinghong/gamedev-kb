---
id: shadeland-island-webgpu-lookdev
title: Island (@xyzpixels) vs Shadeland (MIT)：从手绘海岛跃迁至浏览器实时 WebGPU 迪士尼级实景的 6 大底层公式与 CC0 热带素材白名单
kind: pipeline
tags: [webgpu, terrain, water, weather, assets-3d, cc0, mit-apache, license-risk, pipeline]
license: MIT-and-CC0-Reference-Only
stage: [concept-lookdev, asset-production, engine-rendering]
sources:
  - https://github.com/xikhar/shadeland
  - https://github.com/t9t9/Island
  - https://t9t9.github.io/Island/
updated: 2027-01-01
summary: 同一套岛屿地形骨架下，将手绘 WebGL2（xikhar/shadeland，MIT）升级为扫描 PBR（26 Poly Haven CC0 + 10 ambientCG CC0）+ 4 级 CSM 软阴影 + GTAO 接触暗角 + ACES + 物理浅水焦散与全局雨湿/法线积雪材质联动（t9t9/Island，无 LICENSE 禁抄源码），即使零动物也能直出电影级写实微缩质感。
---

## 版权与商用红线（先核验再用）
- **严禁抄源码 / 扒包**：`t9t9/Island`（`@xyzpixels` 单文件 82.36 MB HTML 成品仓）**无 LICENSE（404，All Rights Reserved）**，严禁复制其代码或直接拆包复用，仅可学习其公开光学与渲染架构思路。
- **可商用算法上游**：其 `licenses.txt` 明确致谢的上游底座 **`xikhar/shadeland`** 为 **MIT 协议**（37 个清晰可读 JS 模块），可合规参考其岸线 Jump-Flood SDF（`src/water/shore.js`）、湿沙 `swash.js`、焦散 `caustics.js` 与白沫 `foam.js` 算法并用 Three.js WebGPU/TSL 重写（保留 MIT 声明）。
- **可免署名商用 CC0 热带海岛资产白名单**：`Island` 实证可用的全部 26 个 Poly Haven 3D/材质与 10 个 ambientCG 材质均为 **CC0 1.0**：
  - **Poly Haven 植被/棕榈/树皮**：`island_tree_01`, `island_tree_02`, `tree_small_02`, `pachira_aquatica_01`, `fern_02`, `anthurium_botany_01`, `calathea_orbifolia_01`, `weed_plant_02`, `palm_bark`, `palm_tree_bark`, `dead_tree_trunk_02`
  - **Poly Haven 悬崖/礁石/珊瑚泥/贝壳**：`marble_cliff_03`, `marble_cliff_06`, `namaqualand_cliff_01`, `namaqualand_boulder_03`, `namaqualand_boulder_05`, `namaqualand_boulder_06`, `coast_rocks_05`, `rock_face_01`, `coral_mud_01`, `lambis_shell`
  - **ambientCG 沙滩/草地/岩石/叶簇**：`Ground037`, `Ground054`, `Ground057`, `Ground060`, `Ground061`, `Grass007`, `Rock057`, `Foliage001`, `Foliage005`, `ShellSet001`

## 核心光学实证：为何“零动物纯场景”也能直出电影感？
1. **光影压实远胜堆砌物件**：4 级 CSM 软阴影投出锐利带空气感的蓝灰棕榈长影，配合 **GTAO 接触暗角**把悬崖凹缝、树根与沙滩“焊死”，彻底消除贴片塑料感；辅以 **ACES Filmic / AgX** 色调映射实现高纯度松石绿浅水与暖白沙的干净分离。
2. **微结构扫描 PBR 替代平滑色块**：拉近至林下贴脸视角，真实扫描树皮/岩缝/枯叶的 Normal + Roughness + AO 依然成立，天然契合现代 3D 动画电影「90% 真实物理自然微材质 × 10% 风格化主角」的视觉法则。
3. **海陆 4 层物理光学**：深度吸收色带（深海藏青 → 浅湾清透松石绿 → 岸边白沙）+ FFT 远浪/浅水拍岸双系统 + 真实水面折射海底焦散 + 潮线/雨天湿沙压暗降粗糙度（`swash`）。
4. **全局材质驱动四天气（无需叠放雪/雨模型）**：下雨同步压低地形/岩石 albedo 与 roughness 并压暗天光；下雪按 `up-facing` 世界法线在沙滩、草坡、岩顶与棕榈叶上自动积雪，同时保留陡峭岩壁原色。

## 避坑清单
- **草坡接缝生硬**：`Island` 大片绿色草坡仍显地形网格与贴图过渡生硬；落入实时项目必须补 `InstancedMesh` 草簇/蕨类 + 坡度噪声混合 + 距离淡入轻量化 POM。
- **单文件 82 MB 过重且未验 Safari/移动端**：严禁把未压缩资源全量塞进单 HTML；必须按需单件直链拉取 CC0 素材，经 `gltf-transform` + KTX2/WebP 压包、画质分档并保留 WebGL2 回退与真机帧率验收。
