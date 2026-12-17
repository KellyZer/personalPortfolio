# Deploying the portfolio

This is a plain static site with no build step. These are the files that go live:

```
index.html     the page
favicon.svg    browser tab icon
assets/        images (webp) + gameplay video (mp4)
```

`originals/` holds the source photos. It is git-ignored and is never published.

## Preview locally

```bash
python3 -m http.server 4321
```

Then open http://localhost:4321.

## Option A: Cloudflare Pages / Netlify / Vercel (recommended)

1. Push this folder to a GitHub repo.
2. Import the repo in the host's dashboard. Framework: **None**. Build command: *(empty)*. Output directory: `/` (root).
3. Each `git push` redeploys the site.

If you don't want to use Git, **Netlify Drop** (app.netlify.com/drop) also works: drag this folder onto the page.

## Option B: GitHub Pages

Push to a repo, then go to **Settings → Pages → Deploy from branch → `main` / root**.

## Custom domain

1. Buy the domain (Cloudflare Registrar, Namecheap, Porkbun…).
2. In your host's dashboard, add the domain under **Custom domains**.
3. At your registrar, add the DNS records the host shows you. These are usually:
   - apex `yourname.com`: an `A`/`ALIAS` record (or Cloudflare handles it automatically)
   - `www`: a `CNAME` pointing to your host's address (e.g. `yourname.netlify.app`, `cname.vercel-dns.com`, `<user>.github.io`)
4. HTTPS is issued automatically within a few minutes to a few hours.

## After the domain is live

Social previews (LinkedIn, iMessage, X) need an **absolute** image URL. In `index.html`, change

```html
<meta property="og:image" content="assets/img-02-f663d4ae.webp">
```

to `https://yourdomain.com/assets/img-02-f663d4ae.webp`. Also consider adding
`<meta property="og:url" content="https://yourdomain.com/">`.
