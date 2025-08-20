
# FPL Bot — Score & Draft (Vercel-ready)

A minimal Next.js app that lets users:
- Upload an **FPL team screenshot** (OCR via Tesseract.js) to detect player names
- Score each player **out of 100** with a transparent breakdown:
  - **Form** = points per game over **last 5** matches
  - **Expected Minutes** = average minutes over **last 3** matches **×** injury status
  - **Fixtures** = next 3 fixtures difficulty mapped to 0–100
  - **xGI per 90** = (xG + xA) / 90 from last 5
  - **Ownership** = selected by percent
- Browse all players, add/remove like a draft sandbox
- Get **transfer suggestions** within a given budget

> Public FPL endpoints are proxied by serverless API routes for CORS & caching.

## 1) Setup

```bash
npm i
npm run dev
```

Open http://localhost:3000

## 2) Deploy to Vercel

```bash
npm i -g vercel
vercel
vercel --prod
```

> No env vars needed. You **can** set `NEXT_PUBLIC_BASE_URL` to your deployed URL to reduce extra hops between routes.

## 3) How scoring works

Weights (can be tuned in `app/api/score/route.js`):

- **Form (PPG last 5)** — 30%
- **Expected Minutes (avg last 3 × injury)** — 30%
- **Fixtures (next 3 difficulty)** — 20%
- **xGI per 90 (last 5)** — 15%
- **Ownership (safety)** — 5%

Normalizations:
- 8 PPG ⇒ 100
- 90 minutes ⇒ 100
- Fixture difficulty 1..5 ⇒ 100..0
- xGI/90 of 0.8 ⇒ 100
- Ownership 60% ⇒ 100

Injury factor:
- status `a`=1.0, `d`=0.7, `u`=0.8, others (`i`,`s`,`n`)=0.2

## 4) Notes

- OCR quality depends on screenshot clarity. Manual add via Player Browser is available.
- API calls are rate-limited by batching (10 at a time) to be gentle on FPL endpoints.
- Transfer suggestions pick top alternatives by position/price range and compute full scores server-side.
