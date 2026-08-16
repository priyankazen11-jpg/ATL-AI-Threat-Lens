# AGENTS.md — ATL AI Threat Lens

Orientation for AI coding agents working in this repository.

## What this is

A three-tier threat analysis platform. Each tier is a separate process on its own port:

| Tier | Stack | Port | Entry point |
|---|---|---|---|
| Frontend | React 18 + TypeScript + Vite + TailwindCSS | 5173 | `client/App.tsx` |
| Backend | Node.js + Express 5 | 8080 | `server/index.ts` |
| ML Engine | Python 3.11 + Flask | 5001 | `python_engine/api.py` |

The browser talks only to the Node backend, which proxies to Flask. Full design rationale is
in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — read it before making structural changes.

## Hard constraints

- **scikit-learn must stay `<1.9.0`.** The `.pkl` models re-import a `_loss` module path on
  unpickling that scikit-learn 1.9.0 removed. Loosening the pin in `requirements.txt` breaks
  model loading with `ModuleNotFoundError: No module named '_loss'` — verified broken on
  1.9.0, working on 1.8.0. Note this is a **scikit-learn** constraint, not a Python one: it
  reproduces on Python 3.11. Only retraining and re-exporting the models can lift it.
- **Python 3.11** is the supported and CI-tested runtime.
- **Never hardcode API keys.** All five threat intelligence keys come from environment
  variables via `python-dotenv`. `.env` is gitignored; `.env.example` holds blank
  placeholders only.
- **Never let an external API failure break a scan.** Every integration in `api.py` is
  wrapped in `try/except` and returns `{"success": False, ...}` on any failure. Preserve this.
- **Never buffer the SSE stream.** `server/routes/scan.ts` calls `flushHeaders()` and writes
  chunks as they arrive. Introducing buffering silently breaks the live terminal.

## Layout

```
client/          React SPA
  pages/         Index.tsx (dashboard) · Login.tsx · NotFound.tsx
  components/    ATLLogo · Navbar · Footer · ui/ (Radix library)
  hooks/         use-theme · use-toast · use-mobile
  lib/utils.ts   cn() — clsx + tailwind-merge
server/          Express backend
  index.ts       App factory, middleware, route registration
  routes/scan.ts URL + file scan proxy, SSE streaming
python_engine/   Flask ML engine
  api.py         REST API, scoring, classification, 5 API integrations
  features.py    50-feature URL extractor
shared/api.ts    Types shared by client and server
scripts/dev.mjs  Runs all three services together
docs/            SETUP · USER_GUIDE · API · ARCHITECTURE
```

Path aliases: `@/*` → `client/`, `@shared/*` → `shared/`

## Commands

```bash
pnpm dev            # all three services
pnpm dev:frontend   # Vite only
pnpm dev:api        # Express only
pnpm dev:ml         # Flask only
pnpm typecheck      # tsc
pnpm test           # Vitest
pnpm format.fix     # Prettier
```

## Conventions

- **Types first.** Response shapes live in `shared/api.ts`. Change the interface and let the
  compiler locate affected call sites on both client and server.
- **Match local style.** The codebase uses aligned property values and `// ── Section ──`
  comment banners in several files. Follow whatever the surrounding file does.
- **Use existing UI primitives** from `client/components/ui/` rather than adding dependencies.
- **Always pass `timeout=`** to `requests` calls in Python.

## Key logic

Two pure functions in `python_engine/api.py` carry most of the domain logic and are the
highest-value things to test:

- `compute_composite_score()` — weighted 0–100 average across responding sources. Weights
  renormalise over participants only, so an unconfigured source lowers confidence without
  skewing the result.
- `classify_threat()` — cascading rule set producing the threat category and severity.
  Evaluated top-down; first match wins. Deliberately separate from the numeric score, so a
  high-precision categorical signal (e.g. a Safe Browsing flag) isn't diluted by averaging.

If you change either, document the reasoning — the weights encode judgements about source
reliability, not arbitrary constants.

## Adding a threat intelligence source

1. Lookup function in `api.py`, following the `try/except` isolation pattern
2. Key added to `.env.example` with a comment and sign-up link
3. Included in `compute_composite_score()` with a justified weight
4. Result type added to `shared/api.ts`
5. Result card rendered in the frontend
6. Documented in `docs/API.md` and `docs/SETUP.md`

## Gotchas

- Environment variables are read **once at startup**. Editing `.env` requires restarting the
  affected service.
- `success: false` from an integration means *no data*, not *nothing found*. Never treat it
  as a clean verdict.
- The login screen is a UI demo backed by `localStorage` — not authentication. Don't build
  security assumptions on it.
- Uploaded files go to the OS temp directory via Multer `diskStorage` and are unlinked in a
  `finally` block. Never switch to `memoryStorage` — the size cap is 15 GB.

## Documentation

Behaviour changes should update the relevant doc in the same PR:

| Doc | Covers |
|---|---|
| `README.md` | Overview, quick start, feature summary |
| `docs/SETUP.md` | Installation, API keys, troubleshooting |
| `docs/USER_GUIDE.md` | Using the app, interpreting results |
| `docs/API.md` | Endpoint and schema reference |
| `docs/ARCHITECTURE.md` | Technical design and rationale |
