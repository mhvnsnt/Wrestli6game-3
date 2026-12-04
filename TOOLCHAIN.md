# TOOLCHAIN — the tools Wrestli6game-3 is built with

**Repo:** `mhvnsnt/Wrestli6game-3` (PUBLIC) — Sovereign Striker / "THE GATES: SOVEREIGN CORE" · **Set up:** 2026-12-04 · Inventory basis: live GitHub connector read of `main` at head `870749e2e4c19c46d915f969c64f6cd12f427cde` (2026-11-27, merge of PR #10) plus the matching local pull at the same head. Anything not read is labelled Unknown, never guessed.

**Rule for this file:** versions come from `package.json` as read 2026-12-04. If a version is not declared there, this file says so instead of guessing.

---

## 1. Core build chain

| Tool | Version (per `package.json`) | Used for |
|---|---|---|
| Vite | `^6.2.0` (also in devDependencies) | Dev server (port 3000) and build; config `vite.config.ts` |
| React / React DOM | `^19.0.0` | UI and screens (`src/components/`, `src/App.tsx`) |
| TypeScript | `~5.8.2` (devDependency) | All game code. `npm run lint` is really `tsc --noEmit`. Config `tsconfig.json` (ES2022, bundler resolution, `@/*` path alias, `noEmit`) |
| Node.js | **Not pinned** — no `engines` field in `package.json` | Local scripts/runtime. README lists Node.js as the only prerequisite |
| npm | lockfile committed | `package-lock.json` (~153 KB) is the one lockfile — no Bun/Yarn/pnpm files in this repo |

## 2. Game stack (key dependencies)

| Tool | Version | Used for |
|---|---|---|
| Three.js | `^0.184.0` (with `@types/three` `^0.184.0`) | 3D fighters/arenas — `src/engine/character3d.ts`, `fighter3d.ts`, `referee3d.ts`, `src/components/GameCanvas.tsx` |
| @google/genai | `^1.29.0` | Gemini API (key via `.env.local`, see `PIPELINES.md`) |
| Tailwind CSS | `^4.1.14` via `@tailwindcss/vite` `^4.1.14`; `tailwindcss` also in devDependencies; `autoprefixer` `^10.4.21` | Styling (`src/index.css`) |
| motion | `^12.23.24` | UI motion |
| lucide-react | `^0.546.0` | Icons |
| express | `^4.21.2` (with `@types/express`, `tsx` `^4.21.0`, `dotenv` `^17.2.3`) | Server-side pieces declared in dependencies; no server entry file was present in the root tree read — treat the Express lane as **declared, usage unverified** |
| clsx `^2.1.1`, tailwind-merge `^3.5.0` | as listed | Class-name helpers |

## 3. Code quality

| Tool | State |
|---|---|
| Type check | `tsc --noEmit` via `npm run lint` — real and runnable |
| ESLint / Prettier | **None** — no config files in the root tree, no dependencies. Do not cite a lint gate that does not exist; the `lint` script name is the trap |
| Tests | **None** — no test script, no test files found. See `WORK_QUEUE.md` item 3 |
| Secret scanning | **No gitleaks config or workflow in this repo.** `docs/NO-DATA-LOSS-RULES.md` requires a clean gitleaks run before merge — today that is an agent-run local step to report honestly, not a CI gate |

## 4. Repo structure the toolchain serves

- `src/engine/` (14 files) — fighter/character logic, physics (`physics.ts`), moves, effects, audio, customizer persistence.
- `src/components/` (21 files) — screens and UI, incl. `GameCanvas.tsx`, `Customizer.tsx`, `CreationSuite.tsx`.
- `src/data/` — `roster.ts`, `moves.ts` (data separated from engine — keep it that way).
- `.agents/skills/genex/` — Genex asset-generation skill (v1.36.0) available to agents in this repo.
- `.github/workflows/no-deletion-guard.yml` — the only CI tooling (see `PIPELINES.md`).

## 5. External / owner-side tools

- **Google AI Studio** — the starter's origin and the hosted app link in `README.md`. The repo is the source of truth now; AI Studio is a route to run it, not the other way round.
- **Bannon tech** is the engineering reference per `docs/DESIGN_DIRECTION.md` (customization-suite patterns pull from Bannon's tooling first) — a reference, not a dependency in `package.json`.
