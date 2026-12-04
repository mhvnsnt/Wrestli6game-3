# AGENT WORKFLOW — how agents work in Wrestli6game-3

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**Purpose:** the working method for any agent doing a job in this repo. It pulls this repo's own laws together — it does not replace them. The binding texts are `AGENTS.md`, `docs/NO-DATA-LOSS-RULES.md`, `docs/DESIGN_DIRECTION.md`, and `HANDOFF.md`.

---

## 1. Before you touch anything

1. Read `HANDOFF.md` first (its own order), then `AGENTS.md`, `WORKING-METHOD.md`, and `docs/`. **Check HANDOFF's date against the code** — at this writing it is dated 2026-11-22 and understates the game; where they disagree, trust the code and flag the fix (`WORK_QUEUE.md` item 2).
2. Read `WORKSHOP.md` and claim your work on `BOARD.md` before your first edit.
3. Take the job from `WORK_QUEUE.md` (top unblocked item) or the job the boss named. Resume from the stated next step — never restart, never re-derive finished work.
4. Check the tree: recent commits on your area, open PRs (none open at this writing), and that your checkout is complete (no sparse/partial tree — §4).

## 2. The shape of every job

**Feature branch + PR for everything.** `AGENTS.md` / HANDOFF §4: "Branch → PR → merge, always. Never push to main directly. Add-only, zero-conflict PRs, no force pushes."

1. **Branch** from current `main`; name it for the job.
2. **Build in small, finished steps.** Land work in the repo as it completes — no temp storage, nothing valuable left only on one machine (no-temp-storage and checkpoint laws, HANDOFF §4).
3. **Pull in first.** Before writing new code/assets/tools, search for and pull in complete existing work, and say in the PR what was searched (PULL-IN-FIRST LAW). Pre-made parts first; hand-building only for gaps.
4. **Run the gates that exist:** `npm run lint` (`tsc --noEmit`) and `npm run build`, and open the built app and look at it. There is no test gate yet — do not claim one ran.
5. **Open the PR** with: what changed, what existing work was searched/used, gate results, and proof for anything visual (a screenshot you actually looked at).
6. **Merge only when all hold** (`docs/NO-DATA-LOSS-RULES.md` §3): GitHub says mergeable and clean; CI green (today that means the no-deletion guard — the build is local-gated until `WORK_QUEUE.md` item 1 lands); deletion list empty (or boss's `approved-deletion` label); gitleaks clean (agent-run, reported honestly — no CI step exists); build passes.
7. **After merge:** close your `BOARD.md` claim with the state left behind, update `HANDOFF.md` in the same PR if the game's state changed, and log the work in `WORKLOG.md` once it exists (item 4).

A red, conflicting, or lossy PR stays open with a comment naming the blocker — the boss decides.

## 3. Secrets and safety checks before every push

- **Deletion check before every commit and merge.** Read `git status` and the diff stat. Every deleted file must be one your task meant to delete; an unexplained deletion is a hard stop (Anti-Clobber Laws — written after a 54,456-file wipe in a sister repo).
- **Credentials never get committed.** `.env*` is git-ignored except `.env.example` (placeholders only: `GEMINI_API_KEY`, `APP_URL` — names, never values, in any file, doc, PR, or chat).
- **No history rewriting.** No force-push, no rebase/amend of pushed work, no branch/asset deletion without backup + owner approval. Undo with `git revert`.

## 4. Tree and history discipline

- **Own the tree.** Never commit from a tree you did not fully populate or verify; check file counts against the branch you started from.
- **No sparse-commit.** A partial checkout silently deletes what it cannot see. If the tree does not match the branch, stop.
- **Conflicts: keep both sides.** Integrate both, with zero unexplained deletions. If that is impossible, stop and name the conflict — do not pick a winner silently.
- **Canon discipline.** SOVEREIGN CORE canon only (`docs/DESIGN_DIRECTION.md`): never import characters/names/factions from other games, never invent new ones for this game, gender correctness is binding, and the customizer never recolors skin.
- **Do not change unrequested things.** A fix in one lane does not touch another lane's systems.

## 5. How to report to the boss

- **Plain, simple words.** Lead with what changed in the game, what to open, what happens next. The boss works from his phone — anything built must be openable/playable from a phone link.
- **Proof, not process.** "Done" needs evidence: PR link, gate output, a screenshot actually viewed. Proof-on-screen is the standard for visual work.
- **Failures first and honestly.** Name the exact blocker, the exact error, and the one step that unblocks it.
- **Do exactly what was asked.** When a request is ambiguous, ask instead of quietly swapping in a cheaper or placeholder approach — and say so in the open if you take a shortcut.
