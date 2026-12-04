# WORKSHOP — the control room for Wrestli6game-3 (Sovereign Striker)

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

---

## 1. What this game is

Sovereign Striker — in the app's own metadata (`metadata.json`): **"THE GATES: SOVEREIGN CORE"**, "a high-fidelity forensic combat simulation and tactical soul auditor" with the declared capabilities COMBAT_ENGINE, PROCEDURAL_PHYSICS, and CHARACTER_CUSTOMIZATION. It began as a Google AI Studio starter (Vite + TypeScript) and now carries real game code, not just a scaffold:

- `src/engine/` — 14 files: fighter, character, 3D character/fighter/referee, physics, moves/move library, effects, audio, customizer persistence, eye colour, sovereign.
- `src/components/` — 21 files: GameCanvas, Customizer (the creation suite), CreationSuite, MainMenu, SelectionScreen, match/tournament/arena/promo screens, HUD and touch/controller UI.
- `src/data/` — `roster.ts` and `moves.ts`; `src/types.ts` and `src/App.tsx` on top. About 14,600 lines were counted across `src/` in the 2026-12-04 local pull.
- Design north stars are recorded in `docs/DESIGN_DIRECTION.md` (owner, 2026-10-09): Ultraviolence Pro Wrestling first, then Neckbreaker, then WWE 2K presentation/creation depth, then MDickie-style systemic simulation. Canon is the original SOVEREIGN CORE multiverse — never import characters, names, or factions from Bannon, Brutal Fist, or any other game (that doc's binding canon lock).

**Honest gap:** `HANDOFF.md` (2026-11-22) still calls the game undefined and the repo a 380 KB scaffold, and `README.md` is still AI Studio boilerplate. Both are out of date against the code above. Refreshing HANDOFF is queue item 2; the README rewrite follows it.

## 2. Verified state at this writing (2026-12-04)

- Default branch `main`, head `870749e2` (2026-11-27, PR #10 merge — PULL-IN-FIRST LAW).
- Recent merges: #10 pull-in-first law (2026-11-27), #9 HANDOFF.md (2026-11-22), #8 pre-made parts first (2026-11-21), #7 sourcing rule (2026-11-19).
- **0 open issues and 0 open pull requests** (live connector read, 2026-12-04). The backlog here is not stuck PRs — it is missing gates (see `WORK_QUEUE.md`).
- Only CI: `.github/workflows/no-deletion-guard.yml`. There is **no build CI, no test script, and no WORKLOG.md** even though `docs/NO-DATA-LOSS-RULES.md` requires a WORKLOG. Those are queue items 1, 3, and 4.
- A local processing pass on 2026-12-04 recorded: install + build clean, built app loads. That was a local check, not CI — no workflow proves it on `main`.

## 3. Where everything lives

| Thing | Place |
|---|---|
| Pickup doc (read first, but dated) | `HANDOFF.md` |
| Agent law (binding) | `AGENTS.md` — Anti-Clobber Laws, no-data-loss rules, sourcing rule, pre-made parts first, PULL-IN-FIRST LAW |
| Working method | `WORKING-METHOD.md` — source material is a construction kit; proprietary material is replaced with the owner's own original material |
| Design direction / canon lock | `docs/DESIGN_DIRECTION.md` |
| Owner rules | `docs/RULES.md` (incl. sale status: no commercial track until the owner says so), `docs/NO-DATA-LOSS-RULES.md` |
| Game source | `src/` — entry `src/main.tsx`, `src/App.tsx`, `index.html` |
| Build config | `package.json`, `vite.config.ts`, `tsconfig.json` |
| App metadata | `metadata.json` |
| Env example (names only) | `.env.example` — `GEMINI_API_KEY`, `APP_URL`; values never go in any doc or commit |
| Agent skill | `.agents/skills/genex/` (Genex asset-generation skill v1.36.0) |
| CI | `.github/workflows/no-deletion-guard.yml` only — see `PIPELINES.md` |
| This workshop set | `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` |

## 4. Reading order for any new job

1. `HANDOFF.md` — then check its date against the code; where they disagree, the code and this file win and HANDOFF needs the fix.
2. `AGENTS.md` — the law. Do not work against it.
3. `docs/DESIGN_DIRECTION.md` (canon lock) and `WORKING-METHOD.md`.
4. This file, then `BOARD.md` (claim your work), `WORK_QUEUE.md` (what is next), `PIPELINES.md`, `TOOLCHAIN.md`.

## 5. The boss's rules (every job)

- **The boss is the boss.** Direct, plain words, work and results first. Never claim "done" without proof you actually checked. Proof-on-screen standard: for anything visual, a screenshot/video of it working counts; a report does not.
- **Stabilization before new features.** The queue is ordered that way on purpose.
- **Branch → PR → merge, always.** Never push to `main` directly.
- **Add-only.** No deletions unless the boss adds the `approved-deletion` label. Read the deletion list before every commit and merge (Anti-Clobber Laws, `AGENTS.md`).
- **Credentials never get committed.** Only `.env.example` with placeholders.
- **Big binaries by checksum manifest, not by faith.** This repo is currently almost all text/source; the first binary wave must land with a SHA-256 manifest (queue item 5).
- **Canon lock.** SOVEREIGN CORE only. No imported characters/names/factions, and no invented ones on the game's behalf.
- **Pull in first.** Never hand-build what already exists; search and pull in complete existing work first, and say in the PR what was searched (PULL-IN-FIRST LAW, `AGENTS.md`).

## 6. How a job starts and ends

**Start:** read in the order above → check `BOARD.md` → add your claim row → take the top unblocked queue item (or the job the boss named) → cut a feature branch.

**End:** local gates green (`npm run lint` = `tsc --noEmit`, `npm run build`) → PR with proof → merge only if it merges cleanly, CI is green, and the deletion list is empty → close your claim on `BOARD.md` → update `HANDOFF.md` in the same PR if the game's state changed → log the work in `WORKLOG.md` once queue item 4 creates it.

If a step cannot be done, name the step, the blocker, and the unblock. A named blocker is a result; silence is not.
