# Deployment instructions

Three options depending on how you want to share the mockup. **Option A is fastest.**

---

## Option A — GitHub Pages (web UI, no terminal needed) · ~2 minutes

1. Go to github.com and click **New repository** (top right → "+" → "New repository")
2. Name: something like `tap-cover-mockup` · leave description blank · set **Public** · do NOT initialise with README (we have one)
3. On the empty-repo page, click **uploading an existing file**
4. Drag these four files into the upload box:
   - `index.html`
   - `README.md`
   - `_config.yml`
   - `.nojekyll`
   - `.gitignore`
5. Commit changes (green button at the bottom)
6. Go to **Settings → Pages** (left sidebar)
7. Under **Build and deployment**: Source = `Deploy from a branch`, Branch = `main`, Folder = `/ (root)` → click **Save**
8. Wait ~60 seconds, refresh the Pages settings screen — the URL will appear at the top
9. Share `https://<your-username>.github.io/tap-cover-mockup/` with Sebele

---

## Option B — GitHub Pages (command line) · ~1 minute if git is set up

```bash
cd /path/to/unzipped/folder
git init
git add .
git commit -m "Initial commit: Tap Cover WhatsApp mockup"
git branch -M main
git remote add origin https://github.com/<your-username>/tap-cover-mockup.git
git push -u origin main
```

Then enable Pages via Settings → Pages as in Option A step 6-7.

---

## Option C — Netlify Drop (no GitHub, instant, 30 seconds)

Best if you want a quick unguessable URL without setting up a repo:

1. Go to https://app.netlify.com/drop
2. Drag the entire unzipped folder (or just the `index.html`) onto the page
3. You get a URL like `https://random-name-abc123.netlify.app`
4. Sign in with email or GitHub to claim the site so it stays live

**Privacy note:** the URL is unguessable but technically public. If Sebele forwards the link, anyone with the link can view. For a truly private share, use a password-protected Netlify or Vercel deployment — happy to help set that up if needed.

---

## Custom domain (optional, for after Friday)

If FCB.ai wants `mockups.fcb.ai/bl-tapcover` or similar:

- GitHub Pages supports custom domains via **Settings → Pages → Custom domain**, requires DNS CNAME pointing `mockups.fcb.ai` → `<your-username>.github.io`
- Netlify has the same feature under **Domain management**

---

## Troubleshooting

**Pages URL shows a 404 after enabling:** wait another minute or two and hard-refresh. GitHub's first deploy can take 2-5 minutes.

**HTML renders as raw code:** `.nojekyll` didn't upload. Re-upload it (it's a zero-byte file — make sure it's present in the repo root).

**Emojis look broken:** the file is UTF-8 and all browsers handle it natively. If you see question marks, the file got corrupted during upload — re-upload `index.html` cleanly.
