# GenAI & Agentic AI Bootcamp — Promo Page

A single-page, static promo site (Mentos-brand style) for the sponsored GenAI & Agentic AI Bootcamp. Plain HTML/CSS, no build step.

## Project structure

```
.
├── index.html      ← the whole page (edit this to change content/links)
├── vercel.json     ← static deployment config
├── package.json    ← optional, only used for local preview
└── .gitignore
```

## Run it locally

No install needed — just open `index.html` in a browser. Or, for a local server:

```bash
npm run dev
```

## Deploy: push to GitHub

```bash
cd genai-agentic-flyer
git init
git add .
git commit -m "Initial commit: GenAI & Agentic AI promo page"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

(Create the empty repo on GitHub first, at github.com/new — don't initialize it with a README so the push above doesn't conflict.)

## Deploy: connect to Vercel

**Option A — Vercel dashboard (no CLI needed)**
1. Go to [vercel.com/new](https://vercel.com/new) and sign in.
2. Click **Import Project**, select your GitHub repo.
3. Framework preset: choose **Other** (it's a static site — Vercel will serve `index.html` automatically).
4. Leave Build Command and Output Directory blank.
5. Click **Deploy**. You'll get a live `https://<project>.vercel.app` URL in under a minute.

**Option B — Vercel CLI**
```bash
npm i -g vercel
cd genai-agentic-flyer
vercel        # follow prompts, links repo to a new Vercel project
vercel --prod # ship it live
```

## Before going live — update these

- The two CTA buttons in `index.html` (`<a href="#" class="btn ...">`) currently point nowhere — swap `#` for a real phone/WhatsApp link (`tel:`/`wa.me/...`), email (`mailto:`), or signup form URL.
- Add the actual event date, time, and venue if you want them on the page.
- Update the footer/Aventis contact details if there's an official course landing page to link out to.
