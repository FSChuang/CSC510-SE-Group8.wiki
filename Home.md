# MealSlot Wiki

## Home / Overview
MealSlot is a web app that helps users decide what to eat using a slot-machine UI.

### Features
- Cook at Home → LLM recipe + YouTube video
- Eat Outside → venue suggestions
- Party Mode → multiplayer constraints + websockets

## Tech Stack

- **Framework:** Next.js 15 (App Router), React, TypeScript (strict)
- **Styling:** Tailwind CSS
- **Data:** Prisma ORM, SQLite (default) / Postgres (optional via Docker)
- **Validation:** Zod
- **API:** Next.js Route Handlers
- **Websockets:** Socket.IO (separate dev server)
- **Tooling:** pnpm, ESLint, Prettier, Vitest, Playwright

### Third-Party APIs

MealSlot requires the following API keys for full functionality:
- **Google Maps JavaScript API** — venue suggestions for “Eat Outside”  
- **YouTube Data API v3** — recipe and cooking videos
Remember to populate the keys in .env.local before running the app.

---
## Quick Start (GitHub Codespaces)

Create a Codespace: GitHub → Code → Codespaces → Create on `main`

Then run:
```
cd proj2/mealslot
corepack enable
corepack prepare pnpm@latest --activate
pnpm install
pnpm prisma db push
pnpm prisma db seed
cp -n .env.example .env.local   # stubs work without keys
pnpm dev                        # Next.js on port 3000 (auto-forwarded)
```
Optional: WebSocket dev server
```
cd ws-server
pnpm install
pnpm dev                        # typically port 4001 (auto-forwarded)
```
Scripts
```
pnpm lint
pnpm typecheck
pnpm test
pnpm test:e2e    # requires Playwright
```

---

## API Documentation
- List of internal API routes (Next.js route handlers)
- Request / response formats
- Deterministic stubs when API keys are missing
- Third-party APIs used: Google Maps, YouTube
- Authentication / API keys

---

## Testing
- Unit tests: tests/unit/
- Component tests: tests/components/
- End-to-end tests: tests/e2e/
- Run tests:
  - pnpm test
  - pnpm test:e2e
  - pnpm vitest run --coverage
- CI workflow overview

---

## Troubleshooting / FAQ
- Common errors during setup or running the app
- Known limitations (e.g., API stubs without keys)
- How to debug or reset database

---

## Contribution Guide / Links
- Link to CONTRIBUTING.md
- How to submit issues and PRs
- GitHub etiquette

---

## Changelog / Release Notes
- Versioned updates
- Key features and bug fixes per version
- Link to GitHub releases

---

## Optional Extras
- Architecture diagram
- Sequence diagrams for Party Mode / API calls
- Screenshots or GIFs of the app
