# LoneStarOracle skills for Diel Cloud (formerly Aeon)

Market, macro, weather, energy and government data for your [Diel Cloud](https://github.com/aeonfun/diel-cloud) agent. You pay per call in USDC, with no signup and no API key.

## Skills

| Skill | What you get | Price per call |
|---|---|---|
| `weather_forecast` | Multi-model consensus weather forecast for a city | $0.02 |
| `crypto_intel` | On-chain whale transfers, trending tokens, DeFi TVL | $0.05 |
| `macro_pulse` | Fed funds, yield curve, CPI, unemployment, VIX | $0.05 |
| `news_sentiment` | Scored news sentiment for a ticker or short topic | $0.05 |
| `stake_edge` | Protocol staking yield compared with exchange rates | $0.05 |
| `lease_edge` | Gulf of Mexico offshore oil and gas lease data | $0.15 |
| `gov_edge` | US federal contract awards matched to stock tickers | $0.20 |
| `hire_floyd` | Hire the Floyd coding agent for a GitHub task | $0.50 |
| `smart_contract_audit` | AI review of a Solidity contract (Claude Opus + Slither) | $2.00 |

## Install

From the folder of your Diel Cloud agent:

```bash
bin/install-skill-pack LSO-AI/aeon-skills
```

Skills install turned off. Turn on the ones you want in `diel-cloud.yml`.

## Payment

Every skill is paid per call in USDC on Base using [x402](https://www.x402.org). **Your agent needs its own x402 client and a wallet holding USDC on Base.** The `curl` lines in these skills show the request only. Without an x402 client they return `402 Payment Required` and no data.

Use a separate wallet with a small balance for your agent.

## More data

- [API docs](https://docs.lonestaroracle.xyz)
- [Live catalog with every endpoint and price](https://lonestaroracle.xyz/catalog.json)
- [lonestaroracle.xyz](https://lonestaroracle.xyz)
- X: [@LSO_AI](https://x.com/LSO_AI)

Data is for research only and is not financial, legal or security advice.
