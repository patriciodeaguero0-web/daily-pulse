# Daily Pulse

A single-page dashboard showing the most important news of the day (one story per sector, pooled and de-duplicated across major outlets) and a Market Pulse section with the 5 most relevant stocks from r/wallstreetbets and from a traditional movers watchlist. Everything refreshes automatically.

## Architecture

```
Browser  ──60s poll──►  /api/markets ─┐
         ──5min poll─►  /api/news   ──┤  Vercel serverless functions
                                      │  (keys stay server-side,
                                      │   tiered in-memory + CDN caching,
                                      │   per-source failure isolation)
                                      └──► Guardian · NYT · GNews · APITube
                                           BBC/CNN/Fox RSS · Finnhub · FMP
                                           ApeWisdom · Tradestie · Marketaux
                                           Alpha Vantage
```

- API keys live only in serverless environment variables — never in the browser.
- Every source is wrapped independently: if one is down or throttled, it is skipped and the last cached value is used. A quiet "may be delayed" toast appears instead of a blank section.
- Cache tiers: primary news/RSS 5 min · quotes 60 s · Reddit sentiment 15 min · Marketaux/APITube 45 min · FMP 30 min · Alpha Vantage 6 h (25/day quota). CDN caching (`s-maxage`) is layered on top so bursts of visitors don't multiply upstream calls.
- Only headline + short summary + link are ever shown, with a source badge linking to the original article.

## Deploy (about 10 minutes)

1. **Get the starred keys** (enough to launch — the rest can be added any time):
   - ★ `GUARDIAN_KEY` — https://open-platform.theguardian.com
   - ★ `NYT_KEY` — https://developer.nytimes.com (enable the *Top Stories API* on your app)
   - ★ `GNEWS_KEY` — https://gnews.io
   - ★ `FINNHUB_KEY` — https://finnhub.io
2. **Push this folder to a GitHub repo**, then import it at https://vercel.com/new (framework preset: *Other* — zero config needed).
3. **Add environment variables** in Vercel → Project → Settings → Environment Variables (see `.env.example`).
4. Deploy. Done — the page is live and self-refreshing.

Optional keys to add later: `APITUBE_KEY`, `MARKETAUX_KEY`, `FMP_KEY` (unlocks intraday sparklines + quote fallback), `ALPHAVANTAGE_KEY`. Benzinga's fee-free Basic News tier requires an AWS Marketplace subscription; wire it into `api/markets.js` alongside the other headline sources once subscribed.

### Local development

```bash
npm i -g vercel
npm install
cp .env.example .env   # fill in your keys
vercel dev             # serves the site + /api functions locally
```

## Rate-limit budget (worst case, defaults)

| Source        | Free limit  | Effective usage with caching                    |
|---------------|-------------|--------------------------------------------------|
| Guardian      | generous    | ≤ 10 sector calls / 5 min                        |
| NYT           | 500/day     | ≤ 9 section calls / 5 min (shared CDN cache)     |
| GNews         | ~100/day    | 1 call / 10 min ≈ 144 max → capped by CDN cache  |
| APITube       | 200/day     | 1 call / 45 min ≈ 32/day                         |
| Finnhub       | 60/min      | ~40 calls per 60 s refresh (quotes+news, cached) |
| FMP           | ~250/day    | cached 10–30 min, per displayed ticker only      |
| Marketaux     | ~100/day    | cached 45 min, 10 tickers ≈ 96/day worst case    |
| Alpha Vantage | 25/day      | retail top-5 only, cached 6 h ≈ ≤ 20/day         |
| RSS / ApeWisdom / Tradestie | none | cached 5–15 min anyway                  |

> GNews' 10-min cache is per warm serverless instance; the CDN `s-maxage` on `/api/news` (5 min) is what actually bounds upstream traffic under load. If you ever see 429s from GNews, raise `TTL.gnews` in `api/news.js`.

## Notes & known trade-offs

- **Sparklines**: with an `FMP_KEY`, cards show true 5-minute intraday lines. Without it, the frontend builds a session sparkline from successive 60-second quote polls (grows the longer the tab is open).
- **CNN RSS** feeds are historically flaky; they're wrapped to fail silently. Verify current feed URLs if a sector looks thin.
- **Market hours**: a simple US regular-session check drives the "Market closed — last session" label.
- **Serverless memory cache** resets on cold starts; the CDN cache headers cover that gap.
- This dashboard is informational only — not investment advice.
