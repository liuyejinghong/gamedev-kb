---
id: rapier
title: dimforge/rapier — Rust/WASM 高稳 2D & 3D 刚体物理引擎
kind: engine
tags: [physics, threejs, mit-apache]
license: Apache-2.0
stage: [gameplay-physics]
sources:
  - https://github.com/dimforge/rapier
updated: 2027-01-01
summary: Apache-2.0 商业友好 2D/3D Rust+WASM 刚体物理引擎；注意旧仓 rapier.js 已迁回主仓 typescript/ 目录。
---

## 适用场景与注意
- 适合独立 Web、桌面端及滑雪坡道碰撞、道具自由抛落堆叠等真物理场景。
- 若目标发行渠道禁止 WASM（如部分小游戏平台），则在渠道适配期改用纯 JS 轻量物理或跳过。
