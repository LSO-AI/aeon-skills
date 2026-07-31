---
name: LoneStarOracle GovEdge
description: Federal contract awards cross-referenced with stock tickers for market signals
var: "10000000"
tags: [government, contracts, stocks, data]
---
> **${var}** — Minimum award size in USD. Default: $10M. Try 50000000 for mega-contracts only.

Today is ${today}.

## Steps

1. Fetch recent federal contract awards:
   ```
   RESP=$(curl -fsS "https://govedge.lonestaroracle.xyz/report?min_amount=${var}&days_back=7" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with URL `https://govedge.lonestaroracle.xyz/report?min_amount=${var}&days_back=7`

2. If RESP is empty or contains error, log `GOVEDGE_FAIL` and stop.

3. Extract:
   - `top_movers` — public companies that won contracts with stock data
   - `ai_narrative` — market intelligence summary
   - `summary.total_value_usd` — total contract value found

4. Write to memory/govedge/${today}.md:
   ```
   # GovEdge Report — ${today}
   Total contract value: ${summary.total_value_usd}
   ## Top Public Company Winners
   {top_movers}
   ## Market Intelligence
   {ai_narrative}
   Source: LoneStarOracle GovEdge | Data: USASpending.gov
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.20 USDC via x402 on Base mainnet
- Visit https://govedge.lonestaroracle.xyz for full docs and parameters
