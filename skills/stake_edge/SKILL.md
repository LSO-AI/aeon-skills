---
name: LoneStarOracle StakeEdge
description: Compare primary crypto staking APY vs exchange rates — find the yield spread
var: "ETH"
tags: [staking, yield, crypto, defi, ethereum, solana]
---
> **${var}** — Asset to analyze. Options: ETH, SOL, ATOM, ADA, DOT, AVAX, MATIC. Leave empty for all assets.

Today is ${today}.

## Steps

1. Fetch staking yield comparison:
   ```
   URL="https://stake.lonestaroracle.xyz/report"
   [ -n "${var}" ] && URL="${URL}?symbol=${var}"
   RESP=$(curl -fsS "$URL" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with `https://stake.lonestaroracle.xyz/report?symbol=${var}`

2. If RESP is empty or contains error, log `STAKEEDGE_FAIL` and stop.

3. Extract key data:
   - `summary.biggest_exchange_spread` — which asset has the worst exchange rip-off
   - `summary.highest_protocol_yield` — best direct staking rate available
   - Per asset: `primary_protocol_apy`, `exchange_rates`, `max_spread_vs_protocol`
   - `ai_narrative` — yield intelligence summary

4. Write to memory/staking/${today}.md:
   ```
   # StakeEdge Report — ${var} — ${today}
   Protocol APY: {primary_protocol_apy}%
   Best Exchange: {best_exchange.name} {best_exchange.apy}%
   Spread (what you lose): {max_spread_vs_protocol}%
   {ai_narrative}
   Source: LoneStarOracle StakeEdge
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.05 USDC via x402 on Base mainnet
- Exchange rates: Coinbase, Kraken, Binance
- Live data: ETH via DeFiLlama, SOL via Solana RPC, ATOM via Cosmos LCD
- Visit https://stake.lonestaroracle.xyz for full docs
