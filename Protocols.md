# 支持协议（v0.2.0）

| 菜单 | 协议 | 分级 |
|---:|---|---|
| 1 | TUIC v5 | 稳定 |
| 2 | Hysteria2 | 稳定 |
| 3 | Shadowsocks（含 SS2022 + ShadowTLS v3） | 稳定 |
| 4 | VLESS-REALITY-Vision | 稳定 |
| 5 | AnyTLS | 稳定 |
| 6 | VLESS-TLS-Vision | 稳定 |
| 7 | VLESS-WS-TLS | 稳定 |
| 8 | Trojan-TLS | 稳定 |
| 9 | Trojan-REALITY | 稳定 |
| 10 | VMess-WS-TLS | 稳定 |
| 11 | SOCKS5 | 稳定 |
| 12 | Snell v3 | 实验性 |
| 13 | NaiveProxy | 实验性 |
| 14 | VLESS-ENC（开发分支，未发版） | [使用与兼容要求](VLESS-ENC) |

Snell v3 和 NaiveProxy 的导出面受限，客户端兼容范围较窄。Snell v3 没有统一 URI；只对 Mihomo v3 明确支持的 `aes-128-gcm` 配置提供无损导出。NaiveProxy 的 sing-box 原生客户端依赖特定平台/构建，自签名证书仅适合测试。

H2MUX 客户端偏好也标为实验性：仅 VMess WebSocket TLS、VLESS WebSocket TLS 和 Trojan TLS 在已验证范围内开放；sing-box 导出携带设置，普通分享 URI/QR 不携带，Mihomo H2MUX 导出明确拒绝。

每个菜单项都是完整协议栈。候选配置先通过 `shoes --dry-run`，再原子提交；激活失败回滚。无法无损表达的客户端格式会返回明确错误，不生成伪 URI 或近似配置。

GitHub Release shoes v0.3.6 与固定 pin 均通过 H2MUX 本地 TCP 数据面验证（VMess/VLESS WebSocket TLS、Trojan TLS；sing-box 1.14.2 Trojan）。这不改变热重载只适用固定 pin 的限制。具体范围和 CI 证据见主仓库 `COMPLETION_AUDIT.md`。

## shoes v0.3.6 客户端要求与迁移

- REALITY 客户端需要 Xray **25.5.16 或更新版本**；外部握手验收使用 Xray 26.x。链式代理的 Reality 出口不再模拟 Chrome 指纹。
- shoes v0.3.3 改变了 Snell salt 长度。升级到 v0.3.6 后，`aes-128-gcm`、`aes-256-gcm` 和默认的 `chacha20-ietf-poly1305` 都应使用 Mihomo 分别测试；失败时重新生成密码并替换客户端配置，不要混用旧密码与新 cipher。
- v0.3.6 不接受旧的 `masks: '*.example.com'` 通配规则；ping-rust 会写成 `domain_pattern` 字符串数组。

## NaiveProxy 测试证书（PR #19，待发布）

自签测试模式生成的证书以当前时间减 1 小时为生效时间，按 CA/B Forum Ballot SC-081v3 时间表与证书的 notBefore 决定期限，并预留 1 天余量：2026-03-15 起 199 天、2027-03-15 起 99 天、2029-03-15 起 46 天，更早阶段为 397 天。期限会逐步缩短，2029 年起大约每 6 周需要重新生成一次；兼容性以客户端实测结果为准。添加和查看显示实际期限与 UTC 到期日期；`sudo prs status`、`service status` 和菜单服务状态在剩余不足该证书有效期的 1/3 或过期时警告。生产环境继续使用受信任证书；其他协议的自签生成方式不变。

到期后使用 `sudo prs regenerate-test-certificate <配置名称>`，或进入“更改配置 → 重新生成测试证书”。更新经过 shoes dry-run、原子提交、受控重启；失败恢复原证书、配置及服务状态。更新后重新导出客户端配置并信任新证书。此流程不跳过客户端证书验证。

v0.2.0 的 NaiveProxy 自签测试证书有效期过长，与 Chromium 系客户端不兼容。升级后，缺少有效期元数据的旧自签 profile，以及记录期限超过其 notBefore 所在阶段上限的证书（包括此前生成的 397 天证书），会提示重新生成；不会自动替换证书。有效期修复的实机客户端信任结果须以主仓库 COMPLETION_AUDIT.md 中的续验收为准。
