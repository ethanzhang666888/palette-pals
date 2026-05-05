# 🎨 Palette Pals

> A soft, playful color tool — color picker, palette generator, and gradient builder, in a single HTML file.
>
> 一个柔和俏皮的色彩小工具——选色器、调色板生成器与渐变构建器，全部装在单个 HTML 文件里。

**Live demo / 在线体验:** https://color-palette-tool-one.vercel.app

---

## ✨ Features / 功能

| EN | 中文 |
|---|---|
| 🎨 **Color picker** with HEX / RGB / HSL / CMYK readouts, click to copy | 🎨 **选色器**：实时显示 HEX / RGB / HSL / CMYK，点击即可复制 |
| 🌈 **Palette generator** with 6 harmony modes (analogous, complementary, triadic, monochrome, pastel, random) | 🌈 **调色板生成器**：6 种配色方案（类似色、互补色、三角色、单色、粉彩、随机柔色） |
| 🔒 **Lockable swatches** + Space-to-shuffle | 🔒 **锁定单个色块** + 空格键一键重新生成 |
| ✨ **Gradient builder** — linear / radial / conic, up to 6 stops, live CSS export | ✨ **渐变构建器**：线性 / 径向 / 锥形，最多 6 个色标，实时输出 CSS |
| 📋 Export palette as **CSS variables / JSON / Tailwind config** | 📋 一键导出 **CSS 变量 / JSON / Tailwind 配置** |
| 🌐 **Bilingual UI** — English / 简体中文, language preference persisted | 🌐 **双语界面**：英文 / 简体中文，语言偏好自动保存 |
| 📱 Responsive design with touch & keyboard support | 📱 响应式设计，支持触摸与键盘操作 |

---

## 🚀 Run locally / 本地运行

```bash
# Clone the repo / 克隆仓库
git clone https://github.com/ethanzhang666888/palette-pals.git
cd palette-pals

# Open directly / 直接打开
open index.html

# Or serve it / 或启动本地服务器
python3 -m http.server 8765
# → http://localhost:8765
```

No build step, no dependencies — just open the file. / 无需构建、无依赖，打开即用。

---

## 🎯 Tech stack / 技术栈

- **Vanilla HTML / CSS / JavaScript** — single file, ~1000 lines / 原生三件套，单文件约 1000 行
- **Google Fonts** — Quicksand, Fraunces, Noto Sans SC
- **No frameworks, no build tools** / 无框架、无构建工具
- **Deployed on Vercel** / 部署在 Vercel

---

## 🌐 Language switching / 语言切换

Click the **EN / 中** toggle in the top-right corner. The choice is saved to `localStorage` and remembered on your next visit. The browser language is auto-detected on first load.

点击右上角的 **EN / 中** 切换按钮。选择会保存到 `localStorage`，下次访问自动记住。首次加载会根据浏览器语言自动选择。

---

## 📜 License / 许可

MIT — feel free to fork, remix, and share. / 自由 fork、改造与分享。

---

Made with 🍭 by Palette Pals. / 由 Palette Pals 用 🍭 精心制作。
