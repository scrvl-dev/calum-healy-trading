# About the template

Every ticker on this site goes through the same three-prompt template. The prompts are reproduced verbatim below; each report on the site is the output of one prompt applied to one ticker.

## 1. The Deep Dive — 4-part company breakdown

> Generate a comprehensive Deep Research Report on [TICKER]. Cover these 4 areas:
>
> 1. Business Model: How do they actually make money? Core product in plain English.
> 2. Moat: Top 3 competitors. Does [TICKER] have a durable edge — patent, switching cost, network effect, or cost structure — that rivals can't copy?
> 3. Catalysts: Upcoming launches, earnings, regulatory events, or partnerships in the next 12 months.
> 4. Asymmetry: Low valuation floor vs high growth ceiling? Why or why not?

## 2. The Peer Comparison — does the valuation actually make sense?

> Search Yahoo Finance and Macrotrends. Build a relative valuation table for [TICKER] vs [PEER 1] and [PEER 2]. Include: P/S (TTM and forward), P/FCF, EV/EBITDA, gross margin, YoY revenue growth, and a Value/Growth Score (P/S TTM ÷ revenue growth %). Lowest score = most growth per dollar of valuation.

## 3. The Bear Case — 3 biggest reasons NOT to own this

> Act as a skeptical short-seller researching [TICKER]. Search SEC filings, earnings transcripts, and recent news. Give me the 3 most serious red flags, ranked by severity. Check for: customer concentration (any single customer over 25% of revenue — latest 10-K), margin compression (gross AND operating, last 4 quarters), unscheduled insider selling (Form 4, not pre-planned 10b5-1), widening GAAP vs non-GAAP gap, and guidance cuts in the last 12 months. Cite sources for each.

---

## How the template is adapted for non-US issuers and ETFs

Two adaptations are needed because the templates assume a US single-company SEC registrant:

### Non-US single-company issuers (e.g. ENR1N — Siemens Energy AG)

Siemens Energy is a German DAX issuer. There is **no 10-K, no Form 4, no 10b5-1 plan**. The German equivalents I map to:

| US concept | Non-US analogue used |
|---|---|
| 10-K | IFRS Annual Report + Half-Year Financial Report (HJFB) |
| Form 4 (insider trades) | Article 19 MAR Managers' Transactions (filed with BaFin, published on pressetext.com) |
| 10b5-1 (planned sales) | No equivalent — German managers' transactions are discretionary unless an explicit trading plan is disclosed |
| GAAP vs non-GAAP | IFRS reported figures vs **Profit before Special items** (the company's own adjusted measure) |
| Guidance (8-K outlook) | Outlook section of the earnings release + ad-hoc disclosures |

### ETFs (e.g. QTUM — Defiance Quantum ETF)

An ETF is not an operating company. There is no business model, no moat in the company sense, no insider selling, no GAAP/non-GAAP. The prompts are reframed:

| Original prompt question | ETF adaptation |
|---|---|
| Business model — how do they make money? | Fund mechanics — issuer fee, basket construction, rebalance rules, distribution model |
| Moat — patent / switching cost / network effect | Fund-structural advantages — fee, AUM, liquidity, brand, methodology |
| Customer concentration >25% | Single-name concentration in the basket + sub-industry concentration |
| Margin compression last 4Q | Performance attribution decay, AUM-driven slippage, NAV-vs-market premium |
| Form 4 insider selling | Issuer fee incentive alignment, AP/MM behaviour, fund-of-funds flow exposure |
| GAAP vs non-GAAP | Headline portfolio P/E vs basket P/E adjusted for unprofitable holdings |
| Guidance cuts last 12 months | Prospectus risk-factor updates, rebalance turnover, recent flow reversals |

Each report flags its adaptations explicitly at the top.

---

## Sources

Every report cites its sources inline. The repeating ones across this site are:

- **SEC EDGAR** — 10-K, 10-Q, N-1A summary prospectuses, N-CSR semi-annual reports.
- **Company IR sites** — earnings releases, annual reports, shareholder letters, capital markets day decks.
- **Yahoo Finance, Stockanalysis.com, Macrotrends, Multiples.vc** — valuation multiples and historical financials.
- **Bloomberg, Reuters, FT** — feature articles and breaking news (cited inline).
- **Pressetext.com, TradingView, Hargreaves Lansdown** — Art. 19 MAR managers' transactions.
- **BestETF.net, ETFBeacon, Composer.trade, Morningstar** — ETF comparisons and metadata.
- **BlueStar Indexes / Solactive** — index methodology guides.

---

## How to run the template on a new ticker

1. Pick a ticker. If it's a foreign listing or an ETF, note the adaptation.
2. Run Prompt #1 (Deep Dive). Use the four-part output to set up the thesis.
3. Pick two peers based on the moat / business-mix analysis from #1. Run Prompt #2 (Peer Comparison).
4. Run Prompt #3 (Bear Case) with the worst-case lens.
5. Cross-check the three outputs. If the Deep Dive is bullish but the Bear Case has a 9/10 red flag, the position is asymmetric on the downside.
6. File the three reports under `research/<TICKER>/` and the site builds them automatically.

## Disclaimer

These are research notes, **not investment advice**. Verify any figure before using it for a real trading decision. Markets move, multiples re-rate, and earnings revise — what was true in late-May 2026 may not be true by the time you read it.
