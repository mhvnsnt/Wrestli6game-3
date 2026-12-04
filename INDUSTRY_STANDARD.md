# INDUSTRY STANDARD — 2026 commercial-studio practice vs Wrestli6game-3's real state

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**How to read this:** each practice is labelled **Verified** / **Partial** / **Missing** / **Unknown** from what was actually read on 2026-12-04. A label is a claim; every row says what it rests on.

---

| # | Studio practice (2026) | State | Evidence |
|---|---|---|---|
| 1 | Trunk-based git: short-lived branches, everything through PRs to one main line | **Verified** (rule + recent history) | Rule is binding in `AGENTS.md`/HANDOFF §4; the last four merges to `main` are all PRs (#7–#10, 2026-11-19 → 11-27) and **0 PRs are open**, so no long-lived branch backlog exists at this writing |
| 2 | CI checks on every push and PR | **Partial** | One workflow exists (`no-deletion-guard.yml`, PR-triggered). No workflow runs on push, and none builds the app. See row 4 |
| 3 | Deletion / data-loss guard in CI | **Verified** | `no-deletion-guard.yml` fails any PR deleting files unless the boss adds `approved-deletion`; backed by the Anti-Clobber Laws in `AGENTS.md` and `docs/NO-DATA-LOSS-RULES.md` |
| 4 | Green-build discipline: main is known-good | **Unknown** | No build CI exists to be green. A local 2026-12-04 pass built clean, but no run on GitHub proves current `main` (`870749e2`). `WORK_QUEUE.md` item 1 closes this |
| 5 | Automated verification: tests, type check, lint | **Partial** | Type check is real (`npm run lint` = `tsc --noEmit`) but local-only and misnamed — it is not a linter. Tests: **none** (no script, no test files found). ESLint/Prettier: none configured |
| 6 | Build pipeline produces the shippable artifact | **Partial** | `npm run build` (Vite → `dist/`) exists and passed locally 2026-12-04. It is not run in CI, not versioned, and not deployed by any workflow in the repo |
| 7 | Release pipeline: versioned, repeatable releases | **Missing** | No release workflow; `package.json` version is the starter's `0.0.0`; HANDOFF (2026-11-22) records no releases. Live release state was not re-read in this inventory — if a release exists, correct this row in the PR that points at it. Sale status per `docs/RULES.md`: no commercial track until the owner declares one |
| 8 | Architecture decision records (ADRs) | **Missing** | No `docs/adr/` and no ADR-format files. `docs/` holds decision-*like* records (`DESIGN_DIRECTION.md`, `RULES.md`, the law files in `AGENTS.md`) — real decisions, but not numbered dated ADRs with context/alternatives/consequences. Studios would adopt ADRs for new decisions or formally name the law-file system as the equivalent |
| 9 | Asset provenance by checksum manifest | **Missing** (not yet applicable in anger) | No manifest exists and no `sha256`/`CHECKSUM` file was in the root tree. The repo is currently text/source only, so nothing is unprovenanced yet — the gap is that no rule is written before binaries arrive. Fix path: `WORK_QUEUE.md` item 5 |
| 10 | Performance budgets (bundle/frame/asset caps, enforced) | **Missing** | No budget config in `package.json`, workflows, or docs read. `metadata.json` declares PROCEDURAL_PHYSICS as a capability but sets no frame/physics budget, and nothing measures the build against one |
| 11 | Secret scanning | **Partial** (rule) / **Missing** (machine gate) | `docs/NO-DATA-LOSS-RULES.md` requires gitleaks clean before merge and `.gitignore` correctly excludes `.env*` (only `.env.example`, placeholders). But there is no gitleaks config or workflow — the scan is an agent habit, not a gate |
| 12 | Branch protection on main | **Unknown** | Nothing in the repo states whether GitHub enforces PR-only merges, required checks, or force-push blocks. The rules say PR-only; enforcement lives in GitHub Settings → Branches, outside the files read. Verify and record the answer here |
| 13 | Dependency management: one lockfile, pinned toolchain | **Partial** | One lockfile (`package-lock.json`) — clean. But Node is not pinned (no `engines`), the package is still named `react-example` at version `0.0.0`, and no Dependabot/renovate config was found in `.github/` |
| 14 | Handoff / pickup documentation | **Partial** | `HANDOFF.md` exists and is well-structured — ahead of many repos — but it is dated 2026-11-22, predates PR #10, and understates the code (calls the game undefined). Also `WORKLOG.md`, which the repo's own rules require, does not exist. Fix path: queue items 2 and 4 |
| 15 | Issue tracking with acceptance terms | **Missing** (as a practice in use) | **0 open issues** (verified 2026-12-04) and none referenced in HANDOFF. There is no tracked backlog at all — the queue in `WORK_QUEUE.md` is this repo's first written one. Whether closed issues exist was not read; the label rests on the open state and the docs |

## The short version for the boss

Genuinely strong here: the no-deletion guard, the add-only PR discipline (zero stuck PRs — the cleanest backlog of the workshop repos so far), one clean lockfile, and a real design/canon doc. What a studio would fix first, in order: build CI so `main` is proven green, refresh HANDOFF so the pickup doc tells the truth, a test decision, and the missing WORKLOG the repo's own rules already require. That is exactly the order `WORK_QUEUE.md` is written in.
