# Research

Stock-research reports built from a three-prompt template (Deep Dive → Peer Comparison → Bear Case).

## Index

### ENR1N — Siemens Energy AG *(Xetra / Frankfurt, ISIN DE000ENER6Y0)*
- [`01_deep_dive.md`](ENR1N/01_deep_dive.md) — 4-part company breakdown (business model, moat, catalysts, asymmetry)
- [`02_peer_comparison.md`](ENR1N/02_peer_comparison.md) — vs GE Vernova (GEV) and Mitsubishi Heavy (7011)
- [`03_bear_case.md`](ENR1N/03_bear_case.md) — 3 biggest red flags ranked by severity

### QTUM — Defiance Quantum ETF *(NASDAQ)*
- [`01_deep_dive.md`](QTUM/01_deep_dive.md) — adapted for an ETF (fund mechanics instead of company P&L)
- [`02_peer_comparison.md`](QTUM/02_peer_comparison.md) — vs ARKQ, BOTZ, IRBO, WQTM
- [`03_bear_case.md`](QTUM/03_bear_case.md) — adapted for an ETF (prospectus risks instead of 10-K)

---

## Template used

Three prompt cards (verbatim):

### 1. The Deep Dive — 4-part company breakdown

> Generate a comprehensive Deep Research Report on [TICKER]. Cover these 4 areas: 1. Business Model: How do they actually make money? Core product in plain English. 2. Moat: Top 3 competitors. Does [TICKER] have a durable edge — patent, switching cost, network effect, or cost structure — that rivals can't copy? 3. Catalysts: Upcoming launches, earnings, regulatory events, or partnerships in the next 12 months. 4. Asymmetry: Low valuation floor vs high growth ceiling? Why or why not?

### 2. The Peer Comparison — does the valuation actually make sense?

> Search Yahoo Finance and Macrotrends. Build a relative valuation table for [TICKER] vs [PEER 1] and [PEER 2]. Include: P/S (TTM and forward), P/FCF, EV/EBITDA, gross margin, YoY revenue growth, and a Value/Growth Score (P/S TTM ÷ revenue growth %). Lowest score = most growth per dollar of valuation.

### 3. The Bear Case — 3 biggest reasons NOT to own this

> Act as a skeptical short-seller researching [TICKER]. Search SEC filings, earnings transcripts, and recent news. Give me the 3 most serious red flags, ranked by severity. Check for: customer concentration (any single customer over 25% of revenue — latest 10-K), margin compression (gross AND operating, last 4 quarters), unscheduled insider selling (Form 4, not pre-planned 10b5-1), widening GAAP vs non-GAAP gap, and guidance cuts in the last 12 months. Cite sources for each.

---

## Notes on adaptations

- **ENR1N** is a German DAX issuer, not a US SEC registrant. References to 10-K / Form 4 / 10b5-1 are mapped to the European equivalents (IFRS Annual Report; Art. 19 MAR managers' transactions; no equivalent of 10b5-1 — sales are discretionary). Profit reporting uses "Profit before Special items" (the IFRS analogue of non-GAAP).
- **QTUM** is an ETF, not an operating company. The Deep Dive is reframed around fund mechanics; the Bear Case uses prospectus risk factors, basket concentration, AUM-flow dynamics and issuer fee incentives instead of 10-K customer concentration / Form 4 insider selling.

## Disclaimer

This is research notes, **not investment advice**. All numbers were sourced from public filings, earnings releases and aggregators (Yahoo Finance, Stockanalysis.com, Macrotrends, Multiples.vc, BestETF.net, SEC EDGAR, Morningstar, Bloomberg, Reuters, company IR sites) as of late-May 2026 and may be stale by the time you read this. Verify any figure before using it for a real trading decision.
