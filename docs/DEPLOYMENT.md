# Deployment — GitHub Pages

This project needs no build step. Pages simply serves the repository as static
files, so "deployment" means pointing Pages at the right branch and folder.

- Repository: <https://github.com/CxWan/ChristmasTree>
- Branch: `main`
- Pages source: **root** (`/`)
- Expected base URL: `https://cxwan.github.io/ChristmasTree/`

---

## 1. Enable GitHub Pages

1. Open <https://github.com/CxWan/ChristmasTree/settings/pages>
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. **Branch**: `main` · **Folder**: `/ (root)` → **Save**.
4. Wait for the first build (usually 30–90 s). The page reloads with a banner
   showing the published URL once it is live.

> Status: **enabled** — Pages serves `main` / `(root)` and the first build
> completed successfully. The steps below document how it was set up, and how
> to re-do it if the setting is ever reset.

### Custom domain (optional)

Add a `CNAME` file at the repository root containing only the domain, then
configure the DNS record with your provider. Not required — the default
`*.github.io` address works on its own.

---

## 2. URLs after deployment

| Entry | URL |
|-------|-----|
| Hub page | `https://cxwan.github.io/ChristmasTree/` |
| Desktop build | `https://cxwan.github.io/ChristmasTree/desktop/` |
| Mobile build | `https://cxwan.github.io/ChristmasTree/mobile/` |

Trailing slashes matter: `desktop/` resolves to `desktop/index.html`.
Without the slash, Pages redirects automatically — if the redirect ever fails,
use the trailing-slash form.

For the phone, the mobile URL is the one to bookmark. On iOS/Android you can
then use **Add to Home Screen** for a full-screen, chrome-free experience.

---

## 3. Verifying a deployment

Work through this list after the first build finishes:

1. **Hub page loads** — `…/ChristmasTree/` shows two cards (desktop and mobile).
2. **Desktop build loads** — the 16:9 scene appears with letterboxing and the
   opening gate reads 「点击开始」.
3. **Tap/click the gate** — the tree starts growing *and* the music starts
   within the same gesture. No second tap should ever be needed.
4. **Audio actually plays** — the file is embedded, so there is no network
   request for an `.mp3`. If you hear nothing:
   - check the device's silent switch / media volume first;
   - open `…/desktop/?audio=debug` — a small status line appears in the
     bottom-left showing `paused / ready / dur / err / src`. `dur` should read
     `170.7`; `err=none`.
5. **Fonts render as script** — the greeting must appear in Great Vibes, not in
   a fallback serif. It is embedded, so a wrong font means the base64 block was
   corrupted during a copy/paste edit.
6. **Code wall scrolls** — the left-hand code column should drift upward
   smoothly and loop without a visible jump.
7. **Mobile build** — open `…/mobile/` on a phone: the scene fills the screen,
   no letterboxing, controls sit bottom-right above the home indicator.
8. **No console errors** — open DevTools → Console on both pages.

### Common deployment problems

| Symptom | Cause / fix |
|---------|-------------|
| 404 on every URL | Pages not enabled, wrong branch, or wrong folder. |
| 404 only on `desktop/` | Folder/file case mismatch — GitHub Pages is case-sensitive (`Desktop/` ≠ `desktop/`). |
| Page loads but is blank | The HTML was truncated during editing (the file is ~1.9 MB — check the file size in the repo). |
| Music silent only on iPhone | Hardware silent switch, or Web Audio muted by the OS. Not a code bug. |
| Music silent in WeChat's browser | Handled by `WeixinJSBridgeReady`; if it still fails, open in Safari/Chrome instead. |
| Build fails | See **Actions → pages build and deployment** for the log. |

---

## 4. Updating the site later

```bash
git add .
git commit -m "describe your change"
git push origin main
```

Pages rebuilds automatically on every push to `main` (usually within a minute).
Hard-refresh the page (`Ctrl`/`Cmd` + `Shift` + `R`) if you still see the old
version — GitHub's CDN caches for a few minutes.

To update only one build, edit that single file:

- `desktop/index.html` — desktop composition
- `mobile/index.html` — mobile composition

Everything each page needs (font, audio, script, styles) is inside that file,
so there is nothing else to rebuild or upload.

---

## 5. Repository hygiene

- Keep both builds under ~2 MB each; GitHub Pages serves files up to 100 MB,
  but a 1.9 MB HTML is already slow on a mobile connection.
- The repository's hard limit is 1 GB and Pages sites are capped at 1 GB.
- Never commit a GitHub token, `.env` file or private key. The `.gitignore`
  already covers the usual cases.
