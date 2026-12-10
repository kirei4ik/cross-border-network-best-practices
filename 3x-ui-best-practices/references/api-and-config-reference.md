> Historical upstream reference, reviewed for instruction safety only. Exact deployed compatibility and upstream freshness not verified. All changes require explicit operator approval; this reference never authorizes execution or secret retrieval.

# 3x-ui API and Configuration Reference

This reference is for agents that need precise 3x-ui/Xray API and config shape details. It is based on the MHSanaei/3x-ui repository, its wiki, and a live OpenAPI document from a 3.x panel.

## Contents

- [Compatibility scope](#compatibility-scope)
- [Live Panel Shape Observed](#live-panel-shape-observed)
- [Authentication](#authentication)
- [Install Reference](#install-reference)
- [Endpoint Risk Classes](#endpoint-risk-classes)
- [Troubleshooting Matrix](#troubleshooting-matrix)
- [Inbound Top-Level Fields](#inbound-top-level-fields)
- [Client Fields](#client-fields)
- [Protocol Settings](#protocol-settings)
- [Stream Settings](#stream-settings)
- [Best-Practice Payloads](#best-practice-payloads)

## Compatibility scope

The original 3.x observation below did not record an exact version. Endpoint availability, authentication and accepted shapes must be confirmed against the deployed schema. Panel objects are not raw Xray configuration. Current upstream documentation was reviewed on 2026-11-04; no live panel was tested in that review.

The classic VLESS profile uses `none` encryption; newer VLESS Encryption modes must be preserved and checked against the matching core. `tcp`/`raw` naming is version-dependent. Vision is a VLESS flow; a permissive panel field does not establish Trojan support.

## Live Panel Shape Observed

The inspected live panel had this sanitized topology:

- Inbounds: 1
- Protocol: `vless`
- Port: `443`
- Transport/security: `tcp` + `reality`
- Sniffing: enabled
- `streamSettings` keys: `network`, `tcpSettings`, `security`, `realitySettings`
- `settings` keys: `clients`, `decryption`, `encryption`
- Client count in slim list: 1

Do not write live secrets into docs. `realitySettings.privateKey`, client `id`, client `password`, client `auth`, and `subId` are secret-bearing.

## Authentication
Use approved secret injection outside model context. Bearer support and UI session/CSRF boundaries depend on deployed version. Never expose tokens or follow authenticated cross-origin redirects.

## Endpoint Risk Classes
Version-dependent candidates for read-only discovery: `/panel/api/server/status`, `/panel/api/inbounds/options`, `/panel/api/inbounds/list/slim`, `/panel/api/clients/list/paged`. Confirm deployed schema first. Full client/config/link endpoints can disclose credentials; do not retrieve into agent context. All mutations require explicit approval; no write endpoints are supplied here.

## Troubleshooting Matrix
See operations-runbook.md for read-only layer checks. Never regenerate credentials, update, disable logs, or alter configuration as a diagnostic shortcut.

## Inbound Top-Level Fields

| Field | Type | Meaning and guidance |
| --- | --- | --- |
| `id` | integer | Server-assigned row id. Omit on create. |
| `remark` | string | Human-readable name; include protocol, port, and purpose. |
| `enable` | boolean | Runtime enabled flag. Use `setEnable` for toggles. |
| `listen` | string | Bind address. Empty usually means all interfaces; use `127.0.0.1` for fallback children. |
| `port` | integer | 0-65535. Must not conflict with another inbound/listener. |
| `protocol` | enum | `vmess`, `vless`, `trojan`, `shadowsocks`, `wireguard`, `hysteria`, `http`, `mixed`, `tunnel`, `tun`. |
| `expiryTime` | integer | Inbound expiry timestamp; `0` means unlimited. |
| `total` | integer | Inbound traffic quota in bytes; `0` means unlimited. |
| `trafficReset` | enum | `never`, `hourly`, `daily`, `weekly`, `monthly`. |
| `settings` | object | Protocol-specific settings; nested JSON preferred. |
| `streamSettings` | object | Transport/security settings for `vmess`, `vless`, `trojan`, `shadowsocks`, `hysteria`; omitted/empty for others. |
| `tag` | string | Unique Xray tag. Can be auto-generated; preserve on update unless intentionally renaming. |
| `sniffing` | object | Traffic sniffing override. Usually enable `http` and `tls`. |
| `nodeId` | integer or null | Remote node target. `0` is normalized to null in source. |

## Client Fields

| Field | Type | Applies to | Meaning |
| --- | --- | --- | --- |
| `email` | string | all tracked clients | Unique stable key; no spaces, slash, backslash, control chars. |
| `id` | UUID | VLESS/VMess | Per-client UUID; server can generate if omitted in client API. |
| `password` | string | Trojan/Shadowsocks | Secret. Trojan uses it directly; Shadowsocks may generate method-specific key. |
| `auth` | string | Hysteria | Secret auth token; server can generate if omitted in client API. |
| `security` | enum | VMess | `auto`, `aes-128-gcm`, `chacha20-poly1305`, `none`, `zero`. |
| `flow` | enum | VLESS over TCP/RAW TLS/Reality | ``, `xtls-rprx-vision`, `xtls-rprx-vision-udp443`. Runtime normalizes UDP443 to Vision. |
| `reverse` | object | VLESS | Optional simple reverse-proxy `{tag, sniffing}`. |
| `subId` | string | tracked clients | Subscription id; server can generate. Treat as secret-bearing. |
| `limitIp` | integer | tracked clients | Max simultaneous IPs; `0` disables. Needs Fail2ban/access log enforcement. |
| `totalGB` | integer | tracked clients | API stores bytes despite name. `0` means unlimited. |
| `expiryTime` | integer | tracked clients | Unix timestamp in milliseconds in API examples; `0` means never expires. |
| `enable` | boolean | tracked clients | Disabled clients are omitted from runtime config. |
| `tgId` | integer | tracked clients | Telegram user id; `0` means none. |
| `group` | string | tracked clients | Optional grouping label. |
| `comment` | string | tracked clients | Operator note. |
| `reset` | integer | tracked clients | Auto-reset period in days; `0` disables. |
| `created_at`, `updated_at` | integer | inbound settings clients | Server fills milliseconds on add/update. |

## Protocol Settings

| Protocol | `settings` fields |
| --- | --- |
| `vless` | `clients[]`, `decryption` default `none`, `encryption` default `none`, `fallbacks[]`, optional `testseed[4]` for Vision padding seed. |
| `vmess` | `clients[]` with `id`, `security`, `email`, limits, expiry, subscription, comments. |
| `trojan` | `clients[]` with `password`, limits, expiry, subscription, comments; `fallbacks[]`. |
| `shadowsocks` | `method`, `password`, `network` (`tcp`, `udp`, `tcp,udp`), `clients[]`, `ivCheck`. |
| `hysteria` | `version` (default `2`), `clients[]` with `auth`. |
| `wireguard` | `secretKey`, optional `mtu`, `peers[]`, `noKernelTun`; peers have `publicKey`, optional `privateKey`, `preSharedKey`, `allowedIPs`, `keepAlive`. |
| `http` | `accounts[]` of `{user, pass}`, `allowTransparent`; no billable client tracking. |
| `mixed` | `auth` (`password` or `noauth`), optional `accounts[]`, `udp`, `ip`. |
| `tunnel` | `rewriteAddress`, `rewritePort`, `portMap`, `allowedNetwork`, `followRedirect`. |
| `tun` | `name`, `mtu`, `gateway[]`, `dns[]`, `userLevel`, `autoSystemRoutingTable[]`, `autoOutboundsInterface`. |

Fallback object:

| Field | Meaning |
| --- | --- |
| `name` | Operator label. |
| `alpn` | Match ALPN such as `h2` or `http/1.1`. |
| `path` | Match HTTP path for WS/gRPC-style child. |
| `dest` | Explicit destination, or empty to use child listen/port. |
| `xver` | PROXY protocol version to send to child; commonly `0` or `2`. |

## Stream Settings

`streamSettings` is a combination of one `network` branch, one `security` branch, and optional extras.

Networks:

| `network` | Settings key | Fields |
| --- | --- | --- |
| `tcp` | `tcpSettings` | `acceptProxyProtocol`, optional `header` of `{type:"none"}` or `{type:"http", request, response}`. |
| `kcp` | `kcpSettings` | `mtu`, `tti`, `uplinkCapacity`, `downlinkCapacity`, `cwndMultiplier`, `maxSendingWindow`. |
| `ws` | `wsSettings` | `acceptProxyProtocol`, `path`, `host`, `headers`, `heartbeatPeriod`. |
| `grpc` | `grpcSettings` | `serviceName`, `authority`, `multiMode`. |
| `httpupgrade` | `httpupgradeSettings` | `acceptProxyProtocol`, `path`, `host`, `headers`. |
| `xhttp` | `xhttpSettings` | `path`, `host`, `mode`, padding/session/seq/uplink fields, `headers`, optional `xmux`; server ignores outbound-only knobs but links may carry them. |
| `hysteria` | `hysteriaSettings` | `version`, `auth`, `udpIdleTimeout`, optional `masquerade`. Only valid with Hysteria protocol. |

Security:

| `security` | Settings key | Fields |
| --- | --- | --- |
| `none` | none | No security payload. |
| `tls` | `tlsSettings` | `serverName`, versions, ciphers, `rejectUnknownSni`, certs, `alpn`, ECH fields, client `settings.fingerprint`, `echConfigList`, `pinnedPeerCertSha256`. |
| `reality` | `realitySettings` | `show`, `xver`, `target`, `serverNames[]`, `privateKey`, client `settings.publicKey`, `settings.fingerprint`, `settings.spiderX`, `shortIds[]`, optional ML-DSA fields. |

Extras:

| Field | Meaning |
| --- | --- |
| `sockopt` | Advanced socket options; use sparingly and preserve existing values. |
| `externalProxy` | Emits multiple share links through external proxies. |
| `finalmask` | Advanced mask configuration; preserve unless intentionally editing. |

Sniffing (routing-only example; preserve intentional destination override/FakeDNS behavior):

```json
{
  "enabled": true,
  "destOverride": ["http", "tls"],
  "metadataOnly": false,
  "routeOnly": true,
  "ipsExcluded": [],
  "domainsExcluded": []
}
```

Valid `destOverride`: `http`, `tls`, `quic`, `fakedns`.

