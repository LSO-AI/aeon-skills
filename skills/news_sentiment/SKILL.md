---
name: LoneStarOracle News Sentiment
description: AI-powered news sentiment analysis for any ticker, crypto, or topic
var: "AAPL"
tags: [news, sentiment, finance, data]
---
> **${var}** — Ticker, crypto symbol, or topic to analyze. Default: AAPL.

Today is ${today}.

## Steps

1. Fetch news sentiment from LoneStarOracle:
   ```
   RESP=$(curl -fsS "https://news.lonestaroracle.xyz/news?query=${var}" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with URL `https://news.lonestaroracle.xyz/news?query=${var}`

2. If RESP is empty or contains error, log `NEWS_FAIL` and stop.

3. Extract:
   - `sentiment` — bullish/bearish/neutral
   - `score` — sentiment score
   - Top headlines with individual scores
   - AI summary

4. Write to memory/news/${today}.md:
   ```
   # News Sentiment: ${var} — ${today}
   Overall: {sentiment} ({score})
   {ai_summary}
   Top Headlines:
   {headlines}
   Source: LoneStarOracle NewsSentiment
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.05 USDC via x402 on Base mainnet
- Visit https://news.lonestaroracle.xyz for full docs
