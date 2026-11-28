# ☼ Life and How to Live It

*人生とその生き方 · a personal operating system, set in an empty Greek bathhouse inside a dream*

A personal, offline-first app for **tablet + laptop** that turns your work, routine and money into a game.

- ⚔️ **Quests** for 8 areas: CIDE teaching · Weaving Memories · Freelance web dev · AI automation · Video · Writing · Personal website · Wealth & admin
- 🛡️ **Routine**: wake time, sleep, exercise, cleaning, reading, deep work and a money check-in, with streaks and a 🌟 Perfect Day bonus
- ⏱️ **Focus timer** that feeds your daily deep-work goal and your hours per area
- 💰 **Treasury**: debit and credit accounts (cut-off / pay-by alerts, utilization), net worth, savings rate, **MXN-per-hour by activity**, an opportunity pipeline for job and client leads, wealth goals
- 🔐 **Sync**: optional end-to-end encrypted sync between devices (AES-GCM, keys derived from a passphrase; the server never sees plaintext)
- 🎮 **Game layer**: XP, levels and titles, coins, reward shop, achievements, reward toasts
- 📅 Export your ideal day to your calendar (`.ics`) for reminders · JSON backup/restore · installable PWA

## Quick start
```bash
npm install
npm run dev        # http://localhost:5173  (use the Network URL on your tablet)
npm test
npm run build
```

## Docs (read in this order)
| File | What |
|---|---|
| [`docs/00-MASTER-PLAN.md`](docs/00-MASTER-PLAN.md) | **The strategy**: activity portfolio, routine, wealth plan, December decision framework, 90-day campaign |
| [`docs/01-PRD.md`](docs/01-PRD.md) | Product requirements, MVP scope, success metrics |
| [`docs/02-ARCHITECTURE.md`](docs/02-ARCHITECTURE.md) | Stack, folders, data flow, **invariants**, sync design |
| [`docs/03-DATA-MODEL.md`](docs/03-DATA-MODEL.md) | Tables, entities, ledger refIds, migration recipe |
| [`docs/04-GAME-DESIGN.md`](docs/04-GAME-DESIGN.md) | XP economy, levels, achievements, planned mechanics |
| [`docs/05-ROADMAP.md`](docs/05-ROADMAP.md) | Phases P0–P5 as agent-sized tickets with acceptance criteria |
| [`docs/06-AGENT-MANUAL.md`](docs/06-AGENT-MANUAL.md) | **How to build this with Cursor**: setup, loop, prompt templates, troubleshooting |
| [`docs/07-DEPLOY.md`](docs/07-DEPLOY.md) | Deploy to Vercel/Cloudflare and install on iPad/Android/laptop |
| [`docs/08-DESIGN-SYSTEM.md`](docs/08-DESIGN-SYSTEM.md) | The look: "Thermae" (palette, hand-drawn glyphs, fonts, imagery, voice) |
| [`docs/prompts/`](docs/prompts) | Copy-paste prompts per phase |
| [`AGENTS.md`](AGENTS.md) + [`.cursor/rules/`](.cursor/rules) | Rules any coding agent follows automatically |

## How it's built
I build this app with AI coding agents (Claude Code and Cursor). I decide what gets built and review the result; the agents implement it under written rules:
- [`AGENTS.md`](AGENTS.md) and [`.cursor/rules/`](.cursor/rules) list the invariants no change may break: schema migrations, the XP ledger, date handling, signed money.
- Work is split into small tickets with acceptance criteria ([`docs/05-ROADMAP.md`](docs/05-ROADMAP.md)). Risky tickets need an approved plan before any code.
- Definition of done: a strict typecheck, 300+ tests and a bundle-size budget all pass, and the change is checked in the browser at tablet and laptop widths.
- Notes that carry context from one work session to the next live in [`docs/handoffs/`](docs/handoffs).

## Stack
React 18 · TypeScript (strict) · Dexie (IndexedDB) · Tailwind · Vite PWA · Vitest · Supabase (sync relay only, end-to-end encrypted) · Vercel

## Status
In daily use on a tablet and a laptop. 300+ unit tests, a bundle-size budget enforced at build time, and schema migrations covered by tests. Work is planned as small tickets in [`docs/05-ROADMAP.md`](docs/05-ROADMAP.md).

## Screenshots
![Today on laptop](docs/screenshot-today.jpg)
![The Scroll and the Cut-Up](docs/screenshot-scroll.jpg)
![The Agora](docs/screenshot-agora.jpg)
![The Archive](docs/screenshot-archive.jpg)
![Treasury on tablet](docs/screenshot-tablet.jpg)
