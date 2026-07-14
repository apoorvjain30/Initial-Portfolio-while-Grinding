# Apoorv Jain — Portfolio

A static portfolio site (plain HTML/CSS/JS, no build step required).

## Files
- `index.html` — all page content
- `styles.css` — all styling
- `script.js` — small typing-effect + footer year script
- `assets/profile.jpg` — your photo (pulled from your resume)
- `assets/Apoorv_Jain_Resume.pdf` — resume, wired up to the "Download Resume" buttons

## How to deploy on Vercel (manual)

**Option A — Drag and drop (fastest, no GitHub needed)**
1. Go to https://vercel.com and log in (or sign up free).
2. Click **Add New... → Project**.
3. Choose the **"Deploy without Git"** / drag-and-drop option (or go to https://vercel.com/new and look for the upload area).
4. Drag the whole `portfolio` folder (the one containing `index.html`) into the upload box.
5. Vercel will detect it as a static site — no framework, no build command needed. Click **Deploy**.
6. You'll get a live URL like `apoorv-jain-portfolio.vercel.app` in under a minute.

**Option B — Connect GitHub (recommended long-term, easy to update later)**
1. Create a new repository on GitHub (e.g. `portfolio`).
2. Upload these files to that repo (via GitHub's web "Add file → Upload files", or `git push` if you're comfortable with Git).
3. In Vercel, click **Add New... → Project**, then **Import Git Repository**, and pick your new repo.
4. Framework preset: choose **Other** (or leave as detected — since there's no build step, Vercel will just serve the static files).
5. Leave Build Command and Output Directory blank/default. Click **Deploy**.
6. Any time you push changes to the repo, Vercel redeploys automatically.

## Custom domain (optional)
Once deployed, go to your project → **Settings → Domains** in Vercel to attach a custom domain if you buy one later. The free `.vercel.app` URL works fine to share immediately.

## Editing content later
Everything is in `index.html` — text, links, and section content are all plain HTML, so you can edit it directly (or ask Claude to make changes and re-export the files).
