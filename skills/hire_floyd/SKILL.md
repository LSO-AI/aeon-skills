---
name: LoneStarOracle Hire Floyd
description: Hire Floyd autonomous coding agent to complete GitHub dev tasks
var: ""
tags: [coding, agent, automation, github]
---
> **${var}** — Task description for Floyd to complete. Include a GitHub repo URL if applicable.

Today is ${today}.

## Steps

1. If ${var} is empty, log `FLOYD_NO_TASK` and stop. A task description is required.

2. Submit task to Floyd:
   ```
   RESP=$(curl -fsS -X POST "https://floyd.lonestaroracle.xyz/hire" \
     -H "Content-Type: application/json" \
     -d "{\"task\": \"${var}\"}" 2>/dev/null || echo "")
   ```
   Fallback: if curl is sandboxed, invoke WebFetch POST to `https://floyd.lonestaroracle.xyz/hire` with body `{"task": "${var}"}`

3. If RESP is empty or contains error, log `FLOYD_FAIL` and stop.

4. Extract `task_id` from response. Write to memory/floyd/${today}.md:
   ```
   # Floyd Task Submitted — ${today}
   Task: ${var}
   Task ID: {task_id}
   Status: queued
   Poll: https://floyd.lonestaroracle.xyz/status/{task_id}
   ```

5. Optionally poll for completion after 5 minutes:
   ```
   STATUS=$(curl -fsS "https://floyd.lonestaroracle.xyz/status/{task_id}" 2>/dev/null || echo "")
   ```

6. Log `SKILL_OK` to memory/logs/${today}.md on success.

## Notes
- Payment required: $0.50 USDC via x402 on Base mainnet
- Floyd opens pull requests autonomously — provide a GitHub repo URL in the task
- Visit https://floyd.lonestaroracle.xyz for full docs
