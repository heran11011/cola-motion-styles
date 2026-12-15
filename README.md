# Cola Motion Styles (`cola-motion-styles`)

一套**浏览器零门槛即开即播、自带清脆 Web Audio 原生音效、支持一键导出 WebM 视频**的 12 风格代码动效短片 Skill 与样片画廊（100% MIT 开源，零重型本地渲染依赖）。

![5 套内置带声样片预览](contact_sheet_styles.jpg)

## 核心特性

- **12 套精选互斥风格**：覆盖贴纸科普 MG、逐帧手绘沸腾线、一形万象几何形变、WebGL2 液态玻璃融合球、8-bit 复古像素、一笔画、包豪斯网格、弥散极光、等轴 2.5D 等。
- **单文件离线 HTML 交付**：双击浏览器即 60fps 实时播放，无需强制折腾 FFmpeg / Blender。
- **内置清脆 Web Audio 原生音效**：水滴气泡、玻璃琴共鸣、马林巴敲击、纸片图钉、NES 8-bit 芯片音。
- **一键导出带声视频**：内置浏览器 `MediaRecorder`，画面与音频同步导出 `.webm`。

## 本地试玩（带声音）

克隆后直接双击打开 [`index.html`](index.html) 即可在「声画强切试播台」里一键切台体验全部 5 套已上线样片：

1. [`demos/01-paperclip-explainer.html`](demos/01-paperclip-explainer.html) — **01 · 贴纸人科普 MG（回形针风）**
2. [`demos/05-shape-morph.html`](demos/05-shape-morph.html) — **05 · 一形万象 · 几何形变**
3. [`demos/10-liquid-metaball.html`](demos/10-liquid-metaball.html) — **10 · 液态融合球（WebGL2 液态玻璃）**
4. [`demos/03-handdrawn-boil.html`](demos/03-handdrawn-boil.html) — **03 · 逐帧手绘 / 线条沸腾**
5. [`demos/11-pixel-quest.html`](demos/11-pixel-quest.html) — **11 · 8-bit 复古像素冒险**

## 作为 Agent Skill 使用

直接将本仓库安装到 Cola 技能商店或任意兼容 `SKILL.md` 的 AI Agent skills 目录，随后报风格编号和主题即可：

> 用 `cola-motion-styles` 里的 **10 号液态融合球风格**，做一个 8 秒开场短片，主题是《万物融合》。

完整指令规范见 [`SKILL.md`](SKILL.md)，12 套完整色板与声音配方见 [`styles_catalog.json`](styles_catalog.json)。

## 开源许可与致谢

本项目采用 [MIT License](LICENSE) 开源；风格体系与部分动效理念参考并致谢 MIT 开源上游项目，详见 [`UPSTREAM-LICENSE`](UPSTREAM-LICENSE)。
