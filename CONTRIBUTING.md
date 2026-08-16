# Contributing to ATL — AI Threat Lens

Thanks for your interest in the project. This guide covers how to get set up, the
conventions the codebase follows, and how to submit a change.

---

## Getting started

1. **Fork** the repository and clone your fork
2. Follow the [Setup Guide](docs/SETUP.md) to get all three services running
3. Create a branch: `git checkout -b feature/your-feature-name`

Confirm your environment works before changing anything:

```bash
pnpm typecheck    # TypeScript passes
pnpm test         # Vitest suite passes
curl http://localhost:5001/health    # ML engine responds
```

---

## Project layout

| Path | Contents |
|---|---|
| `client/` | React frontend — pages, components, hooks |
| `server/` | Express backend — routes and middleware |
| `python_engine/` | Flask ML engine, models, feature extraction |
| `shared/` | TypeScript types used by both client and server |
| `docs/` | Documentation |
| `scripts/` | Development tooling |

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the pieces fit together.

---

## Coding conventions

### TypeScript / React

- Match the surrounding style — the codebase uses aligned property values and section
  comments (`// ── Section ──`) in places; keep that local consistency
- Use the `@/*` alias for client imports and `@shared/*` for shared types
- Compose classes with `cn()` from `client/lib/utils.ts`
- Prefer existing Radix components in `client/components/ui/` over new dependencies
- Run `pnpm format.fix` before committing

### Python

- Follow PEP 8
- **Wrap every external API call in `try/except`** and return `{"success": False, ...}` on
  failure. A dead provider must never break a scan — see the isolation pattern in
  [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#isolation-pattern)
- Always pass an explicit `timeout=` to `requests` calls
- Read configuration from environment variables via `os.getenv`

### Types

Response shapes belong in `shared/api.ts` so client and server stay in sync. If you change a
response, update the interface and let the compiler find the call sites.

---

## Security

> [!IMPORTANT]
> **Never commit secrets.** API keys belong in `.env`, which is gitignored. `.env.example`
> must only ever contain blank placeholders. Before pushing, check:
>
> ```bash
> git diff --cached          # review what you're actually committing
> git status --ignored       # confirm .env is ignored, not staged
> ```
>
> If you do commit a key by accident, **rotate it at the provider immediately** — removing it
> in a later commit does not remove it from history.

Do not add code that logs key values, and do not include real keys in issues, screenshots,
or test fixtures.

---

## Making changes

### Adding an API route

1. Define the response type in `shared/api.ts`
2. Add the handler in `server/routes/`
3. Register it in `server/index.ts`
4. Consume it in the client with the shared type

### Adding a threat intelligence source

1. Write the lookup function in `python_engine/api.py` following the isolation pattern
2. Add its key to `.env.example` with a comment and sign-up link
3. Include it in `compute_composite_score()` with a justified weight — **document why that
   weight** in your PR
4. Add its result type to `shared/api.ts`
5. Render a result card in the frontend
6. Document it in `docs/API.md` and `docs/SETUP.md`

### Changing the ML model

Model changes need evidence. Include in your PR:
- Dataset size and source
- Accuracy, precision, and recall
- How the change affects false positive rate

If you retrain, note the scikit-learn and Python versions used — the current
[Python 3.11 pin](docs/ARCHITECTURE.md#the-python-311-constraint) exists because of a
pickle compatibility break, and retraining on current versions would resolve it.

---

## Testing

```bash
pnpm test         # Vitest
pnpm typecheck    # tsc --noEmit
```

Test scoring and classification logic directly where you can — `compute_composite_score()`
and `classify_threat()` are pure functions and are the highest-value things to cover.

Manually verify before submitting:
- A known-safe URL returns `SAFE`
- A known-malicious URL returns `DANGER` or `CRITICAL`
- Removing an API key degrades that engine to `Unavailable` without breaking the scan
- The live terminal streams steps in order

---

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(python): add PhishTank as a sixth intelligence source
fix(server): prevent SSE buffering behind reverse proxies
docs(api): document the file scan response shape
refactor(client): extract the result panel into its own component
test(python): cover composite score renormalisation
```

Prefixes: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## Pull requests

1. Ensure `pnpm typecheck` and `pnpm test` pass
2. Update documentation alongside behaviour changes
3. Push your branch and open a PR against `main`
4. In the description, cover:
   - What changed and why
   - How you tested it
   - Screenshots for UI changes
   - Any new environment variables or dependencies

Keep PRs focused — one logical change each.

---

## Reporting bugs

Open an issue with:

- What you expected vs. what happened
- Exact steps to reproduce
- `py -3.11 --version`, `node --version`, and your OS
- Relevant terminal output from **both** windows

**Redact your API keys** from any output you paste.

---

## Suggesting features

Check the [roadmap](README.md#-roadmap) first. When opening a feature issue, describe the
problem it solves rather than only the solution — it makes alternatives easier to weigh.

---

## Code of conduct

Be respectful and constructive. Assume good faith. Focus discussion on the code.
