# webhook

[English](README.md) | 简体中文

纯 Lin **Standard Webhooks / Svix** 兼容签名验签库（`v0.1.2`，`Lin >= 0.22.0`）与加固的出站 Webhook 分发器，内置 fail-closed SSRF 防线。

## 核心特性

- **Standard Webhooks / Svix 1.0 签名与验签**：
  - 标准请求头：`webhook-id`、`webhook-timestamp`、`webhook-signature`（`v1,<base64-hmac-sha256>`）。
  - 密钥格式：`whsec_<base64>`（亦支持 `WebhookSecret.FromRaw`），通过 `std.crypto.ConstantTimeEq` 执行恒定时间验签。
  - 支持多密钥轮换（多密钥签名，以及对空格分隔的多个 `v1,...` 签名进行多活跃密钥校验）。
  - 重放容差窗口（`DEFAULT_TOLERANCE_SEC = 300`，拒绝过期重放与异常超前时间戳）。
- **Fail-Closed SSRF 防线（`ip-trie` + `url`）**：
  - 拦截回环（`127.0.0.0/8`、`::1/128`）、RFC 1918 内网（`10/8`、`172.16/12`、`192.168/16`）、CGNAT（`100.64/10`）、链路本地与云元数据（`169.254.0.0/16`、`169.254.169.254`、`fe80::/10`）、IPv6 ULA（`fc00::/7`）、IPv4 映射 IPv6（`::ffff:0:0/96`）、NAT64（`64:ff9b::/96`）以及未指定/组播/保留地址段。
  - 拒绝 userinfo 走私（`user@host`）、尾随点绕过（`localhost.`、`169.254.169.254.`、`metadata.google.internal.`）、混淆 IP 编码（`0x7f000001`、`2130706433`、`0177.0.0.1`）以及非允许的协议与端口。
  - 校验 DNS 返回的**全部** IP 记录（缓解多记录 DNS 重绑定），并在**每一跳 HTTP 重定向**（`301`/`302`/`303`/`307`/`308`）时重新执行校验。
- **高弹性出站分发器（`WebhookDispatcher`）**：
  - 基于 `resilience.RetryPolicy` 的指数退避与抖动重试。
  - 按接收端维护 `resilience.CircuitBreakerCore` 熔断器，避免对故障端点产生惊群重试。
  - 耗尽重试或遇到终止性错误时触发死信队列回调（`DlqCallback`）。
  - 提供 `WebhookTransport` DIP Trait（在 `HAS_NET` 目标上附带 `HttpWebhookTransport` 与 `SystemHostResolver`）。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/webhook" = ">=0.1.2"
```

## 快速上手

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

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`）上使用 `lin bench . --samples 5 --time 200ms` 实测：

| 基准项 | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchWebhookVerifyDualSecret` | `3.8 us` (`800 B / 16a`) | `1.9 us` | `2.00x` | `0 B` | `0` |
| `BenchWebhookSsrfValidatePublicUrl` | `1.7 us` (`179 B / 4a`) | `940.7 ns` | `1.81x` | `15 B` | `1` |
| `BenchWebhookSignV1` | `1.4 us` (`370 B / 8a`) | `776.7 ns` | `1.80x` | `63 B` | `2` |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux`、`wasm32-wasi` 零警告检查（`HttpWebhookTransport` 与 `SystemHostResolver` 仅在 `HAS_NET` 下启用）。
- 依赖：`lin-community/ip-trie`（`>=0.1.1`）、`lin-community/url`（`>=0.2.1`）、`lin-community/resilience`（`>=0.1.3`）。
- 已通过单元/对抗性 SSRF 测试与本地回环 HTTP 投递验证（`4/4`）。在套接字层彻底防御 TOCTOU DNS 重绑定仍取决于底层 `WebhookTransport` 是否直接连接已校验的 IP。

## 验证

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin test --no-cache .
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
