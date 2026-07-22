# 支持协议

## 服务端快速预设

| 菜单 | 协议 |
|---:|---|
| 1 | TUIC v5 |
| 2 | Hysteria2 |
| 3 | Shadowsocks |
| 4 | VLESS-REALITY-Vision（推荐） |
| 5 | AnyTLS |
| 6 | VLESS-TLS-Vision |
| 7 | VLESS-WS-TLS |
| 8 | Trojan-TLS |
| 9 | Trojan-REALITY |
| 10 | VMess-WS-TLS |

每个菜单项都是经过约束的完整协议栈，不要求用户组合传输层、安全层和内层协议。配置在写入前必须通过 shoes `--dry-run`，服务激活失败会自动回滚。

## 客户端导出

ping-rust 会输出协议分享链接，并可导出 Clash Meta、sing-box 与 Nekobox 格式。由于客户端能力不同，无法无损表达的组合会明确报错，不会静默丢失字段。

## 链式出口

当前链式代理支持 SOCKS5、HTTP/HTTPS、Shadowsocks、VLESS TCP/TLS/Reality/WebSocket 和 Trojan TLS/WebSocket。

Hysteria2、TUIC、WireGuard/WARP 暂不能作为 shoes 链式出口。详情参见[链式代理](Chain-Proxy)。
