<div align="center">

<h1>
<img src="https://raw.githubusercontent.com/ai-eastmoney/.github/main/profile/mx-logo.png" width="30" height="30" align="absmiddle" alt="">
 
EastmoneyMCP · Eastmoney Miaoxiang MCP
</h1>

[简体中文](./README.md) · **English**

**Query financial data, retrieve financial information, and screen instruments through natural language with your AI agent.**

🌐 [Official website](https://ai.eastmoney.com/skills) · 📘 [Configuration guide](./docs/mcp-install.md) · 🧩 [EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills)

</div>

Miaoxiang MCP connects agents to Eastmoney data services through the Model Context Protocol. It provides equity, fund, bond, index, macroeconomic, and industry data, together with announcement, research report, and news retrieval. This repository contains capability descriptions, examples, and connection guidance.

## 🚀 Connect with your agent

Send this request to an agent that supports MCP and can configure connections:

```text
Configure the Miaoxiang MCP Server according to:
https://mxapi.eastmoney.com/mxds/doc/mcp-install.md
Prefer curl to retrieve the document.
Do not expose the API key in terminal output, logs, or chat.
```

The agent can follow the guide to identify your client, configure the connection, and check tool availability. Some clients require a reload, restart, or manual trust confirmation.

To read the guide without configuring anything:

```bash
curl -fsSL https://mxapi.eastmoney.com/mxds/doc/mcp-install.md
```

### Connection details

| Setting | Value |
| --- | --- |
| Server name | `mx-ds-mcp` |
| Endpoint | `https://mxapi.eastmoney.com/mxds/mcp` |
| Transport | Streamable HTTP |
| Authentication header | `em_api_key` |
| API key acquisition | [Miaoxiang Skills website](https://ai.eastmoney.com/skills) |

The configuration guide covers Claude Code, WorkBuddy, Codex, OpenClaw (including Miaoxiang Claw), Cursor, Hermes Agent, Trae, and QClaw, with generic instructions for other clients. Follow your client's current documentation alongside the guide.

## 🔑 Get your API key

1. Sign in at the [Miaoxiang Skills website](https://ai.eastmoney.com/skills).
2. Click the key icon in the upper-right corner to open the API key dialog.
3. Click “复制” (Copy) and configure the key locally. The configuration process can read an existing `EM_API_KEY` environment variable.

![Miaoxiang API key guide; the key is redacted](./docs/images/em-api-key-guide.png)

Use the key only for local authentication configuration. Keep it out of public repositories, Issues, terminal logs, and chat. Where supported, use the client's documented environment-variable configuration mechanism.

## 📊 Financial capabilities

Use natural language to retrieve data for known instruments, screen candidates against specified criteria, or find financial news, research reports, and official disclosures.

| Capability | What you can retrieve | Example |
| --- | --- | --- |
| A-share data | Security profiles, quotes, technical indicators, financial statements, valuations, share capital and shareholders, ownership changes, equity incentives, and metrics such as alpha, beta, and the Sharpe ratio | Get Gree Electric's price changes and turnover rates over the last five trading days |
| Hong Kong and US equity data | Company profiles, market data, technical indicators, financial statements, valuations, earnings forecasts, share capital and shareholders, and events such as dividends | Get Apple's and Tesla's price changes and turnover rates over the last 10 trading days |
| Fund data | Fund profiles and issuance details, NAV and returns, performance rankings, dividends, fund units and holders, asset allocation, and holdings | Find the issue date and issuance fee rate of ICBC Shuangying Bond Fund A (010068) |
| Bond data | Issuance and redemption, quotes, valuation, duration, convexity, issuer financials, credit ratings, and convertible bond terms | Find the maturity and issue size of 23广东11 and 19黑龙江债01 |
| Index and sector data | Market data, technical indicators, valuations, and metrics aggregated from constituents for domestic indices and groups such as industry and thematic sectors | Get CSI 300 closing levels and price changes over the last 10 trading days |
| Comprehensive data | Futures, options, equities in Japan, South Korea, Taiwan, and Germany, issuer and unlisted-company data, wealth management products, FX, pension products, and interest rates | Look up Huawei Technologies' company profile or the USD/CNY exchange rate for the latest trading day |
| Macroeconomic and industry data | Global and Chinese macroeconomic indicators, regional data, industry activity, and supply-chain metrics such as GDP, CPI, aggregate financing, output, sales, inventories, operating rates, and prices | Get China's year-over-year CPI over the last 12 months or the latest polysilicon price and its one-year trend |
| Screening and ranking | Screen A-shares, Hong Kong and US stocks, delisted stocks, funds, ETFs, fund companies, fund managers, convertible bonds, domestic futures, sectors, and domestic indices | Screen power-sector ETFs with more than CNY 200 million in assets or convertible bonds priced below CNY 110 |
| News and research | Search financial news and research by instrument, industry, topic, and time. Find analyst ratings, price targets, earnings forecasts, and industry views | Find brokerage research on the semiconductor wafer industry published in the last month |
| Announcements and disclosures | Search disclosures by entity, event, and date. Coverage includes company, fund, bond, and exchange announcements, periodic reports, dividends, private placements, M&A, and regulatory filings | Find Gree Electric's latest dividend announcement |

**How to write a more precise request**

- **Data queries** · Specify the instrument or statistical coverage, metric, time range, and definition. Use the reporting period for financial statements and distinguish trading days from calendar days for market data.
- **Screening** · Specify the instrument type, filters, and sort order. Screen each instrument type separately. Public fund screening uses product-level criteria. ETF screening also supports market indicators. Fund manager screening covers current managers of public funds.
- **Search** · Specify the entity or topic, the event or information of interest, and the time window. Use research search for brokerage views and disclosure search for official filings.

These examples illustrate query formats. Data availability depends on service permissions, coverage, and update times.

## 🧰 Tools

Choose the tool that matches the task. Select a data tool by instrument type, use the screener to build a candidate list, use news and research search for analyst views, and use announcement search for official disclosures.

| Tool | When to use it | Batch limit per request |
| --- | --- | --- |
| `mx_ashare_finance_data` | A-share profiles, quotes and technical indicators, financials and valuations, share capital and shareholders, or company events | Up to 500 instruments |
| `mx_hk_finance_data` | Hong Kong equity quotes, financial statements, valuations, shareholders, IPOs, buybacks, and dividends | Up to 500 instruments |
| `mx_us_finance_data` | US equity quotes, financial statements, valuations, earnings forecasts, shareholders, IPOs, and dividends | Up to 500 instruments |
| `mx_fund_finance_data` | Fund issuance details, NAV and performance, fund units, asset allocation, and holdings | Up to 500 funds |
| `mx_bond_finance_data` | Bond issuance and redemption, quotes and valuation, duration, convexity, ratings, and conversion terms | Up to 500 bonds |
| `mx_index_block_finance_data` | Index or sector levels and returns, technical indicators, valuations, and metrics aggregated from constituents | Up to 500 indices or sectors |
| `mx_comprehensive_finance_data` | Futures, options, equities in Japan, South Korea, Taiwan, and Germany, issuers, unlisted companies, wealth management products, FX, pension products, and interest rates | Up to 500 instruments or entities |
| `mx_macro_data` | Economic data by region, industry, or statistical definition, such as CPI, aggregate financing, output, inventory, and industry prices | — |
| `mx_stocks_screener` | Filter or rank candidates, such as A-shares by valuation or ETFs by fund size | One instrument type per request |
| `mx_finance_search_news` | Financial news, brokerage reports, analyst ratings, price targets, and industry views | — |
| `mx_finance_search_notice` | Official company, fund, bond, and exchange announcements, including periodic reports, dividends, M&A, and regulatory disclosures | — |

### Request parameters

| Parameter | Type | Requirements |
| --- | --- | --- |
| `query` | String | Required. Usually a non-empty natural-language question specifying the subject, metric or event, and time range. Follow the returned help for subsequent MQL requests |
| `profile` | String | Optional and supported only by `mx_comprehensive_finance_data`. Defaults to `mx`. Set it explicitly to `MQL` for MQL requests |

For example, use `mx_ashare_finance_data` to retrieve the same FY2025 metrics for Kweichow Moutai and Wuliangye in one request.

```json
{"query":"查询贵州茅台和五粮液 2025 年年报的营业收入和归母净利润，统一以亿元列示"}
```

On your first MQL request, call `mx_comprehensive_finance_data` with the help query below. For later requests, keep `profile` set to `MQL` and serialize the JSON specified by the help response as the string value of `query`.

```json
{"profile":"MQL","query":"获取使用帮助"}
```

### Splitting requests and reading results

- **Batch queries** · Combine instruments or periods when the same tool and query definitions apply. Split requests when the batch limit is exceeded or the definitions differ. The 500-item batch rule applies to MX data queries.
- **Multiple tasks and instrument types** · If a request asks for A-share financial statements and related research, call the data and search tools separately. To screen both A-shares and Hong Kong stocks, submit two screening requests.
- **Responses** · The tool returns a JSON string containing `data` and `message`. Read both fields because `message` can report an error or indicate that the response contains only partial data.

Some clients display a server prefix before each tool name. Use the names listed in your client.

## 🧩 Use with Skills

[EastmoneySkills](https://github.com/ai-eastmoney/EastmoneySkills) provides diagnosis, research, and report workflows. Miaoxiang MCP supplies callable data and retrieval tools. Query directly through MCP or connect these tools to a workflow as specified by the selected skill.

Some research skills also require a separate MQL MCP, Choice SDK, or document-generation environment. Configuring `mx-ds-mcp` does not install all skills or configure all research dependencies.

## 💬 FAQ

**Do I need to download this repository?**

No. This repository provides documentation for a remote service. You do not need to deploy a server program from this repository locally.

**What if no tools appear after setup?**

Check Streamable HTTP support, saved configuration, and whether the client needs a reload or trust confirmation. Then check authentication and connectivity using the official guide.

**What if tools appear but queries fail?**

Check the key, data permissions, and request scope. Share client details, tool names, and redacted errors when reporting a problem; never include credentials.

## 🤝 Feedback

Use [Issues](https://github.com/ai-eastmoney/EastmoneyMCP/issues) for connection documentation issues and feedback. Include the client version, operating system, reproducible request, and redacted errors.

## 📄 Rights and usage

Copyright in this repository's contents belongs to Eastmoney. Installation and use are subject to applicable license and service terms. Copying, redistribution, or commercial use beyond those permissions requires prior authorization from Eastmoney.

Data and retrieved materials remain subject to source-provider permissions. Results assist information organization and research and do not constitute investment advice. Verify timestamps, sources, and calculation definitions before making decisions.
