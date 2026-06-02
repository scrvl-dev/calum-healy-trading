---
hide:
  - navigation
---

# Calum Healy — Trading Research

Stock research reports built from a three-prompt template: **Deep Dive → Peer Comparison → Bear Case**.

[:material-monitor-dashboard: **Open the Live Dashboard →**](dashboard.md){ .md-button .md-button--primary }

Real-time charts and a thesis monitor for every ticker covered. Quotes via TradingView.

!!! warning "Not investment advice"
    Everything on this site is research notes. All figures were sourced from public filings, earnings releases, and aggregators (Yahoo Finance, SEC EDGAR, Macrotrends, Stockanalysis.com, Bloomberg, Reuters, company IR sites) as of late-May 2026 and may be stale by the time you read them. Verify before trading.

---

## Current coverage

<div class="grid cards" markdown>

-   :material-factory: __ENR1N — Siemens Energy AG__

    ---

    Xetra / Frankfurt · ISIN `DE000ENER6Y0` · ~€136B market cap

    Three reportable engines (Gas Services, Grid Tech, Transformation of Industry) carrying a loss-making wind unit (Siemens Gamesa). FY 2025 revenue **€39.1B (+15.2%)**, order backlog **€154B**, FCF pre-tax **€4.66B**.

    [:octicons-arrow-right-24: Overview](ENR1N/index.md)

    [Deep Dive](ENR1N/01_deep_dive.md) · [Peer Comparison](ENR1N/02_peer_comparison.md) · [Bear Case](ENR1N/03_bear_case.md)

-   :material-chip: __QTUM — Defiance Quantum ETF__

    ---

    NASDAQ · 0.40% expense ratio · ~$5.0B AUM · ~86 holdings

    Modified-equal-weight basket tracking the BlueStar Quantum Computing & Machine Learning Index. Top 10 ~21% of NAV. 1-year total return **+81.2%**.

    [:octicons-arrow-right-24: Overview](QTUM/index.md)

    [Deep Dive](QTUM/01_deep_dive.md) · [Peer Comparison](QTUM/02_peer_comparison.md) · [Bear Case](QTUM/03_bear_case.md)

</div>

---

## The three-prompt template

=== "1. The Deep Dive"

    *Your anchor prompt. Run it first. Feeds every other prompt in the stack.*

    > Generate a comprehensive Deep Research Report on **[TICKER]**. Cover these 4 areas:
    >
    > 1. **Business Model:** How do they actually make money? Core product in plain English.
    > 2. **Moat:** Top 3 competitors. Does [TICKER] have a durable edge — patent, switching cost, network effect, or cost structure — that rivals can't copy?
    > 3. **Catalysts:** Upcoming launches, earnings, regulatory events, or partnerships in the next 12 months.
    > 4. **Asymmetry:** Low valuation floor vs high growth ceiling? Why or why not?

=== "2. The Peer Comparison"

    *Cheap only matters relative to growth. This is how you catch mispriced winners.*

    > Search Yahoo Finance and Macrotrends. Build a relative valuation table for **[TICKER]** vs **[PEER 1]** and **[PEER 2]**. Include: P/S (TTM and forward), P/FCF, EV/EBITDA, gross margin, YoY revenue growth, and a Value/Growth Score (P/S TTM ÷ revenue growth %). Lowest score = most growth per dollar of valuation.

=== "3. The Bear Case"

    *If you can't find 3 real reasons to be bearish, you haven't done the research.*

    > Act as a skeptical short-seller researching **[TICKER]**. Search SEC filings, earnings transcripts, and recent news. Give me the 3 most serious red flags, ranked by severity. Check for: customer concentration (any single customer over 25% of revenue — latest 10-K), margin compression (gross AND operating, last 4 quarters), unscheduled insider selling (Form 4, not pre-planned 10b5-1), widening GAAP vs non-GAAP gap, and guidance cuts in the last 12 months. Cite sources for each.

[See the full template and adaptation notes →](about.md)
