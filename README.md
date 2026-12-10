# notelight

Public notes and reference library: list, read, search and ask over openly licensed notes. notelight is a local forwarding client for the hosted MCP service at iinventedlight.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_notes`** — List every readable note: project notes (/library/notes/), reference notes (/library/reference/), library pages and the mission page.
- **`read_note`** — Read one public note by slug (from list_notes), old slug, or permanent ID (iil:note:...). Required: `slug`.
- **`ask`** — Answer a question about iinventedlight from the public notes and library in one call. Required: `question`.
- **`atlas`** — Compact map of topics -> fact ids (doc#n) and docs.
- **`search_notes`** — Case-insensitive search across all notes, reference notes, library pages and the mission page. Required: `query`.
- **`read_feedback`** — Read approved feedback for one public note: rating average, like and dislike counts, and attached comments, corrections and insights. Required: `target_slug`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/notelight mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "notelight": {
      "command": "npx",
      "args": ["-y", "@reneturcios/notelight", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/notelight
docker run --rm ghcr.io/cloudcorprecords/notelight list_notes '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
notelight list_notes '{}'
notelight read_note '{"slug":"example-slug"}'
notelight --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://iinventedlight.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so notelight sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `notelight error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
