# ATL — Python ML Engine

The Flask service that runs the ML models and queries the external threat intelligence APIs.

## Quick reference

```bash
# Install dependencies (first time only)
py -3.11 -m pip install -r requirements.txt

# Run the engine
py -3.11 api.py            # → http://localhost:5001
```

On macOS/Linux use `python3.11` instead of `py -3.11`, or run `./start.sh`.
On Windows you can also double-click `start.bat`.

> [!IMPORTANT]
> **Python 3.11 is the supported runtime, and scikit-learn must stay below 1.9.**
> The `.pkl` models are pickled scikit-learn objects that re-import a `_loss` module path
> on load — a path scikit-learn 1.9.0 removed. A newer scikit-learn fails with
> `ModuleNotFoundError: No module named '_loss'` **even on Python 3.11**.
> `requirements.txt` pins `scikit-learn<1.9.0`; install from it and don't loosen the pin.

## API keys

Keys are **not** stored in this directory or in `api.py`. They are read from environment
variables, defined in the `.env` file in the **project root**:

```env
VT_API_KEY=
GOOGLE_SB_KEY=
URLSCAN_KEY=
ABUSEIPDB_KEY=
IPQS_KEY=
```

Copy `.env.example` from the project root to `.env` and fill in your values. All five are
optional — the ML model always runs, and each missing key just makes that engine report
`Unavailable`.

**Keys are read once at startup.** Restart the engine after editing `.env`.

📄 **Sign-up instructions for all five free-tier services, plus troubleshooting:**
[`../docs/SETUP.md`](../docs/SETUP.md)

## Files

| File | Purpose |
|---|---|
| `api.py` | Flask REST API — the entry point |
| `features.py` | 50-feature URL extractor |
| `phishing_model_v3.pkl` | GradientBoosting + RandomForest ensemble |
| `spam_model.pkl` | NLP spam / scam classifier |
| `feature_names.pkl` | Feature ordering for inference |
| `requirements.txt` | Python dependencies |

## Verify

```bash
curl http://localhost:5001/health
```

Every entry under `apis_configured` reflects whether that key was found in the environment.

📄 **Endpoint reference:** [`../docs/API.md`](../docs/API.md)
📄 **How it works:** [`../docs/ARCHITECTURE.md`](../docs/ARCHITECTURE.md)
