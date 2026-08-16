# Security Policy

## Reporting a vulnerability

If you find a security issue in ATL, please report it privately rather than opening a public
issue. Use GitHub's [private vulnerability reporting](https://github.com/priyankabalaji-oss/ATL-AI-Threat-Lens/security/advisories/new)
on this repository.

Please include reproduction steps and the impact you believe it has. You can expect an
acknowledgement within a few days.

---

## Handling secrets

ATL integrates five external threat intelligence services, each requiring an API key.

- **Keys live in `.env`**, which is gitignored. They are read from the environment at startup
  by `python-dotenv` — none are hardcoded in source.
- **`.env.example` is the tracked template** and must only ever contain blank placeholders.
- **Never paste keys** into issues, pull requests, screenshots, or logs. The `/health`
  endpoint deliberately reports only whether a key is *present*, never its value.

### If a key is exposed

Rotate it at the provider immediately. Removing a key in a later commit does **not** remove
it from git history, and anything pushed to a public repository should be treated as
compromised from that moment.

| Service | Rotate at |
|---|---|
| VirusTotal | Profile → API Key |
| Google Safe Browsing | [Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials) |
| URLScan.io | [Settings & API](https://urlscan.io/user/apikeys) |
| AbuseIPDB | [Account → API](https://www.abuseipdb.com/account/api) |
| IPQualityScore | [User Settings](https://www.ipqualityscore.com/user/settings) |

All five providers let you delete and reissue keys for free. Because ATL reads keys from the
environment, rotating one means editing `.env` and restarting the ML engine — no code change.

---

## Scope and intended use

ATL is a **defensive analysis tool** built as an academic project. It inspects URL structure
and queries public reputation services. It does not fetch, execute, or interact with the
targets it analyses.

### Known limitations — by design

These are documented rather than fixed, and users should understand them:

- **The login screen is a UI demonstration.** It accepts any credentials and stores a flag in
  `localStorage`. There is no user database, no password verification, and no server-side
  session. It is not an authentication boundary and must not be relied on as one.
- **Uploaded files are transmitted to VirusTotal**, where submissions may be shared with
  security vendors and researchers. Do not upload confidential or personal documents.
- **A `SAFE` verdict is not a guarantee.** It means no configured source flagged the target at
  scan time. Newly created malicious sites routinely score clean.
- **`success: false` from an engine means no data was obtained**, not that nothing was found.
  Unavailable engines reduce confidence in the result.
- **There is no rate limiting or authentication on the API.** ATL is intended to run locally.
  Exposing either service to an untrusted network would let anyone consume your API quotas.

---

## Deploying beyond localhost

The default configuration assumes local development. Before exposing ATL publicly:

1. Replace the demo login with real authentication
2. Keep the Flask engine on a private network — only the Node backend should reach it
3. Add rate limiting to the scan endpoints
4. Restrict the CORS allowlist in `server/index.ts` to your actual origin
5. Serve over HTTPS
6. Lower the 15 GB upload cap to something appropriate for your deployment
7. Store keys in your platform's secret manager rather than a `.env` file on disk
