<div align="center">

# 🛡️ ATL — AI Threat Lens

**A full-stack threat analysis platform that combines a custom-trained machine learning
model with five live threat intelligence feeds to score URLs and files for malicious intent.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Quick Start](#-quick-start) · [User Guide](docs/USER_GUIDE.md) · [Setup Guide](docs/SETUP.md) · [API Reference](docs/API.md) · [Architecture](docs/ARCHITECTURE.md)

</div>

---

## 📖 Overview

Phishing and malware links are cheap to create and hard to spot. A single-source checker —
whether that's an antivirus blocklist or a lone ML classifier — will always miss something:
blocklists lag behind brand-new domains, and models alone have no view of real-world reports.

**ATL — AI Threat Lens** addresses this by **fusing** independent signals. Every URL you submit
is analysed in parallel by a locally-trained ensemble classifier *and* five external threat
intelligence services. Their verdicts are merged into a single **weighted composite danger
score (0–100)**, then mapped to a human-readable threat category such as *Phishing*,
*Ransomware*, or *Botnet / C2*.

Because scoring is weighted rather than a simple OR, a URL that no blocklist has seen yet can
still be flagged on the strength of its structural features — and a single noisy engine can't
by itself condemn a legitimate site.

### Why the multi-source approach matters

| Approach | Catches new threats? | Resists false positives? |
|---|---|---|
| Blocklist only | ❌ Needs prior reports | ✅ |
| ML model only | ✅ Structural detection | ❌ Nothing to cross-check against |
| **ATL (weighted fusion)** | ✅ **ML flags novel domains** | ✅ **5 sources cross-validate** |

---

## ✨ Features

- 🔍 **URL Scanning** — a GradientBoosting + RandomForest ensemble extracts 50 structural
  features from the URL, cross-checked against 5 live threat intelligence APIs.
- 📦 **File & APK Scanning** — streams uploads to VirusTotal's 70+ antivirus engines with
  SHA-256 verification. Handles large files without loading them into memory.
- 📊 **Composite Danger Score** — one weighted 0–100 number, plus a per-source breakdown so
  you can see exactly which engine drove the verdict.
- 🖥️ **Live Terminal** — Server-Sent Events stream each analysis step to the browser in real
  time, so a 30-second scan never looks frozen.
- 🎨 **Threat Result Panel** — colour-coded `SAFE` / `WARNING` / `DANGER` / `CRITICAL` verdicts
  with an ML risk bar and per-engine breakdown cards.
- 🏷️ **Threat Categorisation** — classifies findings as Phishing, Malware, Ransomware,
  Botnet / C2, Spyware, Spam / Scam, Defacement, Exploit, or Benign.
- 🌗 **Light & Dark Themes** — theme preference persists across sessions.
- 👤 **Profile Management** — avatar upload, live name preview, and completion progress.
- 🛡️ **Graceful Degradation** — every external API is optional. Missing keys or a rate-limited
  service reduce confidence but never break a scan.

---

## 🏗️ Architecture

ATL is a **three-tier application**. Each tier runs as its own process, on its own port, and
can be developed or deployed independently.

```
┌────────────────────────────────────────────────────────────┐
│  React Frontend (Vite + TypeScript + TailwindCSS)          │
│  client/pages/Index.tsx                          :5173     │
└──────────────────────────┬─────────────────────────────────┘
                           │  POST /api/scan/url/stream  (SSE)
                           │  POST /api/scan/file
                           ▼
┌────────────────────────────────────────────────────────────┐
│  Node.js / Express Backend  (API gateway + file handling)  │
│  server/routes/scan.ts                           :8080     │
└──────────────────────────┬─────────────────────────────────┘
                           │  HTTP proxy
                           │  POST /analyze/url/stream
                           │  POST /analyze/file
                           ▼
┌────────────────────────────────────────────────────────────┐
│  Python ML Engine (Flask)                        :5001     │
│  python_engine/api.py                                      │
│                                                            │
│   ├─ phishing_model_v3.pkl   GradientBoosting + RandomForest│
│   ├─ spam_model.pkl          NLP spam / scam classifier    │
│   ├─ features.py             50-feature URL extractor      │
│   │                                                        │
│   └─ External threat intelligence ──────────────────────┐  │
│        • VirusTotal          70+ AV engines             │  │
│        • Google Safe Browsing Google's blocklist        │  │
│        • AbuseIPDB            IP reputation             │  │
│        • IPQualityScore       phishing / domain age     │  │
│        • URLScan.io           sandboxed page render     │  │
└─────────────────────────────────────────────────────────┴──┘
```

**Why the Node layer sits in the middle:** it keeps the browser talking to a single origin,
handles multipart uploads to disk (so multi-gigabyte files never hit RAM), and proxies the
SSE stream through unbuffered. The React app never contacts the Python engine directly.

📄 Full component walkthrough: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## 🧠 The Machine Learning Engine

| Property | Value |
|---|---|
| **Training data** | 48,729 real-world URLs (phishing + legitimate) |
| **Features** | 50 structural URL features |
| **Algorithm** | GradientBoosting + RandomForest ensemble |
| **Ensemble weighting** | `(2 × GB + RF) / 3` — GradientBoosting weighted double |
| **Accuracy** | ~95% |
| **Secondary model** | NLP-based spam / scam text classifier |

The 50 features fall into five families, all computed in `python_engine/features.py`:

1. **Length & character counts** — URL, domain, path, query length; counts of `.`, `-`, `@`,
   `?`, `=`, `&`, `%`, digits, and special characters.
2. **Structural flags** — HTTPS present, raw IP as host, embedded `@`, double slash in path,
   hex encoding, non-standard port, punycode (`xn--`), URL shortener.
3. **Entropy & randomness** — Shannon entropy of the URL, domain, and path, plus the domain's
   consonant ratio and longest digit run. Algorithmically generated domains score high here.
4. **Reputation signals** — trusted vs. suspicious TLD, presence in a top-sites list,
   subdomain count and length.
5. **Phishing heuristics** — counts of 43 suspicious keywords (`login`, `verify`, `secure`,
   `bank`…) and **brand impersonation detection**, which fires when a well-known brand name
   appears in a URL whose registered domain isn't that brand's.

---

## 📊 Composite Scoring

Rather than trusting any single verdict, ATL computes a weighted average across every source
that responded successfully. Sources that fail, time out, or lack an API key are excluded and
the remaining weights renormalise — so a missing key lowers confidence without skewing the score.

**URL mode:**

| Source | Weight | Contribution |
|---|---|---|
| VirusTotal | 35% | `(malicious + suspicious × 0.5) / total × 100` |
| ML Model | 30% | Ensemble phishing probability |
| AbuseIPDB | 15% | Host IP abuse confidence score |
| IPQualityScore | 15% | Vendor risk score |
| Google Safe Browsing | 5% | Binary — 0 or 100 |

**File mode:** VirusTotal at 100%, since the ML model and URL-oriented reputation feeds have
no meaningful signal for file contents.

The composite score is reported alongside a categorical verdict derived from a cascading
rule set in `classify_threat()` — for example, 15+ VirusTotal detections classify as
*Exploit Critical*, while 7+ detections plus a ransomware-suggestive filename classify as
*Ransomware*.

| Verdict | Meaning |
|---|---|
| 🟢 `SAFE` | No engine raised a concern |
| 🟡 `WARNING` | Suspicious signals — proceed carefully |
| 🟠 `DANGER` | Multiple engines confirm a threat |
| 🔴 `CRITICAL` | High-confidence severe threat — do not open |

---

## 🚀 Quick Start

### Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| **Python** | **3.11 specifically** | ML engine / Flask API |
| **Node.js** | 18 or higher | Frontend + backend |
| **pnpm** | Latest | JS package manager |

> [!IMPORTANT]
> **Python 3.11 is the supported runtime, and scikit-learn must stay below 1.9.**
>
> The bundled `.pkl` models are unpickled by re-importing the modules present when they were
> trained. scikit-learn 1.9.0 removed the `_loss` module path those pickles reference, so a
> newer version fails at startup with `ModuleNotFoundError: No module named '_loss'`.
> `requirements.txt` pins `scikit-learn<1.9.0` for exactly this reason — **don't loosen it**
> without retraining the models.
>
> Install Python 3.11 from
> [python.org/downloads/release/python-3119](https://www.python.org/downloads/release/python-3119/)
> and invoke it as `py -3.11` on Windows.

### 1. Clone and configure

```bash
git clone https://github.com/priyankabalaji-oss/ATL-AI-Threat-Lens.git
cd ATL-AI-Threat-Lens

# Create your local env file from the template
cp .env.example .env        # Windows (cmd):  copy .env.example .env
```

Open `.env` and add your API keys. **The app runs fine with all of them blank** — the ML model
always works, and each missing key just makes that engine report `Unavailable`.
See **[docs/SETUP.md](docs/SETUP.md)** for step-by-step sign-up instructions for all five
free-tier services.

### 2. Install dependencies

```bash
# JavaScript (frontend + backend)
pnpm install

# Python (ML engine)
cd python_engine
py -3.11 -m pip install -r requirements.txt
cd ..
```

### 3. Run

You need **two terminals**, both kept open while the app runs.

**Terminal 1 — Python ML engine:**
```bash
cd python_engine
py -3.11 api.py
```
Expected output:
```
[ATL] ML Engine starting on http://localhost:5001
[OK] All 5 API keys configured
 * Running on http://127.0.0.1:5001
```

**Terminal 2 — frontend + backend:**
```bash
pnpm dev
```
Expected output:
```
[VITE]  Local:   http://localhost:5173/
[API]   Server running on port 8080
```

### 4. Open the app

Go to **[http://localhost:5173](http://localhost:5173)**

Verify the ML engine independently at
**[http://localhost:5001/health](http://localhost:5001/health)** — it should return
`{"status": "ok", "engine": "ATL Python ML v2", ...}`.

📄 A detailed walkthrough with troubleshooting lives in **[docs/SETUP.md](docs/SETUP.md)**.

---

## 📁 Project Structure

```
ATL-AI-Threat-Lens/
├── client/                     # React SPA frontend
│   ├── pages/
│   │   ├── Index.tsx           # Main dashboard — scanner, terminal, results
│   │   ├── Login.tsx           # Demo login screen
│   │   └── NotFound.tsx        # 404 route
│   ├── components/
│   │   ├── ATLLogo.tsx         # Animated shield logo
│   │   ├── Navbar.tsx          # Navigation, theme toggle, profile menu
│   │   ├── Footer.tsx
│   │   └── ui/                 # Radix UI + Tailwind component library
│   ├── hooks/                  # use-theme, use-toast, use-mobile
│   ├── lib/utils.ts            # cn() class-merging helper
│   ├── App.tsx                 # Router setup and providers
│   └── global.css              # Tailwind layers + CSS design tokens
│
├── server/                     # Node.js / Express backend
│   ├── index.ts                # Express app factory, middleware, routes
│   ├── dev.ts                  # Development entry point
│   ├── node-build.ts           # Production entry point
│   └── routes/
│       ├── scan.ts             # URL / file scan proxy + SSE streaming
│       └── demo.ts             # Example endpoint
│
├── python_engine/              # Python ML engine (Flask)
│   ├── api.py                  # Flask REST API — run this
│   ├── features.py             # 50-feature URL extractor
│   ├── phishing_model_v3.pkl   # GradientBoosting + RandomForest ensemble
│   ├── spam_model.pkl          # NLP spam / scam classifier
│   ├── feature_names.pkl       # Feature ordering for the models
│   ├── requirements.txt        # Python dependencies
│   ├── start.bat / start.sh    # Convenience launchers
│   └── README_SETUP.md         # Pointer to docs/SETUP.md
│
├── shared/api.ts               # TypeScript types shared by client + server
├── scripts/dev.mjs             # Runs Vite, Express, and Flask together
├── netlify/functions/api.ts    # Serverless wrapper for Netlify deploys
│
├── docs/
│   ├── SETUP.md                # Installation + API keys + troubleshooting
│   ├── USER_GUIDE.md           # How to use the app and read results
│   ├── API.md                  # REST endpoint reference
│   ├── ARCHITECTURE.md         # Technical deep dive
│   └── ATL_Local_Setup_Guide.pdf
│
├── .env.example                # Environment variable template
├── package.json
├── vite.config.ts              # Frontend build config
├── vite.config.server.ts       # Backend build config
├── tailwind.config.ts
└── tsconfig.json
```

---

## 🔌 API Reference

### Node.js Backend — `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/ping` | Liveness check |
| `GET` | `/api/ml/health` | Proxied ML engine health + key status |
| `POST` | `/api/scan/url/stream` | **Primary** — URL scan with SSE live progress |
| `POST` | `/api/scan/url` | URL scan, single JSON response (fallback) |
| `POST` | `/api/scan/file` | File / APK scan (`multipart/form-data`) |

### Python ML Engine — `http://localhost:5001`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Status and which API keys are configured |
| `POST` | `/analyze/url` | Full URL analysis, single JSON response |
| `POST` | `/analyze/url/stream` | URL analysis as an SSE event stream |
| `POST` | `/analyze/file` | File analysis via VirusTotal |

📄 Request/response schemas and examples: **[docs/API.md](docs/API.md)**

---

## 🛠️ Available Scripts

```bash
pnpm dev            # Start everything — Vite + Express + Flask
pnpm dev:frontend   # Vite dev server only
pnpm dev:api        # Express backend only
pnpm dev:ml         # Python ML engine only
pnpm build          # Production build (client + server)
pnpm start          # Serve the production build
pnpm typecheck      # TypeScript validation
pnpm test           # Run the Vitest suite
pnpm format.fix     # Format with Prettier
```

---

## 🔒 Security Notes

- **Never commit `.env`.** It is gitignored; `.env.example` is the tracked template. All API
  keys are read from the environment — none are hardcoded in source.
- **Uploaded files are streamed to disk**, sent to VirusTotal, and deleted in a `finally`
  block on both the Node and Python sides, so nothing lingers after a scan.
- **The login screen is a UI demo.** It accepts any credentials and stores a flag in
  `localStorage`. It is not authentication and must not be treated as a security boundary.
- **Scanning is analysis, not detonation.** ATL inspects URL structure and queries reputation
  services. It never fetches or executes the target.

---

## 🧰 Tech Stack

**Frontend** — React 18 · TypeScript 5.9 · Vite · TailwindCSS 3 · Radix UI · Framer Motion ·
React Router 6 · TanStack Query · Recharts · Lucide Icons

**Backend** — Node.js 18+ · Express 5 · Multer · Zod · dotenv

**ML Engine** — Python 3.11 · Flask 3 · scikit-learn · pandas · NumPy · joblib

**Tooling** — pnpm · Vitest · Prettier · ESBuild

---

## 🗺️ Roadmap

- [ ] Persist scan history to a database
- [ ] Real authentication (JWT / OAuth) replacing the demo login
- [ ] Batch URL scanning via CSV upload
- [ ] Exportable PDF scan reports
- [ ] Browser extension for one-click link checking
- [ ] Retrain the ensemble on a refreshed 2026 phishing corpus — this would also lift the
      `scikit-learn<1.9.0` pin, which is a ceiling that will only get more awkward with time

---

## 🤝 Contributing

Contributions are welcome. Please read **[CONTRIBUTING.md](CONTRIBUTING.md)** for the
development workflow, coding conventions, and pull request process.

---

## 📄 License

Released under the MIT License. See **[LICENSE](LICENSE)**.

---

## 🙏 Acknowledgements

Threat intelligence provided by the free tiers of
[VirusTotal](https://www.virustotal.com/),
[Google Safe Browsing](https://developers.google.com/safe-browsing),
[URLScan.io](https://urlscan.io/),
[AbuseIPDB](https://www.abuseipdb.com/), and
[IPQualityScore](https://www.ipqualityscore.com/).

<div align="center">

**Built as a final year project.**

</div>
