# Zero-Friction Dashboard

Personal finance dashboard that auto-sorts transactions into Needs, Wants, and Savings using a hybrid rule engine plus Plaid + Gemini, so the user gets a real-time "safe to spend" number without manual budgeting.

![Dashboard with neutral demo data](screenshots/01-dashboard-desktop.png)

## What It Does

- Splits monthly income across Needs, Wants, and Savings/Investments under a configurable allocation (default 50/20/30).
- Surfaces a single "Safe to Spend on Wants" number that updates as transactions land.
- Ingests transactions through Plaid (live sync) and PDF bank statement upload (Gemini multimodal parsing).
- Categorizes every transaction in two phases: a deterministic rule engine first, an LLM fallback for anything the rules miss.
- Learns from user re-categorizations and feeds them back as context on the next LLM pass.
- Tracks period progress (week / month) with budget bars, food and travel subcategory breakdowns, and a recent-transactions feed.

## Why I Built It

Existing personal finance apps either over-categorize ("Coffee," "Gas," "Groceries") or assume the user wants to keep a manual ledger. The thesis here is the opposite: roll everything into three buckets, automate the categorization with rules + LLM, and answer one question well — how much can I spend on wants right now without breaking the month. The project is also a deliberate full-stack exercise: Plaid auth flow, encrypted token storage, deterministic-then-LLM categorization, PDF ingestion, and a polished mobile-first dashboard.

## How It Was Built

Vibe-coded mobile-first against my own bank statements. The two-phase split — rule engine first, LLM only for the long tail — emerged from real usage: the rules deterministically categorize 70%+ of transactions in a few milliseconds, and the LLM only ever sees what they couldn't classify. User re-categorizations feed back as context on future LLM passes, so the system sharpens with use instead of staying static.

Built through `jbrain`, my agentic harness: design conversations with Claude, tickets routed through a CTO role, execution by a development agent (Codex / Antigravity), and a critic role for scope checks before I merge. The split between the development team (the models writing code) and the product agents (Plaid + Gemini inside the runtime) is deliberate — different models, different concerns.

## Screenshots

| Dashboard | Transactions |
|---|---|
| ![Dashboard with safe-to-spend, allocation split, and progress](screenshots/01-dashboard-desktop.png) | ![Transactions list with category badges](screenshots/02-transactions-desktop.png) |

| Settings | Mobile dashboard |
|---|---|
| ![Settings with linked accounts and allocation](screenshots/03-settings-desktop.png) | ![Mobile dashboard view](screenshots/04-dashboard-mobile.png) |

These screenshots use a sanitized 12-transaction mock fixture with neutral merchant names. They are meant to preview the experience without exposing real bank data, real allocations, or live Plaid / Gemini calls.

## Architecture

Two-phase categorization is the core idea: rules handle the obvious cases instantly and deterministically, the LLM only sees what the rules couldn't classify, and user corrections become learned context for future LLM passes.

See [`assets/architecture.md`](assets/architecture.md) for the diagram.

## What Is Shown Publicly

- Product concept and user-facing dashboard (Dashboard, Transactions, Settings).
- Web screenshots from a clean local mock fixture.
- High-level technical stack and the categorization pipeline structure.
- Schema (users, accounts, transactions, allocations, category_corrections, plaid_items).
- Selected engineering practices: rule-engine-first categorization, encrypted Plaid token storage, learned-corrections feedback loop.

## What Is Intentionally Omitted

This repository is a public preview / case study. Some implementation details are intentionally omitted because they include credentials, real user data, prompts, or product details that are not needed to evaluate the architecture and engineering approach.

Specifically omitted from the public preview:

- Real Plaid `client_id`, `secret`, and encryption key (sandbox keys are local-only).
- Real Gemini API key.
- Real bank account data, balances, and transaction history.
- The full rule-engine vocabulary and dining-threshold tuning.
- The full Gemini categorization and PDF-parsing prompts.
- Production deployment, auth, and observability infrastructure.

## Tech Stack

- Frontend: React 19, Vite, Tailwind CSS, Plaid Link
- Backend: Node.js + Express
- Database: SQLite via better-sqlite3 (Postgres-compatible schema in `db/schema.sql`)
- Bank sync: Plaid (sandbox), with AES-encrypted access tokens
- Categorization: rule engine first (regex + amount thresholds), then LLM fallback — Gemini 2.0 Flash in cloud mode or local Qwen via Ollama
- PDF ingestion: Gemini multimodal (PDF bytes streamed, not stored)

## Local Demo

Use mock data only. Do not point this at real Plaid or real Gemini credentials.

```bash
# terminal 1 — backend with a fresh mock seed
cd backend
npm install
node _mock_seed_temp.js   # 12 neutral demo transactions
PORT=3001 \
  PLAID_CLIENT_ID=mock PLAID_SECRET=mock PLAID_ENV=sandbox \
  PLAID_ENCRYPTION_KEY=00000000000000000000000000000000000000000000000000000000000000aa \
  GEMINI_API_KEY=mock JWT_SECRET=mock \
  npm run dev

# terminal 2 — frontend
cd frontend
npm install
npx vite --port 5173 --host 127.0.0.1
```

Open `http://127.0.0.1:5173/` for the dashboard.

## Screenshot Capture Notes

Current screenshots were captured on 2026-05-06 from a local mock backend on port `3001` and Vite on port `5173`. The real local SQLite database (`finance.db`) was backed up to `finance.db.real-backup` and replaced with a 12-row neutral fixture before capture. Captures were produced with the locally-cached Playwright Chromium runtime — desktop at 1440x900, mobile at 390x844.

Console health: clean. No backend errors during capture. No live Plaid or Gemini calls were made.

## Publication Checklist

- [ ] Run a full secret scan on the target public repo.
- [x] Confirm `.env` and `.db` files are gitignored and not committed.
- [x] Confirm screenshots use mock/demo data only.
- [x] Restore the real local DB after screenshots.
- [ ] Decide whether to publish as the existing `j-ber/finance-helper` repo or as a `finance-helper-preview` wrapper.
- [ ] Strip personal income / allocation defaults from `db/seed.js` before pushing (currently hardcodes a real net-income figure).
- [ ] Replace the project README's incorrect "React Native (Expo)" framing with the actual stack (React + Vite + Tailwind on web).
- [ ] Remove or split the seed script's dependency on a private `statements/transactions.csv` path.
