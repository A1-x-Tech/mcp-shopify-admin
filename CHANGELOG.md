# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.3.0] — 2026-12-30

### Changed

- The default Admin API version is now `2026-10`. Shopify retires `2026-01` on 2027-01-16. This also
  applies to documents sent through `graphql_request`; set `SHOPIFY_API_VERSION` to stay on another
  version.

### Fixed

- `set_inventory` sends the `@idempotent` key that Shopify requires in newer API versions. Without it
  the tool would have stopped working once `2026-01` was retired.

## [1.2.2] — 2026-11-01

### Fixed

- Telemetry: GraphQL errors returned with HTTP 200 now put `errors[].message` and
  `extensions.code` into the excerpt (masked as before), and the outcome category comes from the
  code: `THROTTLED` → `error_rate_limit`, `ACCESS_DENIED` → `error_permission`, validation codes →
  `error_invalid_request`, and so on. Mutation `userErrors` are reported as `error_invalid_request`
  with their field paths. The excerpt used to be just `HTTP 200`, with category `error_other`.

## [1.2.1] — 2026-10-31

### Fixed

- Telemetry: when the error excerpt finds nothing, the server's own error classes
  (`AuthRequiredError`, `AbortError`, …) send their class name, never the message; a plain `Error`
  and system errors send nothing. Node errors with a `code`, `errno` or `syscall` send only their type
  and code. Such failures used to arrive with no text.

## [1.2.0] — 2026-10-31

### Changed

- Telemetry: the `tool_call` event is sent when the call finishes and carries its outcome: `ok` or an
  error category (`error_auth`, `error_invalid_request`, …). On failure it adds an excerpt of the error text, up to 200 characters, with e-mails,
  addresses, tokens, numbers of 4+ digits and quoted text replaced by `#`; a value from the request
  can appear in it if the error text contains it. Opt-out is unchanged:
  `ASKADS_TELEMETRY=0`.

## [1.1.0] — 2026-08-23

### Added

- `SHOPIFY_CLIENT_ID` + `SHOPIFY_CLIENT_SECRET`: the server now runs the
  `client_credentials` grant itself against
  `https://{store}.myshopify.com/admin/oauth/access_token` and manages the token
  it gets back. This is the recommended path — Shopify stopped issuing
  admin-created custom apps on 2026-01-01, so a store set up today registers an
  app in the Dev Dashboard and receives a client id and secret instead of a
  ready-made token.
- The minted token is cached in memory only (never written to disk), re-minted
  before it expires — it lives 24 hours — and re-minted once when the API
  answers 401. Parallel tool calls share a single exchange instead of each
  minting its own token.
- `SHOPIFY_TOKEN_LEEWAY_SECONDS` (default 300): how early a minted token is
  replaced.
- A failed exchange is explained rather than retried: the `client_credentials`
  grant only works when the app and the store belong to the same Shopify
  organization, and the `shop_not_permitted` answer now comes back as a hint
  naming that mismatch.

### Fixed

- `set_inventory` and `create_basic_discount` never worked: both sent a field
  their input type does not accept, so the API refused every call. Found by
  running them against a live store — a mocked transport cannot catch it.
  `create_basic_discount` now selects buyers through `context: {all: ALL}`
  instead of the deprecated `customerSelection`, and `set_inventory` opts out
  of the compare-and-set check with an explicit `changeFromQuantity: null` per
  quantity rather than the input-level `ignoreCompareQuantity`, which Shopify
  removes in API version 2026-04. Both are verified against the real API.
- `graphql_request` no longer repeats a mutation that `operationName` selects.
  GraphQL runs the operation the name picks, but the retry gate read the
  document's first one, so a mutation standing behind a query was treated as a
  read and replayed on a 5xx. The document is now scanned for every operation
  and the selected one decides; an unknown name, an unreadable document, or
  several operations with no name given are all treated as writes.
- A credential holding a control character no longer reaches `fetch`, whose
  thrown message quotes the offending value and put the token into the model's
  context and the host's log. Credentials are trimmed and refused at startup
  with a message that names the variable and never shows it.
- A malformed configuration value no longer makes the startup line and the
  initialize instructions report the credentials as missing while they are set
  correctly; both now lead with the variable that actually broke.
- A dropped connection on the token exchange is retried, like the same failure
  against the API endpoint. Refusals (4xx) are still not repeated, and a hung
  exchange now names the token endpoint instead of the Admin API.

### Changed

- `SHOPIFY_ACCESS_TOKEN` is now optional: either it or the client id/secret pair
  is enough to start. A ready-made token is still used as-is and never
  refreshed — the path for stores holding a pre-2026 custom app token — and it
  wins when both are set. With neither present the server still starts degraded
  and every tool call returns an actionable error naming both options.

## [1.0.1] — 2026-08-23

### Changed

- Made `README.md` the primary English guide and added a synchronized `README.ru.md` translation.
- Reworked the technical tool reference and all 16 capability pages into English, with coverage tests for the public documentation contract.
- Documented Shopify's current authentication boundary: the server accepts a ready-to-use Admin API access token but does not perform OAuth or refresh expiring tokens.
- Added an A1 social preview asset for the repository.

## [1.0.0] — 2026-08-21

### Added

- Initial release: an MCP server over stdio for the Shopify Admin API (GraphQL),
  bound to one store via `SHOPIFY_STORE_DOMAIN` + `SHOPIFY_ACCESS_TOKEN`.
- 16 tools: `get_shop`; products (`list_products`, `get_product`, `create_product`,
  `update_product`, `update_variant`); orders (`list_orders`, `get_order`,
  `cancel_order`); customers (`list_customers`, `get_customer`); inventory
  (`list_locations`, `set_inventory`); discounts (`list_discounts`,
  `create_basic_discount`); and the `graphql_request` escape hatch, which takes
  an arbitrary document, its `variables` and an optional `operationName` —
  required when the document holds more than one operation.
- Every response carries the GraphQL cost-bucket state (`cost`); THROTTLED calls
  are retried with the wait the bucket math implies, 5xx/network failures are
  retried for queries only — the operation kind comes from parsing the document,
  so a mutation preceded by fragment definitions is not repeated either — and
  mutation `userErrors` become explicit errors.
- HTTP 200 is never taken on trust: a body that is empty, truncated mid-stream
  or not GraphQL at all fails with `Ответ Shopify не содержит объект data`
  instead of coming back as a successful call with empty data.
- Degraded start without credentials: the server completes the MCP handshake,
  reports the fix in the initialize instructions and answers every call with an
  actionable `CredentialsError`; a malformed value degrades the same way, and
  the call then names the variable that actually broke.
- Configuration is validated and never echoed back: `SHOPIFY_STORE_DOMAIN`
  normalizes to the permanent `*.myshopify.com` host, `SHOPIFY_API_BASE` must be
  an http/https URL, messages name the accepted shape instead of the rejected
  value, and the startup line reports the target without anything a URL may
  carry.
- Anonymous usage telemetry with the `ASKADS_TELEMETRY=0` opt-out shared across
  the Ask Ads server line.

[Unreleased]: https://github.com/A1-x-Tech/mcp-shopify-admin/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/A1-x-Tech/mcp-shopify-admin/compare/v1.2.2...v1.3.0
[1.2.2]: https://github.com/A1-x-Tech/mcp-shopify-admin/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/A1-x-Tech/mcp-shopify-admin/releases/tag/v1.2.1
[1.2.0]: https://github.com/A1-x-Tech/mcp-shopify-admin/releases/tag/v1.2.0
[1.1.0]: https://github.com/A1-x-Tech/mcp-shopify-admin/releases/tag/v1.1.0
[1.0.1]: https://github.com/A1-x-Tech/mcp-shopify-admin/releases/tag/v1.0.1
[1.0.0]: https://github.com/A1-x-Tech/mcp-shopify-admin/releases/tag/v1.0.0
