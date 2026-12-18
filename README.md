# Maltbot: Decide Inbox

A Next.js dashboard that puts one human approval step in front of background AI agents. Local workers scan RSS feeds and GitHub repos overnight, summarize what they find with a local model, and queue each item in a single **Decide Inbox** where a person approves, ignores, or escalates it.

![Maltbot architecture: local Nightly Build worker with Ollama, Next.js API routes, storage adapters, Decide Inbox, and the person who decides](docs/diagrams/architecture.svg)

## What this project provides

- **Decide Inbox**: one queue for everything the agents propose, with Approve / Ignore / Escalate actions.
- **Nightly Build worker** (`nightly-build-worker/`): a standalone Node.js daemon that reads RSS feeds and GitHub, scores items against your keywords with Ollama, and posts them to the dashboard.
- **First-scan onboarding**: a 4-step setup wizard, after which the server scans your declared feeds and repos so the inbox is not empty on day one.
- **Progressive disclosure**: tabs (Home, Inbox, Workers, Network, Space) unlock as usage grows instead of showing everything at once.
- **Pluggable storage**: file, Supabase, or Turso adapters, selected by environment variables (`src/lib/db/`).

## Who should use this

Developers experimenting with human-in-the-loop agent workflows who want a working reference for the approval-queue pattern, worker registration and heartbeats, and staged UI disclosure.

## Quick start

```bash
npm install
cp .env.example .env.local   # set AUTH_SECRET, AUTH_GOOGLE_ID, AUTH_GOOGLE_SECRET
npm run dev                  # http://localhost:3000
npm test                     # vitest
```

Google OAuth (NextAuth) is used for sign-in. For local development without Google, set `AUTH_DEV_BYPASS_SECRET` and `NEXT_PUBLIC_DEV_BYPASS=true` in `.env.local`.

To run a worker, see [nightly-build-worker/README.md](nightly-build-worker/README.md). It needs Node.js and a local [Ollama](https://ollama.com) model.

## Architecture

![One item through the Decide Inbox: scan, score, ingest, pending, then approve, ignore or escalate](docs/diagrams/decide-flow.svg)

```
nightly-build-worker/   standalone daemon: RSS + GitHub scan, Ollama scoring, POST to /api/workers/ingest
src/app/(dashboard)/    Home, Inbox (decide), Workers, Network, Space, Settings
src/app/api/            workers (register, heartbeat, ingest), decide, network, social, auth
src/lib/                stores, alignment/pulse engines, db adapters (file | supabase | turso)
docs/                   design notes, security layer, Supabase schema
```

## Configuration

Copy `.env.example` to `.env.local`. The main groups:

| Variables | Purpose |
|---|---|
| `AUTH_SECRET`, `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | NextAuth sign-in with Google |
| `AUTH_DEV_BYPASS_SECRET`, `NEXT_PUBLIC_DEV_BYPASS` | Local development without Google sign-in |
| `NEXT_PUBLIC_APP_URL` | Public URL of the dashboard |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | Supabase storage; unset means local `.data/*.json` files |
| `TURSO_DATABASE_URL`, `TURSO_AUTH_TOKEN` | Turso storage, as an alternative to Supabase |
| `WORKER_API_SECRET` | Shared secret workers present when they post to the app |
| `CRON_SECRET` | Protects the scheduled `/api/network/cron` route |
| `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, `XAI_API_KEY` | Optional model providers for in-app features |
| `GITHUB_TOKEN`, `RESEND_API_KEY`, `MOLTBOOK_API_KEY`, `OPENCLAW_*` | Optional integrations (GitHub, email digest, Moltbook, OpenClaw) |

## Tech stack

Next.js 14, React 18, TypeScript, NextAuth, Vitest; worker in Node.js with Ollama.

## Status

Experimental personal project, not deployed as a service. Unit tests cover the alignment engine, disclosure stages, and ingest helpers. Optional Moltbook and OpenClaw integrations are documented in `docs/` and need their own credentials.

## Security

Report vulnerabilities privately, see [`SECURITY.md`](SECURITY.md).

## License

MIT. See [LICENSE](LICENSE).
