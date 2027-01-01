---
id: disney-film-grade-prompting
title: 迪士尼/皮克斯 3D 电影正片级 Prompt 工程实战指南（避塑料盲盒毒词 + Hyperion 光学词汇）
kind: pipeline
tags: [stylized, pipeline, ai-3d]
license: Public-Best-Practice
stage: [concept-lookdev]
sources:
  - https://ai.google.dev/gemini-api/docs/image-generation
updated: 2027-01-01
summary: 拆解为何写 Disney/Pixar style、cute diorama、octane render 必出廉价塑料盲盒/手游图标味，沉淀「零毒词 + 摄影机光学 + Hyperion 路径追踪/SSS/湿沙薄膜反射 + 90% 写实自然×10% 角色艺术化 + 地质剖面宏大尺度」自然语言电影分镜 Prompt 骨架（特别适配 Nano Banana / Gemini 原生图像生成）。
---

## 核心根因：为何常见标签会出“塑料盲盒/手游味”
1. **训练数据污染**：`Disney style`、`Pixar style`、`cute cartoon`、`chibi`、`diorama`、`miniature` 在互联网图库中高度绑定塑料手办、盲盒与休闲手游图标，导致模型直接输出注塑硬高光和玩具比例。
2. **空泛渲染词陷阱**：`octane render`、`unreal engine 5`、`glossy`、`8k`、`masterpiece` 诱发默认高反光蜡质着色，跳过真实风化微材质。
3. **桌面与微缩词锁死尺度**：一旦写 `miniature`、`toy`、`tabletop`，模型会将高山自动矮化为比房子仅高 2 倍的盆景假山。

## 毒词黑名单 vs 电影真值替换表
| 维度 | 严禁毒词 | 电影真值替换表述 |
| :--- | :--- | :--- |
| 风格总称 | `Disney style`, `Pixar style`, `cartoon` | `A 35mm anamorphic still from a high-end 3D animated feature film, lookdev quality` |
| 渲染光影 | `octane render`, `8k`, `glossy` | `physically based path-tracing, multi-bounce global illumination, gentle color in shadows, matte weathered surfaces` |
| 湿滩海水 | `crystal clear water` | `turquoise shallow water absorption, porous light-trapping whitewater foam, thin-film refraction on wet sand reflecting the sky transitioning to dry matte sand` |
| 云雾大气 | `fluffy cute cloud` | `heterogeneous volumetric cumulus clouds with internal multiple scattering, silver linings, layered aerial perspective` |
| 毛绒角色 | `cute chibi cat`, `fluffy toy` | `stylized appealing proportions, procedural fur groom with stylized clumping, micro-flyaways catching warm rim light, backlit ear SSS, oversized expressive dark eyes with soft catch-lights` |
| 切块宏大尺度 | `miniature diorama`, `cute cube` | `colossal geological cross-section cleanly cut along vertical rock strata, a full-scale habitable weathered timber cottage dwarfed by towering volcanic cliffs, swirling mist wrapping mid-elevation ridges` |

## Nano Banana / Gemini 原生生图专属规范
1. **完整自然语言导演分镜（禁关键词堆砌）**：按 `[镜头与焦段/景深] → [地质尺度与主体微材质] → [空间关系与生态密植] → [主光/彩色阴影/SSS/大气] → [胶片颗粒与约束]` 组织完整英文句子。
2. **正向描述替代否定词**：写 `matte weathered timber and damp volcanic basalt` 而非 `no plastic`。
3. **多图参考严格分工**：显式写明 `Using Image 1 strictly for [A] and Image 2 strictly for [B]; keep [X] unchanged.`，杜绝风格串味。
