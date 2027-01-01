---
id: nvidia-simready-assets
title: NVIDIA SimReady Assets：506 GB / 3,285 件 CC BY 4.0 OpenUSD 写实 3D 道具库与免登语义搜索 API
kind: asset
tags: [assets-3d, blender, optimization, pipeline]
license: CC-BY-4.0
stage: [asset-production]
sources:
  - https://huggingface.co/datasets/nvidia/simready-assets
  - https://huggingface.co/spaces/nvidia/simready-central
  - https://nvidia-simready-central.hf.space/docs
  - https://docs.omniverse.nvidia.com/simready/latest/simready-central.html
updated: 2027-01-02
summary: NVIDIA 在 Hugging Face 开源的 3,285 件（约 506 GB）高精度 OpenUSD + PBR 写实生活/工具/工业 3D 道具库（主仓 CC BY 4.0 可商用），配套免登录语义与包围盒尺寸搜索 API，适合零本地占用按需单件提取后经 Blender 转 GLB + KTX2 压包复用。
---

## 版权与商用边界（实核要点）
- **`nvidia/simready-assets` 主仓**：经 HF 元数据及包内 `com.nvidia.simready.packaging.json` 与 `.metadata/LICENSE.txt` 实核，采用 **CC BY 4.0** 协议（可商用、不锁引擎，需保留署名与修改说明）。
- **SimReady Central 聚合检索警示**：搜索 API（`https://nvidia-simready-central.hf.space/search`）同时聚合第三方厂商仓（如 `ForgeCAD`、`UrbanVerse`、`ALLSIDES` 等），协议各异。调用 API 时建议通过 `filter_url_regexp=nvidia/simready-assets` 锁定主仓，或对第三方结果逐件核查协议。

## 资产构成与适用场景
- **优势品类（总计 3,285 个独立目录）**：食品（567）、厨具（180）、纸箱/木箱（154）、餐具（111）、工具（154）、室内摆件（104）、杂货（90）、仓储/托盘（146）、家居家电与复古生活件（含炭炉、传统电饭煲、茶具、大竹蒸笼等亚洲复古道具）。
- **明显短板**：几乎没有自然植被/树木/岩石/海蚀地形、活体动物、风格化手绘模型，且不含音频、HDRI、UI 或 2D 素材。不适合作为自然微缩海岛主地形，但非常适合作为室内/工坊/便利店/咖啡馆及小屋摆件原模。

## Tier 0 零本地硬盘按需接入工作流
1. **绝不全量下载 506 GB**：先免登请求 `GET https://nvidia-simready-central.hf.space/search?description=<关键词>&limit=5&filter_url_regexp=nvidia/simready-assets`（支持按包围盒尺寸与体积过滤）。
2. **按需单目录拉取**：使用 `hf download` 仅拉取命中的单个资产目录（单件含未压缩 4K PNG/MDL，常达 150–200 MB）。
3. **Web/移动端必过转换**：在 Blender 中导入 OpenUSD（`.usda`/`.usd`）→ 按需减面 → 贴图降采样至 ≤1024px 并以 `gltf-transform` 压为 KTX2 + Meshopt `.glb`（进风格化项目前追加 Kuwahara/双边保边柔化去写实高频噪点）。
