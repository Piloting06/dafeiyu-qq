<div align="center">

<img src="assets/hero.svg" alt="Dafeiyu · QQ Community Bot Adapter" width="100%" />

# Dafeiyu QQ

[简体中文](README.md) | English

**Responsive group chat with hard boundaries around business actions.**

A strict TypeScript community-bot adapter for the official QQ Bot API and DSH—featuring deterministic Chinese commands, isolated capability contracts, and tool-free casual chat.

[![CI](https://github.com/Piloting06/dafeiyu-qq/actions/workflows/ci.yml/badge.svg)](https://github.com/Piloting06/dafeiyu-qq/actions/workflows/ci.yml)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-5266eb.svg)](LICENSE)
[![Node](https://img.shields.io/badge/Node-24.22.3-3c9b79.svg)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6.svg)](tsconfig.json)

[Getting Started](docs/getting-started.md) · [Architecture](docs/architecture.md) · [Backend Contract](docs/backend-contract.md) · [Security](docs/security.md) · [ADR-0001](docs/adr/0001-separate-chat-and-actions.md)

</div>

## Overview

```text
@大肥鱼 帮助        -> Concise command guide
@大肥鱼 签到 42     -> Explicit backend check-in callback (optional first-time site ID)
@大肥鱼 领取42      -> Natural Chinese commands without mandatory spacing
@大肥鱼 余额        -> Self-initiated balance query
@大肥鱼 今天辛苦啦  -> Casual chat with zero account or tool privileges
```

> This repository is a **standalone public adapter layer** extracted from production community deployments. It provides an offline synthetic demo, SDK middleware, DSH patching scripts, and formal backend capability contracts. Authentication, balance ledgers, and production dashboards remain owned by your backend.

## Capabilities

| Domain | Guarantees |
| --- | --- |
| **Group Interaction** | Official QQ `@` mentions, deterministic Chinese command routing, Beijing-time staggered greetings, trusted sender mentions |
| **Business Integration** | Explicit, toggleable capability client for claim, check-in, self-balance, and group approval |
| **Flow Control** | Beijing-time quiet hours, bounded queues, per-user cooldowns, event TTL checks, single-shot ID follow-up |
| **Execution Boundary** | Tool-free chat surface with zero file/process execution; public group messages never enter host agents |
| **Engineering Baseline** | Strict TypeScript, synthetic SDK event tests, source-baseline validation, reproducible builds & CI |

## 60-Second Offline Demo

Requires Node.js 24.22.3—no QQ credentials, LLM API keys, or backend server needed:

```sh
git clone https://github.com/Piloting06/dafeiyu-qq.git
cd dafeiyu-qq
npm ci --ignore-scripts --no-audit --no-fund
npm run demo
npm run check
```

Walks through **help -> missing ID -> immediate ID follow-up -> campaign deduplication -> daily check-in -> same-day deduplication -> self-balance** using synthetic SDK events and in-memory points.

## License & Credits

Released under [AGPL-3.0-only](LICENSE). Attribution and modification notes are documented in [NOTICE](NOTICE).
