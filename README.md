# 前端页面 · 12 种视觉风格展厅（Style Atlas）

基于 **Vue 3 + Vite** 的前端视觉风格合集：**12 个完全独立、风格迥异的前端页面**，各自拥有专属的色彩体系、字体配对、空间构图与真实交互（音频合成器、命令行终端、几何构图器、风味轮、K 线图表、战术沙盘等）。

## 快速开始

```bash
npm install
npm run dev
```

打开 http://localhost:5173/ 即可进入 **12 风格总览展厅**，点击任意卡片进入对应页面；页面右下角有悬浮切换面板，支持 `←` / `→` 快速切换风格，`Esc` 返回展厅。

## 12 个风格页面

| # | 路由 | 风格 | 主题 | 亮点 |
|---|------|------|------|------|
| 01 | `#/01` | 瑞士编辑杂志风（KINETIC） | 亮色 | 报刊多栏网格、衬线排版、阅读抽屉 |
| 02 | `#/02` | 新粗野主义风（RAW//2026） | 亮色 | 粗黑边框、硬阴影、票务档位选择 |
| 03 | `#/03` | 装饰艺术奢华风（LE SOLEIL NOIR） | 暗色 | 鎏金几何拱门、酒单风味条、预约抽屉 |
| 04 | `#/04` | 国际主义包豪斯风（FORM × 2026） | 亮色 | 数学网格标尺、可交互海报几何构图器 |
| 05 | `#/05` | Y2K 酸性液态金属风（CHROME://999） | 暗色 | 液态铬银、Web Audio 实时合成器 |
| 06 | `#/06` | 自然有机陶土风（VERDANT & CLAY） | 亮色 | 咖啡风味轮、研磨/克重配置、植物线描 |
| 07 | `#/07` | 复古磷光 CRT 终端风（ORBITAL.OS） | 暗色 | 扫描线、轨道雷达、可输入命令行终端 |
| 08 | `#/08` | 柔和陶艺黏土风（Mochi Studio） | 亮色 | 3D 黏土拟物、番茄钟、心情打卡 |
| 09 | `#/09` | 日式侘寂极简风（間 MA-ARCH） | 亮色 | 竖排排版、留白呼吸感、昼夜光影切换 |
| 10 | `#/10` | 赛博战术全息 HUD 风（AEGIS-X） | 暗色 | 切角面板、可点击节点的战术沙盘 |
| 11 | `#/11` | 孔版印刷拼贴风（INKLAB PRESS） | 亮色 | 半调网点、双色油墨套印错位调色台 |
| 12 | `#/12` | 暗夜精密金融玻璃风（MERIDIAN CAPITAL） | 暗色 | 磨砂 Bento 布局、交互式净值曲线 |

## 项目结构

```
src/
├── App.vue                    # 入口：hash 路由（#/ ~ #/12）与页面切换
├── main.js
├── style.css                  # 全局重置与过渡动画
├── data/
│   └── stylesCatalog.js       # 12 种风格的元数据（配色/字体/标签）
├── components/
│   └── StyleSwitcher.vue      # 右下角悬浮风格切换面板
└── pages/
    ├── GalleryHub.vue         # 12 风格总览展厅
    ├── Page01Editorial.vue    # 01 瑞士编辑杂志风
    ├── Page02NeoBrutalist.vue # 02 新粗野主义风
    ├── Page03ArtDeco.vue      # 03 装饰艺术奢华风
    ├── Page04SwissBauhaus.vue # 04 国际主义包豪斯风
    ├── Page05Y2KChrome.vue    # 05 Y2K 酸性液态金属风
    ├── Page06OrganicBotanical.vue # 06 自然有机陶土风
    ├── Page07RetroTerminal.vue    # 07 复古磷光 CRT 终端风
    ├── Page08SoftClay.vue     # 08 柔和陶艺黏土风
    ├── Page09WabiSabi.vue     # 09 日式侘寂极简风
    ├── Page10CyberHUD.vue     # 10 赛博战术全息 HUD 风
    ├── Page11RisoPop.vue      # 11 孔版印刷拼贴风
    └── Page12ExecutiveGlass.vue   # 12 暗夜精密金融玻璃风
```

## 技术栈

- [Vue 3](https://vuejs.org/)（Composition API，`<script setup>`）
- [Vite](https://vite.dev/) 开发服务器与构建
- 零路由依赖：自实现轻量 hash 路由
- 字体通过 Google Fonts 引入，各页面独立字体配对
