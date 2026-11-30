# 星尘圣诞树 · Stardust Christmas Tree

一棵用粒子堆出来的圣诞树，站在极光下的雪原上。螺旋光带绕着树身向上流动，树顶悬着一颗棱形星。

**纯前端，单文件，打开即看。**

![preview](screenshots/preview.png)

## 在线预览

**https://qinshihuang1051-art.github.io/christmas-tree/**

仓库：https://github.com/qinshihuang1051-art/christmas-tree

## 本地打开

下载 `index.html`，双击即可。不需要装环境、不需要起服务器。

## 技术

| 项 | 说明 |
|---|---|
| 渲染 | Three.js `0.161.0`（ES Module，通过 importmap 从 CDN 加载） |
| 粒子 | `THREE.Points` + 自定义 `ShaderMaterial`，按圆锥体分布生成位置与随机相位 |
| 光带 | 沿锥面参数化的螺旋曲线，顶点着色器内逐点采样 |
| 后期 | `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass` 泛光 |
| 背景 | 极光为多层噪声条带，雪山与冰面是程序化几何 |
| 字体 | Google Fonts `Great Vibes`（标题手写体） |
| 体积 | 单文件约 52 KB |

## 依赖说明

页面从 CDN 加载两样东西：

- `https://cdn.jsdelivr.net/npm/three@0.161.0/` —— Three.js 与后期处理模块
- `https://fonts.googleapis.com/css2?family=Great+Vibes` —— 标题字体

**首次打开需要联网。** 如果所在网络访问不了这两个域名，把 CDN 换成国内镜像即可：
改 `index.html` 顶部的 `importmap`（`three` 与 `three/addons/` 两条）和 `<link href="...fonts.googleapis.com...">` 那一行。

## 自定义

打开 `index.html`，按下面几处查找：

| 想改 | 位置 |
|---|---|
| 标题文字 | 搜 `Great Vibes` 附近的 canvas 文字绘制 |
| 粒子数量 | 搜 `COUNT` / `count` 常量 |
| 树高与粗细 | 搜 `HEIGHT` / `RADIUS` 常量 |
| 光带圈数 | 搜 `TURNS` |
| 配色 | 搜 `new THREE.Color(` 或着色器里的 `vec3` |

## 许可

MIT License，见 [LICENSE](LICENSE)。

页面用到的 Three.js 遵循 MIT，`Great Vibes` 字体遵循 SIL Open Font License。
