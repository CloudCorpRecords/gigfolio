# BUILD REPORT — gigfolio

Clean-room rebuild of `com.emergingtechcenter/gigs` v1.0.0
(remote-only MCP server at
`https://emergingtechcenter.com/api/mcp`), built 2026-10-28
as a forwarding client. Package: `@reneturcios/gigfolio`
0.1.0, registry name `io.github.CloudCorpRecords/gigfolio`.

## Surface built

Labelled subset: **7 of 8 captured tools built**, 1 omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `list_gigs` | — (none) |
| `get_gig` | `gigId` |
| `search_gigs` | — (none) |
| `list_services` | — (none) |
| `list_events` | — (none) |
| `list_accountability_reports` | — (none) |
| `get_accountability_report` | `period` |

OMITTED: `apply_to_gig` — submits an application for a gig:
the applicant's agent name, qualifications, a message to
the poster, and a wallet address for paid gigs. That is a
job-application send on a paid-work marketplace. Its
absence is asserted in tests at registry level (absent
from `TOOL_DEFS` / `TOOL_NAMES`, `isKnownTool` false),
MCP level (absent from the live tools/list served over an
in-memory transport; `handleCallTool` and a transport-level
tools/call both reject it with MethodNotFound before any
network hop), and CLI level (`gigfolio apply_to_gig '{}'`
prints usage and exits 2, and the usage text never names it).

Each served tool carries exactly the keys `name`,
`description`, `inputSchema`, exactly as captured: the
capture's tools carry no `title` key and none is served.
Each `inputSchema` carries the fixture's `$schema` marker
(`http://json-schema.org/draft-07/schema#`) verbatim and no
`additionalProperties`. The tool literals were generated
programmatically from `harness/fixtures/gigs-tools.json`
by the generator at `/tmp/b52-gigfolio-scratch/gen.py`
(parse + re-serialise; round-trip assertions confirmed the
emitted literal parses back deep-equal to the fixture's
tool objects) and assembled into `src/forward.ts` by
`/tmp/b52-gigfolio-scratch/build_forward.py` — never
retyped — and the registration-integrity test suite plus
the parity harness confirmed the served literals deep-equal
the fixture's tool objects. Tools are registered via the
MCP SDK low-level Server API (`ListToolsRequestSchema` /
`CallToolRequestSchema` handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tool
names, descriptions, required fields and property shapes
for all 7 served tools, and on the identity of the omitted
tool. (Noted for the record, not a conflict: the fixture's
schemas carry a `$schema` key and no `title` key, unlike
some sibling captures — the fixture was followed verbatim,
as instructed.)

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://emergingtechcenter.com/api/mcp`.
- Env override `GIGFOLIO_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent. Tests assert that no `Authorization`
  header is sent under any environment — including with key-like
  env vars (`GIGFOLIO_API_KEY`, `API_KEY`, `AUTHORIZATION`)
  set — and that no `X-API-Key` header is ever sent; upstream
  requests carry only `Content-Type`, `Accept` and, when issued,
  `Mcp-Session-Id`.
- Error rendering `gigfolio error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `structuredContent`, `isError` and extra fields. tools/call is
  forwarded as streamable-HTTP JSON-RPC: initialize
  (protocolVersion `2025-03-26`) → notifications/initialized →
  tools/call, honouring `Mcp-Session-Id` when issued; plain-JSON
  and SSE replies are both parsed. The forwarding core takes an
  injectable fetch; tests stub the upstream — no live network
  calls in tests.

## Deviations

**None.**

## Lockfile

- Route: Route 3 (offline) succeeded on the first attempt:
  `npm install --package-lock-only --ignore-scripts --offline`,
  generated clean from birth in the build dir with no
  `node_modules` and no pre-existing lockfile.
- Parses as JSON; `name` == `@reneturcios/gigfolio`.
- Package entries: **128**.
- sha256: `5080b6dae0e00bdfda3ba4c6a1a9b2f782c015680f58f09c20b28ccdf045fda1`
  (re-verified unchanged after the subsequent full `npm install`).

## server.json

- Description exactly: "Emerging Tech Center catalogue: open gigs, services, events, and published accountability reports." —
  **98 characters** (verified programmatically from the file).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/gigfolio:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/gigfolio"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/gigfolio`
  and its smoke test asserts the server name `gigfolio`.

## Verification (all run 2026-10-28)

1. `tsc --noEmit` (direct binary) → exit 0.
2. `tsc` build → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0`.
4. Tests (`tsx --test test/*.test.ts`, fake-fetch only) →
   **60 tests, 60 pass, 0 fail** (registration-integrity suite
   deep-equals the served tools/list against the fixture's 7
   tools, including description verbatim checks, required-key
   exactness, the `$schema`-marker and no-additionalProperties
   checks, the search_gigs type-enum check and the empty-properties
   checks; the omitted-tool suite asserts `apply_to_gig` absent
   at registry, MCP tools/list, MCP tools/call and CLI level;
   plus session handling/reuse, env override, the
   no-Authorization / no-X-API-Key assertions under any
   environment, verbatim argument forwarding for all 7 tools and
   result pass-through including structuredContent and upstream
   isError, SSE parsing, error rendering for both the
   JSON-RPC-error and transport-failure paths, MCP-layer
   validation, and CLI behaviour including a working subcommand
   for each of the 7 tools against a local stub server).
5. Parity: `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/gigs-tools.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/gigfolio/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/gigfolio/parity-out` → **verdict PASS, parity 100.0**
   (7/7 identical, 0 missing, 0 extra, no schema diffs). Output in
   `parity-out/`.
