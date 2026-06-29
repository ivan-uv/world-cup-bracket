# World Cup Family Bracket

Small Next.js app for a family 2026 World Cup knockout bracket pool.

## What it does

- Name entry, then a full knockout bracket picker.
- One starter point for everyone because Canada 1, South Africa 0 is already filled in.
- Scoring: 1 point for the correct winner, 2 points for the exact score.
- Tied knockout scores can be entered as tied scores, with the selected team treated as the penalty winner.
- Leaderboard updates from saved family entries.
- Nightly Vercel cron refreshes results from the ESPN public scoreboard feed.

## Local setup

```bash
npm install
npm run dev
```

Without Supabase environment variables, the app runs in local-only mode and saves picks in this browser.

## Supabase setup

1. Create a Supabase project.
2. Open the SQL editor and run `supabase/schema.sql`.
3. Add these environment variables locally and in Vercel:

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
CRON_SECRET=make-this-a-long-random-string
```

The service-role key stays server-side in Next.js API routes. The browser never receives it.

## Deploy

Deploy this repo to Vercel. The included `vercel.json` runs `/api/refresh-results` every day at 10:00 UTC.

Manual refresh:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" https://your-app.vercel.app/api/refresh-results
```

## Making it a sendable link

The easiest shareable version is Vercel plus Supabase.

1. Put this folder in a GitHub repo.
2. Create a Supabase project.
3. Run `supabase/schema.sql` in the Supabase SQL editor.
4. Create a Vercel project from the repo.
5. Add these Vercel environment variables:

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
CRON_SECRET=make-this-a-long-random-string
```

6. Deploy the Vercel project.
7. Open the production URL once and run a manual refresh:

```bash
curl -H "Authorization: Bearer $CRON_SECRET" https://your-app.vercel.app/api/refresh-results
```

8. Send the Vercel production URL to family.

Vercel cron will call `/api/refresh-results` daily using the schedule in `vercel.json`. The endpoint also accepts the bearer token above for manual refreshes.

GitHub Pages is not a good fit for the current version because it needs server-side API routes for the service-role Supabase key and the nightly refresh. It could be made static with Supabase anonymous access and Row Level Security, but that is a different security model and more database-policy work.

## Data notes

The bracket topology follows FIFA's 2026 knockout bracket structure. The result refresh uses ESPN's public FIFA World Cup scoreboard endpoint because it exposes stable event IDs, status, scores, and winners.

Sources used while building:

- FIFA knockout bracket article: https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/knockout-stage-match-schedule-bracket
- ESPN scoreboard endpoint: https://site.api.espn.com/apis/site/v2/sports/soccer/fifa.world/scoreboard?dates=20260628-20260719
- AP match report for Canada 1, South Africa 0: https://apnews.com/article/canada-south-africa-score-world-cup-704407e25c4ec253daaa2803996d58b0
- Vercel Cron Jobs docs: https://vercel.com/docs/cron-jobs
