# Travel HQ — Marketing Site (`thetravelhq.app`)

Static marketing site and interactive product showcase for **[Travel HQ](https://github.com/BadgerOps/travel-hq)**, styled in the **Aurora Field** (`08/20`) LED-matrix palette and hosted on **Cloudflare Workers Static Assets** (`travel-hq-www`).

## Structure

- `public/index.html` — Landing page with interactive animated GIF walkthrough tabs
- `public/pricing.html` — Free Starter vs. Family Pro ($39/year per household) pricing page
- `public/styles.css` — Aurora Field (`#89addb → #9ac69d → #477e48 → #0e251a → #050707`) editorial stylesheet
- `public/demo.html` — Standalone interactive multi-household Travel HQ simulator
- `public/assets/` — Live animated GIF walkthroughs captured from the running Travel HQ app
- `wrangler.toml` — Cloudflare Workers Static Assets configuration (`travel-hq-www`)

## Local Preview & Deploy

```bash
npm ci                 # install locked wrangler dependency
npm run dev            # preview locally on http://localhost:8787
npm run deploy         # deploy to Cloudflare Workers Static Assets
```

## Custom Domain (`thetravelhq.app`)

Once the `thetravelhq.app` DNS zone is active in Cloudflare, bind the apex custom domain in `wrangler.toml` (or Cloudflare Dashboard → Workers & Pages → `travel-hq-www` → Settings → Domains & Routes):

```toml
routes = [
  { pattern = "thetravelhq.app", custom_domain = true },
  { pattern = "www.thetravelhq.app", custom_domain = true },
]
```
