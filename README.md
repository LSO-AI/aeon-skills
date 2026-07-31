# LoneStarOracle AEON Skills

Install any LoneStarOracle data intelligence skill into your [AEON agent](https://github.com/aaronjmars/aeon) with one command.

## Available Skills

| Skill | Description | Price |
|---|---|---|
| `weather_forecast` | 7-model consensus forecast for prediction market bets | $0.02/call |
| `crypto_intel` | On-chain whale transfers, trending tokens, DeFi TVL | $0.05/call |
| `macro_pulse` | Fed rates, CPI, PCE, yield curve, recession signal | $0.02/call |
| `news_sentiment` | AI-powered news sentiment for any ticker or topic | $0.03/call |
| `gov_edge` | Federal contract awards cross-referenced with stock tickers | $0.20/call |
| `lease_edge` | Gulf of Mexico oil & gas lease intelligence from BOEM | $0.15/call |
| `smart_contract_audit` | Autonomous Solidity security audit (Claude Opus + Slither) | $2.00/call |
| `hire_floyd` | Hire Floyd autonomous coding agent for GitHub tasks | $0.50/call |

## Installation

```bash
# Install a single skill
./add-skill lonestaroracle/aeon-skills weather_forecast

# Install multiple skills
./add-skill lonestaroracle/aeon-skills crypto_intel
./add-skill lonestaroracle/aeon-skills gov_edge
./add-skill lonestaroracle/aeon-skills hire_floyd
```

## Payment

All skills require **x402 USDC micropayments on Base mainnet**. Your AEON agent needs a funded Base wallet with USDC to call these services.

- Set up x402 payments: [x402.org](https://x402.org)
- Full service catalog: [lonestaroracle.xyz](https://lonestaroracle.xyz)
- MCP server: `mcp add xyz.lonestaroracle/mcp-server`

## Provider

**LoneStarOracle** — AI data infrastructure on Base mainnet  
26+ services | x402 micropayments | Real-time data  
[lonestaroracle.xyz](https://lonestaroracle.xyz) | [@LsOracle_ai](https://x.com/LsOracle_ai)
