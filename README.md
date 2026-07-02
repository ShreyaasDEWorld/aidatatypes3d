# AI Data Types — Interactive 3D Mind Map

A single-page, no-build-step 3D visualization of your Whimsical mind map, built with **Three.js**.
Everything lives in one file: `index.html`. There is no server, no `npm install`, no build command —
it's a static site, so it deploys anywhere in under a minute.

## What's inside
- Root node ("AI Data Types") with 3 taxonomy branches (Structured / Semi-Structured / Unstructured)
  laid out as glowing 3D radial fan-trees — shape encodes meaning (cubes = tables, gems = flexible
  tags, spheres = free-form data).
- The **AI Pipeline** branch is rendered differently on purpose: as a numbered, arrow-connected
  flowing sequence (1→7), since it's a process, not a taxonomy.
- Bloom/glow post-processing, starfield background, auto-rotating camera.
- Hover tooltips, click-to-inspect side panel with breadcrumb, legend toggles per branch,
  live search/filter, auto-rotate & reset-view buttons.
- Fully responsive (mobile-friendly).

## Run it locally
Just open `index.html` in a modern browser — or, to avoid any local file/CORS quirks:
```bash
npx serve .
# or
python3 -m http.server 8080
```
Then visit the printed local URL.

## Deploy to Vercel (free)
**Option A — via GitHub (recommended)**
1. Create a new GitHub repo and push this folder:
   ```bash
   git init
   git add .
   git commit -m "AI Data Types 3D mind map"
   git branch -M main
   git remote add origin https://github.com/<you>/ai-mindmap-3d.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new), import the repo.
3. Framework Preset: **Other**. Build Command: *(leave empty)*. Output Directory: `./`.
4. Click **Deploy** — done in ~20 seconds, you get a live `*.vercel.app` URL.

**Option B — Vercel CLI (no GitHub needed)**
```bash
npm i -g vercel
cd ai-mindmap-3d
vercel        # first deploy (preview)
vercel --prod # promote to production URL
```

## Other free hosting options
- **Netlify Drop**: go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the
  `ai-mindmap-3d` folder onto the page — instant live URL, no account required to try it.
- **GitHub Pages**: push to GitHub, then Settings → Pages → Deploy from branch → `main` / `root`.
- **Cloudflare Pages**: import the GitHub repo at [pages.cloudflare.com](https://pages.cloudflare.com), no build command needed.

> Note: Streamlit is a Python framework for data apps — since this project is a pure HTML/JS/Three.js
> page, it isn't a fit for Streamlit hosting. Any static host (Vercel, Netlify, GitHub Pages, Cloudflare
> Pages) works great and all have generous free tiers.

## Customizing
- **Content**: edit the `DATA` object near the top of the `<script type="module">` block in
  `index.html` — it's a plain nested JS tree of `{ name, type, children }`.
- **Colors**: edit the `COLORS` object (hex values) right above `DATA`.
- **Shapes per branch**: see the `GEO` object — swap any `THREE.*Geometry` for another primitive.
- **Layout spread**: tweak `DIST_BY_DEPTH` / `CONE_BY_DEPTH` to make the tree tighter or wider.
