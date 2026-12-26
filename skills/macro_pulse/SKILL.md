---
name: LoneStarOracle MacroPulse
description: Fed rates, yield curve, CPI, PCE, GDP, M2 with recession signal
var: ""
tags: [macro, economics, finance, data]
---
> **${var}** — Optional focus area (e.g. "inflation" or "rates"). Leave empty for full dashboard.

Today is ${today}.

## Steps

1. Fetch macroeconomic indicators:
   ```
   RESP=$(curl -fsS "https://macro.lonestaroracle.xyz/macro" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with URL `https://macro.lonestaroracle.xyz/macro`

2. If RESP is empty or contains error, log `MACRO_FAIL` and stop.

3. Extract key indicators:
   - Fed funds rate, 2s10s yield curve spread
   - CPI YoY, PCE YoY
   - Unemployment rate, GDP growth
   - M2 money supply change
   - Recession signal (if present)
   - AI narrative

4. Write to memory/macro/${today}.md:
   ```
   # MacroPulse — ${today}
   Fed Rate: {fed_funds_rate}% | 2s10s: {yield_curve}bps | CPI: {cpi}% | PCE: {pce}%
   GDP: {gdp}% | Unemployment: {unemployment}%
   ## Signal
   {ai_narrative}
   Source: LoneStarOracle MacroPulse | Data: FRED
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.05 USDC via x402 on Base mainnet
- Visit https://macro.lonestaroracle.xyz for full docs
