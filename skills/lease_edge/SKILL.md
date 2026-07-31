---
name: LoneStarOracle LeaseEdge
description: Gulf of Mexico O&G lease intelligence — leases, auctions, portfolios
var: "active"
tags: [energy, oil-gas, leases, boem, data]
---
> **${var}** — Report type: "active" (active leases), "auctions" (BBG1 results), "portfolio:COMPANY" (company portfolio), "expiring" (expiring leases). Default: active.

Today is ${today}.

## Steps

1. Choose endpoint based on ${var}:
   - `active` → `https://lease.lonestaroracle.xyz/report?status=active&limit=20`
   - `auctions` → `https://lease.lonestaroracle.xyz/auctions`
   - `portfolio:Hess` → `https://lease.lonestaroracle.xyz/portfolio?company=Hess`
   - `expiring` → `https://lease.lonestaroracle.xyz/expiring?days=365`

2. Fetch the selected endpoint:
   ```
   RESP=$(curl -fsS "{chosen_url}" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch with the chosen URL.

3. If RESP is empty or contains error, log `LEASEEDGE_FAIL` and stop.

4. Extract key data based on report type:
   - Active: `summary.active_leases`, `upcoming_sales`, `ai_narrative`
   - Auctions: `total_bonus_usd`, `top_areas`, top bids by amount
   - Portfolio: `total_leases`, `active_leases`, company name from results
   - Expiring: `count`, list of leases with `days_to_expiry`

5. Write to memory/leases/${today}.md and log `SKILL_OK`.

## Notes
- Payment required: $0.15 USDC via x402 on Base mainnet
- BBG1 auction: Dec 10, 2025 — $299.8M total bonus, 180 bids across 20 areas
- Company names resolved (4,037 companies: Shell, BP, Chevron, Hess, Talos, etc.)
- Visit https://lease.lonestaroracle.xyz for full docs
