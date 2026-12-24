# Plate Bank — download page

The page managers open to download and install the real app. Static files only, no
scripts: host it anywhere that serves files over HTTPS (GitHub Pages, Cloudflare Pages).

| File | What |
|---|---|
| `index.html` | The page: download button + 5 install steps (Marathi, small English) |
| `MatoshreePlateBank.apk` | The real app. **Always this name**, so the link never changes |
| `logo.png`, `app-icon.png`, `favicon.png` | From `Frontend/assets` |

Never put the TEST app here.

This folder is its own **public** git repo `sidd-gits/pba_downloadpage`, published with GitHub
Pages (Settings → Pages → Deploy from branch `main`, folder `/ (root)`) at
**https://sidd-gits.github.io/pba_downloadpage/**. The main private repo ignores it.

## New APK

1. Copy the new real APK over `MatoshreePlateBank.apk` (same name).
2. In `index.html` change the version (two places near the top: "आवृत्ती …" and
   "Version …") and, at the bottom under "File check", the version, size in bytes and
   SHA-256 (`Get-FileHash MatoshreePlateBank.apk` in PowerShell).
3. In this folder: `git add -A`, `git commit -m "App 1.2.x"`, `git push`.

Updates sent over the air (`npm run ota`) need no change here: installed apps get them.

`noindex` keeps search engines away, but anyone with the link can download the APK.
That's fine: it holds no secrets, and nobody sees any data without a login.
