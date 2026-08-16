# 🔧 ATL — Complete Setup Guide

Step-by-step installation for **ATL — AI Threat Lens**, from a clean machine to a running app.

Instructions are written for **Windows** (the primary development platform), with
macOS/Linux equivalents noted where the commands differ.

> A PDF version of the original Windows walkthrough is included at
> [`ATL_Local_Setup_Guide.pdf`](ATL_Local_Setup_Guide.pdf).

---

## Table of Contents

1. [What you're installing](#1-what-youre-installing)
2. [Install Python 3.11](#2-install-python-311)
3. [Install Node.js and pnpm](#3-install-nodejs-and-pnpm)
4. [Get the project](#4-get-the-project)
5. [Configure environment variables](#5-configure-environment-variables)
6. [Install dependencies](#6-install-dependencies)
7. [Run the application](#7-run-the-application)
8. [Get your API keys](#8-get-your-api-keys)
9. [Daily start routine](#9-daily-start-routine)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. What you're installing

ATL runs as **three separate services**. Each has its own port, and all three must be running
for the app to work end to end.

| Layer | Technology | Port |
|---|---|---|
| Frontend (UI) | React + TypeScript + Vite | `5173` |
| Backend (API) | Node.js + Express | `8080` |
| ML Engine | Python + Flask | `5001` |

You will need three tools installed:

| Tool | Required version | Used by |
|---|---|---|
| **Python** | **3.11 specifically** | ML engine / Flask API |
| **Node.js** | 18 or higher | Frontend + backend |
| **pnpm** | Latest | JS package manager |

---

## 2. Install Python 3.11

> [!WARNING]
> **Use Python 3.11.** It is the supported and CI-tested runtime for this project.
>
> **Related but distinct:** the `ModuleNotFoundError: No module named '_loss'` error is
> caused by **scikit-learn 1.9.0 or newer**, not by the Python version — it reproduces on
> Python 3.11 too. The models in `python_engine/` are pickled scikit-learn objects that
> unpickle by re-importing the modules present at training time, and 1.9.0 removed the
> `_loss` path they reference.
>
> `requirements.txt` pins `scikit-learn<1.9.0` to prevent this. Install dependencies with
> `pip install -r requirements.txt` (as this guide instructs) and you'll get a working
> version automatically. **Don't install scikit-learn manually or loosen the pin.**

### 2.1 — Download

Go to: **https://www.python.org/downloads/release/python-3119/**

Scroll to the **Files** section and download:
- **Windows installer (64-bit)** → `python-3.11.9-amd64.exe`

### 2.2 — Install

1. Run `python-3.11.9-amd64.exe`
2. On the first screen, **check "Add python.exe to PATH"** ← easy to miss, and required
3. Click **Customize installation**
4. Leave all defaults checked → **Next**
5. Click **Install**, then **Close**

> [!IMPORTANT]
> If you skip "Add python.exe to PATH", the `py` and `python` commands will not be recognised
> in your terminal. You can re-run the installer and choose *Modify* to fix this.

### 2.3 — Verify

Open a **new** Command Prompt (existing windows won't have the updated PATH) and run:

```bash
py -3.11 --version
```

Expected output:
```
Python 3.11.9
```

**macOS / Linux:** install Python 3.11 via [pyenv](https://github.com/pyenv/pyenv),
Homebrew (`brew install python@3.11`), or your distribution's package manager. Substitute
`python3.11` wherever this guide says `py -3.11`.

---

## 3. Install Node.js and pnpm

### 3.1 — Install Node.js

Go to **https://nodejs.org/en/download** and download the **LTS** release
(Windows Installer `.msi`). Keep all defaults.

### 3.2 — Verify

In a new Command Prompt:

```bash
node --version
npm --version
```

Expected output:
```
v20.x.x
10.x.x
```

Any Node version **18 or higher** is fine.

### 3.3 — Install pnpm

```bash
npm install -g pnpm
```

Verify:
```bash
pnpm --version
```

Expected output:
```
10.x.x
```

---

## 4. Get the project

```bash
git clone https://github.com/priyankabalaji-oss/ATL-AI-Threat-Lens.git
cd ATL-AI-Threat-Lens
```

> [!TIP]
> **Choose a path without spaces or brackets.** Paths like
> `C:\Users\You\Downloads\ATL-v5-live (2)\` have historically caused files to be silently
> skipped during zip extraction and confuse some tooling. `C:\Projects\ATL` is a safe choice.

### Verify the folder structure

```bash
dir            # Windows
ls -la         # macOS / Linux
```

You should see:

```
client
docs
python_engine      <-- must exist
scripts
server
shared
package.json
.env.example
```

If `python_engine` is missing, the clone was incomplete — delete the folder and clone again.

---

## 5. Configure environment variables

The project ships a template. Copy it to create your own local config:

```bash
# Windows (cmd)
copy .env.example .env

# macOS / Linux / Git Bash
cp .env.example .env
```

Open `.env` in a text editor. It looks like this:

```env
ML_ENGINE_URL=http://localhost:5001
PING_MESSAGE=pong
ML_ENGINE_PORT=5001

VT_API_KEY=
GOOGLE_SB_KEY=
URLSCAN_KEY=
ABUSEIPDB_KEY=
IPQS_KEY=
```

> [!NOTE]
> **You can leave every API key blank and the app will still run.** The ML model is local and
> always works. Each blank key simply makes that one engine report `Unavailable` in the
> results panel. To enable them, see [section 8](#8-get-your-api-keys).

> [!CAUTION]
> **`.env` is gitignored and must stay that way.** It holds live credentials. Never commit it,
> paste it into an issue, or include it in a submission archive. `.env.example` — which
> contains only blank placeholders — is the file that belongs in version control.

---

## 6. Install dependencies

### 6.1 — JavaScript packages

From the project root:

```bash
pnpm install
```

This reads `package.json` and installs frontend and backend packages into `node_modules`.
Expect output ending in:

```
Packages: +XXX
Done in Xs
```

### 6.2 — Python packages

```bash
cd python_engine
py -3.11 -m pip install -r requirements.txt
cd ..
```

This installs `flask`, `flask-cors`, `python-dotenv`, `joblib`, `pandas`, `scikit-learn`,
`requests`, and `numpy`. Expect:

```
Successfully installed flask-3.x.x flask-cors-6.x.x joblib-1.x.x ...
```

> [!TIP]
> Use `py -3.11 -m pip` rather than a bare `pip`. This guarantees packages land in the
> Python 3.11 installation and avoids `'pip' is not recognized` errors in PowerShell.

---

## 7. Run the application

You need **two terminal windows**, both open the whole time the app is running.

### Terminal 1 — Python ML engine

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

If some keys are blank you'll instead see a `[WARN] Missing API keys: ...` line — that is
expected and harmless.

> [!IMPORTANT]
> **Keep this window open.** Closing it stops the ML engine and all scans will fail.

**Verify it independently** — open http://localhost:5001/health in a browser. You should get:

```json
{
  "status": "ok",
  "engine": "ATL Python ML v2",
  "apis_configured": {
    "virustotal": true,
    "google_safebrowse": true,
    "urlscan": true,
    "abuseipdb": true,
    "ipqualityscore": true
  }
}
```

Each `apis_configured` flag tells you whether that key was found in `.env` — a quick way to
confirm your configuration was picked up.

### Terminal 2 — Frontend and backend

From the project root:

```bash
pnpm dev
```

Expected output:

```
[VITE]  Local:   http://localhost:5173/
[API]   Server running on port 8080
```

**Keep this window open too.**

### Open the app

Go to **http://localhost:5173**

You should see the ATL dashboard. The app is now fully running.

---

## 8. Get your API keys

All five services have a **free tier with no credit card required**. Add each key to your
`.env` file, then restart the ML engine (Terminal 1: `Ctrl + C`, then `py -3.11 api.py`).

| Service | Sign-up | Free limit | `.env` variable |
|---|---|---|---|
| VirusTotal | [virustotal.com/gui/join-us](https://www.virustotal.com/gui/join-us) | 500/day, 4/min | `VT_API_KEY` |
| Google Safe Browsing | [console.cloud.google.com](https://console.cloud.google.com/) | 10,000/day | `GOOGLE_SB_KEY` |
| URLScan.io | [urlscan.io/user/signup](https://urlscan.io/user/signup) | 60/min | `URLSCAN_KEY` |
| AbuseIPDB | [abuseipdb.com/register](https://www.abuseipdb.com/register) | 1,000/day | `ABUSEIPDB_KEY` |
| IPQualityScore | [ipqualityscore.com/create-account](https://www.ipqualityscore.com/create-account) | 200/day | `IPQS_KEY` |

### 8.1 — VirusTotal (most important)

Scans URLs and files against 70+ antivirus engines. This is the single highest-weighted
source in the composite score (35%), and the **only** source used for file scans.

1. Go to https://www.virustotal.com/gui/join-us
2. Sign up with an email address
3. After logging in, click your **profile icon** (top right) → **API Key**
4. Copy the 64-character hex key
5. Add to `.env`: `VT_API_KEY=your_key_here`

### 8.2 — Google Safe Browsing

Checks a URL against Google's malware and phishing blocklist.

1. Go to https://console.cloud.google.com/
2. Sign in with a Google account
3. Create a new project (top bar → "Select a project" → "New Project")
4. Search for **"Safe Browsing API"** → open it → **Enable**
5. Go to **APIs & Services → Credentials** → **+ Create Credentials → API Key**
6. Copy the key (starts with `AIza...`)
7. Add to `.env`: `GOOGLE_SB_KEY=your_key_here`

> The API must be explicitly **enabled** for your project, or requests return HTTP 400.

### 8.3 — URLScan.io

Submits URLs for sandboxed rendering and behaviour analysis.

1. Go to https://urlscan.io/user/signup
2. Sign up
3. Click your **username** (top right) → **Settings & API**
4. Under "API Keys" click **+ Create new API key**, name it (e.g. `ATL`), click **Create**
5. Copy the UUID — **it is shown only once**
6. Add to `.env`: `URLSCAN_KEY=your_key_here`

### 8.4 — AbuseIPDB

Checks the reputation of the IP address a URL's host resolves to.

1. Go to https://www.abuseipdb.com/register
2. Sign up
3. Go to https://www.abuseipdb.com/account/api
4. Click **Create Key** and name it
5. Copy the key
6. Add to `.env`: `ABUSEIPDB_KEY=your_key_here`

### 8.5 — IPQualityScore

Detects phishing, malware, and spam, and reports domain age.

1. Go to https://www.ipqualityscore.com/create-account
2. Sign up (no credit card)
3. Find your **private key** on the dashboard, or at
   https://www.ipqualityscore.com/user/settings
4. Copy the key
5. Add to `.env`: `IPQS_KEY=your_key_here`

### 8.6 — Verify your keys

Restart the ML engine and check:

```bash
curl http://localhost:5001/health
```

Every entry under `apis_configured` should now read `true`.

> [!TIP]
> **Rotating a key.** If a key is ever exposed — pasted in a screenshot, committed by
> accident, shared in a report — revoke and regenerate it in that service's dashboard, then
> update `.env`. All five providers let you delete and reissue keys for free. Because ATL
> reads keys from the environment, rotating one means editing `.env` and restarting Terminal 1;
> no code changes are needed.

---

## 9. Daily start routine

Once everything is installed, starting the app takes two commands:

**Terminal 1 — ML engine:**
```bash
cd path\to\ATL-AI-Threat-Lens\python_engine
py -3.11 api.py
```

**Terminal 2 — Frontend + backend:**
```bash
cd path\to\ATL-AI-Threat-Lens
pnpm dev
```

Then open **http://localhost:5173**.

To stop: press `Ctrl + C` in each terminal.

---

## 10. Troubleshooting

### Installation issues

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named '_loss'` | **scikit-learn 1.9.0+ installed** — it removed the module path the pickled models reference | Reinstall from the pinned requirements: `py -3.11 -m pip install -r requirements.txt --force-reinstall`. Confirm with `py -3.11 -c "import sklearn; print(sklearn.__version__)"` — it must be below `1.9.0`. Also make sure you're running `py -3.11`, not a different interpreter with its own packages |
| `ModuleNotFoundError: No module named 'dotenv'` | Dependencies not installed | `py -3.11 -m pip install -r requirements.txt` |
| `ModuleNotFoundError: flask_cors` | Partial install | `py -3.11 -m pip install -r requirements.txt` |
| `'pip' is not recognized` | pip not on PATH in PowerShell | Use `py -3.11 -m pip` instead, or switch to `cmd` |
| `'py' is not recognized` | Python not added to PATH | Re-run the Python installer → *Modify* → check "Add python.exe to PATH" |
| `pnpm not recognized` | pnpm not installed | `npm install -g pnpm` |
| `ENOENT` or module errors on `pnpm dev` | Incomplete `node_modules` | Delete `node_modules` and run `pnpm install` again |

### Runtime issues

| Symptom | Cause | Fix |
|---|---|---|
| Port `5001` already in use | An old ML engine is still running | Close the previous Terminal 1, or find and kill the process (below) |
| Port `5173` already in use | An old Vite server is still running | Close the previous Terminal 2 |
| App loads but every scan fails | ML engine not running | Confirm Terminal 1 shows `Running on http://127.0.0.1:5001` |
| `ML engine unreachable` in the UI | Backend can't reach Flask | Check `ML_ENGINE_URL` in `.env` matches the port in Terminal 1 |
| All external engines show `Unavailable` | No API keys configured | Add keys to `.env` ([section 8](#8-get-your-api-keys)) and **restart Terminal 1** |
| One engine returns HTTP 401 | Key is wrong, or not yet active | Re-copy the key; new keys can take a minute to activate |
| VirusTotal returns HTTP 204 | Rate limit hit (4/min on free tier) | Wait 60 seconds between scans |
| Google SB returns HTTP 400 | Safe Browsing API not enabled | Enable it for your project in the Google Cloud Console |
| Keys added but still `Unavailable` | Engine not restarted | `.env` is read at startup only — restart Terminal 1 |

### Freeing a stuck port

**Windows:**
```bash
netstat -ano | findstr :5001
taskkill /PID <the_pid_from_above> /F
```

**macOS / Linux:**
```bash
lsof -ti:5001 | xargs kill -9
```

### Still stuck?

1. Confirm all three services are up: http://localhost:5001/health,
   http://localhost:8080/api/ping, and http://localhost:5173
2. Check both terminal windows for red error text — the actual cause is usually printed there
3. Confirm `.env` exists in the **project root** (not inside `python_engine/`) and that you
   restarted the ML engine after editing it
4. Open an issue on GitHub with the error text and the output of `py -3.11 --version` and
   `node --version`

---

**Next:** [User Guide](USER_GUIDE.md) · [API Reference](API.md) · [Architecture](ARCHITECTURE.md)
