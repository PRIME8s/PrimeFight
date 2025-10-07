# Prime8s Arcade Fighter — Deploy on GitHub & Vercel

This repo is ready to deploy on **Vercel** or **GitHub Pages**.

## 🕹 Features
- Touch + keyboard controls
- CPU toggle, health bars, round timer
- Loads GLB characters from `characters.json` (IPFS/Pinata URLs)
- Pure static site (HTML + CSS + JS). No build step required.

---

## 🚀 Deploy to Vercel (Recommended)
1. Create a GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "Prime8s Arcade Fighter"
   git branch -M main
   gh repo create prime8s-arcade-fighter --public --source=. --remote=origin
   git push -u origin main
   ```
2. Go to https://vercel.com → **Add New… → Project** → Import your repo.
3. Settings:
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: `.`
4. Deploy. Your site will be live at `https://<project>.vercel.app`

Vercel config is in `vercel.json`:
```json
{
  "version": 2,
  "public": true,
  "builds": [{ "src": "index.html", "use": "@vercel/static" }],
  "routes": [{ "src": "/(.*)", "dest": "/index.html" }]
}
```

---

## 🌐 Deploy to GitHub Pages
1. Push to GitHub (see step 1 above).
2. In the repo: **Settings → Pages**:
   - Source: `main` branch
   - Folder: `/ (root)`
3. Save. Live at `https://<your-user>.github.io/prime8s-arcade-fighter/`

> If the page shows a blank screen locally, serve via a local server (not `file://`) because `main.js` uses ESM imports.

---

## ⚙️ Local Dev
```bash
python3 -m http.server 8000
# open http://localhost:8000
```
or
```bash
npx http-server
```

---

## 🧩 Customization
- Add/remove GLB links in `characters.json`.
- Tweak damage/hitboxes in `main.js` (`doPunch`, `doKick`, `handleHits`).
- Update stage materials (floor/wall) in `main.js`.

## ❗ CORS Note
GLBs are fetched from Pinata. If any model fails to load on production, ensure the gateway allows cross-origin requests.

---

## 📁 Project Structure
```
index.html
styles.css
main.js
characters.json
vercel.json
.gitignore
README.md
```
