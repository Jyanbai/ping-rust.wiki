# 运维管理

## 服务管理

```bash
sudo ping-rust service status
sudo ping-rust service restart
sudo ping-rust service stop
sudo ping-rust service start
```

也可以进入 `prs → 5) 运行管理`。

## 日志

```bash
sudo journalctl -u shoes.service -n 100 --no-pager
sudo journalctl -u shoes.service -f
```

## 更新

```bash
sudo ping-rust self-update
sudo ping-rust self-update --version v0.1.12
```

自更新会验证 Release 来源、`SHA256SUMS` 与目标版本，使用原子替换并在失败时回滚。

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
