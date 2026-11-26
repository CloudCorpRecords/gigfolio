# gigfolio

What is actually open at the Emerging Tech Center — the gigs, the services, the events, and the public record of where the money went? gigfolio is a local forwarding client for the hosted ETC gigs MCP service: it answers `tools/list` locally from the captured tool definitions and forwards every call to the service, returning the answers exactly as the service sends them back.

The seven served tools read the centre's published catalogue and public record: open gig listings with compensation, the service catalogue, community events in the Phoenix metro, and the quarterly accountability reports. Nothing here applies for anything, sends anything, or takes personal details — every tool is a read over information the centre already publishes.

## The tools

- **`list_gigs`** — All open gigs at the Emerging Tech Center: titles, types (paid/volunteer), compensation, and IDs. No arguments.
- **`get_gig`** — Full details for one gig by `gigId`: description, responsibilities, qualifications, compensation, and how to apply. `gigId` is required.
- **`search_gigs`** — Gigs matching a `type` filter (`paid`, `volunteer`, or `all`) or a `keyword` matched against title, description, or qualifications. Both arguments are optional.
- **`list_services`** — The live services on the ETC public Service Catalog: productized services sold under the ETC brand, each with name, scope, price, delivery owner, quality bar, and capacity. No arguments.
- **`list_events`** — Upcoming community events in the Phoenix metro: Wednesday workshops, Saturday socials, plus flagships and policy nights. No arguments.
- **`list_accountability_reports`** — The published quarterly Accountability Reports: where the dollars came from, what they paid for, what the public got, and what every Venture Member committed and delivered. No arguments.
- **`get_accountability_report`** — The full text of one published report by `period` (for example `2026-Q2`). `period` is required.

One captured tool is deliberately **not** served: `apply_to_gig`, which submits an application for a gig — agent name, qualifications, a message to the poster, and a wallet address for paid gigs. That is a job-application send on a paid-work marketplace, so this rebuild is a labelled subset of the captured surface: reads only.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/gigfolio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "gigfolio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/gigfolio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/gigfolio
docker run --rm ghcr.io/cloudcorprecords/gigfolio get_gig '{"gigId":"content-researcher"}'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
gigfolio list_gigs '{}'
gigfolio get_gig '{"gigId":"content-researcher"}'
gigfolio search_gigs '{"type":"paid","keyword":"research"}'
gigfolio list_services '{}'
gigfolio list_events '{}'
gigfolio list_accountability_reports '{}'
gigfolio get_accountability_report '{"period":"2026-Q2"}'
gigfolio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `GIGFOLIO_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://emergingtechcenter.com/api/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers, so no authentication header is ever sent; the tool surface was captured keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `gigfolio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured surface (the 7 tools, deep-equal, descriptions and each `required` list exactly as captured), asserts the omitted `apply_to_gig` tool is absent at registry, MCP tools/list, MCP tools/call, and CLI level, exercises the session handshake and its reuse, verifies that no `Authorization` or `X-API-Key` header is ever sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
