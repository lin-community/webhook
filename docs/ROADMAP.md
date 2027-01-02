# Roadmap — `webhook`

## Current State (`0.1.4`)

- Pure-Lin Standard Webhooks / Svix 1.0 signer/verifier + fail-closed SSRF guard + resilient dispatcher verified on **Lin 0.22.0** (`native`, `x86_64-linux`, `wasm32-wasi`; `0` warnings, `0 unsafe`).
- Measured zero-allocation dual-secret verification (`1.9 us`, `0 B/op`, `0 allocs/op`) and sub-microsecond signing (`776.7 ns`) / SSRF validation (`940.7 ns`).

## Staged Evolution

### Stage 1 — Transport Pinning & Observability (`0.1.x` -> `0.2.0`)
- Bind `HttpWebhookTransport` directly to the pinned IP in `ValidatedTarget` (preserving TLS SNI / `Host` header) to close socket-level DNS rebinding TOCTOU windows completely.
- Add structured metrics hooks (`attempts`, `circuitOpenRejects`, `ssrfBlocks`, `dlqCount`, latency) compatible with `otel`/`prometheus`.
- Support asymmetric `v1a` (Ed25519) Standard Webhooks signatures alongside symmetric `v1` HMAC-SHA256.

### Stage 2 — Stress & Multi-Tenant Fair Queuing (`0.2.x`)
- Standalone `>= 60s` concurrent dispatcher stress harness with mock slow/5xx/redirect-loop/SSRF-probe receivers under `--opt speed`.
- Per-tenant concurrency caps and response-body size caps to bound slow-receiver memory usage.

### Stage 3 — Pre-1.0 Stabilization (`1.0.0`)
- Freeze `Signer`, `Verifier`, `SsrfPolicy`, `WebhookTransport`, and `WebhookDispatcher` contracts (`semver-check 0 breaking`).

## Upstream Prerequisites

- `lin-community/ip-trie` (`>=0.1.1`): IPv4/IPv6 CIDR classification.
- `lin-community/url` (`>=0.2.1`): strict RFC 3986 URL & redirect normalization.
- `lin-community/resilience` (`>=0.1.3`): retry backoff/jitter and circuit breaker primitives.

## Exit Criteria (S / A / B / C)

| Grade | Exit Criteria |
| --- | --- |
| **C** | Standard Webhooks sign/verify happy path and basic HTTP POST dispatch compile and pass tests. |
| **B** | Adversarial SSRF matrix (IPv4/IPv6/obfuscated/redirects), replay-window checks, and DLQ tests pass cleanly. |
| **A (Current)** | Zero warnings across native + Linux + `wasm32-wasi`, `fmt`/`check --include-tests`/`test` (def + `--opt speed` + `--race`), `semver-check 0 breaking`, `0 unsafe`, real benchmarks, bilingual README + Tier 2 docs. |
| **S** | Pinned-IP socket dialer closing DNS rebinding TOCTOU + `>= 60s` concurrent dispatch/redirect/circuit-breaker fault-injection stress report (`0` unexpected errors). |
