# Security Policy

## Reporting a vulnerability

If you believe you have found a security issue in the SignalForge MCP server (`https://signalforgeapps.com/mcp`) or on `https://signalforgeapps.com`, please report it privately by email to:

**[support@signalforgeapps.com](mailto:support@signalforgeapps.com)**

Please include:

- a description of the issue and its potential impact
- the affected URL or tool name
- steps to reproduce, if available
- any relevant request or response details, with secrets removed

Please do **not** open a public GitHub issue for security reports, and please do not include API tokens, passwords or other credentials in your report.

## Scope

In scope:

- the remote MCP endpoint `https://signalforgeapps.com/mcp`
- the public server card `https://signalforgeapps.com/.well-known/mcp/server-card.json`
- the SignalForge website `https://signalforgeapps.com`

Out of scope:

- vulnerabilities in third-party services, MCP clients or websites that you audit with the tools
- denial-of-service or volumetric testing
- social engineering

Please test only against your own accounts and data, and avoid accessing, modifying or deleting data that is not yours.

## API tokens

Tool calls use your own Apify API token, sent in the `Authorization` or `X-Apify-Token` header. Keep your token private, never commit it to a repository, and rotate it in [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations) if you think it has been exposed.
