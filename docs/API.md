# 🔌 ATL — API Reference

Complete REST reference for both ATL service layers.

| Layer | Base URL (dev) | Source |
|---|---|---|
| Node.js / Express backend | `http://localhost:8080` | `server/routes/scan.ts` |
| Python ML engine (Flask) | `http://localhost:5001` | `python_engine/api.py` |

The browser talks **only** to the Node backend, which proxies to the Python engine. The
Python engine is documented here because it's useful to call directly when debugging, and
because it can be deployed separately.

Shared TypeScript types for every response live in [`shared/api.ts`](../shared/api.ts).

---

## Table of Contents

- [Node.js Backend](#nodejs-backend)
  - [`GET /api/ping`](#get-apiping)
  - [`GET /api/ml/health`](#get-apimlhealth)
  - [`POST /api/scan/url/stream`](#post-apiscanurlstream)
  - [`POST /api/scan/url`](#post-apiscanurl)
  - [`POST /api/scan/file`](#post-apiscanfile)
- [Python ML Engine](#python-ml-engine)
  - [`GET /health`](#get-health)
  - [`POST /analyze/url`](#post-analyzeurl)
  - [`POST /analyze/url/stream`](#post-analyzeurlstream)
  - [`POST /analyze/file`](#post-analyzefile)
- [Data Models](#data-models)
- [Error Handling](#error-handling)
- [Rate Limits](#rate-limits)

---

# Node.js Backend

## `GET /api/ping`

Liveness check for the Express server.

**Response `200`**
```json
{ "message": "pong" }
```

The body is whatever `PING_MESSAGE` is set to in `.env`, defaulting to `"ping"`.

```bash
curl http://localhost:8080/api/ping
```

---

## `GET /api/ml/health`

Proxies the Python engine's health check. The fastest way to confirm the two backend layers
can reach each other.

**Response `200`** — engine reachable
```json
{
  "status": "ok",
  "engine": "ATL Python ML v2",
  "apis_configured": {
    "virustotal": true,
    "google_safebrowse": true,
    "urlscan": true,
    "abuseipdb": true,
    "ipqualityscore": false
  }
}
```

**Response `503`** — engine unreachable
```json
{ "status": "unavailable", "error": "ML engine unreachable" }
```

Times out after 5 seconds. `apis_configured` reports whether each key was found in the
environment — not whether it is *valid*.

```bash
curl http://localhost:8080/api/ml/health
```

---

## `POST /api/scan/url/stream`

**The primary scanning endpoint.** Streams analysis progress to the browser using
Server-Sent Events, then delivers the full result as the final event. This is what powers the
live terminal.

**Request**
```http
POST /api/scan/url/stream
Content-Type: application/json

{ "url": "https://example.com" }
```

**Response** — `Content-Type: text/event-stream`

Each event is a `data:` line containing JSON, terminated by a blank line.

### Event types

**Step event** — one per analysis stage, emitted twice (`running`, then `done`):
```
data: {"type":"step","step":"virustotal","status":"running","message":"Querying VirusTotal — checking against 70+ antivirus engines..."}

data: {"type":"step","step":"virustotal","status":"done","message":"VirusTotal: 8 malicious, 2 suspicious of 94 engines"}
```

| Field | Type | Description |
|---|---|---|
| `type` | `"step"` | Event discriminator |
| `step` | `string` | Stage id — see table below |
| `status` | `"running"` \| `"done"` | Stage state |
| `message` | `string` | Human-readable log line |

**Stage ids, in emission order:**

| `step` | Stage |
|---|---|
| `validate` | URL sanitisation and validation |
| `ml_features` | 50-feature extraction + ensemble prediction |
| `virustotal` | VirusTotal lookup |
| `gsb` | Google Safe Browsing lookup |
| `abuseipdb` | Host IP reputation |
| `ipqs` | IPQualityScore analysis |
| `urlscan` | URLScan.io submission |
| `classify` | Composite scoring and categorisation |

**Result event** — the final event, carrying the complete [`ScanResponse`](#scanresponse):
```
data: {"type":"result","mode":"url","threat_label":"CRITICAL", ...}
```

**Error event:**
```
data: {"type":"error","message":"ML engine unreachable"}
```

### Client example

```javascript
const res = await fetch("/api/scan/url/stream", {
  method:  "POST",
  headers: { "Content-Type": "application/json" },
  body:    JSON.stringify({ url: "https://example.com" }),
});

const reader  = res.body.getReader();
const decoder = new TextDecoder();
let   buffer  = "";

while (true) {
  const { done, value } = await reader.read();
  if (done) break;

  buffer += decoder.decode(value, { stream: true });
  const lines = buffer.split("\n\n");
  buffer = lines.pop() ?? "";              // keep the incomplete tail

  for (const line of lines) {
    if (!line.startsWith("data: ")) continue;
    const event = JSON.parse(line.slice(6));

    if (event.type === "step")   console.log(`[${event.status}]`, event.message);
    if (event.type === "result") renderResults(event);
    if (event.type === "error")  console.error(event.message);
  }
}
```

> [!NOTE]
> Buffer across chunks. A network chunk boundary can land mid-event, so accumulate and split
> on `\n\n` rather than parsing each chunk in isolation.

**Errors:** `400` if `url` is missing or blank. Transport failures arrive as an `error` event
inside the stream, since headers are already sent by then.

**Timeout:** 5 minutes.

---

## `POST /api/scan/url`

Non-streaming URL scan. Same analysis, one JSON response. Use it for scripting or as a
fallback where SSE isn't practical.

**Request**
```http
POST /api/scan/url
Content-Type: application/json

{ "url": "https://example.com" }
```

**Response `200`** — a full [`ScanResponse`](#scanresponse).

**Response `400`** — missing or invalid URL:
```json
{ "error": "URL is required" }
```

**Response `503`** — ML engine unreachable. Returns a safe fallback shape so the UI can still
render:
```json
{
  "error": "ML engine unavailable",
  "mode": "url",
  "threat_label": "WARNING",
  "risk_level": "medium",
  "category": "Analysis Failed",
  "virustotal": { "success": false, "malicious": 0, "suspicious": 0,
                  "harmless": 0, "undetected": 0, "total": 0 }
}
```

**Timeout:** 60 seconds.

```bash
curl -X POST http://localhost:8080/api/scan/url \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

---

## `POST /api/scan/file`

Scans an uploaded file or APK through VirusTotal.

**Request** — `multipart/form-data` with a single `file` field:
```bash
curl -X POST http://localhost:8080/api/scan/file \
  -F "file=@suspicious.apk"
```

**Response `200`** — a [`ScanResponse`](#scanresponse) with `mode: "file"`.

| Property | Value |
|---|---|
| Max file size | 15 GB |
| Timeout | 30 minutes |
| Temp storage | OS temp directory, deleted in a `finally` block |

Files are written to disk rather than buffered in memory, so large uploads don't exhaust RAM.

**Response `400`**
```json
{ "error": "File is required" }
```

**Response `503`**
```json
{ "error": "ML engine unavailable or scan timed out", "mode": "file", ... }
```

> [!CAUTION]
> Uploaded files are transmitted to VirusTotal, and files submitted there may be shared with
> security vendors and researchers. Do not upload confidential or personal documents.

---

# Python ML Engine

Direct access to the Flask engine — useful for debugging without the Node layer in the way.

## `GET /health`

```bash
curl http://localhost:5001/health
```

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

Each `apis_configured` flag is `true` when a non-empty value was loaded from the environment.
It does **not** validate the key against the provider.

---

## `POST /analyze/url`

Full analysis pipeline: ML ensemble, spam classifier, and all five external services, merged
into a composite score and threat classification.

**Request**
```json
{ "url": "https://example.com" }
```

A missing scheme is auto-prefixed with `https://`. Invalid URLs return
`400 {"error": "invalid_url"}`.

**Response `200`**
```json
{
  "mode": "url",
  "composite": {
    "overall": 78.4,
    "breakdown": { "ml": 87.3, "vt": 61.2, "abuseipdb": 42.0, "ipqs": 91.0, "gsb": 100.0 }
  },
  "threat_label": "CRITICAL",
  "risk_level": "critical",
  "category": "Phishing",
  "ml": { "label": "Phishing", "risk": 87.3, "is_spam": false, "spam_conf": 12.4 },
  "virustotal": {
    "success": true, "malicious": 8, "suspicious": 2,
    "harmless": 62, "undetected": 22, "total": 94
  },
  "google_safebrowsing": { "flagged": true, "threat": "SOCIAL_ENGINEERING" },
  "abuseipdb": { "success": true, "ip": "203.0.113.42", "score": 42,
                 "reports": 17, "country": "RU" },
  "ipqualityscore": { "success": true, "risk_score": 91, "phishing": true,
                      "malware": false, "spam": false, "domain_age": "3 days" },
  "urlscan": { "success": true, "result": "https://urlscan.io/result/...", "scan_id": "..." }
}
```

```bash
curl -X POST http://localhost:5001/analyze/url \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

---

## `POST /analyze/url/stream`

SSE version of `/analyze/url`, emitting the step events documented under
[`POST /api/scan/url/stream`](#post-apiscanurlstream). The Node backend proxies this stream
through unmodified.

```bash
curl -N -X POST http://localhost:5001/analyze/url/stream \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

`-N` disables curl's buffering so events appear as they arrive.

---

## `POST /analyze/file`

VirusTotal file analysis. Accepts `multipart/form-data` with a `file` field.

**Response `200`**
```json
{
  "mode": "file",
  "filename": "suspicious.apk",
  "composite": { "overall": 42.6, "breakdown": { "ml": null, "vt": 42.6,
                 "abuseipdb": null, "ipqs": null, "gsb": null } },
  "threat_label": "CRITICAL",
  "risk_level": "critical",
  "category": "Spyware",
  "virustotal": {
    "success": true, "malicious": 28, "suspicious": 4,
    "harmless": 0, "undetected": 34, "total": 66,
    "file_type": "Android",
    "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  }
}
```

In file mode the ML and URL-reputation fields are `null` — only VirusTotal contributes.

Max upload size is 15 GB, and files are streamed to VirusTotal rather than read into memory.

---

# Data Models

All types are defined in [`shared/api.ts`](../shared/api.ts) and imported by both client
and server.

## `ScanResponse`

```typescript
interface ScanResponse {
  mode:         "url" | "file";
  threat_label: ThreatLevel;              // "SAFE" | "WARNING" | "DANGER" | "CRITICAL"
  risk_level:   RiskLevel;                // "safe" | "medium" | "high" | "critical"
  category:     string;                   // "Phishing", "Ransomware", "Benign", ...
  filename?:    string;                   // file mode only
  composite?:   CompositeScore;
  ml?:          MLResult;                 // url mode only
  virustotal:   VirusTotalResult;
  google_safebrowsing?: GoogleSafeBrowsingResult;
  abuseipdb?:      AbuseIPDBResult;
  ipqualityscore?: IPQualityScoreResult;
  urlscan?:        URLScanResult;
  error?:       string;
}
```

## `CompositeScore`

```typescript
interface CompositeScore {
  overall: number;                 // 0–100 weighted average
  breakdown: {
    ml:        number | null;      // 0–100  — null if not applicable
    vt:        number | null;      // 0–100
    abuseipdb: number | null;      // 0–100
    ipqs:      number | null;      // 0–100
    gsb:       number | null;      // 0 or 100
  };
}
```

A `null` entry means that source did not contribute — no API key, an error, a timeout, or not
applicable in this mode.

### Weighting

**URL mode**

| Source | Weight | Formula |
|---|---:|---|
| VirusTotal | 35% | `(malicious + suspicious × 0.5) / total × 100`, capped at 100 |
| ML Model | 30% | Ensemble phishing probability |
| AbuseIPDB | 15% | `abuseConfidenceScore` (already 0–100) |
| IPQualityScore | 15% | Vendor `risk_score` (already 0–100) |
| Google Safe Browsing | 5% | `100` if flagged, else `0` |

**File mode:** VirusTotal at 100%.

Sources that fail or are unconfigured are excluded from both numerator and denominator, so
the remaining weights renormalise automatically.

## `MLResult`

```typescript
interface MLResult {
  label:     string;    // "Phishing" | "Legitimate"
  risk:      number;    // 0–100 ensemble probability
  is_spam:   boolean;   // secondary NLP classifier
  spam_conf: number;    // 0–100 spam confidence
}
```

`risk` is computed as `((2 × GB_proba + RF_proba) / 3) × 100` — GradientBoosting weighted
double against RandomForest. `label` is `"Phishing"` when `risk >= 50`.

## `VirusTotalResult`

```typescript
interface VirusTotalResult {
  success:    boolean;
  malicious:  number;
  suspicious: number;
  harmless:   number;
  undetected: number;
  total:      number;
  file_type?: string;   // file mode
  sha256?:    string;   // file mode
}
```

## Other engine results

```typescript
interface GoogleSafeBrowsingResult { flagged: boolean; threat: string; }

interface AbuseIPDBResult {
  success: boolean; ip: string; score: number;
  reports: number;  country: string;
}

interface IPQualityScoreResult {
  success: boolean; risk_score: number; phishing: boolean;
  malware: boolean; spam: boolean;      domain_age: string;
}

interface URLScanResult { success: boolean; result: string; scan_id: string; }
```

## Threat classification

`threat_label` is derived from `risk_level`:

| `risk_level` | `threat_label` |
|---|---|
| `safe` | `SAFE` |
| `medium` | `WARNING` |
| `high` | `DANGER` |
| `critical` | `CRITICAL` |

`category` comes from a cascading rule set in `classify_threat()`
(`python_engine/api.py`), evaluated top-down — the first matching rule wins.

**URL mode, in evaluation order:**

| Condition | Category | Level |
|---|---|---|
| VT malicious ≥ 15 | Exploit Critical | critical |
| VT malicious ≥ 10 | Botnet / C2 | critical |
| VT malicious ≥ 7 | Ransomware | critical |
| VT malicious ≥ 5, or GSB flagged with VT ≥ 2 | Malware | high |
| VT malicious ≥ 3 | Virus | high |
| VT malicious ≥ 2 and ML says Phishing | Phishing | high |
| VT malicious ≥ 1 and ML risk ≥ 50 | Phishing | high |
| Google Safe Browsing flagged | Phishing | high |
| IPQS reports phishing or malware | Phishing | high |
| Spam detected (local model or IPQS) | Spam / Scam | medium |
| VT malicious ≥ 1 | Spam / Scam | medium |
| VT suspicious ≥ 5 | Defacement | medium |
| VT suspicious ≥ 2, or IPQS risk ≥ 75 | Spam / Scam | medium |
| ML risk ≥ 70 | Phishing | high |
| ML risk ≥ 50 | Suspicious | medium |
| ML risk ≥ 30, or IPQS risk ≥ 50 | Suspicious | medium |
| ML risk < 15, no VT flags, no GSB flag | Legitimate | safe |
| *(otherwise)* | Benign | safe |

**File mode:**

| Condition | Category | Level |
|---|---|---|
| VT malicious ≥ 15, or ransomware-suggestive filename | Ransomware | critical |
| VT malicious ≥ 10 | Virus | critical |
| VT malicious ≥ 5 | Malware | high |
| VT malicious ≥ 3 and extension is `.apk` / `.ipa` | Spyware | high |
| VT malicious ≥ 1 and botnet-suggestive filename | Botnet / C2 | critical |
| VT malicious ≥ 1 | Malware | high |
| VT suspicious ≥ 5 | Exploit Critical | critical |
| VT suspicious ≥ 2 | Suspicious | medium |
| *(otherwise)* | Benign | safe |

---

# Error Handling

## Status codes

| Code | Meaning |
|---|---|
| `200` | Success |
| `400` | Bad request — missing/invalid URL or file |
| `500` | Internal error in the ML engine |
| `503` | ML engine unreachable or timed out |

## Graceful degradation

Every external API call in `api.py` is individually wrapped in `try/except`. A failing
service returns `{"success": false, ...}` with zeroed fields rather than raising — so one
dead or rate-limited provider never fails the whole scan. The failed source is simply
excluded from the composite score.

This means **`success: false` is not a safety signal.** It means *no data was obtained*, which
is different from *nothing was found*.

## Timeouts

| Operation | Timeout |
|---|---|
| Health check | 5 s |
| Individual external API call | 10 s |
| URL scan (non-streaming) | 60 s |
| URL scan (streaming) | 5 min |
| File scan | 30 min |

---

# Rate Limits

ATL imposes no limits of its own. These come from the upstream free tiers:

| Service | Free tier limit |
|---|---|
| VirusTotal | 4 requests/min, 500/day |
| Google Safe Browsing | 10,000 requests/day |
| URLScan.io | 60 scans/min |
| AbuseIPDB | 1,000 checks/day |
| IPQualityScore | 200 lookups/day |

VirusTotal's 4-per-minute cap is the one you'll hit first. When exceeded it returns HTTP 204
and ATL reports `Unavailable` for that engine, leaving the rest of the scan intact.

---

**See also:** [Setup Guide](SETUP.md) · [User Guide](USER_GUIDE.md) · [Architecture](ARCHITECTURE.md)
