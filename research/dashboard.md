---
title: Live Dashboard
hide:
  - navigation
  - toc
---

<div class="section-header">
  <h2 style="margin:0;"><span class="live-dot"></span> Live Dashboard</h2>
  <span class="badge">Live · TradingView</span>
</div>

Quotes and charts are real-time courtesy of [TradingView](https://www.tradingview.com/). The **thesis monitor** tables below each chart turn the watch-triggers from each ticker's Deep Dive and Bear Case into a colour-coded checklist. Use it as a "what would actually change my mind?" panel rather than a trade-execution dashboard — nothing here places orders.

## Watchlist ticker tape

<div class="tradingview-widget-container">
  <div class="tradingview-widget-container__widget"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-ticker-tape.js" async>
  {
    "symbols": [
      { "proName": "XETR:ENR",       "title": "ENR1N · Siemens Energy" },
      { "proName": "NASDAQ:QTUM",    "title": "QTUM · Defiance Quantum" },
      { "proName": "NYSE:GEV",       "title": "GEV · GE Vernova (peer)" },
      { "proName": "TSE:7011",       "title": "7011 · Mitsubishi Heavy (peer)" },
      { "proName": "NASDAQ:ARKQ",    "title": "ARKQ · ARK Robotics (peer)" },
      { "proName": "NASDAQ:BOTZ",    "title": "BOTZ · Global X Robotics (peer)" },
      { "proName": "NASDAQ:SOXX",    "title": "SOXX · Semis index (read-through)" },
      { "proName": "FOREXCOM:SPXUSD","title": "S&P 500" }
    ],
    "showSymbolLogo": true,
    "isTransparent": false,
    "displayMode": "adaptive",
    "colorTheme": "dark",
    "locale": "en"
  }
  </script>
</div>

---

<div class="section-header">
  <h2>ENR1N — Siemens Energy AG</h2>
  <span class="badge">XETR · EUR</span>
</div>

[Deep Dive →](ENR1N/01_deep_dive.md) · [Peer Comparison →](ENR1N/02_peer_comparison.md) · [Bear Case →](ENR1N/03_bear_case.md)

### Entry / fair / trim zones (from the Deep Dive)

<div class="zones">
  <div class="zone long">
    <span class="zone-label">Add / Long</span>
    <span class="zone-price">≤ €130</span>
    Only if Gamesa stumbles and the market overreacts.
  </div>
  <div class="zone fair">
    <span class="zone-label">Fair value band</span>
    <span class="zone-price">€155 – €175</span>
    Most of the FY 2028 plan is already in the price here.
  </div>
  <div class="zone trim">
    <span class="zone-label">Trim</span>
    <span class="zone-price">≥ €185</span>
    Above this the FY 2028 mid-term targets must execute perfectly.
  </div>
</div>

### Live chart

<div class="tradingview-widget-container" style="height: 520px;">
  <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-advanced-chart.js" async>
  {
    "autosize": true,
    "symbol": "XETR:ENR",
    "interval": "D",
    "timezone": "Europe/Berlin",
    "theme": "dark",
    "style": "1",
    "locale": "en",
    "withdateranges": true,
    "hide_side_toolbar": false,
    "allow_symbol_change": false,
    "studies": ["MASimple@tv-basicstudies", "MASimple@tv-basicstudies"],
    "support_host": "https://www.tradingview.com"
  }
  </script>
</div>

### Key stats + technicals

<div class="dash-grid">
  <div class="dash-card">
    <h3>Symbol info</h3>
    <div class="tradingview-widget-container">
      <div class="tradingview-widget-container__widget"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-symbol-info.js" async>
      {
        "symbol": "XETR:ENR",
        "width": "100%",
        "locale": "en",
        "colorTheme": "dark",
        "isTransparent": true
      }
      </script>
    </div>
  </div>
  <div class="dash-card">
    <h3>Technical analysis</h3>
    <div class="tradingview-widget-container">
      <div class="tradingview-widget-container__widget"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-technical-analysis.js" async>
      {
        "interval": "1D",
        "width": "100%",
        "isTransparent": true,
        "height": 420,
        "symbol": "XETR:ENR",
        "showIntervalTabs": true,
        "locale": "en",
        "colorTheme": "dark"
      }
      </script>
    </div>
  </div>
</div>

### Thesis monitor

<div class="thesis-table" markdown>

| Trigger | Direction | Status | Source |
|---|---|---|---|
| Siemens Gamesa reaches break-even by Sep 30 2026 | Bull | <span class="status-dot yellow"></span>Pending — narrowed loss to **-€44m / -1.7%** in Q2 FY 2026 (was -€249m / -9.2%). Two quarters left. | [Bear case #1](ENR1N/03_bear_case.md) |
| Q3 FY 2026 earnings — Aug 5 2026 | Bull / bear | <span class="status-dot neutral"></span>Upcoming. The next binary print. | [Deep Dive — Catalysts](ENR1N/01_deep_dive.md) |
| €2B buyback programme — first tranche complete | Bull | <span class="status-dot green"></span>Completed May 19 2026 (12.6M shares @ avg €158.50). Watching for a follow-on programme. | [TipRanks](https://www.tipranks.com/news/company-announcements/siemens-energy-completes-e2-billion-share-buyback-program) |
| Order intake run-rate ≥ €15B/qtr | Bull | <span class="status-dot green"></span>Q1 FY 2026: €17.6B. Q2 FY 2026: €17.7B (record). US orders +65% YoY. | [Q2 Analyst presentation](https://assets.siemens-energy.com/dam/41a65182-38a3-48d9-a4ee-b4480041e3f9/2026-05-12_Q2_Analyst_presentation_final-pdf_Original%20file.pdf) |
| FY 2026 guidance — net income €3–4B / margin 9–11% | Bull | <span class="status-dot green"></span>Raised April 23 2026; H1 FY 2026 net income €1.44B already on track. | [Shareholder Letter Q2 FY 2026](https://assets.siemens-energy.com/dam/352bf02e-bbc1-4061-b00d-b45200cd6b3b/2026-05-22-Shareholder-Letter-Q2-FY2026_EN-pdf_Original%20file.pdf) |
| Service mix ≥ 40% of revenue | Bull (structural) | <span class="status-dot yellow"></span>FY 2025 service rev €13.4B / €39.1B ≈ **34.3%**. Trending up but not yet through 40%. | [FY 2025 Annual Report](https://assets.siemens-energy.com/dam/32b27e9a-af91-4915-8b51-b3af012d0d98/A-Siemens_Energy_Annual_Report_2025-pdf_Original%20file.pdf) |
| US Section 232 tariff escalation on transformers | Bear | <span class="status-dot yellow"></span>Watching. Re-tightened late 2025; could compress Grid Tech margins. | [Bear case #2](ENR1N/03_bear_case.md) |
| Discretionary insider selling pattern | Bear (soft) | <span class="status-dot yellow"></span>~€2.7M of disclosed sales by management board members Feb–Apr 2026; small but persistent. | [Bear case #3](ENR1N/03_bear_case.md) |

</div>

---

<div class="section-header">
  <h2>QTUM — Defiance Quantum ETF</h2>
  <span class="badge">NASDAQ · USD</span>
</div>

[Deep Dive →](QTUM/01_deep_dive.md) · [Peer Comparison →](QTUM/02_peer_comparison.md) · [Bear Case →](QTUM/03_bear_case.md)

### Entry / fair / trim zones (from the Deep Dive)

<div class="zones">
  <div class="zone long">
    <span class="zone-label">DCA / Add</span>
    <span class="zone-price">~$115 – $120</span>
    Around the 200-day MA, after a semis drawdown.
  </div>
  <div class="zone fair">
    <span class="zone-label">Fair value band</span>
    <span class="zone-price">$135 – $155</span>
    Reflects current AI/quantum cycle pricing; portfolio P/E ~36×.
  </div>
  <div class="zone trim">
    <span class="zone-label">Trim</span>
    <span class="zone-price">≥ $170</span>
    Stretched after 81% trailing 1Y return — asymmetry leans negative.
  </div>
</div>

### Live chart

<div class="tradingview-widget-container" style="height: 520px;">
  <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
  <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-advanced-chart.js" async>
  {
    "autosize": true,
    "symbol": "NASDAQ:QTUM",
    "interval": "D",
    "timezone": "America/New_York",
    "theme": "dark",
    "style": "1",
    "locale": "en",
    "withdateranges": true,
    "hide_side_toolbar": false,
    "allow_symbol_change": false,
    "studies": ["MASimple@tv-basicstudies", "MASimple@tv-basicstudies"],
    "support_host": "https://www.tradingview.com"
  }
  </script>
</div>

### Key stats + technicals

<div class="dash-grid">
  <div class="dash-card">
    <h3>Symbol info</h3>
    <div class="tradingview-widget-container">
      <div class="tradingview-widget-container__widget"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-symbol-info.js" async>
      {
        "symbol": "NASDAQ:QTUM",
        "width": "100%",
        "locale": "en",
        "colorTheme": "dark",
        "isTransparent": true
      }
      </script>
    </div>
  </div>
  <div class="dash-card">
    <h3>Technical analysis</h3>
    <div class="tradingview-widget-container">
      <div class="tradingview-widget-container__widget"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-technical-analysis.js" async>
      {
        "interval": "1D",
        "width": "100%",
        "isTransparent": true,
        "height": 420,
        "symbol": "NASDAQ:QTUM",
        "showIntervalTabs": true,
        "locale": "en",
        "colorTheme": "dark"
      }
      </script>
    </div>
  </div>
</div>

### Thesis monitor

<div class="thesis-table" markdown>

| Trigger | Direction | Status | Source |
|---|---|---|---|
| AUM crosses $10B without flow reversal | Bull | <span class="status-dot yellow"></span>At **$5.0B (May 2026)**, up from <$1B at end-2023. LTM inflows **$1.9B**. | [Bear case — what would cover the short](QTUM/03_bear_case.md) |
| Federal $2B quantum funding deploys | Bull | <span class="status-dot green"></span>Announced May 26 2026: $1B IBM, $375M GlobalFoundries, ~$100M each to D-Wave, Rigetti, Infleqtion. All in QTUM. | [Benzinga, May 26 2026](https://www.benzinga.com/etfs/sector-etfs/26/05/52796817/qtum-etf-crosses-5-billion-even-as-ibm-rigetti-ionq-d-wave-cool-off) |
| Expense ratio cuts to ≤ 0.30% | Bull (vs WQTM threat) | <span class="status-dot red"></span>Still 0.40%. WQTM and ARKQ price competition not yet matched. | [Bear case — what would cover the short](QTUM/03_bear_case.md) |
| Genuine quantum-advantage commercial milestone (IBM/Google) | Bull | <span class="status-dot neutral"></span>Watching IBM Quantum Heron/Condor roadmap + Anderon foundry. | [Deep Dive — Catalysts](QTUM/01_deep_dive.md) |
| Semis cycle drawdown trigger | Bear (entry signal) | <span class="status-dot neutral"></span>Price-vs-200DMA — watching for a pullback to ~$115–120 for DCA-in. | [Asymmetry verdict](QTUM/01_deep_dive.md) |
| BlueStar June 2026 semi-annual reconstitution | Neutral | <span class="status-dot neutral"></span>3rd Friday of June 2026 (Jun 19). Watch for net additions / removals. | [Bear case #2](QTUM/03_bear_case.md) |
| Pure-play quantum mix > 20% of NAV | Bull (theme purity) | <span class="status-dot red"></span>Currently ~8–15% pure-play; ~80% semis. The structural overhang. | [Bear case #1](QTUM/03_bear_case.md) |
| Top-10 weight stays ≤ 25% (diversification preserved) | Bull (structural) | <span class="status-dot green"></span>**21.4%** as of May 18 2026. Equal-weight mechanism intact. | [Defiance fund page](https://www.defianceetfs.com/qtum/) |

</div>

---

## Peer reference charts

For the Deep Dive peer comparisons — useful side-by-side reads when ENR1N or QTUM moves and you want to know whether it's the name or the cohort.

<div class="dash-grid">
  <div class="dash-card">
    <h3>GE Vernova · NYSE:GEV <small>(ENR1N peer)</small></h3>
    <div class="tradingview-widget-container" style="height: 360px;">
      <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-mini-symbol-overview.js" async>
      {
        "symbol": "NYSE:GEV",
        "width": "100%",
        "height": "100%",
        "locale": "en",
        "dateRange": "12M",
        "colorTheme": "dark",
        "isTransparent": true,
        "autosize": true,
        "largeChartUrl": ""
      }
      </script>
    </div>
  </div>
  <div class="dash-card">
    <h3>Mitsubishi Heavy · TSE:7011 <small>(ENR1N peer)</small></h3>
    <div class="tradingview-widget-container" style="height: 360px;">
      <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-mini-symbol-overview.js" async>
      {
        "symbol": "TSE:7011",
        "width": "100%",
        "height": "100%",
        "locale": "en",
        "dateRange": "12M",
        "colorTheme": "dark",
        "isTransparent": true,
        "autosize": true,
        "largeChartUrl": ""
      }
      </script>
    </div>
  </div>
  <div class="dash-card">
    <h3>ARKQ <small>(QTUM peer)</small></h3>
    <div class="tradingview-widget-container" style="height: 360px;">
      <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-mini-symbol-overview.js" async>
      {
        "symbol": "NASDAQ:ARKQ",
        "width": "100%",
        "height": "100%",
        "locale": "en",
        "dateRange": "12M",
        "colorTheme": "dark",
        "isTransparent": true,
        "autosize": true,
        "largeChartUrl": ""
      }
      </script>
    </div>
  </div>
  <div class="dash-card">
    <h3>BOTZ <small>(QTUM peer)</small></h3>
    <div class="tradingview-widget-container" style="height: 360px;">
      <div class="tradingview-widget-container__widget" style="height: 100%;"></div>
      <script type="text/javascript" src="https://s3.tradingview.com/external-embedding/embed-widget-mini-symbol-overview.js" async>
      {
        "symbol": "NASDAQ:BOTZ",
        "width": "100%",
        "height": "100%",
        "locale": "en",
        "dateRange": "12M",
        "colorTheme": "dark",
        "isTransparent": true,
        "autosize": true,
        "largeChartUrl": ""
      }
      </script>
    </div>
  </div>
</div>

---

<div class="dash-disclaimer" markdown>

**Disclaimer.** This dashboard displays third-party market data (TradingView) alongside hardcoded thesis triggers derived from the linked research reports. It is for **research purposes only** and does not constitute investment advice, a recommendation, or any form of trade execution. Prices may be delayed; thesis statuses are not auto-computed and may lag the live market until the next push. Verify before acting.

</div>
