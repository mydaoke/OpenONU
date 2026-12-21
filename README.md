# OpenONU 定制固件（Nokia XG-040G-MD / Airoha AN7581）

基于 [OpenONU/OpenONU](https://github.com/OpenONU/OpenONU) 上游裁剪定制，**仅编译 Nokia XG-040G-MD 标准 UBI 固件（`.itb`）**。

## 登录

- 管理地址：**http://192.168.1.1**（HTTP，非 HTTPS）
- 用户名：`root`，默认**无密码**（首次登录后请立即设置密码）

## 云编译

- 工作流：[`.github/workflows/build-firmware.yml`](.github/workflows/build-firmware.yml)
- 触发：
  - 手动：`Actions` → `Build OpenONU XG-040G-MD UBI` → `Run workflow`
  - 定时：北京时间每周一 03:00（UTC 周日 19:00）检查上游 `OpenONU/OpenONU` 是否有新提交，有则自动编译
- Release：只保留最近 3 个，旧的自动删除（含 tag）

## 组件清单

### 保留（上游）
- `luci-app-airoha-npu`：Airoha SoC 状态（NPU / CPU / Frame Engine）
- 内核 eBPF / BTF / kprobes / cgroup2 / XDP（Linux 7.4）
- OpenWrt 基础架构、PON/IPTV、FullCone NAT、硬件 flowtable、USB3 存储、WireGuard/Tailscale、常用底层模块与诊断工具

### 剔除
- 主题：OpenONU 主题（改用 Argon）
- 代理：DAE、Xray 及其 geoip/geosite
- 非必要：Samba4 NAS、hd-idle、SQM、RTL9617C / AN7583 / ZTE 平台组件

### 新增
| 组件 | 包 |
|---|---|
| Argon 主题 | `luci-theme-argon` + `luci-i18n-argon-config-zh-cn` |
| Tailscale NG | `luci-app-tailscale-ng` + 中文包 |
| 上网时间控制 | `luci-app-timecontrol`（FW4 nftables） |
| KMS 服务器 | `vlmcsd` + `luci-app-vlmcsd` + 中文包 |
| 网络唤醒 | `luci-app-wol` + 中文包 |
| SmartDNS | `smartdns` + `luci-app-smartdns` + 中文包 |
| NATMap | `natmap` + `luci-app-natmap` + 中文包 |
| ghboost（GitHub 加速） | `ghboost` + `luci-app-ghboost` |
| RTP2HTTPD | `rtp2httpd` + `luci-app-rtp2httpd` |
| TTYD | `luci-app-ttyd` + 中文包 |
| DDNS | `ddns-scripts` + DNSPod / Cloudflare / 阿里云扩展 + `luci-app-ddns` + 中文包 |

所有第三方源均在 [`feeds.conf.default`](feeds.conf.default) 中固定版本，`vlmcsd` 与 `luci-app-vlmcsd` 从 ImmortalWrt 固定 commit 内置到 [`package/`](package/) 以避免整套 feed 冲突。

> 警告：严禁跨芯片/跨机型刷机。XG-040G-MD 使用标准 UBI 版（`-usb-sfp` 改机版不在本构建范围内）。刷机前备份 `factory` / `bosa` / `ri` / `reservearea` 等校准分区。
