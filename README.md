# Aventis AI Landing Page

A single-page, static landing page for Aventis Learning Group's 2-day
classroom programme on Generative AI and Agentic AI. Plain HTML + CSS,
no build step, no framework.

## Project structure

```
.
├── index.html      # the entire page (markup + styles)
├── vercel.json     # static hosting config for Vercel
├── package.json    # optional local preview script
└── .gitignore
```

## Preview locally

No build tools are required — you can just open `index.html` directly
in a browser. If you'd rather run it through a local server:

```bash
npx serve .
```

Then visit the URL it prints (usually `http://localhost:3000`).

## Deploy to GitHub

```bash
git init
git add .
git commit -m "Initial commit: Aventis AI landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Replace `<your-username>/<your-repo>` with your actual GitHub repo path.
If the repo doesn't exist yet, create it first on github.com (an empty
repo, no README/license, so it doesn't conflict with this push).

## Deploy to Vercel

**Option A — Vercel dashboard (easiest)**
1. Go to [vercel.com/new](https://vercel.com/new)
2. Import the GitHub repo you just pushed
3. Framework preset: choose **Other** (it's a static site, no build
   command needed)
4. Click **Deploy**

**Option B — Vercel CLI**
```bash
npm i -g vercel
vercel
```
Follow the prompts (link to your Vercel account, confirm the project
name and directory). Running `vercel --prod` afterwards deploys to
your production URL.

## Updating the site

Edit `index.html` directly — all markup and CSS live in that one file.
Push to `main` and Vercel will automatically redeploy if you've linked
the GitHub repo (Option A above).

## Before going live

The following are placeholders in the current copy and should be
replaced with real values:
- The "Call Aventis" / "WhatsApp Aventis" / "Submit an Enquiry" buttons
  are plain text — wire them up to real `tel:`, `https://wa.me/`, and
  form links
- The two testimonials are placeholders
- Confirm SkillsFuture/WSQ funding details before publishing, since
  eligibility rules change
