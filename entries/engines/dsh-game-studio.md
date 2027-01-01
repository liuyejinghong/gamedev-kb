---
id: dsh-game-studio
title: ZSeven-W/dsh-game-studio + dsh-crew — MIT 多渠道小游戏导出、压包与无头试玩工具链
kind: engine
tags: [minigame, optimization, pipeline, mit-apache]
license: MIT
stage: [release-optimization, qa-gate]
sources:
  - https://github.com/ZSeven-W/dsh-game-studio
  - https://github.com/ZSeven-W/dsh-crew
updated: 2027-01-01
summary: MIT 开源小游戏工程脚手架（1,378★，rc.14），覆盖微信/抖音/小红书/B站/TapTap H5 五渠道导出、设备安全区预览、4MB 资源压包与 window.__autoplay 无头自动试玩；另含 dsh-crew 多 Agent 防崩护栏。
---

## 推荐抽取的核心能力（切勿照搬其体素美术模板）
1. **五渠道一键导出与适配**：自动注入 `GameGlobal` 沙箱反遮蔽前言与 `weapp-adapter.js`，覆盖微信、抖音、小红书、B站、TapTap H5。
2. **4 MB 轻量资源压包配方**：紧裁透明边 + 8-bit 透明 PNG 量化（`FASTOCTREE`）+ 48–64 kbps 单声道 MP3。
3. **无头自动试玩契约**：非方向键玩法（三消/卡牌/放置/桌宠）在运行时暴露 `window.__autoplay(state)`，供自动化试玩器全程跑通并截帧验货。
4. **多 Agent 编排护栏（`dsh-crew`，MIT）**：主脑规划 + 低成本工兵隔离工作区并行 + 独立只读验货（不轻信工兵自述测试全绿）。
