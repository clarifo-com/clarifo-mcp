# Clarifo MCP server: financial filings for Claude, ChatGPT and Cursor

Clarifo is a **financial filings MCP server** for US and Nordic listed
companies. The remote Model Context Protocol server at
[`https://mcp.clarifo.com/mcp`](https://mcp.clarifo.com/mcp) lets Claude
(Claude Desktop, Claude.ai and Claude Code), ChatGPT, Cursor and other
MCP-compatible clients search **SEC filings** (10-K, 10-Q, 8-K) and
**Nordic annual reports and interim reports**, pull source-linked financial
data, compare and screen companies, and cite every figure to the filing
page it came from.

Coverage is **7,000+ listed companies** across **11 US and Nordic exchanges
and growth markets** in the United States, Finland, Sweden and Denmark.
Interactive clients sign in with **OAuth 2.1 + PKCE**. Full setup, plans
and the tool list are in the
[MCP documentation](https://www.clarifo.com/docs/mcp).

## Overview and key capabilities

- **SEC filings and Nordic reports.** Search 10-K, 10-Q and 8-K filings
  from SEC EDGAR, plus ESEF annual reports, interim reports and stock
  exchange releases from Nasdaq Helsinki, Stockholm and Copenhagen.
- **Source-linked financial data.** Income statement, balance sheet, cash
  flow and key figures over multiple years. Every read tool returns page
  ids that resolve to the source: a rendered report page for Nordic
  filings, an SEC EDGAR link for US filings.
- **Research in the chat.** Compare companies, screen the universe, read
  cited filing passages, and (in ChatGPT and Claude) open charts, Visual
  Story cards, the cited source page and the Clarifo panel.
- **Remote MCP server.** Streamable HTTP at `https://mcp.clarifo.com/mcp`.
  Hosted by Clarifo. Works as a Claude financial filings connector and as a
  ChatGPT or Cursor MCP server.
- **Your workspace, opt-in.** Company and filing data is read-only.
  Writing to your own account (documents, notes, edits, publishing,
  Automate, portfolio positions) stays off until you turn it on in Clarifo
  under Settings > Integrations, and happens only when you ask. Edits,
  publishing and new automations need your approval in the chat, and
  nothing is deleted for good.

## Data coverage

| | Coverage |
|---|---|
| Companies | 7,000+ listed companies |
| Markets | United States, Finland, Sweden and Denmark |
| US exchanges | NYSE, Nasdaq, Cboe BZX, Texas Stock Exchange, and US OTC filers that report to the SEC |
| Nordic exchanges | Nasdaq Helsinki, Nasdaq Stockholm and Nasdaq Copenhagen, plus their First North growth markets |
| US sources | SEC EDGAR: 10-K, 10-Q, 8-K; 20-F / 40-F data for foreign private issuers; DEF 14A, Form 4, 13F and 13D / 13G on the MCP server |
| Nordic sources | Annual reports (ESEF iXBRL), interim reports and stock exchange releases |
| History | Key figures for 10+ years for US companies and 5+ years for most Nordic companies |
| Citations | Every figure and quote links to the SEC filing or the Nordic report page |

First North growth-market companies do not file iXBRL/ESEF, so they have
filing text and pre-aggregated screening metrics, but no full financial
statements. Full statements exist for US issuers and for Helsinki,
Stockholm and Copenhagen main-list companies. See
[coverage](https://www.clarifo.com/docs/concepts/coverage) for markets,
document types and years.

## Endpoint and authentication

```text
https://mcp.clarifo.com/mcp
```

The server speaks Streamable HTTP. Interactive clients authenticate with
**OAuth 2.1 + PKCE** (`S256`): on first connection the client opens a
browser and you sign in with your Clarifo account.

MCP access requires a Clarifo plan. New accounts can start a **7-day
trial** on the sign-in screen; Stripe Checkout requires a card. Headless
integrations can send a Clarifo Data API key as a bearer token instead;
see the [MCP documentation](https://www.clarifo.com/docs/mcp).

## Quick setup

### Claude (web, Claude Desktop, mobile)

Clarifo is listed as a Claude financial filings connector in Anthropic's
Connectors Directory:

1. Open the Clarifo listing in the
   [Claude Connectors Directory](https://claude.ai/directory/connectors/clarifo)
   and click **Connect**.
2. Sign in with your Clarifo account when the OAuth window opens.

The connector is stored on your Claude account, so it works the same in
Claude Desktop (macOS, Windows), on Claude.ai and on mobile.

If the directory is turned off for your workspace, add it as a custom
connector: in Claude go to **Customize > Connectors**, click **+ Add >
Add custom connector**, name it `Clarifo` and paste
`https://mcp.clarifo.com/mcp`. On Team and Enterprise plans an owner adds it
under **Organization settings > Connectors**, and members then click
**Connect**.

### Claude Code

Install the plugin to get the connection, agents and skills together:

```text
/plugin install clarifo --marketplace clarifo-com/clarifo-mcp
```

Or add only the MCP server:

```bash
claude mcp add --transport http --scope user clarifo https://mcp.clarifo.com/mcp
```

Then run `/mcp` inside Claude Code and choose Clarifo to sign in.

### ChatGPT

Add the Clarifo app from the
[ChatGPT apps directory](https://chatgpt.com/plugins/plugin_asdk_app_6a620fee8fb081918a53bd0341a34664).
Sign in with your Clarifo account when the OAuth window opens. Charts,
source pages and the Clarifo panel open as views in the chat.

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "clarifo": {
      "url": "https://mcp.clarifo.com/mcp"
    }
  }
}
```

Cursor opens the Clarifo OAuth sign-in on first use. See
[integrations/cursor](integrations/cursor/) for a project rule that tells
the agent how to cite Clarifo figures.

### Other MCP clients

Any MCP client that supports Streamable HTTP and OAuth can connect to
`https://mcp.clarifo.com/mcp`. After the first request, complete the
OAuth 2.1 + PKCE sign-in in the browser. Client differences (views, tool
count, API keys) are listed in [docs/tools/clients.md](docs/tools/clients.md).

### Claude Desktop config file (optional)

`claude_desktop_config.json` only starts local servers, so the connector
above is the recommended way. If you manage Claude Desktop through the
config file, the [`mcp-remote`](https://github.com/geelen/mcp-remote) bridge
(Node.js 18+) connects it to the hosted server:

```json
{
  "mcpServers": {
    "clarifo": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.clarifo.com/mcp"]
    }
  }
}
```

The file is at `~/Library/Application Support/Claude/claude_desktop_config.json`
on macOS and `%APPDATA%\Claude\claude_desktop_config.json` on Windows. Restart
Claude Desktop after editing it; the first request opens the OAuth sign-in in
your browser.

## Tools

The assistant chooses the tool from your question. Clarifo has around 55
tools. Names below match the production MCP schema grouped in
[`scripts/tools_reference/categories.json`](scripts/tools_reference/categories.json).
Parameters and behaviour are in the
[tools reference](docs/tools/) and the
[MCP documentation](https://www.clarifo.com/docs/mcp).

| Area | Tools |
|---|---|
| Company lookup and research | `get_company_snapshot`, `research_company`, `resolve_entities`, `discover_companies`, `get_sector_peer_set`, `dd_quickscan`, `get_company_profile` |
| Filings and cited sources | `search_filings`, `search_filing_content`, `get_filing_snapshot`, `fetch_edgar_filing_on_demand`, `document_summary`, `reporting_change` |
| Financials | `get_company_financials`, `get_financial_statement`, `compare_companies`, `get_revenue_geography`, `get_segment_financials`, `screen_segments` |
| Screening | `screen_companies`, `screen_companies_multi`, `screen_quality_growers`, `screen_metric_trend` |
| Trends, forecasts, valuation and prices | `detect_inflection_points`, `forecast_financials`, `value_company`, `get_valuation_history`, `get_industry_valuation_benchmark`, `get_stock_price` |
| US ownership, insiders, governance and events | `ownership`, `insider_activity`, `governance`, `company_events` |
| Reporting standards and intelligence | `answer_reporting_standards`, `intelligence` |
| CEO Barometer | `get_ceo_barometer`, `score_ceo_sentiment_for_company` |
| Charts, cards and views | `render_chart`, `generate_visual_cards`, `get_visual_cards_guide`, `open_in_clarifo` |
| Your workspace (read) | `list_workspace_items`, `get_workspace_item`, `portfolios`, `notes`, `automations` |
| Your workspace (write, opt-in) | `save_to_workspace`, `save_note`, `preview_document_update`, `apply_document_update`, `create_automation_draft`, `activate_automation`, `update_automation`, `move_to_trash`, `restore_from_trash` |

US segment tools (`get_segment_financials`, `screen_segments`) and the US
ownership, insider, governance and 8-K event tools apply to US issuers.
Four AI-narrated capabilities are Pro-only: `document_summary`,
`answer_reporting_standards`, the narrated brief of `intelligence`, and
`score_ceo_sentiment_for_company`. Plans and limits are in the
[MCP documentation](https://www.clarifo.com/docs/mcp).

## Example prompts

US SEC filings:

- "Summarize the AI risk factors in Microsoft's latest 10-K and compare them to Alphabet's."
- "What changed in NVIDIA's 10-K risk factors versus the previous annual report?"
- "Compare NVIDIA and AMD data-center segment revenue and gross margin across the last four quarters."
- "Review Apple's latest 10-Q: revenue, operating margin and cash flow versus the same quarter last year, with citations."
- "List recent 8-K events for Salesforce and quote the material items."

Nordic annual reports and interim reports:

- "Get Nokia Q1 2026 revenue from the interim report and compare it to Ericsson for the same quarter."
- "How do Nordic industrial companies apply IFRS 16 to leases in their latest annual reports?"
- "Compare Kone and Atlas Copco on operating margin over the last three fiscal years, with a citation for every figure."
- "Find Kesko's latest annual report and quote the IFRS 16 lease policy note, with the page."

More recipes, with the tools that run and the pitfalls, are in the
[Cookbook](cookbook/).

## Developer Hub

| | |
|---|---|
| [**Cookbook**](cookbook/) | Recipes with prompts, tool flows and pitfalls: earnings reviews, peer comparisons, risk-factor changes, IFRS policies, pre-DD scans, monitoring, screening. |
| [**Tools reference**](docs/tools/) | Every tool with parameters and behaviour, generated weekly from the production MCP schema. [Client differences](docs/tools/clients.md). |
| [**Claude Code plugin**](plugins/clarifo/) | The MCP connection plus investment, financial-analysis, peer-benchmark and market-monitoring agents and three skills, in one install. |
| [**Integrations**](integrations/) | Templates for the Claude Agent SDK, OpenAI Agents SDK, LangGraph, Vercel AI SDK, Cursor and n8n. |
| [**Changelog**](CHANGELOG.md) | Service and repository versions. |
| [**llms.txt**](llms.txt) | Short index of this repository for AI crawlers and coding agents. |

Questions and ideas go to [Discussions](https://github.com/clarifo-com/clarifo-mcp/discussions).

## Support and security

- Questions, ideas and show-and-tell: [Discussions](https://github.com/clarifo-com/clarifo-mcp/discussions).
- Bugs in the examples or templates in this repository: [Issues](https://github.com/clarifo-com/clarifo-mcp/issues/new/choose).
- Data, account and service problems: [support@clarifo.com](mailto:support@clarifo.com).
- Security reports: see [SECURITY.md](SECURITY.md); never in a public issue.

## License

Code in this repository is MIT-licensed ([LICENSE](LICENSE)) and
documentation is CC BY 4.0 ([LICENSE-docs](LICENSE-docs)). The hosted Clarifo
service, the server source code (not published here), financial data
returned by the service and the Clarifo brand are not covered by either
license; see [NOTICE](NOTICE).

## Links

- Product: [https://www.clarifo.com](https://www.clarifo.com)
- MCP documentation: [https://www.clarifo.com/docs/mcp](https://www.clarifo.com/docs/mcp)
- Coverage: [https://www.clarifo.com/docs/concepts/coverage](https://www.clarifo.com/docs/concepts/coverage)
- Pricing: [https://www.clarifo.com/pricing](https://www.clarifo.com/pricing)
- Support: [support@clarifo.com](mailto:support@clarifo.com)
