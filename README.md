# 🎄 Christmas Interactive Website

A self-contained, interactive Christmas scene for the web — **two independent builds**, one for desktop and one for mobile. Each is a single HTML file with the visuals, the embedded font **and the background music** packed inside: no build step, no CDN, no external asset requests.

> 一个完全自包含的圣诞主题交互网页，分为**桌面版**与**手机版**两个独立版本。每个版本都是一个单独的 HTML 文件，画面、字体与背景音乐全部内嵌，双击即可运行，无需任何构建工具或网络资源。

> **[⬇ Download v1.0.0](https://github.com/CxWan/ChristmasTree/releases/latest)** — offline, double-clickable HTML builds (desktop + mobile + zip bundle).

---

## ✨ Preview

| Desktop · 16:9 | Mobile · portrait |
| :---: | :---: |
| ![Desktop preview](assets/preview-desktop.png) | ![Mobile preview](assets/preview-mobile.png) |

---

## 🎯 What it is

The same scene, authored twice for two very different canvases:

- **Desktop** keeps a cinematic 16:9 frame (letterboxed, like a short film) with the tree centred, ornaments lit from the ground ring, and the code wall drifting on the left.
- **Mobile** is a portrait-native composition: the stage fills the viewport, the camera pulls back so the whole tree fits, the aurora becomes a full-height curtain, the greeting is scaled to the screen width, and controls move to a thumb-reachable corner above the safe area.

The particle tree and the animations are driven by the same WebGL2 renderer in both builds, but the composition, camera framing, text sizing and control placement are **deliberately not shared** — they are tuned per device instead of being one responsive page.

---

## 🚀 Features

### Shared
- **Particle Christmas tree** — tens of thousands of GPU points forming the canopy, the spiral garlands and the ground ring.
- **Aurora night sky** — a procedurally animated 2D canvas backdrop.
- **Snow** — an independent layer drawn in screen pixels, so flakes stay round at any aspect ratio.
- **Radiant star** — a four-point star with corona, rays and flickering glints on the tree top.
- **"Merry Christmas" greeting** — Great Vibes (embedded as a base64 WOFF2 subset), drawn with a silver gradient and a soft bloom.
- **Scrolling code wall** — a decorative Python listing, two identical copies plus a CSS `translateY(-50%)` loop, faded out on three edges with `mask-image`.
- **Embedded background music** — a 64 kbps MP3 stored as base64 inside the HTML, decoded at runtime into a `Blob` URL and played through a single `<audio>` element. 30 % volume, looping.
- **Opening gate** — the page waits for one tap/click; that same gesture starts both the animation and the music (browser autoplay policy).
- **Graceful fallbacks** — Canvas 2D renderer when WebGL2 is unavailable; `prefers-reduced-motion` still shows the finished frame.

### Desktop only
- 16:9 stage with letterboxing, framed for large screens.
- Static hint line in the bottom-right corner: `R` replay · drag to orbit · double-click to reset · `F` fullscreen · `M` mute.
- Mouse drag to orbit the tree around its axis.
- Keyboard shortcuts: `R` restart (animation + music from zero), `F` fullscreen, `M` mute.

### Mobile only
- **Portrait-native layout** — stage fills `100vw × 100dvh`, camera pulled back so the tree, the ground ring and the greeting all fit.
- **Touch drag to orbit** (`touch-action: none`, so the page never scrolls or zooms mid-gesture).
- **Bottom-right controls** — `↻ 重播` and `⟲ 复位`, positioned with `env(safe-area-inset-*)` so they clear the iPhone home indicator and the Android gesture bar.
- Greeting scaled to 82 % of the screen width and re-positioned together with the tree, so both move as one unit.
- Optimised render resolution (`devicePixelRatio` capped, height ceiling around 1080 px) for steadier frame rates on phones.

---

## 📁 Project structure

```text
Christmas-Website/
├── README.md
├── .gitignore
├── LICENSE                  # placeholder — licence still to be confirmed
├── index.html               # small hub page linking to both builds
│
├── desktop/
│   └── index.html           # desktop build (self-contained, ~1.9 MB)
│
├── mobile/
│   └── index.html           # mobile build (self-contained, ~1.9 MB)
│
├── assets/
│   ├── preview-desktop.png  # README screenshots
│   ├── preview-mobile.png
│   └── FONT-LICENSE.txt     # SIL OFL 1.1 for the embedded Great Vibes subset
│
└── docs/
    ├── DEPLOYMENT.md        # GitHub Pages guide + verification checklist
    └── PROJECT_STRUCTURE.md # file map, entry points, maintenance notes
```

| Directory | Purpose |
|-----------|---------|
| `desktop/` | Desktop entry. Everything it needs is inside `index.html`. |
| `mobile/` | Mobile entry. Everything it needs is inside `index.html`. |
| `assets/` | Documentation assets only — preview images and the font licence. **Nothing here is loaded by the pages.** |
| `docs/` | Deployment and maintenance documentation. |

> The two builds share no runtime files — no shared CSS, JS, font or audio file. That is intentional; see [`docs/PROJECT_STRUCTURE.md`](docs/PROJECT_STRUCTURE.md).

---

## 🌐 Live demo

Live on GitHub Pages (source: `main` → repository root).

| Version | URL |
|---------|-----|
| Hub | [cxwan.github.io/ChristmasTree](https://cxwan.github.io/ChristmasTree/) |
| Desktop | [cxwan.github.io/ChristmasTree/desktop/](https://cxwan.github.io/ChristmasTree/desktop/) |
| Mobile | [cxwan.github.io/ChristmasTree/mobile/](https://cxwan.github.io/ChristmasTree/mobile/) |

---------|---------------|
| Desktop | `https://cxwan.github.io/ChristmasTree/desktop/` |
| Mobile | `https://cxwan.github.io/ChristmasTree/mobile/` |

---

## 💻 Run locally

Both files also work straight from disk, but a local HTTP server is closer to production (and avoids `file://` quirks in some browsers).

**Option A — VS Code Live Server**

1. Open the project folder in VS Code.
2. Install the *Live Server* extension.
3. Right-click `desktop/index.html` (or `mobile/index.html`) → **Open with Live Server**.

**Option B — Python**

```bash
# from the project root
python -m http.server 8000
```

Then open:

- Desktop — <http://localhost:8000/desktop/>
- Mobile — <http://localhost:8000/mobile/> (narrow the window, or open it on a phone on the same Wi-Fi using your machine's LAN IP)

**Option C — just double-click** `desktop/index.html`. It is fully self-contained; the music and the font live inside the file.

> The first click/tap on the opening gate is required: browsers only allow audio with sound to start inside a user gesture.

---

## 🛠 Tech stack

| Layer | What is used |
|-------|--------------|
| Markup / styling | HTML5, CSS3 (`mask-image`, `clamp()`, `env(safe-area-inset-*)`, container queries for the code wall) |
| Logic | Vanilla JavaScript (ES2020) — no framework, no bundler, no npm dependencies |
| 3D rendering | WebGL2 + GLSL ES 3.00 (point sprites, additive blending, three-pass bloom) |
| 2D rendering | Canvas 2D (aurora backdrop, snow layer, greeting sprite) |
| Audio | `HTMLAudioElement` playing a `Blob` URL created from embedded base64 — no audio library |
| Font | Great Vibes, embedded as a base64 WOFF2 subset |

---

## ✅ Browser support

- Chrome / Edge / Brave — recent versions
- Safari (macOS and iOS) — recent versions
- Firefox — recent versions
- WebGL2 is preferred; without it the page falls back to a Canvas 2D renderer with the same composition.

---

## 📝 Credits & licence status

- **Font** — [Great Vibes](https://fonts.google.com/specimen/Great+Vibes) by TypeSETit, licensed under the **SIL Open Font License 1.1**. Full licence text and copyright notice: [`assets/FONT-LICENSE.txt`](assets/FONT-LICENSE.txt).
- **Background music** — bundled in the repository for demo purposes only; rights belong to the original creator.
- **Renderer** — the particle tree engine was adapted from a third-party WebGL Christmas tree project. If you plan to redistribute it commercially, verify the original engine's licence first.
- **Project licence** — **not chosen yet**, see [`LICENSE`](LICENSE). Common options:

  | Licence | What it means for this project |
  |---------|-------------------------------|
  | **MIT** | Anyone may use, modify and redistribute, including commercially, provided the copyright notice is kept. Shortest and most permissive; the usual choice for small visual demos. |
  | **Apache-2.0** | Like MIT but adds an explicit patent grant and requires marking modified files. More formal, common in corporate projects. |
  | **GPL-3.0** | Derivatives must stay GPL and ship source. Keeps the project open but blocks reuse in closed-source products. |
  | **CC BY-NC 4.0** | Not a software licence — fine for the artwork, forbids commercial reuse. |

  Until a licence file is added, the default is **all rights reserved**.

---

## 👤 Author

**CxWan** — <https://github.com/CxWan>
