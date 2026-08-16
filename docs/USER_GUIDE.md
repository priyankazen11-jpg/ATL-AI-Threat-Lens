# 📘 ATL — User Guide

How to use **ATL — AI Threat Lens**, and — more importantly — how to read what it tells you.

> **New here?** Install the app first with the [Setup Guide](SETUP.md), then come back.

---

## Table of Contents

1. [Before you start](#1-before-you-start)
2. [Signing in](#2-signing-in)
3. [The dashboard](#3-the-dashboard)
4. [Scanning a URL](#4-scanning-a-url)
5. [Scanning a file or APK](#5-scanning-a-file-or-apk)
6. [Reading your results](#6-reading-your-results)
7. [Understanding the engine breakdown](#7-understanding-the-engine-breakdown)
8. [The live terminal](#8-the-live-terminal)
9. [Managing your profile](#9-managing-your-profile)
10. [Themes](#10-themes)
11. [Limitations — what ATL cannot tell you](#11-limitations--what-atl-cannot-tell-you)
12. [FAQ](#12-faq)

---

## 1. Before you start

Both services must be running before you scan anything:

| Service | Started by | Verify at |
|---|---|---|
| Python ML engine | `py -3.11 api.py` in `python_engine/` | http://localhost:5001/health |
| Frontend + backend | `pnpm dev` in the project root | http://localhost:5173 |

If the ML engine isn't running, the app still loads but every scan returns
**"ML engine unavailable"**.

Open **http://localhost:5173** to begin.

---

## 2. Signing in

The app opens on a sign-in screen at `/login`.

1. Enter **any** email address and **any** password
2. Optionally tick **Remember me**
3. Click **Sign in**

> [!WARNING]
> **This login is a UI demonstration, not real authentication.** It accepts any input and
> stores a flag in your browser's `localStorage`. There is no user database, no password
> checking, and no server-side session. Treat it as a screen mock-up — never as a security
> boundary, and never enter a password you use elsewhere.

**Remember me** ticked keeps you signed in between browser sessions; unticked ends the
session when you close the tab. To sign out, use the profile menu in the top-right.

---

## 3. The dashboard

After signing in you land on the main dashboard, which has four regions:

| Region | What it does |
|---|---|
| **Navigation bar** | Logo, theme toggle, notifications, profile menu |
| **Scan panel** | Tabs for **URL Scan** and **File / APK Scan** |
| **Live terminal** | Real-time analysis log — collapsible via **Toggle Terminal** |
| **Results panel** | Verdict, risk score, and per-engine breakdown |

The results panel stays empty until your first scan completes.

---

## 4. Scanning a URL

1. Select the **URL Scan** tab
2. Type or paste a URL into the **Enter Website URL** field
3. Click **Analyze URL** (or press Enter)
4. Watch the live terminal as each engine reports back
5. Read the verdict in the results panel

### What counts as a valid URL

- `https://example.com` ✅
- `http://example.com/login?id=1` ✅
- `example.com` ✅ — the scheme is optional; `https://` is added automatically
- `192.168.1.1/admin` ✅ — raw IPs are accepted, and are themselves a risk signal
- `not a url` ❌ — rejected before any scan runs

### How long it takes

A full URL scan typically takes **5–30 seconds**. The ML model returns in milliseconds; the
rest of the time is spent waiting on the five external services. The live terminal shows you
which one is currently being queried, so a slow scan is never a mystery.

> [!TIP]
> **Free-tier rate limits are the usual cause of slow or partial scans.** VirusTotal allows
> 4 lookups per minute. Scanning several URLs quickly will make VirusTotal report
> `Unavailable` until the window resets — the other engines and the ML model still work.

---

## 5. Scanning a file or APK

1. Select the **File / APK Scan** tab
2. Click the upload area and choose a file — or drag and drop it
3. Click **Analyze File**
4. Wait for the VirusTotal result

### What happens to your file

Your file is uploaded to the local Node backend, written to a temporary directory, streamed
to VirusTotal for multi-engine analysis, and then **deleted from disk** once the scan
finishes or fails. Streaming means even very large files never get loaded into memory.

> [!CAUTION]
> **Uploaded files are sent to VirusTotal, a third-party service, and files submitted to
> VirusTotal may be shared with security researchers and vendors.** Never upload confidential,
> proprietary, or personal documents. Use ATL for suspicious files you obtained externally —
> not for anything private.

### What you get back

File scans report the **VirusTotal verdict only**. The ML model is trained on URL structure
and has nothing meaningful to say about file contents, so it is skipped — which is why the
composite score in file mode is VirusTotal at 100%.

You'll see:
- **Detection rate** — how many of the ~70 engines flagged it
- **SHA-256 fingerprint** — the file's unique hash, useful for reporting or cross-referencing
- **File type** as VirusTotal identified it
- **Threat category** — Ransomware, Malware, Spyware, Botnet / C2, Suspicious, or Benign

---

## 6. Reading your results

### The verdict badge

The headline result is one of four colour-coded levels:

| Badge | Level | What it means | What to do |
|---|---|---|---|
| 🟢 | **SAFE** | No engine raised a concern | Normal caution applies |
| 🟡 | **WARNING** | Suspicious signals present, but not confirmed malicious | Don't enter credentials; verify the domain independently |
| 🟠 | **DANGER** | Multiple engines confirm a threat | Do not visit or open |
| 🔴 | **CRITICAL** | High-confidence severe threat | Do not visit. If you already did, change any credentials you entered |

### The composite score (0–100)

Beneath the badge is a single number combining every source that answered:

| Score | Interpretation |
|---|---|
| **0–24** | Clean — nothing of concern |
| **25–49** | Low risk — minor or ambiguous signals |
| **50–74** | Elevated risk — treat as untrusted |
| **75–100** | High risk — actively dangerous |

For URLs the weighting is VirusTotal 35%, ML model 30%, AbuseIPDB 15%, IPQualityScore 15%,
Google Safe Browsing 5%. **Only sources that actually responded are counted**, and the
remaining weights renormalise — so a missing API key lowers confidence without distorting
the score.

### The threat category

Alongside the verdict, ATL names *what kind* of threat it found:

| Category | Meaning |
|---|---|
| **Legitimate** / **Benign** | No threat indicators |
| **Suspicious** | Unusual structure, nothing confirmed |
| **Spam / Scam** | Unsolicited marketing or low-grade fraud |
| **Phishing** | Attempts to steal credentials |
| **Defacement** | A compromised but legitimate site |
| **Virus** / **Malware** | Distributes malicious software |
| **Spyware** | Surveillance software (common for flagged APKs) |
| **Ransomware** | Encrypts files and demands payment |
| **Botnet / C2** | Command-and-control infrastructure |
| **Exploit Critical** | Actively weaponised exploit content |

### The ML risk bar

A separate bar shows the **ML model's own opinion**, independent of the external services —
the ensemble's probability that the URL is phishing, based purely on its structure.

This is the most interesting number for a **brand-new** malicious URL. Blocklists need
someone to have reported a site first; the model doesn't. **A high ML score with clean
external engines often means the threat is too new to have been reported yet** — that
combination deserves more suspicion, not less.

---

## 7. Understanding the engine breakdown

Each source gets its own result card. Any card may read **Unavailable**, which means that
engine had no API key, hit a rate limit, or timed out — *not* that the target is safe.

### 🦠 VirusTotal
Submits the URL or file to **70+ antivirus engines**. Reports counts of **Malicious**,
**Suspicious**, **Harmless**, and **Undetected**, plus a detection rate.
*Reading it:* even 1–2 detections out of 70 is worth attention — but a handful of lesser-known
engines flagging something is a weaker signal than several major vendors agreeing.

### 🔍 Google Safe Browsing
Checks Google's blocklist for `MALWARE`, `SOCIAL_ENGINEERING`, and `UNWANTED_SOFTWARE`.
*Reading it:* binary and high-precision. A flag here is strong evidence. Silence means little —
Google's list is authoritative but not exhaustive, and lags new domains.

### 🌐 AbuseIPDB
Resolves the domain to an IP and reports that IP's **abuse confidence score** (0–100),
report count, and country.
*Reading it:* judges the **host, not the page**. A high score on shared hosting may reflect a
different site on the same server, so weigh it alongside the other engines.

### 📈 IPQualityScore
A commercial risk score (0–100) with explicit phishing / malware / spam flags and **domain age**.
*Reading it:* domain age is the standout signal. Phishing sites are typically days old, and a
legitimate business with a domain registered last week is unusual.

### 🔬 URLScan.io
Loads the page in a sandbox and captures a screenshot plus behavioural data, returning a link
to the full report.
*Reading it:* informational — it doesn't feed the composite score. The screenshot is the
fastest way to confirm a suspected brand impersonation with your own eyes.

### 🧠 ML Model (local)
Your locally-trained ensemble — no network call, no rate limit, no API key.
*Reading it:* the only engine that can flag a URL nobody has ever reported.

---

## 8. The live terminal

The terminal panel streams the scan as it happens, via Server-Sent Events. Click
**Toggle Terminal** to show or hide it.

A typical URL scan logs:

```
URL validated and sanitised
Extracting 50 URL features (entropy, keyword density, TLD, subdomain depth...)
ML ensemble complete — Phishing (87.3% risk), spam=False
Querying VirusTotal — checking against 70+ antivirus engines...
VirusTotal: 8 malicious, 2 suspicious of 94 engines
Querying Google Safe Browsing — checking MALWARE, SOCIAL_ENGINEERING...
Google Safe Browsing: SOCIAL_ENGINEERING detected
Resolving domain to IP, checking AbuseIPDB reputation database...
AbuseIPDB: score 42, 17 reports, country RU
Running IPQualityScore — phishing/malware/spam/domain-age analysis...
IPQualityScore: risk 91, phishing=True, domain age 3 days
Submitting to URLScan.io for screenshot and behaviour analysis...
Running threat classifier — weighing all signals...
Classification: CRITICAL — Phishing (composite=78.4%)
```

Beyond looking good, this is genuinely useful: it shows **which** engine a slow scan is
waiting on, and it makes the reasoning behind the final verdict auditable step by step.

---

## 9. Managing your profile

Open the profile menu from the top-right of the navigation bar.

- **Avatar** — click the image to upload a new one; it updates immediately
- **Full Name**, **Username**, **Email Address**, **Mobile No.** — validated as you type
- **Completion bar** — fills as you fill in fields

All profile data is stored in your browser's `localStorage` — nothing is sent to a server.
It persists on this browser and this machine only, and clearing browser data resets it.

---

## 10. Themes

Toggle between **dark** (default) and **light** using the control in the navigation bar. Your
choice is saved to `localStorage` and reapplied on your next visit.

---

## 11. Limitations — what ATL cannot tell you

Understanding where the tool stops is part of using it well.

- **A SAFE verdict is not a guarantee.** It means no engine flagged the target *at the moment
  you scanned*. Brand-new phishing sites routinely score clean for their first hours.
- **The ML model is ~95% accurate, which means it is wrong sometimes.** It reads URL structure
  only — it never loads the page. An unusual but legitimate URL can score high.
- **Free tiers throttle.** `Unavailable` cards mean *no data*, not *no threat*.
- **File scanning depends entirely on VirusTotal.** No key means no file scanning at all.
- **Nothing is stored.** There is no scan history; results disappear on refresh. Screenshot
  or export anything you need to keep.
- **ATL analyses, it does not protect.** It has no browser integration and cannot block
  anything. It informs your decision — it doesn't act on it.
- **The login is a demo.** See [section 2](#2-signing-in).

> [!TIP]
> **The most valuable pattern to recognise:** a **high ML score with clean external engines**.
> Reputation feeds need a prior report; the model doesn't. That combination is the signature of
> a threat too new to have been catalogued — exactly the case ATL's multi-source design exists
> to catch.

---

## 12. FAQ

**Why Python 3.11, and what causes the `_loss` error?**
Python 3.11 is the supported, CI-tested runtime. The `ModuleNotFoundError: No module named
'_loss'` error is a *separate* issue caused by **scikit-learn 1.9.0 or newer** — the models
are pickled scikit-learn objects that re-import the modules present at training time, and
1.9.0 removed the `_loss` path. `requirements.txt` pins `scikit-learn<1.9.0`, so installing
via `pip install -r requirements.txt` avoids it. If you hit the error anyway, you likely have
a newer scikit-learn installed — see [Setup troubleshooting](SETUP.md#10-troubleshooting).

**Do I need all five API keys?**
No. The ML model is local and always runs. Each missing key just makes that engine report
`Unavailable`. VirusTotal is the most valuable single key — it carries the highest weight for
URLs and is the *only* source for files.

**Every external engine says "Unavailable". Why?**
Either no keys are configured, or the ML engine wasn't restarted after you edited `.env`.
Keys are read at startup only. Check http://localhost:5001/health — every entry under
`apis_configured` should read `true`.

**Can I scan a URL without visiting it?**
Yes — that's the point. ATL analyses the URL string and queries reputation databases. It never
fetches or executes the target. (URLScan.io does load the page, but in its own remote sandbox,
not on your machine.)

**Is my scan history saved?**
No. Results live in browser memory and are lost on refresh. Persistent history is on the
[roadmap](../README.md#-roadmap).

**Why did a site I know is safe get flagged?**
Most often shared hosting — AbuseIPDB scores the *IP*, which may host other, worse sites. It
can also be an aggressive single vendor in VirusTotal, or a legitimately unusual URL structure.
Check the breakdown: one flag among five clean engines is very different from four agreeing.

**Can I scan several URLs at once?**
Not currently — one at a time. Batch CSV scanning is on the roadmap. Note that free-tier rate
limits (VirusTotal: 4/minute) would constrain bulk scanning regardless.

**Does this work offline?**
Partially. The ML model runs entirely locally, so you'd still get a risk score and a
classification. All five external engines require internet access.

---

**See also:** [Setup Guide](SETUP.md) · [API Reference](API.md) · [Architecture](ARCHITECTURE.md)
