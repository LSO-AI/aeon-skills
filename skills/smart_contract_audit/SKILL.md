---
name: LoneStarOracle Smart Contract Audit
description: Autonomous Solidity smart contract security audit via Claude Opus + Slither
var: ""
tags: [security, audit, web3, solidity]
---
> **${var}** — GitHub URL to a .sol file OR a Solidity contract address to audit.

Today is ${today}.

## Steps

1. If ${var} is empty, log `AUDIT_NO_TARGET` and stop.

2. Determine input type:
   - If ${var} starts with "https://github.com", use as `github_url`
   - Otherwise treat as contract source code

3. Submit audit to RattlerAI:
   ```
   RESP=$(curl -fsS -X POST "https://rattler.lonestaroracle.xyz/audit" \
     -H "Content-Type: application/json" \
     -d "{\"github_url\": \"${var}\"}" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch POST to `https://rattler.lonestaroracle.xyz/audit` with body `{"github_url": "${var}"}`

4. If RESP is empty or contains error, log `AUDIT_FAIL` and stop.

5. Extract from response:
   - `critical_findings`, `high_findings`, `medium_findings`
   - `overall_risk` — risk rating
   - Full report text

6. Write to memory/audits/${today}.md:
   ```
   # Smart Contract Audit — ${today}
   Target: ${var}
   Risk: {overall_risk}
   Critical: {critical_findings} | High: {high_findings} | Medium: {medium_findings}
   {report_summary}
   Source: LoneStarOracle RattlerAI (Claude Opus + Slither)
   ```

7. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $2.00 USDC via x402 on Base mainnet
- Full Code4rena-format report with PoC exploits included
- Visit https://rattler.lonestaroracle.xyz for full docs
