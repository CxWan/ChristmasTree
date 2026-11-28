# Project structure

This repository holds **two independent builds of the same Christmas scene**.
They are not responsive variants of one page: each is composed for its target
device, and neither loads a file from the other.

---

## 1. Tree

```text
ChristmasTree/
├── README.md
├── .gitignore
├── LICENSE
├── index.html                 ← hub page: links to both builds
│
├── desktop/
│   └── index.html             ← desktop entry point
│
├── mobile/
│   └── index.html             ← mobile entry point
│
├── assets/
│   ├── preview-desktop.png    ← README screenshot (not loaded by any page)
│   ├── preview-mobile.png     ← README screenshot (not loaded by any page)
│   └── FONT-LICENSE.txt       ← SIL OFL 1.1 text for the embedded font
│
└── docs/
    ├── DEPLOYMENT.md
    └── PROJECT_STRUCTURE.md
```

---

## 2. Entry points

| Build | File | URL after deployment | Target |
|-------|------|----------------------|--------|
| Desktop | `desktop/index.html` | `…/ChristmasTree/desktop/` | Desktop browsers, 16:9 window |
| Mobile | `mobile/index.html` | `…/ChristmasTree/mobile/` | Portrait phones |
| Hub | `index.html` | `…/ChristmasTree/` | Links to the two builds |

`index.html` at the root is a convenience page only. It contains no animation;
it exists so that the Pages root does not 404 and so visitors can pick a build.

---

## 3. Why each build is a single file

Both `desktop/index.html` and `mobile/index.html` are around **1.9 MB** and
contain everything they need:

| Content | How it is stored |
|---------|------------------|
| Styles | Two `<style>` blocks in the head |
| Scene, animation, interaction | One large `<script>` block |
| Great Vibes font | base64 WOFF2 inside an `@font-face` rule |
| Background music | 64 kbps MP3 as base64 in a `<script id="bgm-data">` text node (~1.7 MB of base64) |

At runtime the music is converted once:

```
<script id="bgm-data"> base64… </script>
        │
        │  atob → Uint8Array → new Blob([…], {type:'audio/mpeg'})
        ▼
    URL.createObjectURL(blob)  →  bgm.src = "blob:…"
        ▼
    <audio id="bgm" loop>  →  play() inside the user's first tap
```

The Blob route is used instead of a `data:` URI in the `src` attribute because
mobile browsers handle multi-megabyte `data:` URIs for media inconsistently.

**Consequence for maintenance:** there is no shared CSS/JS/asset layer, and
nothing in `assets/` is fetched at runtime. Editing one build can never break
the other.

---

## 4. What differs between the two builds

Same engine, different composition. The relevant knobs are all inside each
file:

| Aspect | Desktop | Mobile |
|--------|---------|--------|
| Stage | fixed 16:9, letterboxed | `100vw × 100dvh`, no letterbox |
| Camera | default framing | pulled back in portrait (`camera.zoom * 0.68`) and shifted vertically |
| Greeting | baseline at 93.2 % of height | 82.5 % of height, width = 82 % of screen (capped) |
| Code wall | `width: 25%`, tall column | `width: 35vw`, `height: 40dvh`, smaller font, top-left |
| Controls | text hints, bottom-right | two buttons, bottom-right + `env(safe-area-inset-*)` |
| Input | mouse drag, `R` / `F` / `M` | touch drag, on-screen buttons |
| Tree height | 2.54 world units | 2.794 (stretched +10 % for a slimmer silhouette) |

---

## 5. Where to change what

| Goal | File | Look for |
|------|------|----------|
| Colours, particle counts, timeline | both `index.html` | `const SETTINGS = Object.freeze({…})` |
| Tree height / silhouette | both | `const TREE_HEIGHT = …` |
| Camera framing on phones | `mobile/index.html` | the portrait branch, `cameraView(camera.yaw, …, camera.shiftY + …)` |
| Greeting position | both | `const y = portrait ? ch * … : ch * 0.932;` |
| Code wall size / font | both | `.winter-code` and `.winter-code pre` rules |
| Music volume / loop | both | `bgm.volume = 0.30` and `bgm.loop = true` |
| Button placement (mobile) | `mobile/index.html` | `#actions` rule |

---

## 6. Maintenance notes

- **Files are big.** Open them in an editor that handles multi-megabyte
  single-line files (the base64 audio is one line). VS Code is fine; be careful
  with tools that re-flow lines.
- **Do not split the base64 audio out** unless you also plan to host the MP3 —
  the whole point of the single file is that it works offline and from a
  `file://` path.
- **Keep the two builds independent.** A change requested for mobile should not
  be applied to desktop by default; the compositions were tuned separately.
- **Regenerating builds:** the two `index.html` files here are the authoritative
  artefacts. If a source copy exists elsewhere on your machine, remember that
  it is the *source*, not what is deployed — always compare sizes before
  overwriting.
- **Verify after editing:** open the file in a browser and confirm (1) the gate
  appears, (2) one tap starts both animation and music, (3) the greeting is in
  the script font, (4) the console is clean.
