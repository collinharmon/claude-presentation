## Stock Dashboard App — Planning Prompt

We have an existing Next.js 16 app (TypeScript, Tailwind CSS v4, shadcn/ui) with a working dotted line chart component at `src/components/ui/line-chart.tsx` that wraps Recharts. There's also a Card, Badge, and Button component in `src/components/ui/`. The app lives at `c:\Users\colli\stock-dryrun`.

### Goal

Build a full stock analysis dashboard that reuses and extends our existing dotted line chart UI. The app needs an Express backend (in a `server/` directory at the project root) that proxies free stock API calls, and a rich multi-view frontend.

### Free Stock Data APIs to use

Use **Alpha Vantage** (free tier, 25 requests/day, requires API key from https://www.alphavantage.co/support/#api-key) as the primary data source. It covers:
- Daily/weekly/monthly time series (historical prices)
- Intraday prices (5min, 15min, 30min, 60min intervals)
- Quote endpoint (current price, change, volume)
- Technical indicators (SMA, EMA, RSI, MACD, Bollinger Bands)
- Company overview / fundamentals (P/E ratio, market cap, earnings)
- Sector performance

As a secondary/fallback, use **Finnhub** (free tier, 60 calls/min, API key from https://finnhub.io/) for:
- Real-time quote data
- Company news and sentiment
- Basic financials

The Express backend should proxy all API calls so keys never reach the client. Store API keys in a `.env` file. Include a `.env.example` with placeholder values and document the key signup process in a `README.md`.

### Architecture

```
stock-dryrun/
├── server/                    # Express backend
│   ├── index.ts               # Entry point, CORS, routes
│   ├── routes/
│   │   ├── quotes.ts          # Current price, batch quotes
│   │   ├── timeseries.ts      # Historical price data
│   │   ├── technicals.ts      # SMA, EMA, RSI, MACD, Bollinger
│   │   ├── fundamentals.ts    # Company overview, earnings
│   │   └── sectors.ts         # Sector performance
│   └── lib/
│       ├── alphaVantage.ts    # AV client with rate limiting
│       └── finnhub.ts         # Finnhub client
├── src/
│   ├── app/
│   │   ├── layout.tsx         # Root layout with sidebar navigation
│   │   └── page.tsx           # Redirects to /dashboard
│   ├── components/
│   │   ├── ui/                # Existing: line-chart, card, badge, button
│   │   ├── layout/
│   │   │   ├── sidebar.tsx    # Left nav menu with view switching
│   │   │   └── header.tsx     # Top bar: search stock ticker, app title
│   │   ├── charts/
│   │   │   ├── stock-line-chart.tsx      # Wraps our dotted line for stock prices
│   │   │   ├── multi-stock-chart.tsx     # Overlay multiple tickers on one chart
│   │   │   ├── technical-indicator-chart.tsx  # RSI, MACD, Bollinger overlays
│   │   │   └── sector-heatmap.tsx        # Sector performance visualization
│   │   └── widgets/
│   │       ├── stock-quote-card.tsx       # Live price, change %, badge up/down
│   │       ├── watchlist.tsx              # User's saved tickers
│   │       ├── ticker-search.tsx          # Autocomplete search input
│   │       └── time-range-selector.tsx    # 1D, 1W, 1M, 3M, 6M, 1Y, 5Y buttons
│   ├── views/                 # One component per sidebar view
│   │   ├── dashboard.tsx      # Overview: watchlist quotes + one featured chart
│   │   ├── multi-compare.tsx  # Side-by-side or overlaid charts for N tickers
│   │   ├── deep-dive.tsx      # Single stock: price chart + technicals + fundamentals
│   │   ├── technicals.tsx     # Technical analysis view with indicator selection
│   │   ├── sectors.tsx        # Sector performance breakdown
│   │   └── portfolio.tsx      # Placeholder for future account sync
│   ├── hooks/
│   │   ├── use-stock-data.ts  # Fetch + cache time series from backend
│   │   ├── use-quote.ts       # Fetch current quote
│   │   └── use-technicals.ts  # Fetch indicator data
│   └── lib/
│       ├── utils.ts           # Existing cn() utility
│       ├── api.ts             # Fetch wrapper pointing at Express backend
│       └── format.ts          # Currency formatting, date formatting, % change
├── .env.example
├── README.md
└── package.json
```

### Sidebar Views (left nav menu)

1. **Dashboard** — Default landing. Shows a watchlist of ticker cards (price, daily change with green/red Badge, sparkline). Below: a featured dotted line chart of the user's top pick or most active ticker. Quick-glance view.

2. **Compare Stocks** — User picks 2–6 tickers. Renders them as a grid of dotted line chart Cards (2 columns), each showing price over the selected time range. Also offer a toggle to overlay all tickers on a single chart with different colored dotted lines for direct comparison.

3. **Deep Dive** — Pick one ticker. Top section: large dotted line price chart with time range selector (1D to 5Y). Below that: a row of stat cards (P/E, market cap, 52-week high/low, volume, dividend yield) sourced from Alpha Vantage company overview. Below that: company news headlines from Finnhub.

4. **Technical Analysis** — Pick a ticker, then toggle on/off technical indicators. Each selected indicator renders as its own dotted line chart Card stacked vertically:
   - **SMA/EMA** — Moving average overlaid on price chart (user picks period: 20, 50, 200 day)
   - **RSI** — Separate chart, 0–100 scale, horizontal lines at 30 (oversold) and 70 (overbought)
   - **MACD** — Signal line, MACD line, histogram
   - **Bollinger Bands** — Upper, middle, lower bands overlaid on price

5. **Sector Performance** — Bar or grouped chart showing S&P 500 sector returns (real-time, 1D, 5D, 1M, 3M, YTD, 1Y, 3Y, 5Y, 10Y from Alpha Vantage sector endpoint). Can also use dotted line charts for top/bottom performing sectors over time.

6. **Portfolio** *(Phase 2 placeholder)* — UI shell with a message: "Connect your brokerage account to see your portfolio here." Include a dropdown mock for selecting a broker (Robinhood, Schwab, Fidelity, etc.) and a disabled "Connect" button. The architecture should anticipate Plaid integration for account syncing in the future, but do NOT implement Plaid now — just leave the placeholder view and a comment in the code about where that integration would go.

### Dotted Line Chart Usage Details

Every stock price chart in the app should use our existing `ChartContainer`, `ChartTooltip`, `ChartTooltipContent` from `src/components/ui/line-chart.tsx`. The `<Line>` elements should use `strokeDasharray="4 4"` to maintain the dotted line aesthetic. Use the existing `ChartConfig` pattern for theming — define a config per ticker with colors from our CSS chart variables (`--chart-1` through `--chart-5`) and cycle through them for multi-stock views. When overlaying multiple tickers, each gets a distinct dotted color and a chart legend.

### State & Data

- Use React context or zustand (your call) for global state: current view, watchlist tickers, selected ticker for deep dive, selected time range, selected indicators.
- The watchlist should persist to localStorage so it survives refresh.
- Cache API responses in memory with a TTL (5 minutes for quotes, 1 hour for daily series, 24 hours for fundamentals) to stay within free tier rate limits.
- Show loading skeletons in the Card components while data fetches.

### Express Backend Details

- Runs on port 3001
- CORS configured to allow localhost:3000
- Rate limiting middleware to avoid burning through Alpha Vantage's 25/day limit — queue requests, deduplicate identical in-flight requests, and cache responses server-side too
- All routes return JSON, errors return `{ error: string }` with appropriate status codes
- Add a `GET /api/health` endpoint

### What to produce

1. A step-by-step implementation plan covering every file that needs to be created or modified
2. Identify which existing files need changes and what those changes are
3. Call out any additional npm packages needed (e.g., express, cors, dotenv, zustand, axios)
4. Note risks: rate limit constraints, API response shape gotchas, and how to handle them
5. Specify the README content: project description, setup steps (key signup, .env, install, run both servers), and screenshots placeholder

Do NOT write code yet. Produce only the plan.
