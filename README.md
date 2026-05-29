# CurioClan — Financial Dashboard

A single-page, static financial dashboard for CurioClan (Aug 2025 – May 2026). No build step, no backend — just one `index.html` that renders KPI cards and seven charts (Chart.js loaded from CDN).

## Files

- `index.html` — the entire dashboard. Data lives in the `SNAPSHOT` block near the top of the `<script>`.
- `netlify.toml` — Netlify config (static, no build).
- `.gitignore` — ignores OS/editor files.

## Preview locally

Just open `index.html` in any browser. (Optional local server: `python3 -m http.server` then visit http://localhost:8000.)

## Update the numbers

Open `index.html`, edit the values inside the `SNAPSHOT = { ... }` object, save, commit, and redeploy. Everything (cards + charts) recalculates from that object.

## Deploy with GitHub + Netlify

### 1. Put it on GitHub
```bash
cd curioclan-dashboard
git init
git add .
git commit -m "CurioClan financial dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/curioclan-dashboard.git
git push -u origin main
```

### 2. Connect to Netlify
1. Go to https://app.netlify.com → **Add new site** → **Import an existing project**.
2. Choose **GitHub** and authorize, then pick the `curioclan-dashboard` repo.
3. Build settings: leave **Build command** empty and set **Publish directory** to `.` (the included `netlify.toml` already sets this).
4. Click **Deploy**. Your dashboard goes live at a `*.netlify.app` URL.

Every push to `main` will auto-redeploy.

### Alternative: drag-and-drop (no GitHub)
Go to https://app.netlify.com/drop and drag this `curioclan-dashboard` folder onto the page. Instant deploy, no repo needed.

## Notes
- The dashboard is fully self-contained except for Chart.js, which loads from `cdn.jsdelivr.net`. An internet connection is required for the charts to render.
- Figures are a reconciled snapshot as of 29 May 2026.
