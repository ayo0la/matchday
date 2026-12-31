# Matchday

Live football scores, fixtures and league tables in one place. Live at [matchday-sooty.vercel.app](https://matchday-sooty.vercel.app).

## What it does

- **Live scores** that refresh every minute
- **Fixtures and standings** for the Premier League, La Liga, Bundesliga, Serie A, Ligue 1 and the Champions League
- **League filter** to follow only the competitions you care about
- **Match alerts**: the app compares each refresh with the last one and shows a toast at kick-off, goals, half-time and full-time. You choose which alerts you get.

## Stack

Next.js, React, TypeScript and CSS Modules. Data comes from [football-data.org](https://www.football-data.org). Tests run on Jest.

## Run it

```bash
npm install
npm run dev
npm test
```

You need a free football-data.org API key in `.env.local` as `FOOTBALLDATA_KEY`.
