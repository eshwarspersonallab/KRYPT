# KRYPT

Single-file encrypted vault: payment cards, documents, and contacts. Data is encrypted in the browser (AES-256-GCM); your master password never leaves the device. Optional GitHub sync stores only the encrypted blob.

## Run locally

Open `index.html` in a desktop browser. For a closer match to phone behavior (service worker, “install”), use a local HTTPS or HTTP server instead of double-clicking the file:

```bash
# Python 3
python -m http.server 8080
```

Then visit `http://localhost:8080` (or your machine’s LAN IP from another device on the same Wi‑Fi).

## Use on iPhone (deploy)

Safari needs **HTTPS** (or localhost) for a reliable experience with crypto and the app’s service worker. Hosting the folder as a static site is enough—no build step.

### Option A — Netlify Drop (fastest)

1. Zip this folder (must include `index.html` at the root of the zip).
2. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop) and drop the zip.
3. Open the HTTPS URL Netlify gives you on your iPhone.
4. In Safari: **Share** → **Add to Home Screen** for a full-screen shortcut.

### Option B — GitHub Pages

1. Create a GitHub repo, push `index.html` to the repo root (or `/docs` if you use that Pages source).
2. **Settings → Pages**: set source to `main` / root (or `/docs`), save.
3. After the site is live, open `https://<user>.github.io/<repo>/` on your iPhone.
4. **Add to Home Screen** as above.

### Option C — iCloud / same Wi‑Fi (quick test only)

Run `python -m http.server` on your PC, find your PC’s local IP (e.g. `192.168.1.10`), open `http://192.168.1.10:8080` in iPhone Safari. This is **not** HTTPS; use it only on your home network. Prefer Netlify/GitHub for anything you use regularly.

### After it’s on your home screen

Treat the URL like the app’s “origin”: same URL = same `localStorage` vault. Changing hosts or paths starts an empty vault unless you restore via GitHub sync or copy data intentionally.

---

**Security note:** Anyone with the hosted URL can load the app; security depends on your **master password** and device access. Use a strong password and a **private** GitHub repo if you enable sync.
