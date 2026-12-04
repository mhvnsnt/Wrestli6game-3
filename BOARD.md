# BOARD — who is working on what in Wrestli6game-3 right now

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**Purpose:** the claim board. Claim before you edit, close your claim when you stop. It stops two agents editing the same files at the same time without knowing it.

---

## The rules

1. **Look before you start.** Read Active Claims below, the recent commits on your area, and the open PR list. If someone is mid-work there, do not start a second conflicting edit.
2. **Claim before you edit.** One row: date, agent/session, exact files or area, one plain sentence on what you are doing.
3. **Branch → PR → merge.** Never push work-in-progress to `main` (see `AGENT_WORKFLOW.md`).
4. **Close your claim when you stop**, finished or not, with the state left behind (checks green/red, PR number, what is still open). A claim older than a day with no commits is free for the next agent to take over — note the takeover in the row.
5. **Deletions are named, never silent.** Read the deletion list before every commit and merge. The `no-deletion-guard` workflow fails any PR that deletes files unless the boss adds the `approved-deletion` label. Full text: Anti-Clobber Laws in `AGENTS.md`, `docs/NO-DATA-LOSS-RULES.md`.
6. **No sparse or partial checkouts for commits.** A commit from a tree that cannot see the whole repo silently deletes what it cannot see. Verify your tree matches the branch before you commit.
7. **Do not touch another lane's work.** If it blocks you, say so here and in your report.

## Active claims

| Date | Agent | Files / area | Doing what | State left behind |
|---|---|---|---|---|
| 2026-12-04 | Muse (boss's session, Wrestli6game-3 workshop chat) | Docs only: `WORKSHOP.md`, `BOARD.md`, `WORK_QUEUE.md`, `PIPELINES.md`, `TOOLCHAIN.md`, `AGENT_WORKFLOW.md`, `INDUSTRY_STANDARD.md` (new, repo root) | Setting up the workshop/studio document set, matched to this repo's real state | Game files untouched; no deletions |

## Standing ownership

| Area | State | Note |
|---|---|---|
| Open PRs / issues | **None open** (verified 2026-12-04) | No triage backlog exists here — unlike sister repos, the work is gates and docs freshness, not stuck PRs |
| `HANDOFF.md` freshness | Unclaimed | It predates PR #10 and understates the code; queue item 2 |
| CI / build gate | Unclaimed | Only the no-deletion guard runs; queue items 1 and 3 |

## Recently closed

| Date | What happened |
|---|---|
| 2026-11-27 | PR #10 merged — PULL-IN-FIRST LAW added to agent docs; current `main` head `870749e2` |
| 2026-11-22 | PR #9 merged — `HANDOFF.md` pickup doc landed |
| 2026-11-21 | PR #8 merged — pre-made parts first rule |
| 2026-11-19 | PR #7 merged — sourcing rule |
