# Replit Projects

What's in the Repo
🏗️ Production-Ready Monorepo Scaffold
A fully wired pnpm workspace with Node.js 24 and TypeScript 5.9 — not a starter template, but an opinionated, battle-tested structure used in real Replit apps:

artifacts/api-server — Express 5 backend with structured logging, Zod validation, and health checks out of the box
artifacts/mockup-sandbox — A full Vite + React design sandbox with 50+ shadcn/ui components pre-installed, ready for rapid UI prototyping
lib/ — Shared libraries for the DB (Drizzle ORM + PostgreSQL), API spec (OpenAPI), and generated React Query hooks — all type-safe end-to-end
🔁 Incremental GitHub Sync Tool
A custom push-to-github script (scripts/src/push-to-github.mjs) that:

Only uploads changed files — computes git blob SHA-1 hashes locally and diffs against the remote tree, so only what's new gets uploaded
No API key needed — uses Replit's OAuth GitHub integration under the hood
DRY_RUN=1 mode — preview what would change before pushing anything
Works with any repo: GITHUB_REPO=owner/repo pnpm --filter @workspace/scripts run push-to-github
How This Helps the GitHub Community
Benefit	Detail
Free full-stack scaffold	Anyone can fork this and have a production-grade Node/React/Postgres stack in minutes, with no boilerplate to write
Contract-first API pattern	The OpenAPI → Orval codegen workflow shows how to generate type-safe hooks and Zod schemas from a single spec — a pattern many teams struggle to set up
Replit → GitHub bridge	The sync script solves a real pain point: Replit projects live in isolation. This tool lets you push any Replit project to GitHub without manual copy-pasting
Supply-chain safety built in	The pnpm-workspace.yaml enforces a 1-day minimum release age for npm packages by default — an often-overlooked defense that any team can copy
Reference for monorepo structure	Shows exactly how to split composite libs vs. leaf artifacts, manage TypeScript project references, and share code across packages cleanly
