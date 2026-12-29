# webhook

English | [简体中文](README.zh-CN.md)

Pure-Lin **Standard Webhooks / Svix** compatible signing and verification library (`v0.1.2`, `Lin >= 0.22.0`) and hardened outbound webhook dispatcher with fail-closed SSRF protection.

## Features

- **Standard Webhooks / Svix 1.0 Signing & Verification**:
  - Canonical headers: `webhook-id`, `webhook-timestamp`, `webhook-signature` (`v1,<base64-hmac-sha256>`).
  - Secret format: `whsec_<base64>` (plus `WebhookSecret.FromRaw`), constant-time verification via `std.crypto.ConstantTimeEq`.
  - Multi-secret rotation (sign with multiple keys, verify space-delimited `v1,...` signatures against multiple active keys).
  - Replay tolerance window (`DEFAULT_TOLERANCE_SEC = 300`; rejects expired replays and far-future timestamps).
- **Fail-Closed SSRF Guard (`ip-trie` + `url`)**:
  - Blocks loopback (`127.0.0.0/8`, `::1/128`), RFC 1918 (`10/8`, `172.16/12`, `192.168/16`), CGNAT (`100.64/10`), link-local & cloud metadata (`169.254.0.0/16`, `169.254.169.254`, `fe80::/10`), IPv6 ULA (`fc00::/7`), IPv4-mapped IPv6 (`::ffff:0:0/96`), NAT64 (`64:ff9b::/96`), and unspecified/multicast/reserved ranges.
  - Rejects userinfo smuggling (`user@host`), trailing-dot bypasses (`localhost.`, `169.254.169.254.`, `metadata.google.internal.`), obfuscated IP encodings (`0x7f000001`, `2130706433`, `0177.0.0.1`), and disallowed ports/schemes.
  - Validates **every** DNS-resolved IP (mitigates multi-record DNS rebinding) and **re-validates every HTTP redirect hop** (`301`/`302`/`303`/`307`/`308`).
- **Resilient Outbound Dispatcher (`WebhookDispatcher`)**:
  - Exponential backoff + jitter via `resilience.RetryPolicy`.
  - Per-endpoint `resilience.CircuitBreakerCore` to prevent thundering-herd retries against failing receivers.
  - Dead Letter Queue (`DlqCallback`) for exhausted / terminal deliveries.
  - `WebhookTransport` DIP trait (`HttpWebhookTransport` and `SystemHostResolver` included on `HAS_NET` targets).

## Installation

Add `webhook` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/webhook" = ">=0.1.2"
```

## Quick Start

```lin
import webhook

let secret = "whsec_MfKQ9r8GKYqrTwjUPD8ILPZIo2LaLaSw"
let signer = try webhook.Signer.FromSecretString(secret)
let verifier = try webhook.Verifier.FromSecretString(secret)

let payload = "{\"event\":\"order.paid\"}"
let signed = try signer.Sign("msg_001", 1700000000, payload)
let verified = try verifier.Verify(signed.ToHeaderMap(), payload, 1700000010)

let guard = try webhook.SsrfGuard.New(webhook.SsrfPolicy.Strict())
let resolver = webhook.StaticHostResolver.New()
// resolver.AddRecord("hooks.example.com", [publicIp])
// let target = try guard.ValidateUrl("https://hooks.example.com/events", resolver)
```

## Benchmarks

Measured with `lin bench . --samples 5 --time 200ms` on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchWebhookVerifyDualSecret` | `3.8 us` (`800 B / 16a`) | `1.9 us` | `2.00x` | `0 B` | `0` |
| `BenchWebhookSsrfValidatePublicUrl` | `1.7 us` (`179 B / 4a`) | `940.7 ns` | `1.81x` | `15 B` | `1` |
| `BenchWebhookSignV1` | `1.4 us` (`370 B / 8a`) | `776.7 ns` | `1.80x` | `63 B` | `2` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, and `wasm32-wasi` (`HttpWebhookTransport` and `SystemHostResolver` are gated by `HAS_NET`).
- Dependencies: `lin-community/ip-trie` (`>=0.1.1`), `lin-community/url` (`>=0.2.1`), `lin-community/resilience` (`>=0.1.3`).
- Verified with unit/adversarial SSRF tests and live loopback HTTP delivery (`4/4`). Note that defending against TOCTOU DNS rebinding at the socket layer depends on the underlying `WebhookTransport` connecting to the validated IP.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
