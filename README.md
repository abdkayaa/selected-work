# Selected work

Work I built for clients and for my own use: storefronts and payment flows, CRM and POS systems, data pipelines, automation, protocol work and LLM tooling. Each write-up covers the problem, the constraints, what I built and the result.

Targets, hostnames, credentials, selectors and customer records are removed; the engineering stays.

## What these have in common

- Finding where the real data lives: the JSON behind the page, the frame on the wire, the stream behind the UI.
- Working with real auth, sessions and identifiers.
- Surviving rate limits, schema drift and interruptions.
- Making the result repeatable: checkpoints, stop conditions, redaction.

## Work

| Project | Area | What it does | Stack |
| --- | --- | --- | --- |
| [Catalog stock sync](cases/stock-sync.md) | Data extraction | 9.8k SKUs, ~1.6M units, resumable | PHP · SQLite |
| [Appointment slot monitor](cases/slot-monitor.md) | Automation | login + OTP + calendar + selection | Python |
| [Retail availability monitor](cases/availability-monitor.md) | Data extraction | price/stock from the JSON behind the page | Python · Playwright |
| [BLE/RFCOMM protocol map](cases/ble-protocol.md) | Protocol RE | control channel + Windows client | Python |
| [Tool-calling bridge](cases/tool-calling-bridge.md) | LLM systems | OpenAI-compatible, live tool loop | Python · FastAPI |
| [Commerce stack](cases/commerce-stack.md) | Product | iyzico, 7 feeds; CRM/POS | PHP · TypeScript · Python |

## Scope

Built for clients on their own systems, on accounts I control, or on my own hardware. No target names, hostnames, credentials, selectors or customer records.

## Public tools

- [api-archaeology](https://github.com/abdkayaa/api-archaeology) — HAR → endpoint model + throttled client.
- [startup-skill](https://github.com/abdkayaa/startup-skill) — founder-lens `/startup` skill for hackathons.
- [Kök Avı](https://github.com/abdkayaa/kok-avi) — accessibility-first PWA; hackathon finalist.
- [intra_reimagined](https://github.com/abdkayaa/intra_reimagined) — Firefox extension; merged upstream PRs.
