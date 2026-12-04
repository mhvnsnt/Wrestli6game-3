# WORK QUEUE — what gets done next in Wrestli6game-3, in order

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**Rule:** stabilization first, new features after. Take the top unblocked item; do not skip down the list. An item is done only when its proof exists and was checked.

---

## 1. Add build CI (the repo has none)

- **Why:** The only workflow is `no-deletion-guard.yml`. Nothing on GitHub proves `main` builds. The one build pass on record is a local 2026-12-04 check (install + build clean, app loads) — local is not a gate.
- **Proof:** A workflow (e.g. `.github/workflows/build.yml`) that runs on push to `main` and on PRs: install, `npm run lint` (`tsc --noEmit`), `npm run build` — seen green on current `main`, run linked from the PR that closes this item.
- **Status:** Not started.

## 2. Refresh HANDOFF.md to match the code

- **Why:** HANDOFF (2026-11-22) says the game is undefined, the repo is a 380 KB scaffold, and the last push was 2026-11-21. Reality: PR #10 landed 2026-11-27; `metadata.json` names the game (THE GATES: SOVEREIGN CORE) with declared capabilities; `docs/DESIGN_DIRECTION.md` records the design; `src/engine` + `src/components` carry roughly 14,600 lines including a creation suite, game canvas, physics, and a roster. The next agent reading HANDOFF first — as HANDOFF itself orders — starts from a wrong picture.
- **Proof:** HANDOFF updated in a normal add/merge PR (add, don't delete, per its own rule): correct head/date, the metadata/design facts, the real engine/component/data layout, and §6's "what is Sovereign Striker?" answered from `metadata.json` + `DESIGN_DIRECTION.md` instead of left open.
- **Status:** Not started.

## 3. Add a test setup, or record the decision not to

- **Why:** `package.json` has no test script and no test files were found in the tree read. A combat engine (`fighter.ts`, `physics.ts`) with no automated check at all means every change is verified by eye only.
- **Proof:** Either a minimal test runner wired as `npm test` with first tests on pure engine/data logic (moves/roster data integrity is a safe start), run in the CI from item 1 — or an ADR-style note in `docs/` recording the boss's decision to stay test-free for now, so the gap is a decision and not an accident.
- **Status:** Not started. The decision half is the boss's call; the setup half is agent work once he makes it.

## 4. Create WORKLOG.md (required by the repo's own rules, missing)

- **Why:** `docs/NO-DATA-LOSS-RULES.md` §5 says every repo keeps a WORKLOG logging every change with date, agent, branch, what, why, source, and backups. This repo has none at root. The rule is written; the file does not exist.
- **Proof:** `WORKLOG.md` on `main`, seeded with this workshop PR as its first entry, and the next merged PR after it actually logging itself there.
- **Status:** Not started.

## 5. Checksum manifest rule for the first binary wave

- **Why:** The boss's standing rule: big binaries are tracked by a committed SHA-256 manifest, not committed raw and not taken on faith. This repo is currently text/source only (root tree read 2026-12-04 shows no binary asset folders), so now — before models/textures/audio arrive — is the cheap moment to set the rule in writing.
- **Proof:** A short `ASSET_MANIFEST.md` convention (or a section in `PIPELINES.md`) stating: binaries over an agreed size go to verified storage, the manifest lists path + SHA-256 + source, and a PR adding a binary without a manifest line does not merge. Boss sets the size line.
- **Status:** Not started. Size threshold is the boss's call.

## 6. Rewrite README.md from AI Studio boilerplate to the real game

- **Why:** README still says "Run and deploy your AI Studio app" and names no game. HANDOFF already flags this; it follows item 2, because the README should copy the corrected HANDOFF facts, not invent new ones.
- **Proof:** README on `main`: what Sovereign Striker is (from `metadata.json` + `DESIGN_DIRECTION.md`), how to run it (`npm install`, set `GEMINI_API_KEY` in `.env.local`, `npm run dev` — port 3000), how to check it (`npm run lint`, `npm run build`), and links to `HANDOFF.md`, `WORKSHOP.md`, `AGENTS.md`.
- **Status:** Not started. Blocked on item 2's facts, not on permission.

## 7. Land this workshop set

- **Why:** These seven docs only help if they are in the repo, on `main`, where agents actually read.
- **Proof:** All seven files present at repo root on `main` via branch → PR → merge, no deletions.
- **Status:** In progress (drafted 2026-12-04; claim row already on `BOARD.md`).
