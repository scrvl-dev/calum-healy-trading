# calum-healy-trading

Personal trading research notes and analyses.

## Live site

**[https://scrvl-dev.github.io/calum-healy-trading/](https://scrvl-dev.github.io/calum-healy-trading/)**

Reports are published as a static site (MkDocs Material) via GitHub Pages on every push to `main`.

## Current coverage

| Ticker | Name | Listing | Reports |
|---|---|---|---|
| **ENR1N** | Siemens Energy AG | Xetra / Frankfurt | [Deep Dive](research/ENR1N/01_deep_dive.md) · [Peer Comparison](research/ENR1N/02_peer_comparison.md) · [Bear Case](research/ENR1N/03_bear_case.md) |
| **QTUM** | Defiance Quantum ETF | NASDAQ | [Deep Dive](research/QTUM/01_deep_dive.md) · [Peer Comparison](research/QTUM/02_peer_comparison.md) · [Bear Case](research/QTUM/03_bear_case.md) |

## Research template

Each ticker gets three reports built from a shared three-prompt template:

1. **Deep Dive** — business model, moat, catalysts, asymmetry.
2. **Peer Comparison** — relative valuation vs two peers, with a Value/Growth score.
3. **Bear Case** — three biggest red flags ranked by severity.

See [`research/about.md`](research/about.md) for the full template text and notes on how it's adapted for non-US issuers (e.g. ENR1N) and ETFs (e.g. QTUM).

## Local preview

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>.

## Deploy

GitHub Actions builds and publishes the site on every push to `main` via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

One-time setup required in the GitHub repo: **Settings → Pages → Build and deployment → Source: "GitHub Actions"**.

---

**Not investment advice.** Verify all figures before acting.
