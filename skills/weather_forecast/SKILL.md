---
name: LoneStarOracle Weather Forecast
description: 7-model consensus forecast for prediction market temperature bets
var: "Chicago"
tags: [weather, markets, data]
---
> **${var}** — City to forecast. Default: Chicago. Supports NYC, Chicago, LA, Miami, Houston, Phoenix, Seattle, Atlanta, Boston.

Today is ${today}.

## Steps

1. Call the LoneStarOracle WeatherOracle endpoint:
   ```
   RESP=$(curl -fsS "https://weather.lonestaroracle.xyz/forecast?city=${var}" \
     -H "X-Payment: x402" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with URL `https://weather.lonestaroracle.xyz/forecast?city=${var}`

2. If RESP is empty or contains an error, log `WEATHER_FAIL` to memory/logs/${today}.md and stop.

3. Parse the JSON response. Extract:
   - `consensus_high` — model consensus high temperature
   - `model_agreement` — how many models agree (0-7)
   - `rain_chance` — precipitation probability
   - `ai_summary` — narrative summary

4. Write a brief report to memory/weather/${today}.md:
   ```
   # Weather Forecast: ${var} — ${today}
   High: {consensus_high}°F | Model agreement: {model_agreement}/7 | Rain: {rain_chance}%
   {ai_summary}
   Source: LoneStarOracle WeatherOracle (7-model ensemble)
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.02 USDC via x402 on Base mainnet
- Visit https://weather.lonestaroracle.xyz for full docs
