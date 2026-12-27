<p align="center">
  <img src="https://signalforgeapps.com/assets/favicon-512.png" alt="SignalForge logo" width="96" height="96">
</p>

<h1 align="center">SignalForge MCP Server</h1>

<p align="center">
  Remote <a href="https://modelcontextprotocol.io/">Model Context Protocol (MCP)</a> server for web, accessibility, email DNS, EU tender and tech job audits.<br>
  <a href="https://signalforgeapps.com">signalforgeapps.com</a> · <a href="https://signalforgeapps.com/mcp/">MCP docs</a> · <a href="https://x.com/signalforge_io">@signalforge_io</a>
</p>

This repository contains public documentation and client configuration examples for the **SignalForge remote MCP server**. The server itself is hosted by SignalForge; there is nothing to install or run locally. Point any Streamable HTTP MCP client at the endpoint below.

| | |
| --- | --- |
| **Endpoint** | `https://signalforgeapps.com/mcp` |
| **Transport** | Streamable HTTP (JSON-RPC 2.0) |
| **Protocol versions** | `2025-06-18`, `2025-03-26`, `2024-11-05` |
| **Authentication** | Your own Apify API token, sent as `Authorization: Bearer <YOUR_APIFY_TOKEN>` (or `X-Apify-Token: <YOUR_APIFY_TOKEN>`) on `tools/call` |
| **Discovery** | `initialize`, `ping` and `tools/list` need no authentication |
| **Server card** | [`https://signalforgeapps.com/.well-known/mcp/server-card.json`](https://signalforgeapps.com/.well-known/mcp/server-card.json) |
| **Registry name** | `com.signalforgeapps/signalforge-mcp` |
| **Tools** | 5, all read-only |

## Contents

- [Quick start](#quick-start)
- [Authentication and pricing](#authentication-and-pricing)
- [Tools](#tools)
- [Tool reference](#tool-reference)
- [Example requests](#example-requests)
- [Glama listing](#glama-listing)
- [Links](#links)
- [Support](#support)

## Quick start

Replace `YOUR_APIFY_TOKEN` with your Apify API token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations). Never commit a real token.

### Cursor

Add to `.cursor/mcp.json` in a project, or to `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "signalforge": {
      "url": "https://signalforgeapps.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Claude Desktop

Claude Desktop connects to remote MCP servers through custom connectors:

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Enter the URL `https://signalforgeapps.com/mcp`.
3. Under **Sign-in method**, choose **API key**, paste your Apify API token, and set **Send as** to **Authorization: Bearer**.
4. Click **Add**, then enable the connector in a chat.

For local setups that use `claude_desktop_config.json` (stdio only), bridge to the remote endpoint with [`mcp-remote`](https://github.com/geelen/mcp-remote):

```json
{
  "mcpServers": {
    "signalforge": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://signalforgeapps.com/mcp",
        "--header",
        "Authorization:${SIGNALFORGE_AUTH}"
      ],
      "env": {
        "SIGNALFORGE_AUTH": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Claude Code users can register the server directly:

```bash
claude mcp add --transport http signalforge \
  https://signalforgeapps.com/mcp \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "signalforge": {
      "serverUrl": "https://signalforgeapps.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Generic Streamable HTTP clients

Any MCP client that supports remote Streamable HTTP servers can connect with:

| Setting | Value |
| --- | --- |
| URL | `https://signalforgeapps.com/mcp` |
| Transport | Streamable HTTP |
| Header | `Authorization: Bearer YOUR_APIFY_TOKEN` (alternative: `X-Apify-Token: YOUR_APIFY_TOKEN`) |

Clients that only support local stdio servers can use the `mcp-remote` bridge shown above.

## Authentication and pricing

- Connecting and listing tools is free and requires no token.
- Each `tools/call` runs on Apify with **your own** Apify API token and is billed pay-per-event to your Apify account. Apify includes free monthly credit, so you can test right away. SignalForge adds no subscription or markup for connecting to this MCP server.
- Treat your Apify token like a password. SignalForge states that tokens are never logged or stored; see the [MCP docs](https://signalforgeapps.com/mcp/) for details.

## Tools

All five tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true`. Every input schema sets `additionalProperties: false`, so unknown parameters are rejected.

| Tool | Title | Required parameters | What it returns |
| --- | --- | --- | --- |
| `llms_txt_audit` | AI Readiness (GEO) Auditor & llms.txt Generator | `urls` | 0–100 GEO score, 16 AI crawler `robots.txt` checks, Schema.org JSON-LD checks, and an optional ready-to-deploy `llms.txt` |
| `wcag_accessibility_audit` | First-Pass Accessibility Checker | `urls` | 0–100 accessibility score, A+ to F grade, severity counts, WCAG criteria, sample CSS selectors, and fix instructions |
| `email_deliverability_grade` | Email Deliverability & DNS Auth Grader | `domains` | 0–100 score, letter grade, SPF, DKIM, DMARC, MX, BIMI, MTA-STS and TLS-RPT checks, and remediation steps |
| `eu_ted_tenders_search` | EU Public Procurement Tenders Search (TED Europa v3) | none | Deduplicated, normalized EU tender notices with buyer, CPV codes, publication date, deadline, estimated value, and official TED/PDF links |
| `comeet_tech_jobs_search` | Multi-ATS Tech Career Boards Jobs Search | none | Structured open tech jobs from public Greenhouse, Lever, Ashby, SmartRecruiters and Comeet career boards, or curated tech company presets |

## Tool reference

### `llms_txt_audit` — AI Readiness (GEO) Auditor & llms.txt Generator

Audit one or more websites or domains for AI search readiness (0-100 GEO score, 16 AI crawler robots.txt checks, Schema.org JSON-LD checks) and optionally auto-generate a ready-to-deploy llms.txt file. Powered by SignalForge on Apify.

| Parameter | Type | Required | Default | Constraints | Description |
| --- | --- | --- | --- | --- | --- |
| `urls` | array of strings | yes | — | minItems 1 | List of websites or domains to audit (e.g. ['https://signalforgeapps.com']). |
| `generateLlmsTxt` | boolean | no | `true` | — | Crawl the site's sitemap and key pages to automatically generate a ready-to-deploy llms.txt file. |
| `maxPagesForGeneration` | integer | no | `12` | 3–40 | Maximum number of high-value pages to inspect per domain when generating llms.txt. |
| `includeRawLlmsTxt` | boolean | no | `false` | — | Include the raw text of the website's existing /llms.txt (truncated to 50 KB) in the output. |
| `requestTimeoutMs` | integer | no | `12000` | 3000–30000 | Per-request HTTP timeout in milliseconds. |
| `maxConcurrency` | integer | no | `5` | 1–15 | Number of domains to audit in parallel. |

### `wcag_accessibility_audit` — First-Pass Accessibility Checker

Run a paid automated first-pass accessibility audit covering a subset of WCAG 2.2 criteria on public URLs without a headless browser. This is not a full conformance audit; manual testing is still needed. Returns a 0-100 accessibility score, A+ to F grade, severity counts, WCAG criteria, sample CSS selectors, and fix instructions.

| Parameter | Type | Required | Default | Constraints | Description |
| --- | --- | --- | --- | --- | --- |
| `urls` | array of strings | yes | — | minItems 1 | List of public website URLs or domains to audit (e.g. ['https://signalforgeapps.com']). |
| `maxSampleSelectorsPerIssue` | integer | no | `5` | 1–20 | Maximum number of sample offending CSS selectors to include per issue type. |
| `requestTimeoutMs` | integer | no | `12000` | 3000–30000 | Per-URL HTTP timeout in milliseconds. |
| `maxConcurrency` | integer | no | `8` | 1–20 | Number of URLs to audit in parallel. |

Automated checks are a first pass. Pair them with manual testing and assistive-technology review before making accessibility conformance claims. SignalForge also offers [paid audits and monitoring for agencies](https://signalforgeapps.com/agencies/).

### `email_deliverability_grade` — Email Deliverability & DNS Auth Grader

Grade domains for email deliverability and DNS authentication: SPF, DKIM (14+ common selectors plus custom selectors), DMARC, MX, BIMI, MTA-STS, and TLS-RPT, with a 0-100 score, letter grade, and remediation steps.

| Parameter | Type | Required | Default | Constraints | Description |
| --- | --- | --- | --- | --- | --- |
| `domains` | array of strings | yes | — | minItems 1 | List of domains or website URLs to grade (e.g. ['signalforgeapps.com']). |
| `customDkimSelectors` | array of strings | no | `[]` | — | Extra DKIM selectors to probe in addition to the 14 built-in common selectors. |
| `checkHttpsPolicies` | boolean | no | `true` | — | Fetch https://mta-sts.<domain>/.well-known/mta-sts.txt and validate BIMI SVG logo URLs via HTTPS. |
| `requestTimeoutMs` | integer | no | `8000` | 2000–20000 | Per-check timeout in milliseconds. |
| `maxConcurrency` | integer | no | `10` | 1–30 | Number of domains to grade in parallel. |

### `eu_ted_tenders_search` — EU Public Procurement Tenders Search (TED Europa v3)

Query the official TED Europa Search API v3 for EU public procurement tenders and contract notices. Returns deduplicated, normalized JSON with buyer, CPV codes, publication date, deadline, estimated value, and official TED/PDF links.

| Parameter | Type | Required | Default | Constraints | Description |
| --- | --- | --- | --- | --- | --- |
| `countryCodes` | array of strings | no | — | — | Filter by 3-letter EU/EEA country codes (e.g. ['DEU', 'FRA', 'NLD']). Leave empty for all EU countries. |
| `cpvCodes` | array of strings | no | — | — | Common Procurement Vocabulary codes (e.g. ['72*'] for IT/software services, ['45*'] for construction). |
| `keywords` | string | no | — | — | Optional keyword search inside notice text (e.g. 'cloud' or 'cybersecurity'). |
| `publicationDateFrom` | string | no | last 30 days | YYYY-MM-DD | Minimum publication date in YYYY-MM-DD format. Defaults to last 30 days if omitted. |
| `publicationDateTo` | string | no | — | YYYY-MM-DD | Optional maximum publication date in YYYY-MM-DD format. |
| `noticeType` | string | no | `""` | `""`, `cn-standard`, `can-standard`, `pin-only`, `cn-social` | Optional TED notice type filter ('cn-standard' for active Contract Notices, 'can-standard' for Contract Award Notices). |
| `customQuery` | string | no | — | — | Optional raw TED Europa v3 expert query (overrides structured filters above when provided). |
| `preferredLanguage` | string | no | `eng` | ISO 639-2 | 3-letter ISO 639-2 language code for notice titles (default: 'eng'). |
| `maxResults` | integer | no | `10` | 1–1000 | Maximum number of tender notices to return (default 10 for compact MCP responses, up to 1000). |

### `comeet_tech_jobs_search` — Multi-ATS Tech Career Boards Jobs Search

Fetch structured open tech job postings from public Greenhouse, Lever, Ashby, SmartRecruiters, and Comeet career boards or built-in curated tech company presets, with filtering by keyword, department, country, and workplace type.

| Parameter | Type | Required | Default | Constraints | Description |
| --- | --- | --- | --- | --- | --- |
| `companyUrls` | array of strings | no | — | — | List of public career board URLs (Greenhouse, Lever, Ashby, SmartRecruiters, Comeet). Leave empty to use built-in curated tech company presets. |
| `useCuratedPresets` | boolean | no | `false` | — | When enabled (or when companyUrls is empty), fetches open roles from curated tech companies across Greenhouse, Lever, Ashby, SmartRecruiters, and Comeet. |
| `keyword` | string | no | — | — | Case-insensitive substring filter matched against job title and department (e.g. 'Engineer', 'Security'). |
| `department` | string | no | — | — | Case-insensitive substring filter matched against department name (e.g. 'R&D', 'Engineering'). |
| `country` | string | no | — | — | Filter by 2-letter ISO country code or location text (e.g. 'IL', 'US', 'GB'). |
| `workplaceType` | string | no | `all` | `all`, `remote`, `hybrid`, `onsite` | Filter jobs by remote, hybrid, or on-site workplace policy. |
| `maxJobsPerCompany` | integer | no | `10` | 1–500 | Maximum number of matching job postings to return per company board. |
| `maxTotalJobs` | integer | no | `10` | 1–5000 | Global cap on total job postings returned (default 10 for compact MCP responses). |
| `requestTimeoutMs` | integer | no | `15000` | 3000–30000 | Per-board HTTP request timeout in milliseconds. |
| `maxConcurrency` | integer | no | `5` | 1–15 | Number of company career boards to fetch in parallel. |

## Example requests

List the tools (no token needed):

```bash
curl -sS https://signalforgeapps.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Call a tool (uses your Apify token and may incur Apify usage charges):

```bash
curl -sS https://signalforgeapps.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "email_deliverability_grade",
      "arguments": { "domains": ["signalforgeapps.com"] }
    }
  }'
```

Example prompts:

- "Audit https://signalforgeapps.com for AI search readiness and check which AI crawlers are allowed."
- "Run a first-pass accessibility audit on https://signalforgeapps.com and summarize the top fixes."
- "Grade email deliverability and DNS authentication for signalforgeapps.com."
- "Find 5 recent EU IT software tenders (CPV 72*) in Germany published this month."
- "Search curated Multi-ATS tech job boards for remote Security Engineer openings."

## Glama listing

SignalForge is listed as a connector on [Glama](https://glama.ai/mcp/connectors/com.signalforgeapps/signalforge-mcp), an independent MCP directory. On the listing you can:

- browse the server's tools and check its quality score
- test the server online using [MCP Inspector](https://glama.ai/mcp/inspector)

[![Glama score badge for SignalForge Web & API Auditing Tools](https://glama.ai/mcp/connectors/com.signalforgeapps/signalforge-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.signalforgeapps/signalforge-mcp)

## Links

- [SignalForge](https://signalforgeapps.com) — official website
- [SignalForge MCP Server docs](https://signalforgeapps.com/mcp/) — setup, tools and pricing
- [Free Multi-Signal Audit](https://signalforgeapps.com/report/) — run a free audit in the browser
- [Bulk audits for agencies](https://signalforgeapps.com/agencies/)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/?search=com.signalforgeapps%2Fsignalforge-mcp)
- Registry manifest: [`server.json`](./server.json)

- [5-Domain Agency Portfolio Checker](https://signalforgeapps.com/tools/portfolio-checker/) — Audit up to 5 domains at once across WCAG 2.2, DMARC/SPF, and llms.txt.
- [ADA/EAA Risk & Agency Retainer ROI Calculator](https://signalforgeapps.com/tools/ada-eaa-risk-calculator/) — Estimate accessibility risk exposure and agency retainer pricing.
- [2026 Shopify 300-Store Technical Benchmark](https://signalforgeapps.com/research/shopify-300-store-benchmark-2026/) — Live benchmark of 300 Shopify stores across WCAG 2.2, DMARC, and GEO/llms.txt.

## Support

Questions, bug reports or feedback: [support@signalforgeapps.com](mailto:support@signalforgeapps.com)

Security reports: see [SECURITY.md](./SECURITY.md).

## License

The documentation and configuration examples in this repository are released under the [MIT License](./LICENSE).
