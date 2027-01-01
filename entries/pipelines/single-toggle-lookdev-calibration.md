---
id: single-toggle-lookdev-calibration
title: 单开关逐层定标法与零历史「只挑缺点」盲审（RSI 双向闭环）
kind: pipeline
tags: [pipeline, threejs, webgpu]
license: MIT
stage: [lookdev-tuning, qa-gate]
sources:
  - https://github.com/georgealways/lil-gui
updated: 2027-01-01
summary: 防止调光改脏与内部自嗨放水的核心 QA 方法论：每次只调 1 个效果开关并做同机位对照；审片必用零历史独立视角只列缺点；连修 2 轮不过立即熔断换路，跑通好招立刻提拔固化。
---

## 3 条实操铁律
1. **单开关逐层叠加**：用 `lil-gui` 隔离水体、切壁、湿沙、Bloom、焦散等层级，上一层调至不输标杆再开下一层，严禁一轮同时盲改 6 层参数互相打架。
2. **零历史只挑缺点盲审**：审片视角绝不透传“比上一版进步很大”，只对照商业标杆打分并列出 Blocker/High 缺陷；6 项硬指标任一项 `<8.0` 直接打回。
3. **两轮止损 + 正负双向 RSI**：同一方法连修 2 轮不过线立刻熔断拉黑并换底层路径；验证拿高分的黄金配方立刻提拔写进默认管线并升版本号。
