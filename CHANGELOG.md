# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the package uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-12

First stable release. The public interface is now covered by Semantic Versioning: no breaking changes without a
new major version. Code written for 0.1.x keeps working unchanged.

### Changed

- Webhook documentation: delivery is guaranteed with retries; store the event `id` under a unique key to process
  each event once.

## [0.1.0] - 2026-11-19

First public release, API version `2026-10-23`.

### Added

- `Birinchishop` client for every REST endpoint of the Partner API v1: account, offers, links, orders,
  sale chance, stats, events, AI insights, Meta ads (campaigns, pause/resume/budget, actions), webhooks and reference.
- Test mode (sandbox) support: `isTestMode()` for `bsk_test_` keys and `setTestOrderStatus()`
  (`POST /sandbox/orders/{order_id}/status`).
- Automatic retries with exponential backoff and jitter for `429 rate_limited`, `5xx` and network errors
  (GET requests and `createOrder`), honouring `Retry-After` / `RateLimit-Reset` (capped at 60 s).
- `Idempotency-Key` on every `createOrder` call (UUID v4 unless you pass your own), kept across retries;
  replays are reported as `replayed => true`.
- Pagination generators: `iterOffers()`, `iterLinks()`, `iterOrders()`, `iterEvents()` and `paginate()`.
- Typed exceptions (`BirinchishopException` and subclasses) carrying HTTP status, API error code, details,
  request id and `Retry-After`.
- `Webhook::verifySignature()` / `Webhook::constructEvent()` (HMAC-SHA256, constant-time, 300 s tolerance)
  and `TrackingUrl::fill()`.
- Pluggable `HttpTransport` interface; default `CurlTransport` (ext-curl). No other runtime dependencies.

[1.0.0]: https://github.com/Birinchishop/birinchishop-php/releases/tag/v1.0.0
[0.1.0]: https://github.com/Birinchishop/birinchishop-php/releases/tag/v0.1.0
