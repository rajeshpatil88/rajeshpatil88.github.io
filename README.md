# Rajesh Patil — Portfolio

A single-page portfolio site. Plain HTML, CSS, and JavaScript — no framework, no build step.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole page (content lives here) |
| `styles.css` | All styling |
| `script.js` | Scroll reveal, active-nav, footer year |
| `favicon.svg` | Browser tab icon |
| `Rajesh_Patil_Resume.pdf` | Linked from the "View résumé" buttons |
| `.nojekyll` | Tells GitHub Pages to serve files as-is (no Jekyll processing) |

## Deploy to `rajeshpatil88.github.io`

This is a GitHub Pages **user site**, so the repo name has to match your username exactly.

1. Create a new repo named **`rajeshpatil88.github.io`** — the repo name must match your GitHub username exactly.
2. Upload every file in this folder to the **root** of that repo (not inside a subfolder). Easiest path: drag them all into the GitHub "upload files" page, or:
   ```bash
   git init
   git add .
   git commit -m "portfolio"
   git branch -M main
   git remote add origin https://github.com/rajeshpatil88/rajeshpatil88.github.io.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**. Under "Build and deployment", set **Source = Deploy from a branch**, branch **main**, folder **/ (root)**. Save.
4. Wait ~1 minute, then open **https://rajeshpatil88.github.io** — your site is live.

## Editing

All text content is in `index.html` — search for the section you want and edit the words directly. To change the accent colour, edit `--signal` at the top of `styles.css`. To swap the résumé, replace `Rajesh_Patil_Resume.pdf` (keep the same filename, or update the two `href` links in `index.html`).

## Local preview

Just open `index.html` in a browser, or run a tiny server:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Later: custom domain

If you buy a domain (e.g. `rajeshpatil.com`), add a file named `CNAME` containing just that domain, then set the DNS records at your registrar (A records to GitHub's IPs + a `www` CNAME). Your `github.io` URL keeps working too.
