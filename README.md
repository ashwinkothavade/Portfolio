# Ashwin Kothawade — Portfolio

Single-file static site. **No build step.** Just two files in this folder:

```
index.html
Ashwin-Kothawade-Resume.pdf
```

---

## Deploy in 60 seconds

### Option 1 — GitHub Pages (recommended, free, your existing GitHub)

```bash
# 1. Create a new repo on github.com (e.g. "portfolio" or "ashwinkothavade.github.io")
git init
git add .
git commit -m "Portfolio"
git branch -M main
git remote add origin https://github.com/ashwinkothavade/<repo-name>.git
git push -u origin main
```

Then in the repo on github.com:
**Settings → Pages → Source: Deploy from a branch → main / root → Save.**

Your site goes live at `https://ashwinkothavade.github.io/<repo-name>/`
(or just `https://ashwinkothavade.github.io/` if you name the repo `ashwinkothavade.github.io`).

To use a custom domain (`ashwin.dev` etc.): add a `CNAME` file with the domain, then point your DNS at GitHub.

### Option 2 — Netlify Drop (zero config, drag & drop)

1. Open <https://app.netlify.com/drop>
2. Drag this **whole folder** onto the page
3. Done — Netlify gives you a live URL instantly.
4. Set a custom name in the site settings.

### Option 3 — Vercel

```bash
npm i -g vercel
vercel
```

Follow the prompts. Vercel auto-detects it as a static site.

### Option 4 — Cloudflare Pages

`Create application → Upload assets → drag this folder.` Done.

---

## Test locally first

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

or with Node:

```bash
npx serve .
```

---

## Update workflow

When you edit `index.html`:

```bash
git add index.html
git commit -m "Update copy"
git push
```

GitHub Pages / Netlify / Vercel will redeploy automatically within a minute.

---

## Contact form

Currently posts to `https://formspree.io/f/xqenwqwg`. To replace with your own endpoint, search for `formspree.io/f/xqenwqwg` in `index.html` and swap in your form ID.

If the endpoint isn't reachable, the form falls back to opening the visitor's email client with the message pre-filled — so you never miss a message.
