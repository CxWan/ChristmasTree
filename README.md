# 🎄 Christmas Tree · 粒子圣诞树

一份可以在浏览器里直接打开的 **3D 粒子圣诞树**：极光夜空、飘雪、螺旋绸带、树梢松绿、四角星芒，并带背景音乐。

支持 **PC 横屏** 与 **手机竖屏** 两套界面，都是**单文件 HTML**，不依赖任何框架或构建工具。

![PC 版](preview-pc.png)

## 在线观看

启用 GitHub Pages 后（见下方「部署」），直接打开：

```
https://cxwan.github.io/ChristmasTree/
```

首页会自动给出推荐入口：

| 入口 | 适用 |
|------|------|
| `pc.html` | 电脑、平板横屏（16:9 构图） |
| `mobile.html` | 手机竖屏（全屏铺满，带重播/复位按钮） |

> 进入后需要**点一下画面**（「点击开始」），因为浏览器只允许在用户手势之后播放声音。

## 单文件版（音乐内嵌）

single.html 是**完全自包含**的版本：树、极光、雪、代码墙、祝福语**以及背景音乐**全部在一个文件里。

- 音乐以 data:audio/mpeg;base64,... 内嵌，不依赖 gm.mp3
- 文件约 1.9 MB（音频 1.3 MB @64 kbps + base64 膨胀 33%）
- 打开后点一下「点击开始」，动画与音乐在同一手势里同时开始（不会再需要点第二次）
- 页面上没有独立的音乐开关：音乐作为背景随页面一起运行，30% 音量、循环播放
- 适合直接发给别人、离线打开、或部署到任意静态托管

其中 pc-single.html 是同一套内嵌方案的 **PC 横屏版**。

其他两个入口（pc.html / mobile.html）仍然引用外部 gm.mp3。

## 效果

| PC · 横屏 | 手机 · 竖屏 |
|-----------|-------------|
| ![pc](preview-pc.png) | ![mobile](preview-mobile.png) |

## 操作

| 操作 | 效果 |
|------|------|
| 点击/轻触 | 开始动画 + 播放音乐（音量 30%，循环） |
| 按住拖动 | 绕树旋转、上下俯仰（查看树体） |
| 双击 | 视角复位 |
| `R` / **↻ 重播** | 动画与音乐同时从头开始 |
| `F` | 全屏 |
| `M` | 静音开关 |

手机版左下角另有 **↻ 重播**、**⟲ 复位** 两个按钮。

## 文件结构

```
.
├── index.html          导航页（按屏幕方向推荐入口）
├── pc.html             PC / 横屏版
├── mobile.html         手机 / 竖屏版
├── bgm.mp3             背景音乐（两版共用）
├── preview-pc.png
├── preview-mobile.png
├── FONT-LICENSE.txt    内嵌字体许可是 SIL OFL 1.1
└── README.md
```

`pc.html` 与 `mobile.html` 都是**自包含**的：样式、脚本、字体全部内联，唯独音乐是外部文件 `bgm.mp3`。

> 换歌：把新音频命名为 `bgm.mp3` 覆盖即可，不必改代码。
> 只是想静音演示：删掉 `bgm.mp3` 也能正常播放动画（会静默失败）。

## 本地预览

浏览器的 `file://` 对音频还算友好，但用本地服务器最稳：

```bash
# 在仓库目录下
python -m http.server 8000
```

- 电脑：`http://localhost:8000/`
- 手机（同一 Wi-Fi）：`http://<电脑局域网IP>:8000/`

## 部署到 GitHub Pages

1. 仓库 → **Settings** → **Pages**
2. **Source** 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)`
3. 保存后等 1 分钟左右，访问 `https://cxwan.github.io/ChristmasTree/`

之后手机浏览器直接输这个地址即可，也可以「添加到主屏幕」。

## 想改哪里

所有可调参数集中在两个 HTML 的 `<script>` 开头：

**`pc.html` / `mobile.html` 通用**

```js
const SETTINGS = Object.freeze({
  treeParticles: 76500,        // 树的粒子数（性能主要看这里）
  groundParticles: 14600,      // 地面星环粒子
  garlandTurns: 5.85,          // 绸带绕圈数
  rotationSpeed: 0.087,        // 自动旋转速度（弧度/秒）
  dustColor: [...],            // 冷蓝尘
  silverColor: [...],
  whiteColor: [...],
  greenColor: [0.58, 1.00, 0.64],   // 树梢松绿
  festiveRed: [...], festiveGold: [...],
  bloomThreshold: 0.20,
  bloomStrength: 1.53,
  phases: { /* 时间轴：每个动作的秒数 */ },
});
```

**树梢绿色的比例**：在 `makeTree()` 里搜索

```js
greenTip = length > .72 && random() < .55;
```

`length > .72` = 只取枝头，`< .55` = 枝头里 55% 的点变绿。

**祝福文字**：字体已内嵌（base64），换字体只需替换 `@font-face` 的 `src` 与 `createGreeting()` 里的 `font`。

**时间轴**：`SETTINGS.phases` 里的秒数决定 起跳 → 落水 → 画树 → 绸带 → 树顶 → 文字 的节奏。

## 兼容性

- Chrome / Edge / Safari / Firefox 新版均可
- 优先 WebGL2；不支持时自动降级到 Canvas 2D 渲染器
- 尊重系统「减少动态效果」：开启时直接显示定稿画面

## 致谢与授权

- **字体**：[Great Vibes](https://fonts.google.com/specimen/Great+Vibes)，SIL Open Font License 1.1，见 `FONT-LICENSE.txt`
- **音乐**：仓库自带 `bgm.mp3`，仅供演示，版权归原作者
- **渲染引擎**：基于一份第三方 WebGL 圣诞树作品改造（重写了文字、配色、交互与时间轴）。**若你打算以商业方式再分发，请先确认原引擎的授权**
- 本人新增/修改的部分（导航页、手机竖屏适配、交互、按钮、雪层、README）可自由取用
