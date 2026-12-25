---
name: "agents-md-repo-map"
description: "Create or update a root AGENTS.md and per-area nested AGENTS.md files inside a codebase so coding agents immediately know the main branch, folder/file ownership, sources of truth, commands, and legacy do-not-touch zones instead of looping in endless research sprees. Use when onboarding an AI agent to a large repo, stopping agent research loops, or documenting repo architecture for AI coding tools."
---
# AGENTS.md repo map (stop agent digging loops)

## Why this exists
In a large repository, coding agents waste time and tokens running endless `grep`/`find` loops, reading legacy folders, or editing the wrong branch. A short, maintained hierarchy of `AGENTS.md` files gives any agent the exact map of `main`, every area's files, and the rules in under 60 seconds.

## Structure: root + one per area
- **Root `AGENTS.md`** (max ~120 lines): repo-wide map, canonical branch, top-level folders, global commands, hard rules, and links to area `AGENTS.md` files.
- **Area `AGENTS.md`** (max ~120 lines each, placed inside each major folder like `apps/desktop/AGENTS.md`, `services/api/AGENTS.md`, `packages/contracts/AGENTS.md`): exact entry points, file-by-file ownership, local flow, invariants, and local test commands.
- **Rule of thumb:** an `AGENTS.md` is an **index**, not a novel. Point to exact file paths instead of copying code into the doc.

## Anti-digging & anti-loop rules (put at the top of root `AGENTS.md`)
1. **Read before searching:** read root `AGENTS.md`, then the target area's `AGENTS.md`, before running repo-wide `grep` or `find`.
2. **Research budget:** once you have found the entry file, its schema/contract, and its test file (usually 3–5 file reads), stop exploring and start planning or editing.
3. **Name dead/legacy zones explicitly:** list deprecated folders, old branches, and generated files under **Do Not Touch** so agents never wander into them.
4. **Pin the canonical branch:** state the exact default branch (`main`), any active integration branch, and where real production code lives vs. prototypes.
5. **Pin single sources of truth:** list exact paths for DB schema, API/IPC contracts, env config, and CI workflows.

## Root `AGENTS.md` template
```markdown
# AGENTS.md

## Ground rules for agents
- Read this file and the relevant area's `AGENTS.md` before searching the repo.
- Canonical branch: `main` (note any active feature/integration branch if different).
- Stop researching once you have the entry file, contract/types, and test file.
- Never edit generated files or legacy folders listed below.

## Repo map (top-level folders)
| Folder | Owns | Status | Area guide |
| --- | --- | --- | --- |
| `apps/desktop/core/` | Active desktop app (main, preload, services) | Active | `apps/desktop/core/AGENTS.md` |
| `apps/desktop/main/` | Legacy desktop main process | Deprecated — do not extend | — |
| `services/api/` | Backend HTTP API, auth, billing | Active | `services/api/AGENTS.md` |
| `packages/contracts/` | Shared Zod/JSON schemas | Source of truth | `packages/contracts/AGENTS.md` |

## Single sources of truth
- DB schema: `prisma/schema.prisma`
- API / IPC contract: `packages/contracts/src/index.ts`
- Env & config validation: `services/api/src/config/env.ts`
- CI workflows: `.github/workflows/`

## Commands (run from repo root)
- Install: `<cmd>`
- Dev: `<cmd>`
- Typecheck: `<cmd>`
- Test (fast/focused): `<cmd>`
- Build: `<cmd>`

## Do not touch / hard constraints
- Never commit secrets or `.env` files.
- Do not modify `<legacy-folder>/` or `<generated-folder>/` by hand.
- Always run `<focused-test-cmd>` before finishing.
```

## Area `AGENTS.md` template (one per major folder)
```markdown
# <Area Name> — AGENTS.md

## Purpose
One sentence on what this area owns and what it does NOT own.

## Key files & folders
- `index.ts` — entry point / wiring
- `routes/` — HTTP/IPC handlers (thin; no business logic)
- `services/` — core domain logic
- `*.test.ts` — unit tests

## Request / data flow (5 lines max)
1. Input enters at `...` and is validated by `...`
2. Business logic runs in `...`
3. Persistence happens in `...`

## Invariants & traps
- Rule 1 (e.g., all writes go through one transaction)
- Trap 1 (e.g., do not import `foo` from `bar`; use the contract package)

## Focused commands
- Test this area only: `<cmd>`
- Typecheck this area: `<cmd>`
```

## How an agent should generate `AGENTS.md` for an existing big repo
1. Check `git branch --show-current`, default branch (`main`), and top-level directories (`ls`).
2. Identify **active** vs. **legacy/deprecated** vs. **generated** folders (check `package.json` scripts, CI workflows, and recent git commits on `main`).
3. Write the **root `AGENTS.md`** first (map, branch, sources of truth, commands, do-not-touch list).
4. For each active area (typically 3–6 areas), inspect only its entry point, folder list, and test config, then write its concise **area `AGENTS.md`**.
5. Verify every file path and command mentioned actually exists — never guess paths.

## Keeping `AGENTS.md` fresh (maintenance rule)
- Whenever a PR adds/renames a folder, moves an entry point, deprecates an old stack, or changes a build/test command, update the nearest `AGENTS.md` in the **same PR**.
- If an `AGENTS.md` grows past ~150 lines, split details into a child folder's `AGENTS.md` instead of letting it bloat.
