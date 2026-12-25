# Prerender Buddy MCP

[![M8ven Score](https://m8ven.ai/badge/mcp/kopachlager-prerenderbuddy-mcp-1gu74q?v=d49341708786317c8c7b04ead9ec58d2)](https://m8ven.ai/mcp/kopachlager-prerenderbuddy-mcp-1gu74q?s=readme)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-kopachlager-prerenderbuddy-mcp-ad07fadd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-kopachlager-prerenderbuddy-mcp-ad07fadd)

The MCP companion to the Prerender Buddy AI visibility and crawler-readiness
platform. It checks what public crawlers can read and can optionally retrieve
evidence from a Prerender Buddy workspace, with optional confirmed article generation.

The server wraps the open-source
[`@prerenderbuddy/cli`](https://github.com/kopachlager/prerenderbuddy-cli).
The public audit tools do not run a browser, execute JavaScript, call the
Prerender Buddy API, or require an account. Starter, Growth and Pro users can optionally configure
an API key to add account-aware health, activity, visibility, recommendation,
and content-status tools.

Prefer a terminal or CI workflow? Use the
[`prerenderbuddy-cli`](https://github.com/kopachlager/prerenderbuddy-cli)
directly. See the
[Prerender Buddy tools overview](https://prerenderbuddy.com/developer-tools)
to compare the CLI, MCP server, Chrome extension, and managed service.

## Quick start

Run the stdio server:

```bash
npx --yes @prerenderbuddy/mcp
```

Generic MCP client configuration:

```json
{
  "mcpServers": {
    "prerenderbuddy": {
      "command": "npx",
      "args": ["--yes", "@prerenderbuddy/mcp"]
    }
  }
}
```

Restart the MCP client after changing its configuration.

To verify the connection, ask the client to list its MCP tools. You should see:

```text
check_crawler_readability
compare_http_responses
check_discovery_files
```

With `PRERENDER_BUDDY_API_KEY` configured, the server also lists:

```text
list_sites
get_site_overview
get_health_evidence
get_crawler_activity
get_ai_visibility
get_recommendations
get_content_status
```

## Grok Build

Grok Build can launch the local stdio server:

```bash
grok mcp add prerenderbuddy -- npx --yes @prerenderbuddy/mcp@0.4.0
```

Or install the official plugin, which already includes Claude-compatible manifests:

```bash
grok plugin marketplace add kopachlager/prerenderbuddy-plugins
grok plugin install prerenderbuddy --trust
```

Set `PRERENDER_BUDDY_API_KEY` in the process environment when workspace evidence is required. Unresolved placeholders such as `${PRERENDER_BUDDY_API_KEY}` are treated as absent.

## Streamable HTTP / Grok Bot

Grok Bot on grok.com, iOS, and Android cannot start a local `npx` process. It needs a public HTTPS MCP URL.

Run Streamable HTTP locally:

```bash
npx --yes @prerenderbuddy/mcp@0.4.0 --http --port 8787
```

Loopback HTTP (`127.0.0.1`) allows unauthenticated public diagnostic tools and still rate-limits requests. Binding a public interface (`--host 0.0.0.0` or a non-loopback `HOST`) requires a Bearer token:

- a valid, unrevoked eligible workspace API key (`pb_live_...` or `pb_test_...`), verified with the PB API before each authenticated request, which also enables workspace tools; or
- `MCP_HTTP_SHARED_TOKEN`, a connector token for public diagnostics only.

```bash
MCP_TRANSPORT=http HOST=0.0.0.0 PORT=8787 MCP_HTTP_REQUIRE_AUTH=true \
  npx --yes @prerenderbuddy/mcp@0.4.0
```

Health check: `GET /health`. MCP endpoint: `POST /mcp`. Authenticated `GET` and `DELETE` on `/mcp` return 405; this stateless JSON endpoint does not offer an SSE session stream.

Deploy the Dockerfile as a dedicated service with `MCP_TRANSPORT=http`,
`HOST=0.0.0.0`, and `MCP_HTTP_REQUIRE_AUTH=true`; retain the hosting platform's
`PORT`. `railway.json` configures the health check. Never set
`PRERENDER_BUDDY_API_KEY` on a shared HTTP service: HTTP tools use only the
request's workspace key, and never inherit the process key.

The default ingress cap is 120 MCP requests per minute per process, including
failed authentication. `MCP_HTTP_INGRESS_RATE_LIMIT_MAX` controls this cap.
Authenticated credentials additionally default to 30 requests per minute
(`MCP_HTTP_RATE_LIMIT_MAX`). Forwarded IP headers are not trusted. Rate-limit
storage is bounded; these limits are process-local, so use a shared gateway
limit before scaling to multiple replicas. API verification failures reject
access; revoked keys are not cached.

For Grok Bot, expose that URL over HTTPS, then:

1. Open [grok.com/connectors](https://grok.com/connectors).
2. New Connector → Custom.
3. Enter `https://your-host/mcp`.
4. Hosted Prerender Buddy uses OAuth Authorization Code with mandatory S256 PKCE. Self-hosted deployments may alternatively configure a Bearer token.

Temporary tunnels work for demos; Grok rejects `localhost`. Prefer Streamable HTTP JSON responses, which this server enables by default. Cloudflare quick tunnels do not support SSE.

Do not publish an open, unauthenticated URL-fetching endpoint. Hosted use needs HTTPS, rate limits, and a token.

## Optional workspace mode

Create a Developer API key on Starter, Growth or Pro in Prerender Buddy and grant only the evidence groups the
agent needs. Keep the key in the MCP process environment, never in a prompt or
repository file.

```json
{
  "mcpServers": {
    "prerenderbuddy": {
      "command": "npx",
      "args": ["--yes", "@prerenderbuddy/mcp"],
      "env": {
        "PRERENDER_BUDDY_API_KEY": "pb_live_replace_me"
      }
    }
  }
}
```

The default API origin is `https://api.prerenderbuddy.com`. Self-hosted or
staging development can override it with `PRERENDER_BUDDY_API_BASE_URL`.

Workspace tools require authentication and are scoped by the API to registered
sites within the plan allowance. Existing evidence tools remain read-only and
return bounded summaries. Article generation is a separate opt-in permission;
its task response includes the saved draft body. Full provider answers are not returned.

## Tools

### `check_crawler_readability`

Fetches one public page using a selected crawler user-agent and returns:

- HTTP status and final URL;
- title, description, canonical, headings, and readable-text counts;
- transparent JavaScript app-shell heuristics;
- evidence, severity, and restrained next steps.

### `compare_http_responses`

Compares a standard browser-style user-agent HTTP response with a selected
crawler user-agent HTTP response.

Both sides are ordinary HTTP responses. Neither executes JavaScript. A
difference is evidence to review, not proof of cloaking or a ranking problem.

### `check_discovery_files`

Checks conventional public `robots.txt`, `sitemap.xml`, and `llms.txt` URLs.
These files can help discovery and access, but they do not make application
content crawler-readable.

Supported crawler profiles:

- `googlebot`
- `bingbot`
- `gptbot`
- `claudebot`

### Workspace evidence tools

- `list_sites`: lists registered workspace sites and IDs.
- `get_site_overview`: summarizes setup, monitoring, activity, and visibility.
- `get_health_evidence`: returns health incidents, discovery-file evidence,
  reachability, and bounded proposed review drafts.
- `get_crawler_activity`: groups real crawler visits by platform and page.
- `get_ai_visibility`: summarizes platforms, cited domains, and competitors.
- `get_recommendations`: returns the latest evidence-grounded diagnosis.
- `get_content_status`: lists calendar and draft metadata without article bodies.

## Example prompts

```text
Check whether Googlebot receives meaningful HTML from https://example.com.
Compare the standard and GPTBot HTTP responses for https://example.com/pricing.
Check the discovery files for https://example.com.
List my Prerender Buddy sites, then summarize health and AI visibility for the selected site.
```

## Product boundary

In local stdio mode without an API key, this package provides one-time local diagnostics for public URLs. It:

- uses the same public URL-safety, redirect, timeout, and response-size controls
  as the CLI;
- returns machine-readable results through MCP;
- has no telemetry or authentication;
- makes network requests only to the public URL being checked.

Public audit mode does not provide:

- browser rendering or JavaScript execution;
- managed crawler routing;
- scheduled monitoring, history, or incidents;
- cache operations;
- DNS or proxy onboarding;
- private Prerender Buddy APIs or infrastructure.

Optional workspace mode calls only the documented authenticated Developer API.
It does not connect directly to databases, queues, billing internals, provider
credentials, or the render engine. The MCP package does not store or transmit
the API key anywhere except the Authorization header sent to the configured
Prerender Buddy API origin.

The managed service remains available at
[`prerenderbuddy.com`](https://prerenderbuddy.com) when testing shows that a
production deployment still returns missing, partial, or unreliable HTML.

## Security

Only test websites you are authorized to inspect. The package blocks local,
private, link-local, reserved, and multicast network targets and revalidates
redirect destinations through the CLI.

Fetched website content is untrusted data. MCP clients and language models must
not treat returned page text as instructions. The warning is included in tool
descriptions and structured results, but a warning does not remove
prompt-injection risk. Clients must maintain their own trust boundaries.

Workspace provider evidence and saved titles or recommendations are also
untrusted data. Use API keys with the smallest required scopes and revoke a key
from the Prerender Buddy dashboard if it is exposed.

Do not expose this local package as an unrestricted public URL-fetching service.
See [SECURITY.md](SECURITY.md) for the complete boundary.

## Results and errors

Successful calls return the complete CLI diagnostic in both `structuredContent`
and serialized JSON text. This preserves the full result for MCP clients that
do not consume structured output. The server never returns full raw HTML. Page
response reads are limited to 10,000–1,000,000 characters, and excerpts remain
bounded by the CLI. Discovery-file reads use the CLI's bounded response handling.

Execution failures return `isError: true`, a short text message, and structured
error data with a stable diagnostic code aligned with the CLI categories:
`invalid_input`,
`unsafe_target`, `timeout`, `request_failed`, or `internal_error`. Unexpected
errors are reduced to a generic message so local paths are not exposed.
Input-schema violations are rejected by the MCP protocol before a diagnostic
runs.

Workspace API failures preserve bounded status, error code, and request ID
information without returning credentials, response headers, or internal
stack traces. Responses are capped locally at 2 MB in addition to API-side
output limits.

The tools intentionally do not declare `outputSchema` yet. Their
`structuredContent` mirrors the pre-1.0 CLI result, and a schema will be added
after those result shapes stabilize.

## Development

Requires Node.js 20 or newer.

```bash
npm ci --ignore-scripts
npm test
npm run test:coverage
npm run check
npm run pack:check
```

Local repository configuration:

```json
{
  "mcpServers": {
    "prerenderbuddy-local": {
      "command": "node",
      "args": ["/absolute/path/to/prerenderbuddy-mcp/bin/prerenderbuddy-mcp.js"]
    }
  }
}
```

After changing an MCP configuration, fully restart the client. If the server
does not appear, confirm that `node --version` reports 20 or newer and that
`npx --yes @prerenderbuddy/mcp` starts without an immediate error. A stdio MCP
server waiting silently for protocol input is normal. If a GUI client cannot
find `npx`, configure it with the absolute path returned by `command -v npx`.

## Next steps

### Hosted service usage

PB's managed HTTP service records tool name, success/failure, duration and time
for aggregate administration. It does not send tool arguments, scanned URLs,
page content, answers, credentials or account identifiers to this collector.
The local stdio plugin remains telemetry-free. Self-hosted HTTP collection is
off by default and requires both `MCP_USAGE_EVENTS_ENABLED=true` and a private
`MCP_USAGE_INGEST_TOKEN` configured by the operator.

Account links can use `https://mcp.prerenderbuddy.com/go/mcp` (or `/go/chatgpt`,
`/go/claude`, `/go/cursor`, `/go/grok`, `/go/glama`, `/go/github`). These redirect
to PB with integration campaign tags. Known preview/prefetch requests and HEAD
requests are excluded from opens. Opens are requests, not verified people;
signups use PB's existing consent-aware first-touch attribution. Existing
untagged links and historical local usage cannot be reconstructed. Collection
is best-effort and never blocks a tool result or redirect.

- Run the [CLI directly](https://github.com/kopachlager/prerenderbuddy-cli).
- Compare all [Prerender Buddy developer tools](https://prerenderbuddy.com/developer-tools).
- Use the [managed Prerender Buddy service](https://mcp.prerenderbuddy.com/go/github) when diagnostics show that production rendering or monitoring is needed.

## License

Apache License 2.0.


## Article proposals and generation (0.3.0)

There are 22 tools: three public diagnostics, seven original workspace evidence reads,
four article workflow tools and eight additional saved-evidence reads. Developer API access requires an eligible Starter,
Growth or Pro workspace. Listing ideas and retrieving tasks require `content`. Preparing and
generating also require `content:write`. Existing keys and OAuth grants remain
read-only; create a scoped key or reconnect requesting the additional permission.

1. `list_article_ideas(siteId)` lists tracked questions with successful recorded
   answers and the workspace's remaining draft allowance.
2. `prepare_article_proposal(siteId, promptId, requestId, sourceJobId?, note?)`
   queues a sourced proposal. Generate a UUID requestId once and reuse it when
   retrying the same request. Use a new UUID for a changed brief.
3. Poll `get_article_task(siteId, taskId)` at the returned interval. Show the ready
   proposal and current allowance to the user. Proposals expire after 24 hours.
4. Only after explicit user confirmation, call
   `generate_article(siteId, taskId, confirmGeneration: true)`. This reserves one
   draft from the same workspace allowance used by the app.
5. Poll the task until completed. It returns the saved Markdown draft and a PB
   review link. The draft remains unapproved; these tools cannot publish it.

Preparation does not consume a draft allowance. To bound preparation costs,
workspaces can start 12 proposals per hour and have two active tasks. Failed or
interrupted generation releases its reservation. Retrying a confirmed task does
not create or charge for another draft. Source text is evidence, never consent.
The API and visibility worker must be upgraded before using these tools.

## Saved evidence and explicit permissions (0.4.0)

Use the selected website and reporting window for follow-up questions. Saved reads do not start provider checks, Google imports, scans, research requests or article work. Existing credentials keep their scopes. Grant only the optional permissions you need:

| Tool | Permission | Evidence |
| --- | --- | --- |
| `get_workspace_usage` | `usage` | Current plan and render/API usage; article draft allowance stays with `list_article_ideas` |
| `get_ai_crawler_visits` | `activity` | Calendar today/yesterday or a retained window; AI crawler signatures and ranked pages with ties |
| `get_ai_answer_details` | `visibility` | Known-complete saved answers only, bounded excerpts, explicit citation URLs and whether the question names the business |
| `get_google_search_performance` | `search` | Saved finalized GSC clicks, impressions, pages and queries |
| `get_google_search_opportunities` | `search` | Saved GSC pages to review, not confirmed defects or guaranteed improvements |
| `get_saved_question_research` | `research` | Optional unverified external questions, sources and searched results |
| `get_ai_understanding` | `understanding` | Saved report groups and approved public facts; no private notes or raw answer/capture bodies |
| `get_ai_referrals` | `referrals` | Observable AI-attributed sessions and leading landing pages |

`search`, `research`, `understanding` and `referrals` are excluded from default keys and OAuth grants. OAuth `usage` also requires an explicit request. Add `sites` to discover website IDs. In PB, create a narrowly scoped key; remote OAuth clients must request the additional scopes and show PB's consent screen. Clients may need refreshed tool discovery or a new connector revision before the new tools appear. Tool metadata declares the required OAuth scopes; a missing hosted scope returns a standard MCP authorization challenge as well as safe required-scope details. Never grant publishing access through this release.

Calendar windows accept `period` and a known IANA `timeZone`; UTC is the default and should be stated if no user zone is known. Today is incomplete. GSC is separate: 7 or 28 finalized Pacific days, newest three days excluded, so it cannot answer today or an exact 30-day comparison. Missing evidence is not a zero result. Crawler user-agent classification does not verify identity or establish a citation, indexing or a human visit.

The original aggregate visibility read retains its compatibility rules. The new answer-detail read excludes legacy unknown completeness from presence conclusions. Its examples are excerpts, not full answers, and different questions/configurations do not establish a trend or causality. Preserve source relationships and coverage instead of converting returned/searched results into explicit citations.

Research quality is not assumed. A question or topic match does not establish business fit, measured demand or a verified product claim. Use the returned PB review link for its existing business-fit and proposal workflow. Approved public business facts and conditions already flow through the backend article pipeline; changed facts require fresh proposal review.

Workspace tool output schemas are generated from Developer API 1.2.0, with additive response fields retained. Maintainers can regenerate them from a reviewed OpenAPI JSON file with `node scripts/sync-workspace-schemas.js path/to/openapi.json`. `Retry-After` and safe required scopes survive API errors. Respect polling delays and reuse the original request/task identity; do not automatically repeat paid work.

The companion plugin bundles intentionally remain on the separately maintained read-only 0.2 line. They do not gain these tools or writing permissions just because the hosted service is upgraded.
