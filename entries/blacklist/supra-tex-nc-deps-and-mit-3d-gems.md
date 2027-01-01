---
id: supra-tex-nc-deps-and-mit-3d-gems
title: SUPRA-Tex 商用协议排雷（端到端含 3 项非商用依赖）与上游两大纯 MIT 3D 底座（TRELLIS.2-4B / Pixal3D）
kind: blacklist
tags: [ai-3d, license-risk, mit-apache]
license: Mixed-NC-Blocked-EndToEnd
stage: [asset-production]
sources:
  - https://github.com/Supra-3D/SUPRA-Tex
  - https://huggingface.co/supra3d/supra-tex
  - https://huggingface.co/microsoft/TRELLIS.2-4B
  - https://github.com/TencentARC/Pixal3D
updated: 2027-01-02
summary: 社区宣传常将 SUPRA-Tex 简称为“MIT 开源 7 秒图生 3D”，但实核其 THIRD_PARTY_NOTICES 与上游模型卡后发现端到端 infer.py 强依赖 Qwen-Image-2.1（非商用研究协议）、MoGe-2（CC-BY-NC-SA）与 Sprint3D（CC BY-NC），且 7–8 秒需 3×A100 80GB 多卡；商业主线禁用其端到端管线，可单独采用其上游核验的纯 MIT 底座 microsoft/TRELLIS.2-4B 与 TencentARC/Pixal3D。
---

## 为什么端到端 `SUPRA-Tex` 不可直接用于商业游戏？
1. **隐蔽非商用依赖链（实核 `THIRD_PARTY_NOTICES.md` 与 `pipeline.json`）**：
   - 虽然仓库源码与 `completion/`（2.1B 材质补全权重）采用 MIT，但端到端单图生 3D（`infer.py`）捆绑了：
     - `Qwen/Qwen-Image-2.1` → **Qwen Research License（仅限非商用研究/评估）**；
     - `Ruicheng/moge-2-vitl-normal` → **CC-BY-NC-SA-4.0（非商用）**；
     - `Sprint3D` 加速学生权重 → **CC BY-NC 4.0（非商用）**；
     - 另有 `facebook/dinov3`（需人工审批）与 `briaai/RMBG-2.0`（自定义授权需另核）。
   - 仅在完全剥离上述非商用模块、且自带白模与合规参考 PBR 图仅跑 `texturing.py` 补全时，才接近商用安全。
2. **算力与速度真相（非消费级单卡 7 秒）**：
   - “7–8 秒”前提为 **3× A100 80GB 常驻多卡服务** + 预热 + 非商用 Sprint3D；
   - 单卡 A100 80GB 实测耗时 **146–176 秒**；免费 Colab T4（15 GB VRAM）无法运行完整 `infer.py`，仅能约 4.85 分钟运行 `texturing.py` 补纹理；强依赖 CUDA 扩展（`nvdiffrast`/`cumesh`/`o_voxel`），不支持 Apple Silicon MPS。

## 合规替代方案（同链路实核纯 MIT 宝藏）
- **`microsoft/TRELLIS.2-4B`**（**MIT License**）与 **`microsoft/TRELLIS`**（**MIT License**）：商用安全，适合免费/按量云端 GPU 零现金多视图 3D 出模。
- **`TencentARC/Pixal3D`**（**MIT License**）：商用安全的高精度几何底座。
- 若追求商用省心高面数多视图 4K PBR，继续优先使用官方按量商用 API，绝不混用含 NC 权重的学术整合脚本。
