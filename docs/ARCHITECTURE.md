# Architecture — `webhook` (`0.1.4`)

## 1. Role & DAG Layering

`webhook` is a **Tier 2** pure-Lin Standard Webhooks / Svix 1.0 signing, verification, and hardened outbound delivery library for the Lin programming language (`>=0.22.0`).

- **Purity**: 100% `[pure]` Lin (`0 unsafe`, `0 FFI`). Core signing, verification, SSRF policy evaluation, and dispatcher logic compile cleanly on `native`, `x86_64-linux`, and `wasm32-wasi`; concrete HTTP/DNS transport adapters (`transport_net.lin`) are gated by `HAS_NET`.
- **Direct Dependencies**:
  - `lin-community/ip-trie` (`>=0.1.1`): CIDR/prefix classification for fail-closed SSRF blocking across IPv4/IPv6 ranges.
  - `lin-community/url` (`>=0.2.1`): strict URL parsing, scheme/port/userinfo validation, and redirect URL resolution.
  - `lin-community/resilience` (`>=0.1.3`): `RetryPolicy` exponential backoff + jitter and per-endpoint `CircuitBreakerCore`.

## 2. Module Map & Delivery Pipeline

| Module | Responsibility |
| --- | --- |
| `src/errors.lin` | `WebhookErrorKind` & `WebhookError` typed diagnostics |
| `src/signing.lin` | `WebhookSecret` (`whsec_`), `Signer`, `Verifier`, `SignedHeaders`, `VerifiedWebhook`, multi-secret rotation, replay tolerance (`DEFAULT_TOLERANCE_SEC = 300`), constant-time HMAC-SHA256 |
| `src/ssrf.lin` | `HostResolver` trait, `StaticHostResolver`, `SsrfPolicy`, `SsrfGuard`, `ValidatedTarget` (CIDR deny lists, obfuscated IP & trailing-dot rejection) |
| `src/dispatcher.lin` | `WebhookTransport` DIP trait, `TransportRequest`/`TransportResponse`, `DispatcherConfig`, `WebhookDispatcher`, retry + circuit breaker + `DeadLetterEvent` DLQ callback |
| `src/transport_net.lin` | `HAS_NET` `SystemHostResolver` and `HttpWebhookTransport` |

```text
payload + WebhookSecret ─▶ Signer.Sign ─▶ SignedHeaders (webhook-id/timestamp/signature)
                                                 │
target URL ─▶ SsrfGuard.ValidateUrl (DNS all-IPs + redirect re-check) ─▶ WebhookDispatcher
                                                                             ├─ RetryPolicy + CircuitBreakerCore
                                                                             ├─ WebhookTransport (DIP)
                                                                             └─ DlqCallback (DeadLetterEvent)
```

## 3. Security Invariants & Failure Degradation

- **Constant-Time Verification & Replay Window**: `Verifier` uses `std.crypto.ConstantTimeEq` over space-delimited `v1,...` signatures, supports multi-key rotation, and rejects expired or far-future timestamps outside the tolerance window.
- **Fail-Closed SSRF Guard**: Rejects loopback, RFC 1918, CGNAT, link-local / cloud metadata (`169.254.169.254`, `metadata.google.internal.`), IPv6 ULA, IPv4-mapped IPv6 (`::ffff:0:0/96`), NAT64 (`64:ff9b::/96`), multicast/reserved CIDRs, userinfo smuggling (`@`), trailing-dot bypasses, obfuscated IP literals (`0x7f000001`, decimal, octal), and disallowed schemes/ports. Validates **every** resolved IP and re-validates **every** HTTP `3xx` redirect hop.
- **Resilient Backpressure**: Per-endpoint `CircuitBreakerCore` trips on sustained receiver failures to prevent thundering-herd retries; terminal or exhausted attempts emit `DeadLetterEvent` to the caller's DLQ callback.

## 4. Explicit Non-Goals

- No persistent outbound job queue or database-backed delivery scheduler (callers persist `DeadLetterEvent` or schedule via `db`/`kv`/`queue`).
- Socket-level TOCTOU DNS rebinding protection depends on the concrete `WebhookTransport` connecting directly to the validated IP returned in `ValidatedTarget`.
- No webhook management UI or subscription registry CRUD server.
