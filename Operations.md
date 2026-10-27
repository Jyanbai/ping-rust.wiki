# 运维管理

## 服务管理

```bash
sudo ping-rust service status
sudo ping-rust service restart
sudo ping-rust service stop
sudo ping-rust service start
```

也可以进入 `prs → 5) 运行管理`。固定 pin 来源的常规受管 profile 新增、修改端口、删除非最后节点会尝试 Verified Hot Reload，并验证 MainPID、服务状态与监听集合；失败恢复旧配置和服务状态。

## 日志

```bash
sudo journalctl -u shoes.service -n 100 --no-pager
sudo journalctl -u shoes.service -f
```

## 更新

```bash
sudo ping-rust self-update
sudo ping-rust self-update --version v0.2.0
```

主菜单 `6) 更新` 是 Update Center：提供 ping-rust 自更新、已验证 shoes pin、显式 Release 安装和状态检查。Release 安装固定为经过验收的 shoes `v0.3.6`（`SHOES_RELEASE_TAG`）；上游有更新 Release 时只显示“未经验证”提示，不会自动安装。已知较低 shoes Release 默认拒绝，需明确允许降级。自更新会验证 Release 来源、`SHA256SUMS` 与目标版本，使用原子替换并在失败时回滚。

## 备份和恢复

在 `prs → 9) 其他` 中选择备份或恢复。备份包含私钥、证书、密码、链式节点凭据和管理状态，应当按敏感文件保管。

## 端口与 BBR

“其他”菜单还提供 TCP/UDP 端口检查和 BBR 设置。BBR 会修改系统 sysctl，执行前应确认当前 VPS 内核支持。

## 卸载

```bash
sudo ping-rust uninstall
sudo ping-rust uninstall --purge
```

执行清除配置前先创建备份；敏感配置删除后可能无法恢复。

## Hot Reload 的 shoes 来源要求

热重载需要 `verified-pin` 来源，revision 必须是 `3737e07467387044e677ae7cf8b1c16d291f1b68`。shoes v0.3.6 watcher 监听配置父目录，源码去抖窗口为 5 秒；ping-rust 使用 10 秒超时和同目录原子替换，不再触碰额外锚点文件。默认一键安装使用 GitHub Release，因此不启用 Verified Hot Reload。新增、改端口、删除非最后节点只有在 MainPID 不变、服务 active、监听集合更新且 journal 只增加一次 `Servers ready` 时才算成功；unit 被修改或存在 drop-in 时使用受控重启。

在 `prs → 6) 更新 → shoes 内核` 中选择已验证固定 pin，或执行：

```bash
sudo ping-rust update --method cargo
```

源码编译需要 Rust、C linker、Git 和构建依赖，耗时取决于 CPU、磁盘和缓存。低于 1 GiB 内存不建议编译；需预留内存、swap 和磁盘空间。实测耗时与峰值见主仓库验收记录。切换成功后 provenance 才是 `verified-pin`。满足来源、unit、drop-in 和锚点条件后，监听变更才尝试热重载并验证 PID 与监听；验证失败恢复旧配置和服务。

