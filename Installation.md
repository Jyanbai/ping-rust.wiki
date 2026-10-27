# 安装说明

## 支持环境

- Ubuntu 22.04 / 24.04
- Debian 12
- Rocky Linux 9 / AlmaLinux 9
- x86_64 与 aarch64
- systemd

## 一键安装（推荐）

```bash
bash <(curl --proto '=https' --tlsv1.2 -fsSL \
  https://raw.githubusercontent.com/Jyanbai/ping-rust/main/scripts/install.sh)
```

默认流程：

1. 检测 CPU 架构；
2. 下载对应的 musl 静态二进制；
3. 验证 `SHA256SUMS`；
4. 原子安装到 `/usr/local/bin/ping-rust`；
5. 创建 `prs` 快捷命令；
6. 安装 shoes；
7. 自动部署随机端口 VLESS-REALITY 并输出分享链接。

## 安装选项

```bash
# 指定版本
bash scripts/install.sh --version v0.2.0

# 只安装管理工具，不部署 Reality
bash scripts/install.sh --no-bootstrap

# 指定目录
bash scripts/install.sh --install-dir /usr/local/bin
```

## 从 crates.io 安装

```bash
cargo install ping-rust --locked
sudo ping-rust
```

该方式需要 Rust、C linker、Git、CA 证书和常用构建工具。低内存 VPS 更推荐使用预编译静态二进制。

## 验证

```bash
ping-rust --version
command -v prs
sudo systemctl status shoes.service
```

## Hot Reload 的 shoes 来源要求

默认安装、bootstrap、新增节点时的自动安装与 `update --method release` 只安装经过验收的固定 shoes Release（当前 `v0.3.6`，即源码中的 `SHOES_RELEASE_TAG`），不跟随上游 latest。上游发布更新版本时，Update Center 只提示“上游有更新版本 vX（未经验证）”，不会自动安装。

热重载需要 `verified-pin` 来源，revision 必须是 `3737e07467387044e677ae7cf8b1c16d291f1b68`。shoes v0.3.6 监听配置父目录，去抖窗口为 5 秒；ping-rust 等待 10 秒并用同目录原子替换触发 watcher。默认一键安装使用 GitHub Release，因此不启用 Verified Hot Reload。新增、改端口、删除非最后节点会在 MainPID 不变且监听集合符合预期时成功；unit 被修改或存在 drop-in 时使用受控重启。

在 `prs → 6) 更新 → shoes 内核` 中选择已验证固定 pin，或执行：

```bash
sudo ping-rust update --method cargo
```

源码编译需要 Rust、C linker、Git 和构建依赖，耗时取决于 CPU、磁盘和缓存。低于 1 GiB 内存不建议编译；需预留内存、swap 和磁盘空间。实测耗时与峰值见主仓库验收记录。切换成功后 provenance 才是 `verified-pin`。满足来源、unit、drop-in 和锚点条件后，监听变更才尝试热重载并验证 PID 与监听；验证失败恢复旧配置和服务。

