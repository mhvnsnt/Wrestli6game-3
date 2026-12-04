# PIPELINES — how Wrestli6game-3 builds, checks, and ships

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**Rule for this file:** only what is real today. Anything proposed is labelled **PROPOSED**.

---

## 1. Local pipeline (from `package.json` — name `react-example`, version `0.0.0`, private)

| Step | Command | What it does |
|---|---|---|
| Install | `npm install` | Uses the committed `package-lock.json` |
| Run it | `npm run dev` | `vite --port=3000 --host=0.0.0.0` |
| Type check ("lint") | `npm run lint` | `tsc --noEmit` — note: this script is a **type check**, not a linter. There is no ESLint config in this repo |
| Build | `npm run build` | `vite build` → `dist/` |
| Preview | `npm run preview` | `vite preview` |
| Clean | `npm run clean` | `rm -rf dist` |
| Test | — | **No test script exists.** See `WORK_QUEUE.md` item 3 |

Env: copy `.env.example` to `.env.local`; keys are `GEMINI_API_KEY` and `APP_URL` (names only — values never in docs, commits, or PRs). `vite.config.ts` injects `GEMINI_API_KEY` as `process.env.GEMINI_API_KEY`, uses React + Tailwind Vite plugins, the `@` alias to repo root, and disables HMR when `DISABLE_HMR=true` (AI Studio behaviour — the config says do not modify that line).

Local verification on record: a 2026-12-04 processing pass ran install + build clean and the built app loaded. That is a local result, not a CI gate.

**The full local gate before a PR, today:** `npm run lint` → `npm run build` → open the built app and look at it (proof-on-screen standard for anything visual). If a gate is red, the work is not done.

## 2. CI (GitHub Actions — what exists today)

Exactly one workflow:

### `no-deletion-guard.yml`
- **Trigger:** pull requests (opened, synchronize, reopened, labeled, unlabeled).
- **Runs on:** `ubuntu-latest` (hosted — not self-hosted).
- **Rule:** checks out with full history, diffs base...head with `--diff-filter=D`; if the PR deletes any file it fails — unless the PR carries the `approved-deletion` label, which only the boss adds. This is the machine form of the Anti-Clobber Laws in `AGENTS.md`.

### What CI does not do today
- No build, no type check, no tests on push or PR. Nothing proves `main` is green. That is `WORK_QUEUE.md` item 1, and until it lands, CI state for the build is honestly **Unknown**, not green.

## 3. Release pipeline

- **None in the repo.** No release workflow, no tags or releases recorded in `HANDOFF.md` (2026-11-22), and `package.json` version is the starter's `0.0.0`. (Release/tag state was not re-read live in the 2026-12-04 inventory beyond HANDOFF — treat "no releases" as **per HANDOFF**, and verify when item 1's work touches GitHub settings.)
- The ship step today is: merge to `main`. The AI Studio link in `README.md` (`https://ai.studio/apps/7cf3a75a-5c9c-46e2-9d33-eb197fbbfddf`) is the hosted-app route the starter shipped with; whether it tracks current `main` is **Unknown**.
- Sale status (`docs/RULES.md`): no commercial/sale track until the owner explicitly says so. No release work should be framed as sale readiness before that.

## 4. Asset pipeline

- No asset pipeline exists yet: no model/texture/audio folders in the root tree, no build step for assets. The Genex skill at `.agents/skills/genex/` is an available generation lane for game assets (the user's own pipeline/sources take precedence where they exist — per that skill's own exception).
- When binaries arrive, `WORK_QUEUE.md` item 5's checksum-manifest rule applies from the first file, not retroactively.

## 5. PROPOSED additions (not real yet — do not cite as gates)

1. **PROPOSED — build CI.** The workflow in `WORK_QUEUE.md` item 1 (install → lint/typecheck → build, on push to `main` and on PRs).
2. **PROPOSED — tests in CI.** Only after item 3 lands a test script.
3. **PROPOSED — manifest check in CI.** After item 5, a step that fails a PR adding a large binary with no manifest line.

Each proposal needs its own PR. Until merged, they are plans, not pipeline.
