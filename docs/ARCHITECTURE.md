# 🏗️ ATL — Architecture

A technical walkthrough of how **ATL — AI Threat Lens** is built and why it's structured
the way it is.

---

## Table of Contents

1. [Design goals](#1-design-goals)
2. [System overview](#2-system-overview)
3. [Why three tiers](#3-why-three-tiers)
4. [Request lifecycle](#4-request-lifecycle)
5. [The ML engine](#5-the-ml-engine)
6. [Feature engineering](#6-feature-engineering)
7. [Threat intelligence integration](#7-threat-intelligence-integration)
8. [Composite scoring](#8-composite-scoring)
9. [Real-time streaming](#9-real-time-streaming)
10. [File upload pipeline](#10-file-upload-pipeline)
11. [Frontend architecture](#11-frontend-architecture)
12. [Configuration and secrets](#12-configuration-and-secrets)
13. [Build and deployment](#13-build-and-deployment)
14. [Known limitations](#14-known-limitations)

---

## 1. Design goals

Four constraints shaped the system:

1. **No single point of truth.** Any one detection source can be wrong. Verdicts must come
   from combining independent signals, weighted by how reliable each one is.
2. **Degrade, don't fail.** External APIs rate-limit, time out, and go down. A missing source
   must reduce confidence, never break the scan.
3. **Detect the unreported.** Blocklists need a prior report. A locally-trained model that
   reads URL structure can flag a domain registered an hour ago.
4. **Show the work.** A 30-second scan that shows nothing looks broken, and an unexplained
   verdict is hard to trust. Progress and reasoning must both be visible.

---

## 2. System overview

```
┌──────────────────────────────────────────────────────────────────┐
│  BROWSER                                                         │
│  React 18 SPA · Vite · TypeScript · TailwindCSS · Radix UI       │
│  client/pages/Index.tsx                                :5173     │
└───────────────────────────────┬──────────────────────────────────┘
                                │ same-origin fetch
                                │ POST /api/scan/url/stream   (SSE)
                                │ POST /api/scan/file    (multipart)
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│  NODE.JS / EXPRESS  —  API gateway                     :8080     │
│  server/index.ts · server/routes/scan.ts                         │
│                                                                  │
│   • CORS + JSON body parsing                                     │
│   • Multer disk-storage uploads (15 GB cap)                      │
│   • SSE pass-through proxy (unbuffered)                          │
│   • Fallback responses when the engine is down                   │
└───────────────────────────────┬──────────────────────────────────┘
                                │ HTTP  →  ML_ENGINE_URL
                                │ POST /analyze/url/stream
                                │ POST /analyze/file
                                ▼
┌──────────────────────────────────────────────────────────────────┐
│  PYTHON / FLASK  —  ML + threat intelligence           :5001     │
│  python_engine/api.py                                            │
│                                                                  │
│   ┌── Local inference ────────────────────────────────────────┐  │
│   │  features.py            50-feature URL extractor          │  │
│   │  phishing_model_v3.pkl  GradientBoosting + RandomForest   │  │
│   │  spam_model.pkl         NLP spam / scam classifier        │  │
│   └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│   ┌── External intelligence (each independently guarded) ─────┐  │
│   │  VirusTotal · Google Safe Browsing · AbuseIPDB            │  │
│   │  IPQualityScore · URLScan.io                              │  │
│   └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│   compute_composite_score()  →  weighted 0–100                   │
│   classify_threat()          →  category + severity              │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Why three tiers

Two tiers would be simpler. The split earns its keep:

**Python has to be its own process.** The models are scikit-learn artefacts; there is no
sane way to run them inside Node. Python owns inference and, by extension, everything that
feeds scoring.

**The Node layer is not a pass-through.** It:

- **Keeps the browser same-origin.** The SPA calls `/api/*` on its own host, so there's no
  CORS negotiation and no second base URL to configure in the client.
- **Absorbs file uploads.** Multer streams multipart bodies to the OS temp directory. Flask's
  default request handling would buffer them in memory.
- **Hides the ML engine.** Flask never needs to be publicly routable. In production the
  Python service can sit on a private network.
- **Provides fallbacks.** When the engine is unreachable, Node synthesises a valid
  `ScanResponse` with `threat_label: "WARNING"` so the UI renders a degraded state instead
  of crashing.

**The tiers are independently deployable.** The Python engine can move to its own host by
changing one variable, `ML_ENGINE_URL`.

---

## 4. Request lifecycle

A URL scan, end to end:

```
 1. User submits URL                              client/pages/Index.tsx
 2. POST /api/scan/url/stream                     fetch, streaming response
 3. Express sets SSE headers, flushes             server/routes/scan.ts
 4. Express opens POST to Flask                   /analyze/url/stream
 5. Flask validates + normalises the URL          is_valid_url()
      → emits step: validate/done
 6. Flask extracts 50 features                    features.py
 7. Flask runs the ensemble                       predict_url()
      → emits step: ml_features/done
 8. Flask queries 5 external APIs sequentially    each wrapped in try/except
      → emits running + done per source
 9. Flask computes the composite score            compute_composite_score()
10. Flask classifies the threat                   classify_threat()
      → emits step: classify/done
11. Flask emits the final result event            {"type":"result", ...}
12. Express relays each chunk unbuffered          reader.read() → res.write()
13. Browser parses events, updates terminal + UI
```

Steps 5–11 stream to the browser as they happen — the user sees stage 8 in progress rather
than a spinner.

---

## 5. The ML engine

### Models

| File | Contents | Role |
|---|---|---|
| `phishing_model_v3.pkl` | `{"gb": GradientBoosting, "rf": RandomForest}` | Primary URL classifier |
| `spam_model.pkl` | scikit-learn NLP pipeline | Secondary spam / scam detection |
| `feature_names.pkl` | Ordered feature list | Guarantees column order at inference |

Both models load **once at import time**, not per request — inference is then a few
milliseconds against warm objects.

### Ensemble prediction

```python
def predict_url(url):
    f    = extract_features(url)
    df   = pd.DataFrame([f])
    gb_p = gb.predict_proba(df)[0]
    rf_p = rf.predict_proba(df)[0]
    risk = ((2 * gb_p + rf_p) / 3)[1] * 100
    return ("Phishing" if risk >= 50 else "Legitimate"), round(risk, 1)
```

GradientBoosting is weighted **double** against RandomForest. GB performed better on the
validation set, but keeping RF in the mix guards against GB's sharper overfitting on
unusual inputs — averaging two differently-biased learners is more stable than either alone.

### Training summary

| Property | Value |
|---|---|
| Dataset | 48,729 real URLs (phishing + legitimate) |
| Features | 50 structural features |
| Algorithms | GradientBoostingClassifier + RandomForestClassifier |
| Accuracy | ~95% |

### The `_loss` constraint

Pickle does not store code. It stores *references* to the classes that produced an object,
and unpickling re-imports them by their original module path. These models were trained
against a scikit-learn build whose loss functions were reachable at a `_loss` module path
that **scikit-learn 1.9.0 removed**. Load them under 1.9.0 and import fails immediately:

```
ModuleNotFoundError: No module named '_loss'
```

> [!IMPORTANT]
> **The binding constraint is the scikit-learn version, not the Python version.** This is
> worth stating plainly because the error is easy to misdiagnose — it reproduces on
> Python 3.11 with scikit-learn 1.9.0, and disappears on the same Python with 1.8.0.

`requirements.txt` therefore pins:

```
scikit-learn>=1.3.0,<1.9.0
```

Verified working on 1.8.0; verified broken on 1.9.0. Python 3.11 remains the supported and
CI-tested runtime.

Because the pin is a ceiling, it will age: eventually the project will be stuck on an
unsupported scikit-learn. **Retraining and re-exporting the models on a current release is
the only real fix**, which is why it sits on the roadmap rather than being deferred
indefinitely. The CI job guards the pin by importing `api.py` on every push, so a careless
loosening fails the build rather than reaching a user.

---

## 6. Feature engineering

`features.py` turns a raw URL string into 50 numeric features, grouped into five families.

### 6.1 Length and counts (20 features)
`url_len`, `domain_len`, `path_len`, `query_len`, `fragment_len`, and counts of `.`, `-`, `_`,
`/`, `@`, `?`, `=`, `&`, `%`, digits, letters, special characters, subdomains, parameters,
and path depth.

*Rationale:* phishing URLs skew long and structurally noisy — padding a legitimate-looking
brand string with subdomains and parameters is a standard obfuscation.

### 6.2 Structural flags (17 features)
`has_https`, `has_ip`, `has_at`, `has_double_slash`, `has_hex_encoding`, `has_port`,
`has_fragment`, `is_trusted_tld`, `is_suspicious_tld`, `domain_is_alexa`, `is_shortener`,
`has_punycode`, `tld_in_subdomain`, `domain_has_digits`, `domain_has_hyphen`,
`http_in_path`, `has_www`.

*Rationale:* each encodes a known evasion. `has_at` catches the classic
`https://google.com@evil.com` credential trick — browsers treat everything before `@` as
userinfo and navigate to `evil.com`. `has_punycode` catches homograph attacks using
Unicode lookalikes. `tld_in_subdomain` catches `paypal.com.evil.tk`.

### 6.3 Entropy and randomness (5 features)
`url_entropy`, `domain_entropy`, `path_entropy`, `domain_consonant_ratio`,
`longest_digit_seq`.

*Rationale:* Shannon entropy separates human-chosen names from machine-generated ones.
Domain generation algorithms produce high-entropy strings like `x7fk2ml9qz.com`, and an
unusual consonant ratio flags unpronounceable domains that no marketing team would pick.

### 6.4 Reputation (4 features)
`subdomain_len`, `longest_subdomain`, `domain_hyphen_count`, plus top-sites membership.

### 6.5 Phishing heuristics (4 features)
- `suspicious_keyword_count` — hits across 43 terms (`login`, `verify`, `secure`, `bank`,
  `paypal`, `urgent`, `suspend`…)
- `phish_hints` — a tighter subset of 8 high-signal terms
- `has_brand_impersonation` — **the highest-signal single feature**: fires when a major brand
  name appears in the URL but the registered domain isn't that brand's. `paypal-security.tk`
  trips it; `paypal.com` does not.

---

## 7. Threat intelligence integration

Five services, each contributing a different *kind* of evidence:

| Service | Evidence type | Answers |
|---|---|---|
| VirusTotal | Multi-vendor consensus | "Do 70+ AV engines flag this?" |
| Google Safe Browsing | Authoritative blocklist | "Is this on Google's list?" |
| AbuseIPDB | Host reputation | "Is the hosting IP known-abusive?" |
| IPQualityScore | Commercial risk + domain age | "How old is this domain? Risk score?" |
| URLScan.io | Behavioural sandbox | "What does the page actually do?" |

The value is in the **independence**. VirusTotal reflects vendor detections; Safe Browsing
reflects Google's crawl; AbuseIPDB reflects human abuse reports; IPQS reflects commercial
telemetry; the ML model reflects structure alone. Different blind spots means the union
covers more than any one of them.

### Isolation pattern

Every integration follows the same defensive shape:

```python
def some_api_check(url):
    try:
        if not SOME_KEY:
            return {"success": False, ...}      # not configured
        response = requests.get(..., timeout=10)
        if response.status_code == 200:
            return {"success": True, ...}
        return {"success": False, ...}          # non-200
    except:
        return {"success": False, ...}          # network / parse failure
```

Three consequences that matter:

1. **No exception escapes an integration.** One dead provider cannot fail a scan.
2. **Every failure mode collapses to `success: False`** — missing key, HTTP error, timeout,
   and malformed response are indistinguishable to the caller, which is exactly what the
   scoring layer needs.
3. **A 10-second timeout caps the blast radius** of a hanging provider.

> `success: False` means *no data*, never *nothing found*. The scoring layer treats these as
> "abstain", not "clean" — an important distinction, since treating an unreachable engine as
> a clean verdict would systematically under-report risk.

---

## 8. Composite scoring

### The problem with simpler approaches

- **Simple average:** treats a 5%-reliable signal as equal to a 35%-reliable one.
- **Maximum:** any single false positive condemns the URL.
- **Boolean OR:** same, and throws away all magnitude information.

### The approach used

A weighted average over sources that actually responded:

```python
overall = sum(score * weight for score, weight in zip(scores, weights)) / sum(weights)
```

Because the denominator is `sum(weights)` over **participating** sources only, weights
renormalise automatically. If AbuseIPDB and IPQS are both unconfigured, the remaining 70%
of weight redistributes proportionally rather than the score being silently deflated by 30%.

### Weights and rationale

| Source | Weight | Why |
|---|---:|---|
| VirusTotal | 35% | Consensus of 70+ independent vendors — the strongest single signal |
| ML Model | 30% | The only source that works on never-before-seen URLs |
| AbuseIPDB | 15% | Real abuse reports, but judges the *host*, not the page |
| IPQualityScore | 15% | Good signal, single commercial vendor |
| Google Safe Browsing | 5% | Very high precision, but binary and low recall |

Google Safe Browsing's low weight is deliberate and slightly counter-intuitive: it's the
*most trustworthy* source when it fires, but it fires rarely and carries no magnitude. Its
influence flows mainly through `classify_threat()`, where a GSB flag alone escalates to
`DANGER` regardless of the composite score.

### Normalisation

Each source is mapped onto a common 0–100 scale before weighting:

| Source | Transform |
|---|---|
| VirusTotal | `(malicious + suspicious × 0.5) / total × 100`, capped at 100 |
| ML Model | Already 0–100 |
| AbuseIPDB | `abuseConfidenceScore`, already 0–100 |
| IPQualityScore | `risk_score`, already 0–100 |
| Google Safe Browsing | `100` if flagged, else `0` |

Suspicious VirusTotal detections count half — they represent genuine but weaker evidence
than a confirmed malicious verdict.

### Classification vs. scoring

The composite score and the threat category are computed **separately and deliberately so**.
`compute_composite_score()` produces a continuous magnitude; `classify_threat()` runs a
cascading rule set to name the threat *kind* and assign severity.

They can disagree, and that's the point: a URL with a moderate composite score but a
Safe Browsing `SOCIAL_ENGINEERING` flag is still classified `Phishing` / `DANGER`. A pure
numeric threshold would dilute a high-precision categorical signal into an average.

---

## 9. Real-time streaming

### Why SSE and not WebSockets

The data flow is strictly one-way — server to client — for the duration of a single request.
SSE fits exactly: it runs over plain HTTP, needs no handshake or extra protocol, works
through the existing Express route, and reconnects natively in the browser. WebSockets would
add bidirectional machinery for a problem that isn't bidirectional.

### Flask side

`analyze_url_stream()` is a Python generator. Each `yield` emits one SSE frame:

```python
yield f'data: {json.dumps({"type":"step","step":"virustotal","status":"running", ...})}\n\n'
```

Flask returns it as a `text/event-stream` response, so frames leave the server as they're
produced rather than after the handler completes.

### Express pass-through

The tricky part is **not buffering**. Express happily accumulates a response body, which
would defeat the entire mechanism. `server/routes/scan.ts` therefore:

```typescript
res.setHeader("Content-Type",      "text/event-stream");
res.setHeader("Cache-Control",     "no-cache");
res.setHeader("Connection",        "keep-alive");
res.setHeader("X-Accel-Buffering", "no");   // disable nginx buffering in production
res.flushHeaders();                          // commit headers before any body

const reader = fetchRes.body.getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  res.write(decoder.decode(value, { stream: true }));
  if (typeof res.flush === "function") res.flush();
}
```

`flushHeaders()` opens the stream on the browser side immediately. `X-Accel-Buffering: no`
matters only in production, where a reverse proxy would otherwise buffer the whole response
and deliver it in one lump.

### Error handling mid-stream

Once headers are sent, HTTP status codes are no longer available. Failures after that point
must be delivered *inside* the stream:

```typescript
res.write(`data: ${JSON.stringify({ type: "error", message: "ML engine unreachable" })}\n\n`);
res.end();
```

---

## 10. File upload pipeline

Handling files up to 15 GB rules out buffering anywhere in the chain.

```
Browser  ──multipart──▶  Express/Multer  ──▶  OS temp dir
                                              │
                                              ├─▶ streamed to Flask
                                              │        │
                                              │        └─▶ streamed to VirusTotal
                                              │
                                              └─▶ unlinked in `finally`
```

Design points:

1. **Multer uses `diskStorage`, not `memoryStorage`** — bytes go straight to
   `os.tmpdir()` and never sit in the Node heap.
2. **Flask streams by path**, not bytes. `vt_scan_file_path()` takes a file path and hands a
   file handle to `requests`, which chunks it to VirusTotal.
3. **SHA-256 is computed incrementally** in fixed-size blocks, so hashing a 15 GB file uses
   constant memory.
4. **Cleanup is in `finally` on both sides.** The temp file is unlinked whether the scan
   succeeds, fails, or times out.
5. **Timeout is 30 minutes** — a large upload to VirusTotal is legitimately slow.

---

## 11. Frontend architecture

### Stack

| Concern | Choice |
|---|---|
| Framework | React 18 |
| Build | Vite |
| Language | TypeScript 5.9 |
| Styling | TailwindCSS 3 + CSS custom properties |
| Components | Radix UI primitives |
| Animation | Framer Motion |
| Routing | React Router 6 (SPA mode) |
| Server state | TanStack Query |
| Charts | Recharts |
| Icons | Lucide React |

### Structure

```
client/
├── App.tsx              Router, QueryClient, Tooltip/Toast providers
├── global.css           Tailwind layers + CSS custom-property design tokens
├── pages/
│   ├── Index.tsx        Dashboard — scanner, terminal, results
│   ├── Login.tsx        Demo sign-in
│   └── NotFound.tsx     404
├── components/
│   ├── ATLLogo.tsx      Animated SVG shield
│   ├── Navbar.tsx       Nav, theme toggle, notifications, profile
│   ├── Footer.tsx
│   └── ui/              Radix-based component library
├── hooks/               use-theme · use-toast · use-mobile
└── lib/utils.ts         cn() — clsx + tailwind-merge
```

### Theming

Colours are CSS custom properties (`--atl-surface`, `--atl-text`, `--atl-muted`…) defined in
`global.css` and switched by a `data-theme` attribute on `<html>`. The attribute is set from
`localStorage` **before React mounts**, in `App.tsx`:

```typescript
const storedTheme = window.localStorage.getItem("atl-theme");
document.documentElement.dataset.theme = storedTheme === "light" ? "light" : "dark";
```

Setting it pre-mount avoids a flash of the wrong theme on first paint.

### Type safety across the stack

`shared/api.ts` holds interfaces imported by both client and server via the `@shared/*` path
alias. A change to a response shape surfaces as a compile error on both sides at once, rather
than as a runtime bug.

---

## 12. Configuration and secrets

All configuration comes from environment variables. `.env.example` is the tracked template;
`.env` is gitignored and holds real values.

| Variable | Consumer | Purpose |
|---|---|---|
| `ML_ENGINE_URL` | Node | Where to reach the Flask engine |
| `PING_MESSAGE` | Node | `/api/ping` response body |
| `ML_ENGINE_PORT` | Python | Flask listen port |
| `VT_API_KEY` | Python | VirusTotal |
| `GOOGLE_SB_KEY` | Python | Google Safe Browsing |
| `URLSCAN_KEY` | Python | URLScan.io |
| `ABUSEIPDB_KEY` | Python | AbuseIPDB |
| `IPQS_KEY` | Python | IPQualityScore |

**Node** loads `.env` via `dotenv/config` at the top of `server/index.ts`.
**Python** loads it via `python-dotenv` in `api.py`, reading the project-root `.env` first,
then an optional `python_engine/.env` override:

```python
load_dotenv(os.path.join(ROOT_DIR, ".env"))
load_dotenv(os.path.join(BASE_DIR, ".env"), override=True)
```

Keys are read **once at startup**, so editing `.env` requires restarting the engine.

The `/health` endpoint reports which keys were found — without exposing their values — which
makes misconfiguration diagnosable without ever printing a secret.

---

## 13. Build and deployment

### Development

`scripts/dev.mjs` spawns all three services and wires their output to one console:

```javascript
const commands = [
  { name: "VITE", command: "npm run dev:frontend" },
  { name: "API",  command: "npm run dev:api"      },
  { name: "ML",   command: "npm run dev:ml"       },
];
```

If any child exits non-zero, the script tears down the others and exits — no orphaned
processes holding ports.

### Production build

```bash
pnpm build          # build:client + build:server
```

| Step | Config | Output |
|---|---|---|
| `build:client` | `vite.config.ts` | `dist/spa/` — static SPA bundle |
| `build:server` | `vite.config.server.ts` | `dist/server/` — Node bundle |

Serve with `pnpm start`, which runs `dist/server/node-build.mjs`.

### Netlify

`netlify.toml` publishes `dist/spa` and maps `/api/*` to a serverless function wrapping the
same Express app via `serverless-http`:

```typescript
export const handler = serverless(createServer());
```

> [!IMPORTANT]
> **The Python engine cannot run on Netlify Functions.** Deploying the frontend and Node
> backend there requires hosting Flask separately — Render, Railway, Fly.io, or any VM — and
> pointing `ML_ENGINE_URL` at it. Without that, scans return `503`.

---

## 14. Known limitations

Documented deliberately — each is a real constraint, not an oversight.

| Limitation | Impact | Path forward |
|---|---|---|
| **scikit-learn pinned `<1.9.0`** | Blocks upgrades; the ceiling ages badly | Retrain and re-export the models on a current release |
| **Python 3.11 is the tested runtime** | Newer versions unverified | Retrain, then validate on current Python |
| **No persistence** | Scan history lost on refresh | Add a database layer |
| **Demo-only authentication** | `localStorage` flag, no real auth | JWT/OAuth with a user store |
| **Sequential API calls** | Scans take 5–30 s | Parallelise with `asyncio` / `concurrent.futures` |
| **No caching** | Repeat scans re-query and burn quota | Cache results by URL hash with a TTL |
| **Free-tier rate limits** | VirusTotal caps at 4/min | Paid tiers, or a request queue |
| **Single-instance state** | No horizontal scaling | Externalise state before scaling out |
| **URL-only ML** | Model never sees page content | Add HTML/DOM features via sandboxed fetch |
| **No test coverage on scoring** | Regressions in weights go unnoticed | Unit-test `compute_composite_score` and `classify_threat` |

The sequential API calls are the most tractable win: the five external lookups are fully
independent, so running them concurrently would cut a typical scan from ~20 s to roughly the
duration of the slowest single call.

---

**See also:** [Setup Guide](SETUP.md) · [User Guide](USER_GUIDE.md) · [API Reference](API.md)
