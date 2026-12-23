# Firefly MCP: financial data tools for AI agents

Firefly is a hosted (remote) MCP server and REST API that gives AI agents structured financial data: SEC insider trades (Form 4), 13F / 13D / 13G holdings, point-in-time company financials, CFTC Commitments of Traders, the US Treasury yield curve, BTC / ETH options implied volatility, perpetual funding, event studies and more.

Nothing to install. Point your MCP client at one URL:

```
https://fireflyai.xyz/mcp
```

It works without a key at a low daily limit, so you can try it right now.

Every response carries `as_of` (the date the data is from), `source`, `delayed` and `unit`, so an agent can cite what it used and a backtest does not peek into the future. Firefly provides data and calculations, not investment advice.

## Connect

**Claude Code**

```bash
claude mcp add --transport http firefly https://fireflyai.xyz/mcp
```

**Cursor, Claude Desktop, Windsurf and other clients** (`mcp.json`)

```json
{
  "mcpServers": {
    "firefly": {
      "url": "https://fireflyai.xyz/mcp"
    }
  }
}
```

**With a key** (higher limits; get one at <https://fireflyai.xyz/en.html>)

```json
{
  "mcpServers": {
    "firefly": {
      "url": "https://fireflyai.xyz/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

**REST, no MCP client needed**

```bash
curl -s -X POST https://fireflyai.xyz/api/call/get_yield_curve \
  -H 'content-type: application/json' -d '{}'
```

```json
{
  "ok": true,
  "as_of": "2026-12-21",
  "source": "US Treasury",
  "unit": "yields in annualized percent; spreads and changes in basis points (bp)",
  "data": {
    "curve": { "3M": 4.45, "2Y": 4.86, "10Y": 5.02, "30Y": 5.41 },
    "spreads_bp": { "2s10s": 16.0, "3m10y": 57.0, "5s30s": 55.0 },
    "inverted": { "2s10s": false, "3m10y": false, "5s30s": false }
  }
}
```

(The response is shortened here; the real one lists every maturity and the 1-day, 1-week, 1-month and 1-year changes.)

`GET https://fireflyai.xyz/api/tools` lists every tool with its arguments.

## Tools

Symbols look like `US:AAPL`, `CN:600519`, `CRYPTO:BTCUSDT`. Call `resolve_symbol` when unsure.

| Tool | What it returns |
| --- | --- |
| `get_insider_trades` | SEC Form 4 insider trades for one company, or the latest buys, significant buys, sales and option grants market-wide. Transaction codes are decoded, so a tax-withholding disposal is not mistaken for an open-market sale |
| `get_institutional_holdings` | 13F fund portfolios, 13D / 13G filings, filing search |
| `get_financials_pit` | US company financials as they were known on a given date (`as_of`), for backtests without look-ahead bias |
| `search_filings` | SEC filings (10-K, 10-Q, 8-K and more) by ticker |
| `get_cot_positioning` | CFTC Commitments of Traders futures positioning |
| `get_yield_curve` | US Treasury yield curve, spreads, inversion flags, changes |
| `get_macro_series` | Policy rates, CPI, jobs and other macro series |
| `get_options_surface` | BTC and ETH implied volatility surface and skew |
| `get_perp_funding` | Perpetual funding rate, basis, open interest |
| `event_study` | Abnormal returns around the event dates you pass in |
| `get_support_resistance` | Support and resistance zones for a stock or crypto pair |
| `analyze_risk` | Portfolio risk for a list of symbols |
| `get_price_history` | Candles |
| `get_crypto_fundamentals` | Token valuation, supply, fees |
| `get_capital_flows` | Where money is moving in crypto and US equities |
| `resolve_symbol` | Find the symbol ID for a name or ticker |

Pro plan tools: `get_analyst_ratings`, `get_earnings_calendar`, `screen_stocks`, `get_crypto_market_structure`, `get_prediction_markets`, `get_market_news`, and the full history of `get_insider_trades` and `get_institutional_holdings`.

Free preview without a plan or key: `get_insider_trades` and `get_institutional_holdings` return the 5 most recent rows, read directly from SEC EDGAR.

```bash
curl -s -X POST https://fireflyai.xyz/api/call/get_insider_trades \
  -H 'content-type: application/json' -d '{"symbol":"US:NVDA"}'
```

## Things to ask your agent

- "Did any NVIDIA insiders actually sell on the open market this quarter, or was it all tax withholding?"
- "What did Apple's balance sheet look like as known on 2024-02-01? Do not use anything filed later."
- "Is the 2s10s curve inverted today, and how has it moved over the past month?"
- "How are asset managers positioned in gold futures according to the latest COT report?"
- "Run an event study on TSLA around its last four earnings dates."

## Limits and pricing

- No key: a few calls a day, enough to try it.
- Free account: more calls per day.
- Pro and Pro Max: the Pro tools and higher limits.

Current numbers, as JSON: <https://fireflyai.xyz/api/billing/config>. Plans: <https://fireflyai.xyz/en.html>.

## Pay per call with x402 (no account, no key)

Agents that hold USDC on Base can buy single calls over [x402](https://www.x402.org/): no signup, no API key, no subscription.

- `POST https://fireflyai.xyz/x402/<tool>` with the tool arguments as JSON. Without a payment the answer is HTTP 402 with the price and payment details; retry with the `X-PAYMENT` header and you get the data.
- $0.005 per call for the base tools, $0.04 for the Pro data tools (insider trades, 13F, analyst ratings, earnings calendar, screener and so on).
- You are not charged when the tool fails.
- Machine-readable listing: <https://fireflyai.xyz/.well-known/x402> and <https://fireflyai.xyz/openapi.json>. Also indexed on [x402scan](https://www.x402scan.com/server/fireflyai.xyz).

```bash
curl -i -X POST https://fireflyai.xyz/x402/get_yield_curve \
  -H 'content-type: application/json' -d '{}'
# HTTP/1.1 402 Payment Required  -> accepts: exact, USDC on Base, 0.005
```

## Single-purpose REST APIs on RapidAPI

If you only need one dataset and prefer RapidAPI billing, the same data is published there as separate APIs, each with a free tier:

- [CFTC COT Report (Commitments of Traders)](https://rapidapi.com/chingfeng2021/api/cftc-cot-report-commitments-of-traders)
- [Point-in-Time Financials (SEC EDGAR fundamentals)](https://rapidapi.com/chingfeng2021/api/point-in-time-financials-sec-edgar-fundamentals)
- [US Treasury Yield Curve, Spreads and Inversion](https://rapidapi.com/chingfeng2021/api/us-treasury-yield-curve-spreads-and-inversion)
- [SEC EDGAR Filings Search by Ticker](https://rapidapi.com/chingfeng2021/api/sec-edgar-filings-search-by-ticker-10k-10q-8k)
- [Bitcoin / Ethereum Options Implied Volatility Skew](https://rapidapi.com/chingfeng2021/api/bitcoin-ethereum-options-implied-volatility-skew)
- [Event Study: Cumulative Abnormal Returns](https://rapidapi.com/chingfeng2021/api/event-study-cumulative-abnormal-returns)
- [Support and Resistance Levels (stocks, crypto)](https://rapidapi.com/chingfeng2021/api/support-and-resistance-levels-stocks-crypto)
- [Firefly Financial Data (all tools)](https://rapidapi.com/chingfeng2021/api/firefly-financial-data)

## Guides

- [Look-ahead bias in backtests: a point-in-time NVDA example](https://fireflyai.xyz/guides/look-ahead-bias-backtest.html)
- [SEC Form 4 insider trades API: reading NVIDIA's filings the right way](https://fireflyai.xyz/guides/sec-form-4-insider-trades-api.html)

## Data sources and attribution

SEC EDGAR, US Treasury, CFTC, FRED, the Federal Reserve Bank of New York, BLS and the World Bank, among others. Responses from providers that ask for a notice include an `attribution` field.

- This product uses the FRED® API but is not endorsed or certified by the Federal Reserve Bank of St. Louis.
- U.S. Commodity Futures Trading Commission, Commitments of Traders reports.

## About this repository

This repository holds the documentation and connection examples for the hosted Firefly server. The server itself runs at <https://fireflyai.xyz>; there is nothing to build or deploy. It is also listed in the official MCP registry as `xyz.fireflyai/firefly`.

Questions or problems: open an issue here.

## Other tools by Firefly (Apify Store)

Small data tools that run on Apify, no proxies needed:

- [Website Contact Scraper](https://apify.com/fireflyai/website-contact-scraper) — emails, phones and social links from a list of websites
- [ATS Jobs Scraper](https://apify.com/fireflyai/ats-jobs-scraper) — jobs from Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee
- [Remote Jobs Scraper](https://apify.com/fireflyai/remote-jobs-aggregator) — six remote job boards merged and de-duplicated
- [Startup Funding Leads from SEC Form D](https://apify.com/fireflyai/startup-funding-leads-sec-form-d) — new private fundraises as sales leads
- [Bulk Domain Availability Checker](https://apify.com/fireflyai/bulk-domain-availability-checker) — RDAP + DNS check for many domains
