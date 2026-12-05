# AutoBot — AI WhatsApp Auto-Reply from Your Own Knowledge Base

> **English** · [Bahasa Indonesia ↓](#autobot--balas-wa-otomatis-pakai-ai)

AutoBot answers customer WhatsApp messages for a small business using **only that business's own documents and Google Sheets**.
If a question is not covered by the knowledge base, the bot stays silent or hands the chat to a human. It does not guess
from general knowledge. The owner manages everything from a self-hosted web admin panel. Chat history and secrets stay on the
owner's own server.

![Dashboard](docs/screenshots/01-dashboard.png)

| Answer test: one answered from the docs, one rejected as out of context | Knowledge base |
|---|---|
| ![Answer test](docs/screenshots/02-answer-test.png) | ![Knowledge base](docs/screenshots/03-knowledge-base.png) |

More screenshots: [messages](docs/screenshots/04-messages.png) · [decision log](docs/screenshots/05-decision-log.png) ·
[brand settings](docs/screenshots/06-brand-settings.png) · [login with authenticator](docs/screenshots/07-login-totp.png).
All data in the screenshots is fictional ("Kedai Kopi Senja", a demo coffee shop).

## Features

- **Grounded answers with a relevance gate.** Documents (.md, .txt, .pdf, .docx, .csv, .xlsx, .json) are chunked and indexed
  with SQLite FTS5 (BM25). A message is answered only when the best match passes a relevance threshold. Otherwise it is logged as out of context.
- **Google Sheets as a live source.** Connect a sheet with a service account, map a tab as knowledge or catalog, preview it, and sync on a schedule.
  A sync that would delete more than half of the rows waits for the owner's approval.
- **Two answer modes.** *AI mode* uses Claude (Anthropic) or any OpenAI-compatible API (OpenAI, Gemini, DeepSeek, Groq, OpenRouter, custom endpoint).
  *Extractive mode* needs no AI key and replies with the matching passage and its source.
- **Conversation memory.** Per-contact short-term turns plus a compact long-term memory, kept at a bounded size.
- **Human handoff.** The bot hands a chat to an admin when asked or when it is unsure. The admin can take over a chat from the panel.
- **Admin panel.** Dashboard with reply-rate stats, live message inbox, answer tester, decision log, brand voice and conversion settings.
- **Security.** Single owner. Password (Argon2) plus mandatory TOTP and 10 recovery codes. WhatsApp OTP during setup.
  Server-side sessions with device list and revoke. Login throttling, CSRF/Origin checks, nonce-based CSP, and an audit log.
- **Split deployment.** The web panel never holds the WhatsApp session, AI keys, or Google keys. These live only in the worker.
  Docker Compose runs web, worker, and Caddy on separate networks. The web container has no internet access.
- **Operations.** Scripts for secret init, encrypted backup (`age`), restore, and reset.
- **Tests.** Unit and component tests with Vitest. A Docker end-to-end test drives the setup wizard, login, session, and SSE through Caddy
  against a stub worker, with no WhatsApp needed.

## Tech stack

| Layer | Technology |
|---|---|
| Web panel | Next.js 16, React 19, TypeScript, Bootstrap 5, Zod |
| Bot worker | Node.js 22, [Baileys](https://github.com/WhiskeySockets/Baileys) (WhatsApp Web), Anthropic SDK + OpenAI-compatible HTTP, pino |
| Knowledge | SQLite FTS5 search, pdf-parse, mammoth (.docx), read-excel-file (.xlsx), Google Sheets API |
| Database | SQLite via better-sqlite3 (one database for the web app, one for the worker) |
| Auth | Argon2 (`@node-rs/argon2`), TOTP, recovery codes, server-side sessions |
| Deploy | Docker Compose, Caddy (reverse proxy, automatic HTTPS), Docker secrets |
| Tooling | npm workspaces monorepo, esbuild, Vitest, Testing Library |

```
apps/web             admin panel: login, setup wizard, UI
apps/worker          bot: WhatsApp, reply pipeline, knowledge, Google Sheets sync, all bot secrets
packages/contracts   shared RPC names, schemas, types
deploy/              Dockerfiles, docker-compose, Caddy, backup/restore scripts, end-to-end test
```

## Quick start

**Local (development), Node 22:**

```bash
npm install
npm run dev          # worker on 127.0.0.1:4000, panel on http://localhost:3000
```

The one-time **setup token** is printed in the terminal. Local data lives in `.local-data/` (git-ignored).

**Docker (web + worker + Caddy):**

```bash
npm run docker:init  # once: creates secrets in deploy/secrets/
npm run docker:up
npm run docker:logs  # setup token is in the web log
```

**Tests:**

```bash
npm run typecheck
npm test
bash deploy/test/run.sh   # Docker end-to-end, stub worker
```

## Honest notes

- AutoBot uses **Baileys, an unofficial WhatsApp Web library**. This is against WhatsApp's terms of service, and a number can be banned.
  Use a **secondary number**, not your main business line.
- The architecture keeps all WhatsApp code behind one gateway in the worker, so it can be adapted to the official
  **WhatsApp Cloud API**.
- The UI is currently in Indonesian.

---

# AutoBot — Balas WA Otomatis pakai AI

<img src="build/autobot-logo.png" width="360" alt="AutoBot: WhatsApp support, automated" />

# AutoBot

---

**WhatsApp support, automated.** AI answers from your own knowledge base and hands the conversation to a human the moment the rules say so.

Built with Next.js 16, React 19, Node.js 22 and SQLite. **55 RPC methods behind one allowlist, 880 tests across 65 files, one owner account guarded by TOTP and step-up auth.**

[![Next.js](https://img.shields.io/badge/Next.js-16.4.6-30363d?style=flat-square&labelColor=30363d)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-30363d?style=flat-square&labelColor=30363d)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0.2-30363d?style=flat-square&labelColor=30363d)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22-30363d?style=flat-square&labelColor=30363d)](https://nodejs.org/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-30363d?style=flat-square&labelColor=30363d)](https://www.sqlite.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-30363d?style=flat-square&labelColor=30363d)](https://docs.docker.com/compose/)
[![Tests](https://img.shields.io/badge/Tests-880%20Passed-2ea043?style=flat-square&labelColor=2ea043)](https://vitest.dev/)
[![Typecheck](https://img.shields.io/badge/Typecheck-0%20Errors-8957e5?style=flat-square&labelColor=8957e5)](https://www.typescriptlang.org/)

[Preview](#-live-preview) • [Features](#-key-features) • [Architecture](#-architecture) • [Tech Stack](#-tech-stack) • [Quick Start](#-quick-start) • [Quality](#-quality-assurance) • [Deployment](#-production-deployment)

</div>

## 🖼️ Live Preview

No public URL is hosted. The panel runs at `http://localhost:3000` after the Quick Start; screenshots use fictitious numbers (`62800000010x`).

<p align="center"><img src="docs/screenshots/desktop-light_dashboard.png" width="100%" alt="Dashboard with daily counters, seven-day trend and quick-start checklist" /></p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-light_pesan-percakapan.png" width="100%" alt="Conversation list with status filters and handoff badges" /><br /><br /><strong>Messages</strong>: four status filters, take-over and hand-back, admin replies</td>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-light_pengetahuan.png" width="100%" alt="Knowledge page with files and Google Sheets sources" /><br /><br /><strong>Knowledge</strong>: files, Google Sheets sources, sample data</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-light_uji.png" width="100%" alt="WhatsApp-style answer sandbox" /><br /><br /><strong>Answer Sandbox</strong>: WhatsApp-style simulation before the bot goes live</td>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-light_log.png" width="100%" alt="Message log with sources and escalation reasons" /><br /><br /><strong>Log</strong>: sources, decision and escalation reason per reply</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-light_connector.png" width="100%" alt="WhatsApp connector, bot switch and service health" /><br /><br /><strong>Connector</strong>: WhatsApp session, bot switch, clock health</td>
    <td width="50%" align="center"><img src="docs/screenshots/desktop-dark_dashboard.png" width="100%" alt="Dashboard in dark theme" /><br /><br /><strong>Dark theme</strong>: same data, no separate build</td>
  </tr>
</table>

<details>
<summary>📐 Mobile layout</summary>

<p align="center">
  <img src="docs/screenshots/mobile-light_dashboard.png" width="240" alt="Mobile dashboard" />
  <img src="docs/screenshots/mobile-light_pesan-percakapan.png" width="240" alt="Mobile conversation view" />
  <img src="docs/screenshots/mobile-dark_dashboard.png" width="240" alt="Mobile dashboard in dark theme" />
</p>

</details>

---

## ✨ Key Features

| Module | Capabilities |
| :--- | :--- |
| **Dashboard (`buildDashboard`)** | Five counters (`replied`, `refused`, `handoff`, `errors`, `links`), a seven-day trend, and a four-step start checklist. |
| **Conversations (`ReplyPipeline`, `HandoffService`)** | Four status filters (all, needs admin, bot, taken over), take-over, hand-back, bulk switching via `chat:set-handling-bulk`, and admin send-as. |
| **Answer Gate (`decide`)** | SQLite FTS5 retrieval, a `0.6` coverage threshold, at most five hits per reply, and explicit `out_of_context` reasons. |
| **Policy Engine (`evaluateRules`)** | Six forced-handoff triggers, including sensitive keywords, two low-confidence turns, and `STALL_TURNS = 6` without progress. Deterministic rules run before the model suggestion. |
| **Knowledge Base (`chunkText`, `IndexStore`)** | Seven file extensions (`.md`, `.txt`, `.pdf`, `.docx`, `.csv`, `.xlsx`, `.json`), 500-token chunks with 80-token overlap, and reindex on demand. |
| **Google Sheets Connector** | Multiple read-only sources, preview before sync, change confirmation, and an owner-approved domain allowlist for checkout links. |
| **Brand Studio** | Six tabs (identity, conversion rules, links, leads, hours, reply behavior), 20 retained versions, presets, import/export, and chat preview. |
| **AI Settings** | Seven providers: Claude, OpenAI, DeepSeek, Gemini, Groq, OpenRouter and any OpenAI-compatible endpoint. Keys stay in the worker. |
| **Auth & Security** | Argon2id passwords, mandatory TOTP, 10 recovery codes, WhatsApp OTP, 10 step-up RPC methods, device revocation, 30-minute idle and 12-hour absolute sessions. |
| **RPC Contract (`packages/contracts`)** | 61 channels (55 methods + 6 events), two principals (`owner`, `setup`), and four methods for the setup wizard. |

---

## 🏗️ Architecture

```mermaid
flowchart LR
  Owner["👤 Owner (browser)"] -->|HTTPS| Caddy["Caddy<br/>only public listener"]
  Caddy -->|edge network| Web["apps/web<br/>Next.js · auth · TOTP · BFF"]
  Web -->|"RPC + SSE · WORKER_TOKEN"| Worker["apps/worker<br/>Baileys · gate · rules · knowledge"]
  Worker <-->|WebSocket| WA["WhatsApp"]
  Worker -->|HTTPS · BYOK| AI["AI provider"]
  Worker -->|read-only| Sheets["Google Sheets API"]
  Customer["👤 Customer"] <--> WA
```

- **Credential isolation.** `apps/web` never holds the WhatsApp session, AI key or Google key; only `apps/worker` mounts `ENGINE_SECRET_KEY`. A compromised panel cannot impersonate the bot.
- **Allowlist-first RPC.** Every call is checked against `rpc-policy.ts`; unlisted methods are refused, `setup` may call only four, and ten destructive methods require password re-entry within `REAUTH_WINDOW_MS` (10 minutes).
- **Retrieval before generation.** `decide()` rejects empty or weak matches at `0.6`, so the model sees at most five grounded chunks; low-confidence and stalled conversations escalate instead of guessing.
- **One socket, one writer.** `instance-lock.ts` keeps a single Baileys connection, and SQLite runs in WAL mode with forward-only migrations (`db.ts`).

---

## 🛠️ Tech Stack

- **Backend:** `next@16.4.6`, `react@19.3.1`, `@whiskeysockets/baileys@7.0.0-rc14`, `@anthropic-ai/sdk@1.8.0`, `pino@10.4.0`, `zod@4.6.7`, `better-sqlite3@13.2.0`
- **Knowledge:** `pdf-parse@2.4.5`, `mammoth@1.13.0`, `read-excel-file@9.3.20`, Google Sheets API, SQLite FTS5 (`unicode61 remove_diacritics 2`)
- **Frontend:** `bootstrap@5.3.9`, `bootstrap-icons@1.13.2`, `@fontsource/inter@5.3.0`, `qrcode@1.5.4`, React Server Components
- **Security:** `@node-rs/argon2@2.2.2`, TOTP, HMAC-hashed OTP challenges, AES-GCM secrets encrypted with a 32-byte key
- **Quality & Verification:** `typescript@7.0.2` (strict), `vitest@5.1.0`, `@testing-library/react@16.3.3`, Docker E2E suite with a stub worker
- **Infrastructure:** `docker compose`, Caddy (automatic HTTPS), Node.js 22 slim images, four networks, three file-mounted secrets

---

## 🚀 Quick Start

Requires Node.js 22 and npm; Docker is only needed for the container path.

```bash
git clone https://github.com/sakeeo/AutoBot.git autobot && cd autobot
npm install
npm run dev                 # web + worker, http://localhost:3000
```

Docker path — Caddy in front, web and worker isolated:

```bash
npm run docker:init         # creates 3 secrets in deploy/secrets/ (never commit)
npm run docker:up           # builds and starts caddy, web, worker
npm run docker:logs         # read the setup token from the web log
```

| Credential | Source |
| :--- | :--- |
| Setup token | Printed by `npm run dev`, or by `npm run docker:logs`; single use |
| Owner WhatsApp number | Entered in the wizard; must differ from the bot number |
| Username / password | Chosen in the wizard after WhatsApp is linked |
| TOTP secret + 10 recovery codes | Enrolled in the wizard; shown once |

> ⚠️ The setup token, owner number and `deploy/secrets/*` are credentials. Enter the number only in the wizard — never in a file, commit, or chat. Keep `deploy/secrets/` out of backups.

Key environment variables: `APP_URL`, `WORKER_URL`, `WORKER_TOKEN_FILE`, `AUTH_SECRET_KEY_FILE`, `ENGINE_SECRET_KEY_FILE`, `SESSION_IDLE_MINUTES` (5–1440, default 30), `SESSION_ABSOLUTE_HOURS` (1–168, default 12).

---

## ⚙️ Operations

There is no external job queue: `ReplyPipeline` is in-process and event-driven, and SSE carries `evt:message`, `evt:status` and `evt:handoff` to the panel.

- **Clock watchdog.** `clock-monitor.ts` samples the HTTPS `Date` header every six hours; `/api/health` exposes `worker.clock.skewMs` and warns from 10 seconds.
- **Health and restarts.** Both containers define health checks and `restart: unless-stopped`; web and worker run read-only with `cap_drop: ALL`.
- **Backups.** `deploy/scripts/backup.sh` copies both SQLite databases online plus the WA session and knowledge files, encrypts with `age`, and prunes archives older than 14 days.
- **Account recovery.** `npm run reset-account` deletes only owner credentials; sessions, knowledge and conversations remain. `deploy/scripts/reset.sh` erases everything.

```bash
npm run reset-account            # local; stop npm run dev first
npm run docker:reset-account     # Docker; prints a fresh setup token
OUT_DIR=/backups AGE_RECIPIENT=age1... bash deploy/scripts/backup.sh
```

---

## ✅ Quality Assurance

```bash
npm run typecheck        # tsc --noEmit: exit 0
npm test                 # 65 files, 880 tests passed
bash deploy/test/run.sh  # Docker E2E: 37/37 checks (stub worker, Caddy)
```

`npm test` covers the contracts, web auth/rate limits, the answer gate, rules, guards, chunking, Sheets sync and accounting for handoffs. The Docker suite builds the real web image, puts it behind Caddy and drives the wizard, login, TOTP, session and SSE paths; see [release-gate-evidence.md](docs/nextjs-refactor/release-gate-evidence.md) for per-gate status.

---

## 📦 Production Deployment

The stack is three services on four networks: `caddy` (`public`, `edge`), `web` (`edge`, `internal`), `worker` (`internal`, `egress`). Only Caddy publishes a port.

```bash
DOMAIN=panel.example.com APP_URL=https://panel.example.com \
  CADDYFILE=Caddyfile CADDY_BIND=0.0.0.0 npm run docker:up
```

- **Secrets:** `deploy/secrets/{worker_token,auth_secret_key,engine_secret_key}` are mounted read-only and split by service; both processes refuse a worker token under 32 characters or an encryption key that is not 32 bytes.
- **Public path:** DNS, ports 80/443, NTP and `APP_URL=https://…` are required. This VPS path is documented but not yet exercised in the repo's evidence; the local Docker path is.
- **Upgrades:** back up, tag images with `TAG=<sha>`, then `docker compose up -d --build`. Roll back by tag; migrations are forward-only.

Further reading: [operations.md](docs/nextjs-refactor/operations.md) · [architecture-plan.md](docs/nextjs-refactor/architecture-plan.md) · [design-guide.md](docs/design-guide.md) · [manual-acceptance.md](docs/manual-acceptance.md)

---

<div align="center">
  Built by <strong>Kerabat Koding</strong>
</div>
