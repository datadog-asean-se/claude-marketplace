---
name: postman-to-datadog-synthetics
description: Convert Postman collections and individual Postman requests/tests into Datadog Synthetics single-step API HTTP Tests using the `user-datadog-synthetics-mcp` server (`synthetics_test_wizard` + `get_synthetics_tests` + `edit_synthetics_tests`). Use this skill whenever the user wants to migrate, port, translate, or convert Postman tests into Datadog Synthetics; says things like "turn my Postman collection into Synthetics tests", "create a Datadog Synthetic for this request", "migrate Postman to Datadog", "set up uptime/HTTP test for endpoint X", "convert my Postman smoke tests", "replace Newman with Datadog", or pastes a Postman v2.1 JSON / Postman collection ID / Postman request and asks for Datadog monitoring. Also trigger when the user pastes a `curl` command they previously ran in Postman and asks "make this a Synthetic" or "add this as an HTTP check in Datadog". Strictly single-step API HTTP tests — multistep tests, browser tests, and Terraform are out of scope for this skill.
---

# Postman → Datadog Synthetics (single-step API Test)

Convert Postman tests into Datadog Synthetics single-step API HTTP tests. The goal is to keep the same engineer-friendly assertion semantics from Postman while landing the test on Datadog's managed locations, with the right tags, alerting, and grouping so it shows up cleanly in the Synthetics list and any downstream monitors.

This skill is opinionated about **single-step** API HTTP tests because that's the only shape the `user-datadog-synthetics-mcp` server can author today. Anything that needs chaining, scripts, OAuth dances, JSON-path body assertions, or JSON-schema validation is flagged for the Datadog UI/REST-API path instead — the skill won't pretend to do those.

## When to use

Trigger this skill whenever:

- The user shares a Postman collection (UID, v2.1 JSON, or just a URL) and asks for Datadog Synthetics coverage.
- The user pastes a single Postman request — including a curl version of one — and asks to "set it up as a Synthetic".
- The user is replacing Newman / Postman Monitors with Datadog Continuous Testing.
- The user has an SLO that depends on a HTTP endpoint they've been hitting from Postman.

**Don't trigger** when the user wants browser tests, gRPC/TCP/DNS subtypes, or wants to author Multistep tests programmatically — point them to the Datadog UI or REST API instead.

## Prerequisites

Before running the workflow:

1. **Datadog Synthetics MCP must be authenticated.** If `synthetics_test_wizard` is not in the available tools list, call the server's `mcp_auth` tool first (or ask the user to authenticate it).
2. **Postman source of truth.** Either:
   - The Postman MCP is configured and you have a collection UID — use `getCollection(collectionId)` to fetch the full tree, then drill into each request with `getCollectionRequest(...)` if needed, **or**
   - The user pastes a Postman v2.1 JSON export, **or**
   - The user pastes one or more curl commands / a single request spec.
3. **A clear Datadog org**. The MCP creates tests in whatever Datadog org it's authenticated against — confirm with the user up front if there's any ambiguity, especially for production orgs.

## Workflow

### Step 1 — Inventory

List every request the user wants to migrate. For each, capture: `method`, `URL` (with variables resolved or noted), `headers`, body (raw/JSON/form), Postman test scripts (so you can translate assertions), and any pre-request script side effects (auth refresh, variable setting).

If the Postman source is a collection UID, use the Postman MCP `getCollection` to fetch the tree. If the user pasted v2.1 JSON or curl, parse it directly. Don't ask the user to retype anything that's already in the source.

### Step 2 — Classify

Bucket each request into one of three lanes. Tell the user honestly which lane each request falls into — overpromising what single-step can do is a worse failure than asking the user to split a request out.

| Bucket | Trigger | What this skill does |
|---|---|---|
| **A. Standalone smoke** | No reliance on dynamic variables set by upstream requests; assertions are status / shape / timing / header. | Create a single-step API HTTP test via `synthetics_test_wizard`. |
| **B. Chained workflow** | Uses or sets a runtime variable (`pm.environment.set` / `{{dynamic}}`) that depends on a previous request. | **Out of scope here.** Recommend Multistep API Test via Datadog UI or REST API. If the user really wants single-step coverage of a chained step, pin the dynamic variable to a known fixed value (e.g. `/posts/1`) and **explicitly tell them this is an approximation**. |
| **C. Needs scripts / JSON-path / JSON-schema / OAuth dance** | Postman pre-request scripts that mutate state, advanced body assertions, complex auth flows. | **Out of scope here.** Recommend UI/API. The MCP body assertion is raw-text regex only — explain this clearly. |

### Step 3 — Map Postman environments to Datadog globals

For each variable used by the requests in scope:

- **Public / non-sensitive** (`baseUrl`, `userId`, region codes) → Datadog **Global Variable** of type `text`, named `UPPER_SNAKE_CASE`. Recommend a namespace prefix when there's any chance of collision (`POSTMAN_DEMO_BASE_URL` rather than `BASE_URL`).
- **Secret** (tokens, API keys) → Datadog **Global Variable** of type `secret`. Never inline into the URL or headers.

The MCP can't create global variables; document the list the user needs to create in `Settings → Synthetic Monitoring → Global Variables` and surface that as a checklist. In Synthetics, reference them as `{{ VAR_NAME }}` inside the URL, headers, or body.

### Step 4 — Translate per request

Map every Postman concept to its Synthetics equivalent. Be deliberate about lossy translations — when a Postman assertion can't be perfectly expressed, choose the closest correct approximation and say so.

**Concept mapping (single-step lane only):**

| Postman | Datadog Synthetics single-step | Notes |
|---|---|---|
| Request method/URL/headers/body | `testConfig.request.method` / `.url` / `.headers` / `.body` (+ `bodyType`) | Always pass `bodyType` for non-GET (e.g. `"application/json"`). |
| Collection `event` test `pm.response.to.have.status(N)` | `{ type: statusCode, operator: is, target: N }` | Direct. |
| Collection-level `pm.expect(pm.response.responseTime).to.be.below(N)` | `{ type: responseTime, operator: lessThan, target: N, timingsScope: all }` | `timingsScope` is required — use `all` unless the user wants to exclude DNS. |
| `pm.response.headers.get('Content-Type').to.include('application/json')` | `{ type: header, property: content-type, operator: contains, target: application/json }` | Lowercase the header name; Synthetics matches case-insensitively. |
| `pm.expect(body).to.have.property('id')` | `{ type: body, operator: contains, target: '"id"' }` | Substring of the raw JSON text. Cheapest "key exists" check. |
| `pm.expect(body.id).to.eql(1)` | `{ type: body, operator: matches, target: '"id"\\s*:\\s*1\\b' }` | Use `\b` so `1` doesn't match `100`. |
| `pm.expect(body.email).to.match(/@/)` | `{ type: body, operator: matches, target: '"email"\\s*:\\s*"[^"]+@[^"]+\\.[^"]+"' }` | Anchor with the key name. |
| `pm.expect(body).to.be.an('array')` and `length === N` | `{ type: body, operator: matches, target: '"id"\\s*:\\s*N' }` | Approximate by checking the highest expected id is present. Real array-length is not expressible in single-step regex. Flag this to the user. |
| Negative test ensuring no error envelope | `{ type: body, operator: doesNotContain, target: '"error"' }` | Cheap guard. |
| Postman env variable `{{baseUrl}}` | Datadog global `{{ BASE_URL }}` | Convert to UPPER_SNAKE_CASE and namespace as needed. |
| `pm.environment.set('postId', body.id)` (chained) | (not in single-step) | Belongs in Multistep. Out of scope here. |
| Newman in CI | `datadog-ci synthetics run-tests` in CI, filtering by tag | Mention only if the user asks about CI. |

**Authoring rules**

- **Name**: lead with a project/suite prefix in brackets, e.g. `[Postman Demo] Smoke - GET /users/1 (user JSON shape)`. The prefix is what users will scan in the Synthetics list.
- **Message**: 1–3 sentence description of what it covers and provenance ("Migrated from Postman collection X"). Never `@mention` anyone — the MCP rejects that.
- **Tags**: at minimum `source:postman`, plus a stable `suite:<slug>` shared across all tests migrated together. Add `env:<env>`, `team:<team>`, and method/endpoint/case tags (`endpoint:posts`, `method:post`, `case:negative`) for filtering. Suites in Datadog are tag-driven groupings, so the `suite:` tag is the most important one.
- **Locations**: default to a short list (`aws:ap-southeast-1`, `aws:ap-northeast-1`, `aws:us-east-2`) but always confirm with the user — the relevant location depends on where users actually consume the endpoint. If they only want one, that's fine, but warn them `min_location_failed` must be `1` in that case.
- **`tick_every`**: ask the user; sensible defaults are 60s (real prod uptime SLO), 300s (smoke), 3600s (low-stakes endpoints). Don't quietly pick 60s without confirmation — it's pricey.
- **Alerting**: `min_failure_duration` should usually be **≥ tick_every** so a single transient blip doesn't page. With `tick_every: 60`, `min_failure_duration: 120` requires 2 consecutive fails. With `tick_every: 3600`, `min_failure_duration: 600` essentially requires 2 consecutive fails. `min_location_failed` must be at least 1 and ≤ number of locations.
- **`status`**: `live` if the test is real; `paused` if it's a placeholder. Default `live` once you've previewed and the user has approved.
- **`follow_redirects: true`** by default unless the user is testing the redirect itself.
- **`httpVersion: any`** unless the user explicitly requires HTTP/2 or HTTP/1.

### Step 5 — Preview every test

Always call `synthetics_test_wizard` with `mode: preview` first. The wizard runs the test live and returns actual response data plus per-assertion pass/fail. Surface this to the user as a small results table:

- Each assertion: expected → actual → ✓/✗
- The total response time and timing breakdown (DNS / TCP / SSL / TTFB / download).
- The location used.

Only after the user explicitly approves should you call `mode: create`. Don't auto-create on a green preview without confirmation, **except** when the user has already given blanket approval ("create them all", "go ahead", etc.) for a batch.

### Step 6 — Create (single-step) and capture the registry

For each approved test, call `synthetics_test_wizard` with `mode: create`. Capture from each response: `public_id`, `name`, `org_id`, `created_at`, and the request URL/method. Maintain a small registry (markdown table) that the user can paste into their wiki or repo so they can find the tests later.

Tests are addressable in the Datadog UI at `https://app.<site>.datadoghq.com/synthetics/details/<public_id>` and groupable via the suite tag at `https://app.<site>.datadoghq.com/synthetics/tests?tags=suite:<slug>`. The MCP's response sometimes returns internal fabric URLs — translate them for the user.

### Step 7 — Verify

Call `get_synthetics_tests` filtered by the `public_ids` you just created to confirm all of them exist and are `live`. Optionally, run a `mode=results` query a few minutes later to see the first scheduled execution land.

### Step 8 — Next steps (only if asked)

Suggest, but don't do without permission:

- Build a monitor over the suite tag (`tag:suite:<slug>`) so all tests in the migration alert as a group.
- Add the suite to CI via `datadog-ci synthetics run-tests` filtered on the same tag.
- For Multistep needs (Bucket B requests), point the user to the Datadog UI or REST API — explicitly mention Multistep API Tests live under the same `subtype: multi` API. Terraform is intentionally not part of this skill.

## Translation reference — quick patterns

When a Postman test script doesn't map cleanly, fall back on these patterns:

**Regex-on-JSON-text patterns (single-step body assertions are regex over the raw response text):**

- `"key"\s*:\s*VALUE\b` — exact value (use `\b` to avoid prefix matches like `1` vs `100`).
- `"key"\s*:\s*"[^"]+"` — non-empty string value.
- `"key"\s*:\s*"[A-Za-z][^"]*"` — string that starts with a letter (good "name" check).
- `"key"\s*:\s*"[^"]+@[^"]+\.[^"]+"` — email-shape value.
- `"key"\s*:\s*\d+` — numeric value.
- `"key"\s*:\s*(true|false)` — boolean.
- `"key"\s*:\s*\[` — array start (proves the value is an array).
- `doesNotMatch '"key"\s*:\s*[2-9]\b'` — bracketed exclusion (e.g. "no userId other than 1 appears").

**Status assertion patterns:**

- Happy path: `statusCode is N`.
- Reject 5xx: `statusCode isNot 500` (covers literal 500 only — to broadly reject server error, add `isNot 502`, `503`, `504` as needed).
- Negative endpoint test: `statusCode is 404`.

**Header assertion patterns:**

- Content-type / cache / CORS: `header content-type contains application/json`.
- Existence is only expressible via `header X is/contains <something>` (no direct "exists" operator). Reverse it with `doesNotExist` if absence matters.
- Numeric header: `header content-length lessThan 100000` (e.g. response-size sanity).

**Timing:**

- Always include `responseTime lessThan <target>` with `timingsScope: all`. Use `withoutDNS` only when the endpoint is internal/private and DNS latency would dominate the result.

## Limitations to call out to the user

Be honest about these — they decide whether the user is satisfied with single-step or needs to escalate to UI / REST.

1. **No multistep authoring.** Chaining (`pm.environment.set` → use in next step) requires Multistep API Test, which this MCP cannot create.
2. **No JSON-path assertions.** Body assertions are raw-text regex. JSON-tree queries (`$.foo[0].bar` operators) need the Datadog UI/API.
3. **No JSON-schema validation.** No `validatesJSONSchema` in this MCP.
4. **No collection variables / per-test local variables in single-step.** Use Datadog global variables.
5. **No pre-request scripts in single-step.** If the Postman test depends on a `pm.sendRequest`/token refresh, that's Bucket C — escalate to Multistep.
6. **`tick_every` minimum is 30s, maximum is 604800s (1 week).**
7. **`min_location_failed` must be ≥ 1 and ≤ number of locations.** If the user wants only 1 location, that's also `min_location_failed: 1`.

## Defaults (use these unless the user specifies otherwise)

- **Locations**: `aws:ap-southeast-1` (Singapore), `aws:ap-northeast-1` (Tokyo), `aws:us-east-2` (Ohio). For Thailand-based users specifically, default to `aws:ap-southeast-1` alone if they ask for "just one location".
- **`tick_every`**: 300s for smoke; 3600s for low-stakes endpoints; ask before going below 300s.
- **`min_failure_duration`**: roughly `2 × tick_every` so transient blips don't page.
- **`min_location_failed`**: 1 (always required as a minimum).
- **`follow_redirects`**: true.
- **`httpVersion`**: `any`.
- **Tags baseline**: `source:postman`, `suite:<slug>`, `env:<env>`, `team:<team>`, plus endpoint/method/case tags.
- **Status**: `live` after approved preview.

## Output format

End every conversion run with a registry table the user can copy:

```markdown
| # | Test name | public_id | Method · URL |
|---|---|---|---|
| 1 | [Postman Demo] Smoke - GET /posts | rd9-hrc-adj | GET /posts |
| 2 | [Postman Demo] Smoke - GET /users/1 | sv7-p2v-286 | GET /users/1 |
```

Then a one-line summary of: how many tests created, which Postman requests were skipped/escalated and why, the suite tag for grouping, and the URL pattern to access them in the Datadog UI.

## Edge cases and how to handle them

- **`{{baseUrl}}` contains a full URL with protocol.** Confirm the user is happy migrating that as-is to a Datadog global. The Synthetics URL must be a complete URL — the MCP rejects placeholder hosts like `https://<YOUR_DOMAIN>`.
- **Postman test asserts an array length that's not reflected in the body's text.** Explain you'll approximate by checking that the highest expected id is present, and recommend Multistep + JSON-path for an exact length check.
- **Postman uses `pm.expect(...).to.be.oneOf([200, 404])`.** Single-step has no "one-of-N" status operator. Either split into two tests pointing at the two paths, or pick the most likely status and document the trade-off.
- **The Postman request hits a non-public URL (localhost, internal hostname).** Datadog managed locations can't reach private networks. Suggest a Datadog private location and ask the user for its exact name (must be prefixed `pl:`).
- **Cloudflare or WAF in front of the API.** Datadog Synthetics sends a `sec-datadog` header and uses `Datadog/Synthetics` user agent. If the user is behind a strict WAF, suggest they allowlist Datadog's IP ranges and/or the `sec-datadog` header.
- **The user pastes a curl with `Authorization: Bearer <very-long-token>`.** Don't put the token in the test config inline. Tell them to create a secret global variable in Datadog UI and reference it as `{{ TOKEN_NAME }}` in the headers.
- **Wizard preview fails with `validation error`.** Usually a missing `bodyType` for a non-GET request, or a placeholder host. Re-read the wizard schema in the MCP tool descriptor and fix the offending field before retrying.

## What good looks like

A complete, well-run conversion of an N-request Postman folder should produce:

- N (or N − escalated) live Synthetics API HTTP tests with a shared `suite:` tag.
- A markdown registry table linking each Postman request to its `public_id`.
- A short, honest summary of: what was skipped/approximated and why.
- Zero secrets inlined in test configs (all via Datadog secret globals).
- Confirmation each test is `live` via `get_synthetics_tests`.
