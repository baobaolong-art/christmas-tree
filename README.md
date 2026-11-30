# 星尘圣诞树 · Stardust Christmas Tree

一棵用粒子堆出来的圣诞树，站在极光下的雪原上。螺旋光带绕着树身向上流动，树顶悬着一颗棱形星。

**纯前端，无需后端。**

![preview](screenshots/preview.png)

## 在线预览

**https://qinshihuang1051-art.github.io/christmas-tree/**

仓库：https://github.com/qinshihuang1051-art/christmas-tree

## 两个版本，按场景选

| 文件 | 依赖 | 适合 |
|---|---|---|
| `index.html` | Three.js + Google Fonts（CDN） | 联网环境、GitHub Pages |
| `offline.html` + `vendor/` | 无，全部本地 | 断网、内网、离线演示 |

### 用 `index.html`
双击即可，但**需要联网**（首次约 2–3 秒从 CDN 拉取 Three.js 与字体）。

### 用 `offline.html`
所有依赖已放在 `vendor/`（共 12 个文件 / 1.29 MB），断网也能跑。

浏览器出于安全策略，**不允许 `file://` 页面用 ES Module 加载本地脚本**，所以直接双击 `offline.html` 会白屏。三种正确打开方式：

**① 命令行带参数**

```bat
chrome.exe --allow-file-access-from-files "file:///路径/offline.html"
```

**② 建一个快捷方式**（Windows）

- 目标：`chrome.exe`
- 参数：`--allow-file-access-from-files "file:///E:/你的路径/offline.html" --new-window`

**③ 起一个静态服务**

```bash
python -m http.server 8080
# 然后访问 http://localhost:8080/offline.html
```

## 技术

| 项 | 说明 |
|---|---|
| 渲染 | Three.js `0.161.0`（ES Module + importmap） |
| 粒子 | `THREE.Points` + 自定义 `ShaderMaterial`，按圆锥体分布生成位置与随机相位 |
| 光带 | 沿锥面参数化的螺旋曲线，顶点着色器内逐点采样 |
| 后期 | `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass` 泛光 |
| 背景 | 极光为多层噪声条带，雪山与冰面是程序化几何 |
| 字体 | `Great Vibes`（离线版已本地化为 `vendor/great-vibes.woff2`） |

## 目录

```
.
├── index.html            CDN 版（Pages 入口）
├── offline.html          离线版
├── vendor/               离线依赖
│   ├── three.module.js
│   ├── great-vibes.woff2
│   ├── postprocessing/   EffectComposer / RenderPass / UnrealBloomPass / OutputPass / ShaderPass / MaskPass / Pass
│   └── shaders/          Copy / Output / LuminosityHighPass
├── christmas-tree.html   同 index.html 的副本，便于直接下载
├── screenshots/
└── LICENSE
```

## 自定义

打开 `index.html`，按下面几处查找：

| 想改 | 位置 |
|---|---|
| 标题文字 | 搜 `Great Vibes` 附近的 canvas 文字绘制 |
| 粒子数量 | 搜 `COUNT` / `count` 常量 |
| 树高与粗细 | 搜 `HEIGHT` / `RADIUS` 常量 |
| 光带圈数 | 搜 `TURNS` |
| 配色 | 搜 `new THREE.Color(` 或着色器里的 `vec3` |

改完记得同步 `offline.html`（两处差异只在 `importmap` 与字体声明）。

## 许可

MIT License，见 [LICENSE](LICENSE)。

Three.js 遵循 MIT；`Great Vibes` 字体遵循 SIL Open Font License。
