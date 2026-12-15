# tianrong-huang.github.io

My personal homepage, published with GitHub Pages: **https://htr001.github.io/**

## What is here

| File | Purpose |
|---|---|
| `index.html` | The whole site: HTML and CSS in one file, no build step, no dependencies |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Preview locally

Open `index.html` in a browser, or serve the folder:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000/>.

## Publish

1. Create a **public** repository named exactly `htr001.github.io` (a new repository, no README).
2. In this folder:

```powershell
git init
git add -- index.html .nojekyll README.md
git commit -m "Publish portfolio homepage with projects section"
git branch -M main
git remote add origin https://github.com/htr001/htr001.github.io.git
git push -u origin main
```

3. On GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**.
4. Wait for the first deployment, then open <https://htr001.github.io/>.

## Updating later

Edit `index.html`, then `git add index.html`, `git commit -m "..."`, `git push`. Pages rebuilds automatically.
