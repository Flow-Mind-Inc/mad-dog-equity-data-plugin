---
name: equity-research
description: Research a listed company with Mad Dog Equity Data — financial statements, what the company wrote in its filings, what management said on an earnings call, analyst estimates, prices and valuation inputs. Use when the user asks about a specific stock's numbers, filings, earnings call or analyst views.
---

# Equity research with Mad Dog Equity Data

The `mad-dog-equity-data` MCP server returns data with its source. Cite that source in the answer.

## Pick the tool

| The user wants | Tool |
|---|---|
| What the company is, sector, market cap, currency | `get_fundamental_profile` |
| Revenue, profit, cash flow over years or quarters | `get_financial_statements` |
| Revenue by segment or region | `get_revenue_segments` |
| A figure the company tagged in its filings (e.g. remaining performance obligations) | `query_filing_facts` |
| What a 10-K / 10-Q / 8-K / 20-F says (risk factors, a note) | `get_sec_filings`, then `read_filing_text` |
| What management said on an earnings call | `list_documents` (kind `earnings_call`), then `read_filing_text` |
| Analyst price targets and consensus | `get_analyst_estimates` |
| Price history, indicators, unusual moves | `get_price_analysis`, `detect_market_events` |
| A ratio not in the statements | `compute_custom_metric` |
| Inputs for a DCF | `get_valuation_inputs` |
| How much of the plan is used | `get_mcp_usage`, `list_active_data_passes`, `estimate_data_cost` |

## Rules

- Tickers use the exchange suffix outside the US: `0700.HK`, `600519.SS`, `7203.T`, `SAP.DE`.
- Quote filings and calls verbatim from `read_filing_text`; do not paraphrase inside quotation marks.
- Keep the currency and fiscal period the tool returns. Do not convert or relabel them.
- When a tool says data is absent or still being prepared, say so. Do not fill the gap from memory.
- Opening a new stock uses one Data Pass for 24 hours. Before a request that spans many stocks, call `estimate_data_cost` and tell the user the cost.
- Nothing returned is investment advice; do not present it as such.
