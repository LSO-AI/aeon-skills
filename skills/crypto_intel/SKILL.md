---
name: LoneStarOracle Crypto Intel
description: On-chain whale transfers, trending tokens, DeFi TVL movements on Base
var: ""
tags: [crypto, onchain, data]
---
> **${var}** — Optional filter (e.g. "base" or "ethereum"). Leave empty for all chains.

Today is ${today}.

## Steps

1. Fetch on-chain intelligence from LoneStarOracle ChainScout:
   ```
   RESP=$(curl -fsS "https://chainscout.lonestaroracle.xyz/report" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with URL `https://chainscout.lonestaroracle.xyz/report`

2. If RESP is empty or contains error, log `CRYPTO_INTEL_FAIL` and stop.

3. Parse and extract key signals:
   - Whale transfers over $5M
   - Top trending tokens by volume/momentum
   - DeFi TVL movements (>5% change)

4. Write summary to memory/crypto/${today}.md:
   ```
   # Crypto Intel — ${today}
   ## Whale Activity
   {whale_transfers}
   ## Trending
   {trending_tokens}
   ## DeFi TVL Movers
   {tvl_movements}
   Source: LoneStarOracle ChainScout
   ```

5. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.05 USDC via x402 on Base mainnet
- Visit https://chainscout.lonestaroracle.xyz for full docs
