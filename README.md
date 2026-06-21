# 🍸 The Next Pour

A live, public, single-page **"Strava for a night out"** — part bartender, part pacer, part
morning-after oracle, styled like a premium activity tracker. Open the link on your phone,
log the night as an *activity*, get honest drink math, keep water in the picture, and earn
bragging rights for the **responsible** stuff: pacing, hydration, smooth recovery, getting home.

> **Design principle (enforced in code):** every leaderboard, badge and streak celebrates
> moderation, hydration, pacing and getting home — **never** quantity consumed.

## What it does
- **Three real paradigms** (distinct routes): 🏠 Home (recipe from your cabinet), 🍻 Pub
  (recommends the exact drink to order + Shout Mode), 🍾 Theka (computes an exact shopping
  list within your budget, water & snack baked in).
- **Calibration engine** — Standard Drink Units, Widmark BAC estimate, hangover score.
  Labelled everywhere as a *rough estimate, never drive-safe*.
- **Strava layer** — per-night activity cards, stats dashboard (animated charts),
  achievement badges, hydration/pacing streaks, shareable Night Card, group leaderboard.
- **Liquid Motion UI** — Canvas fluid that tilts with the gyroscope, glassmorphism, a
  persistent glass HUD that fills with your drinks and clears when you log water.
- **Get-home-safe** — one-tap cab links, a pre-filled "heading home" SMS, and 112.

## Tech / architecture
- **Static, no backend, no login, no trackers.** All data lives in `localStorage` on each
  visitor's own device. "Open to all" = anyone can use the link, **not** that data is shared.
- Single self-contained **`index.html`** (HTML + CSS + vanilla JS, inline SVG drink art).
  Deliberately one file so it deploys with **zero config** and works on a weak connection.
- Self-test: open **`index.html?test`** (or run `runTests()` in the console) — proves the
  quarter math (180 ml @ 42.8% ≈ 4.4 SDU), the SDU formula, and the BAC curve.

## Run locally
```bash
# any static server works, e.g.
python3 -m http.server 4317
# then open http://localhost:4317
```
Or just double-click `index.html`.

## Deploy (pick one — all are free, root `index.html` = zero config)

**Netlify Drop (no CLI, fastest):** go to <https://app.netlify.com/drop> and drag this
folder in. Instant public URL.

**GitHub Pages:**
```bash
git remote add origin https://github.com/<you>/the-next-pour.git
git push -u origin main
# GitHub → repo Settings → Pages → Source: "Deploy from a branch" → main / root
```
Live at `https://<you>.github.io/the-next-pour/`. Redeploy = push to `main`.

**Vercel:** `npm i -g vercel && vercel --prod` (or import the repo on vercel.com).

**Cloudflare Pages:** `npm i -g wrangler && wrangler pages deploy . --project-name the-next-pour`.

## Editing
- Tunable constants live in the `CONFIG` object (drink math, serving sizes, ABV defaults).
- Seed data to extend: `PUB_MENU` (bar drinks), `THEKA_CATALOG` / `MIXERS` / `ESSENTIALS`
  (theka prices — placeholders, edit per city).
- Drink artwork: `drinkArt(type, family, size)` — swap in your own SVGs or open-licensed
  photos (drop into `/assets`, add an `ATTRIBUTIONS.md`; never trademarked brand logos).
