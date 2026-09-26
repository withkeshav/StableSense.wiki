# Getting Started

## Requirements

Node.js 18 or newer. That is the whole list for the frontend.

## Run the dashboard locally

```
git clone https://github.com/withkeshav/StableSense.git
cd StableSense
npm install
npm run dev
```

## Build for production

```
npm run build:all
```

Use `build:all`, not `build`. The research hub is a **separate** Vite build that emits into `dist/research/`. Running plain `npm run build` empties `dist/` and deletes the hub, which then 404s. This has bitten this project in production before, which is why CI now builds both.

| Command | What it does |
|---|---|
| `npm run dev` | Development server, frontend only |
| `npm run build` | Main app only. **Wipes `dist/research/`** |
| `npm run build:research` | Research hub only, into `dist/research/` |
| `npm run build:all` | Both. Use this one |
| `npm test` | Unit tests (pure logic only, no network) |

## The optional backend

Live market data is fetched browser-direct, so the dashboard works with no backend at all. The optional backend in `backend/` adds history, so the charts can show a 90-day series.

```
cd backend
npm install
npm run fetch   # backfill history
npm start       # serves /api/healthz, /api/ai, /api/history on :8787
```

Backend secrets live only in `backend/.env`, which is git-ignored. Never commit it.

## If something looks wrong

- **The research hub 404s** after a deploy. You built with `npm run build` instead of `build:all`. Rebuild.
- **A chart is blank.** The dashboard degrades to a hyphen rather than showing a false number, so a blank field usually means the upstream source did not answer, not that the value is zero. That is deliberate.
- **Version mismatch.** `APP_VERSION` in `src/config.js`, `version` in `package.json` and the CHANGELOG should always agree. If they do not, that is a bug worth reporting.
