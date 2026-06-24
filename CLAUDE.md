# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## What This Project Is

**SMAIRS** — Single Manuscript AI Revision System ("Opening Lab"). A local-first
**Tauri v2 desktop app** that analyzes ONE professionally-edited novel (80k–120k
words) to:

1. Segment the manuscript into **scenes** (the atomic unit, not chapters).
2. Build a **reveal graph** (what the reader knows, and when).
3. Generate 3–5 **opening candidates** (single scene, composite, or sequence).
4. Detect **spoiler violations** and **context gaps** for each candidate.
5. Compute **edit burden** and propose **anchored micro-edits** + bridge paragraphs.
6. Export a **submission bundle** (opening pages + synopsis + rationale memo).

The same analysis pipeline runs headless via CLI scripts and inside the Tauri UI.

## Tech Stack (Non-Negotiable)

| Concern        | Choice                                                  |
| -------------- | ------------------------------------------------------- |
| App shell      | **Tauri v2** (Rust core + WebView). **No Electron.**    |
| UI             | **React 18 + TypeScript 5 + Vite 5**                    |
| Editor         | **CodeMirror 6** (virtual scrolling for large docs)     |
| State          | **Zustand** (+ `@tanstack/react-query` for async). **No Redux.** |
| Search index   | **Tantivy** (Rust) via Tauri commands. No external search. |
| Persistence    | **SQLite** (`sql.js` in web, `tauri-plugin-sql` native) + flat `.txt`/YAML |
| Validation     | **Zod** (runtime validation of LLM JSON)                |
| Tests          | **Vitest** + Testing Library (unit/UI); **Playwright** (e2e). **No Jest.** |
| Exports        | **Pandoc**-driven (DOCX / MD / HTML / PDF) + diff packs  |
| Runtime        | Node **20 LTS**, npm **10.x**, Rust stable              |

Privacy model is **local-first**: manuscripts, indices, and caches live on disk;
the only outbound network traffic is explicit LLM calls.

## Repository Layout

```
src/                        # React/TS frontend + shared analysis logic (runs in web AND tauri)
  App.tsx, main.tsx         # App entry
  runtime.ts                # RUNTIME flag ('web' | 'tauri'), isTauri helper
  tauriInvoke.ts            # IPC wrapper; no-ops / mocks in web mode
  cli/                      # Headless entry points (scene-inventory.ts, analyze-opening.ts)
  features/
    manuscript/             # CORE pipeline: importer, segmentation, analyzer, reveal-graph,
                            #   spoiler-detector, context-analyzer, edit-burden, opening-candidates,
                            #   anchoring, diff-engine, bridge-generator, report-renderer, types.ts
    llm/                    # Provider abstraction: providers.ts (profiles/MockCaller), orchestrator,
                            #   provider-factory, providers/{anthropic,openai,google}.ts, queue, cache,
                            #   opening-scorer, judge-comparator, structure-analyzer, usage-tracker
    export/                 # bundleGenerator, pandoc-exporter, submission-bundle, docx-track-changes
    search/                 # searchApi.ts (invokes Tauri Tantivy commands)
    version/                # versionManager, storage (revision history + diffs)
    dev/                    # dev-only tooling
  ui/                       # Presentational app shell: layouts/, panels/, tabs/, modals/, themes/
  stores/                   # Zustand stores: manuscript, analysis, decision, preferences + StoreProvider
  components/               # DebugPanel, LLMMonitorWidget
  editor/                   # CodeMirror wrapper
  lib/                      # db.ts, events.ts, hash.ts, jobQueue.ts, metrics.ts, queries.ts, retry.ts
  utils/                    # error-reporter, error-recovery, shared helpers
  workers/                  # off-main-thread jobs
src-tauri/                  # Rust Tauri core
  src/lib.rs                # module root: types, jobs, commands, db, search
  src/commands/             # IPC commands: analysis, candidates, export, fs, search, version
  src/bin/generate_types.rs # generates TS types from Rust (run via npm run generate:types)
  tauri.conf.json5
tests/                      # Vitest specs (*.spec.ts), e2e/ (Playwright), fixtures/, __mocks__/
scripts/                    # tsx CLI tools: manuscript-validate, manuscript-fix, deploy, benchmarks
data/                       # (local only, gitignored) manuscript.txt, manuscript.yml
out/                        # Generated reports / analysis output
.smairs/                    # Analysis + LLM cache (clear with npm run cache:clear)
docs/                       # ARCHITECTURE.md, CONTRACTS.md, RUNBOOKS.md
types/                      # Shared cross-cutting types (burden-types, spoiler-types)
```

Root-level `*.md` files (ARCHITECTURE.md, AGENT_STACK.md, PROJECT_VISION.md,
LLM_INTEGRATION.md, EXPORT_GUIDE.md, SEARCH_FEATURES.md, etc.) are design/reference
docs. `PROJECT_VISION.md` is authoritative when docs conflict.

## Common Commands

```bash
# Setup
npm ci                      # install (postinstall runs generate:types via cargo)

# Dev servers
npm run dev                 # Vite web dev server (browser, mocked Tauri IPC)
npm run tauri:dev           # full Tauri desktop app (Rust + WebView)

# Quality gates (run these before considering work done)
npm run typecheck           # tsc on app + node configs, no emit
npm run lint                # ESLint (flat config: eslint.config.mjs)
npm test                    # Vitest run (unit + integration)
npm run test:unit           # unit only
npm run test:integration    # tests/integration/
npm run test:e2e            # Playwright e2e
npm run precommit           # lint + typecheck + test:unit (the local gate)

# Headless analysis pipeline (no GUI needed)
npm run cli -- data/manuscript.txt out/report.md        # scene inventory
npm run analyze:opening -- data/manuscript.txt out/dir  # full Opening Lab analysis
npm run cli:test:nix        # deterministic CLI smoke (LLM_OFFLINE=1, fixed timestamp)

# Manuscript hygiene
npm run manuscript:validate -- data/manuscript.txt
npm run manuscript:fix

# Maintenance
npm run generate:types      # regenerate src/types from Rust (cargo bin)
npm run cache:clear         # wipe .smairs/ cache
npm run build               # vite build (web); build:tauri / tauri:build for desktop
```

CI (`.github/workflows/ci.yml`) runs on **windows-latest / Node 20**:
manuscript validate → deterministic CLI smoke → typecheck → lint → test →
perf spec. Match this locally with `npm run precommit`.

## LLM Integration — Read Before Touching `src/features/llm/`

LLM access is abstracted through **capability profiles**, never raw model IDs.
Callers request a profile; `resolveProfile()` in `src/features/llm/providers.ts`
returns an `LLMCaller`.

| Profile             | Default model              | Use                              |
| ------------------- | -------------------------- | -------------------------------- |
| `STRUCTURE_LONGCTX` | `anthropic:claude-4-sonnet`| Whole-manuscript structural pass |
| `FAST_ITERATE`      | `openai:gpt-5-mini`        | Targeted micro-passes, scoring   |
| `JUDGE_SCORER`      | `google:gemini-2.5-pro`    | Comparative / rubric judgment    |

Models are overridable via env (`LLM_PROFILE__STRUCTURE`, `__FAST`, `__JUDGE`,
and `LLM_FALLBACK__*`). **Profiles are the contract; concrete model IDs are
implementation detail.** (Note: some prose docs/README still list older defaults
like `claude-3-5-sonnet` — the code in `providers.ts` is the source of truth.)

Rules when working with LLM code:

- **Offline/mock mode** (`LLM_OFFLINE=1`) must always work: `MockCaller` returns
  **deterministic** fixtures seeded by an FNV-1a hash of the prompt. Tests and CLI
  smoke runs rely on this — never make mock output time- or random-dependent in a
  way that breaks determinism (`tests/determinism.spec.ts` guards this).
- Validate structured LLM output with **Zod**; retry once on validation failure.
- Never persist raw chain-of-thought / reasoning — keep only final JSON/text.
- Keep concurrency low (1–2); requests go through the central queue with
  exponential backoff. Normalize token usage across providers.
- 1M-context whole-doc capability is gated behind `LLM_LONGCTX_ENABLE=true`.
- `useRealLLM`/`USE_REAL_LLM=true` opts into real API calls; default is mock.

Env vars live in `.env` (copy from `.env.example`): `ANTHROPIC_API_KEY`,
`OPENAI_API_KEY`, `GOOGLE_API_KEY`, `LLM_OFFLINE`, `MAX_CONCURRENT_LLM_CALLS`, etc.

## Conventions

- **Module style:** ESM (`"type": "module"`). Relative imports use **`.js`
  extensions** even from `.ts` source (bundler/Node ESM resolution). The `@/*`
  alias maps to `src/*` (configured in tsconfig + vite + vitest).
- **TypeScript is strict**, including `noUncheckedIndexedAccess`. Honor it — guard
  array/object index access; don't reach for `!` or `any` to silence it.
- **Web vs Tauri:** code in `src/` runs in BOTH the browser dev environment and
  the Tauri WebView. Gate native-only behavior behind `isTauri` / `RUNTIME` from
  `src/runtime.ts`, and route IPC through `src/tauriInvoke.ts` so web mode degrades
  gracefully (mocked/no-op).
- **Scenes are atoms; anchors, not line numbers.** Text references use the
  multi-tier fuzzy `anchoring.ts` strategy so they survive edits (target ≥90%
  preservation). Don't introduce line-number-based references.
- **Performance budgets:** cold start ≤4s, open 120k words (warm) ≤800ms, search
  p95 ≤120ms, 60fps scrolling. Keep heavy work off the UI thread (`src/workers/`).
- **Formatting:** Prettier + ESLint (flat config `eslint.config.mjs`). Run
  `npm run format` / `npm run lint:fix`. Match surrounding style.
- **Tests:** colocated `*.test.ts(x)` under `src/`, plus `tests/*.spec.ts`.
  Tauri API is auto-mocked in Vitest via `tests/__mocks__/tauri-api.ts`. e2e specs
  live in `tests/e2e/` and run under Playwright (excluded from Vitest).

## Working Agreements

- **Run the gates before declaring done:** `npm run typecheck && npm run lint &&
  npm test` (or `npm run precommit`). Report real results — if tests fail, say so.
- **Don't break offline determinism.** Verify CLI smoke (`npm run cli:test:nix`)
  still produces stable output when touching the pipeline or LLM mocks.
- **Preserve the non-negotiables:** no Electron, no Redux, no server backend, no
  cloud sync, no external search service. Keep document content local by default.
- **Branch/commit/push** to the assigned feature branch only. Do not open a PR
  unless explicitly asked.
```
