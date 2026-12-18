# Mad Dog Equity Data

Source-cited equity data for Claude, from [Mad Dog Alpha](https://mdalpha.ai).

Ask Claude about a listed company and it reads the data with its source attached: financial statements over four fiscal years and eight quarters, what the company wrote in its 10-K, 10-Q, 8-K or 20-F, figures the company tagged in its filings, earnings call transcripts (prepared remarks and Q&A), analyst price targets and consensus, revenue segments, price history and valuation inputs.

Markets: the United States, Hong Kong, mainland China, Japan, Korea, Taiwan, Europe, Canada, Australia, Singapore and India. Use the exchange suffix outside the US, for example `0700.HK`, `600519.SS`, `7203.T` or `SAP.DE`.

## What the plugin contains

- **MCP server** `mad-dog-equity-data` at `https://api.mdalpha.ai/mcp` (remote, HTTP). It is the only destination the plugin sends data to. It receives the tool arguments you or Claude choose — ticker symbols and filing, section or keyword choices — and your Mad Dog Alpha account identity after you sign in.
- **Skill** `equity-research`: tells Claude which of the server's 15 tools answers which question, and to quote filings verbatim and keep the currency and fiscal period as returned.

The plugin runs no local code, hooks or scripts, and reads no files or credentials from your machine.

## Account and usage

On first use Claude asks you to sign in to a free Mad Dog Alpha account (OAuth). Usage is counted in Data Passes: one pass opens one stock to every tool for 24 hours. Plans and limits: https://app.mdalpha.ai/mcp

Nothing returned is investment advice.

## Example prompts

- What did analysts ask about cloud infrastructure in the Q&A of Oracle's latest earnings call?
- How does NVIDIA's latest 10-K describe its risk factors on export controls?
- Tencent (0700.HK) revenue and free cash flow over the last four fiscal years.
- Which analysts changed their price target on Tesla in the last 30 days?

## Support

- Privacy policy: https://mdalpha.ai/policy/privacy-policy
- Terms of service: https://mdalpha.ai/policy/terms-of-service
- Contact: support@mdalpha.ai
