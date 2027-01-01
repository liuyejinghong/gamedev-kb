---
id: mobile-webgl-survival-checklist
title: 移动端 H5 / 微信小游戏 5 大真机隐形杀手体检清单
kind: pipeline
tags: [minigame, optimization, audio, pipeline]
license: MIT
stage: [qa-gate, release-optimization]
sources:
  - https://x.com/finiyang/status/2123725927414972793
  - https://github.com/ZSeven-W/dsh-game-studio
updated: 2027-01-01
summary: 避免“桌面浏览器跑绿、手机真机白屏/全哑/遮挡”的 5 项硬检清单：单 WebGL 上下文、沙箱全局对象、胶囊/灵动岛安全区、iPhone 静音键音频兜底与 4 MB 主包体积红线。
---

## 5 大真机隐形杀手与对策
1. **单 WebGL 上下文硬上限**：严禁为缩略图/图标另开第二个 `WebGLRenderer`（小游戏真机直接白屏）；图标须离线预渲染为紧裁透明 PNG。
2. **沙箱全局对象遮蔽**：小游戏 `WASubContext` 下 `window`/`document`/`localStorage`/`requestAnimationFrame` 可能为 `undefined`，须在打包入口统一注入 `GameGlobal` 适配层。
3. **右上角原生胶囊与灵动岛遮挡**：所有 HUD 布局必须按设备安全区避让右上角原生胶囊 `••• | ◎` 与顶部刘海。
4. **iPhone 静音拨片导致全哑**：音频须配置 `obeyMuteSwitch: false` + 首次触屏发送静音脉冲解锁上下文 + 优先使用兼容 PCM 短采样（避开旧 WebView 不兼容的振荡器节点）。
5. **主包体积与自动巡检**：小游戏主包死守 `< 4.00 MB`；非摇杆游戏预留 `window.__autoplay(state)` 钩子让无头试玩器跑完全局并截帧核验。
