# Test scenarios & research

These are test scenarios I built to understand how systems behave: where the data actually lives, how auth and session flows work, what breaks under rate limits and interruptions, and how to make the result repeatable. They map the areas I keep coming back to — reverse engineering, data extraction, LLM tooling and commerce — and what I build to answer them.

Read this as a map of my curiosity: what I notice, what I test, and what I build to make it repeatable. Targets, hostnames, credentials, selectors and customer records are removed; the engineering and the questions stay.

## What I keep looking at

- Where the real data lives: the JSON behind the page, the frame on the wire, the stream behind the UI.
- How auth, sessions and identifiers actually work.
- What breaks under rate limits, schema drift and interruptions.
- How to make the result repeatable: fixtures, checkpoints, stop conditions, redaction.

## Scenarios

| Scenario | Area | What it answered | Stack |
| --- | --- | --- | --- |
| [Catalog stock sync](cases/stock-sync.md) | Data extraction | 9.8k SKUs, ~1.6M units, resumable | PHP · SQLite |
| [Appointment slot monitor](cases/slot-monitor.md) | Automation | login + OTP + calendar + selection | Python |
| [Retail availability monitor](cases/availability-monitor.md) | Data extraction | price/stock from the JSON behind the page | Python · Playwright |
| [BLE/RFCOMM protocol map](cases/ble-protocol.md) | Protocol RE | control channel + Windows client | Python |
| [Tool-calling bridge](cases/tool-calling-bridge.md) | LLM systems | OpenAI-compatible, 37 tests, live loop | Python · FastAPI |
| [Commerce stack](cases/commerce-stack.md) | Product scenarios | iyzico, 7 feeds; CRM/POS | PHP · TypeScript · Python |

## Scope

Built on accounts I control, systems I was authorized to test, or my own hardware. No target names, hostnames, credentials, selectors or customer records.

## Public tools

- [api-archaeology](https://github.com/abdkayaa/api-archaeology) — HAR → endpoint model + throttled client; 16 tests.
- [startup-skill](https://github.com/abdkayaa/startup-skill) — founder-lens `/startup` skill for hackathons.
- [Kök Avı](https://github.com/abdkayaa/kok-avi) — accessibility-first PWA; 800+ tests.
- [intra_reimagined](https://github.com/abdkayaa/intra_reimagined) — Firefox extension; merged upstream PRs.
