# webhook

Pure-Lin **Standard Webhooks / Svix** compatible signing & verification library and hardened outbound webhook dispatcher.

## Features

- **Standard Webhooks / Svix 1.0 Signing & Verification**:
  - Canonical headers: `webhook-id`, `webhook-timestamp`, `webhook-signature` (`v1,<base64-hmac-sha256>`).
  - Secret format: `whsec_<base64>` (plus `WebhookSecret.FromRaw`), constant-time verification via `std.crypto.ConstantTimeEq`.
  - Multi-secret rotation (sign with multiple keys, verify space-delimited `v1,...` signatures against multiple active keys).
  - Replay tolerance window (default `300` s; rejects expired replays and far-future timestamps).
- **Fail-Closed SSRF Guard (`ip-trie` + `url`)**:
  - Blocks loopback (`127.0.0.0/8`, `::1/128`), RFC 1918 (`10/8`, `172.16/12`, `192.168/16`), CGNAT (`100.64/10`), link-local & cloud metadata (`169.254.0.0/16`, `169.254.169.254`, `fe80::/10`), IPv6 ULA (`fc00::/7`), IPv4-mapped IPv6 (`::ffff:0:0/96`), NAT64 (`64:ff9b::/96`), unspecified/multicast/reserved ranges.
  - Rejects userinfo smuggling (`user@host`), trailing-dot bypasses (`localhost.`, `169.254.169.254.`, `metadata.google.internal.`), obfuscated IP encodings (`0x7f000001`, `2130706433`, `0177.0.0.1`), and non-allowed ports/schemes.
  - Validates **every** DNS-resolved IP (defends against multi-record DNS rebinding) and **re-validates every HTTP redirect hop** (`301`/`302`/`303`/`307`/`308`).
- **Resilient Outbound Dispatcher**:
  - Exponential backoff + FullJitter via `resilience.RetryPolicy`.
  - Per-endpoint `resilience.CircuitBreakerCore` to prevent thundering-herd retries against failing receivers.
  - Dead Letter Queue (`DlqCallback`) for exhausted / terminal deliveries.
  - `WebhookTransport` DIP trait (`HttpWebhookTransport` included on `HAS_NET` targets).

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
lin bench .
```

## License

Apache-2.0
