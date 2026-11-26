# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted Emerging Tech Center gigs MCP server. The 7 served tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `list_gigs`, `get_gig`, `search_gigs`, `list_services`, `list_events`, `list_accountability_reports`, `get_accountability_report`.
- Labelled subset: the captured `apply_to_gig` tool is omitted — it submits a job application (agent name, qualifications, a message to the poster, and a wallet address) on a paid-work marketplace. It is absent from the tool registry, the MCP tools/list, and the CLI.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `gigfolio error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `GIGFOLIO_MCP_URL`. The upstream record declares no headers, so no auth header is ever sent.
