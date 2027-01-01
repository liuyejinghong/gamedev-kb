---
id: howler-js
title: goldfire/howler.js — Web 3D 空间音频与移动端解锁总控
kind: engine
tags: [audio, mit-apache]
license: MIT
stage: [gameplay-audio]
sources:
  - https://github.com/goldfire/howler.js
updated: 2027-01-01
summary: 25.5k★ MIT Web 音频标准库，解决 BGM 淡入淡出、3D 空间距离衰减与 iOS 音频解锁，推荐配合 ffmpeg 响度标准化与多变体音效防洗脑。
---

## 实战配方
- 同一动作（脚步、水花、按键）准备 3–5 个变体并做随机微调音高，结合 `ffmpeg` 统一 LUFS 响度后再接入 `Howler.js` 空间衰减。
