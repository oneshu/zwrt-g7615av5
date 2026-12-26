# zwrt-g7615av5

**ZTE ZXHN G7615AV5 专用固件仓库**，基于上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 `next` 分支维护。

- **基础**：ImmortalWrt 25.12-G7615AV5 / Linux 7.3.10（ZX279133 目标）
- **定位**：轻量级二级路由 / Wi-Fi 6 AP 固件，尽量贴近官方 ImmortalWrt 风格
- **布局**：兼容 ZTE-BootWeb 185 MiB 统一 UBI
- **界面**：官方 `immortalwrt/luci`（`openwrt-25.12` 分支）+ 原生 Bootstrap 主题 + 官方 SSH Banner；内置极简只读 `Status → NPU Offload`（`luci-app-zte-npu-status`）与 `Status → Overview` 摘要卡片

---

## 1. 硬件规格

| 子系统 | 硬件 / 驱动 | 说明 |
| --- | --- | --- |
| **SoC / CPU** | ZTE ZX279133（双核 Cortex-A53） | 512 MiB DDR3；受保护 `cpufreq`（`schedutil` + 60s 启动保护） |
| **Flash** | 256 MiB SPI-NAND（128 KiB PEB） | 原厂只读分区 + BootWeb 保留区 + 185 MiB 统一 UBI，详见[分区布局与启动链](#2-分区布局与启动链) |
| **2.5G 网口（`lan1`）** | ZTE ZX279051 / RTL8226B @ MDIO0 PHY1 | 经 ZX279201A XMAC3（`2500base-x`/`sgmii`）接 SoC `eth0`（10GBASE-R，UNI57）；`preferred-slave` 时钟角色 |
| **1G 网口（`lan2..lan4`）** | 内置 GE PHY `0xb/0xc/0xd` @ MDIO0 | 直连 SMAC1..3，由 `zx279133-ge` 管理 |
| **Wi-Fi 6（DBDC）** | MT7916（PCIe0 HIF2 `14c3:790a` + PCIe1 主控 `14c3:7906`） | `mt7915e` + 32 MiB WOE DDR（`0x93000000`）NPU Offload（Zero-CPU）；硬件 BA Reorder（32 BAID、自动回退软件重排）；校准由 `zte-wlan-caldata` 从 `/dev/mtd3(wlan)` 只读提取 |
| **NPU 硬件转发** | `zx279133-eth`（`19000000.ethernet`） | 4-way DDR 流表 + Cuckoo Hash + 硬件老化；与 WOE Wi-Fi 卸载、ZX279201 UNI56/57 卸载共存 |
| **硬件加解密** | BTTL SEC + TRNG（`zx279133-ipsec`） | 200 MHz，24 种算法 + `hw-aes-gcm-sg-zc`；PD1..PD3 被原厂 TrustZone 锁定，自动复用为 `1Q-Mux(PD0)` 模式 |
| **PON / FTTR** | GN28L95 (XG-PON) + GN25L95 (GPON) / UX3326 (FTTR) | 二级路由场景默认关闭光发射（`npu-pon disable_tx=1`）；不安装 `zte-fttrd`、`zte-meshd` 及 PON/FTTR/Mesh LuCI 页面 |
| **温控 / LED** | `zx279133-pvt` / `leds-zx279133-sr` | 无风扇被动散热；板级 thermal trips：85°C CPU 降频、100°C critical 关机；16-bit 串行移位寄存器前面板 LED |
| **物理按键** | `gpio-keys` | `reset`（`gpio1.9`）、`wps`（`gpio2.15`）、`wlan`（`gpio3.0`）；长按 `reset` 5 秒全灯闪烁并恢复出厂 |

---

## 2. 分区布局与启动链

当前设备采用 ZTE-BootWeb 布局（256 MiB SPI-NAND）：

```text
0x00000000   3 MiB   u-boot            只读，原厂引导
0x00300000   2 MiB   others            只读，原厂保留
0x00500000   2 MiB   parameter tags    只读，板卡参数 / MAC
0x00700000   2 MiB   wlan              只读，Wi-Fi 校准
0x00900000   8 MiB   usercfg           只读，原厂配置
0x01100000   6 MiB   middle            只读，BootWeb 恢复台 + ZXBW 状态
0x01700000  48 MiB   原厂 kernel1       BootWeb 启动链保留，不暴露给 Linux
0x04700000 185 MiB   ubi               统一动态 UBI
  ├─ ubi0:kernel        约 7.2 MiB     FIT 内核
  ├─ ubi0:rootfs        约 19.2 MiB    SquashFS 只读根
  └─ ubi0:rootfs_data   约 147.3 MiB   UBIFS overlay（可用约 120+ MiB）
```

启动流程（相对官方 ImmortalWrt 仅引导层引入 BootWeb，OS 启动框架保持原生）：

- **引导链**：原厂 U-Boot（未修改）→ `middle` 分区内的 BootWeb（按 `ZXBW` 标志选择 `owrt` / `bootweb` / `oem`）→ BootWeb 在移交控制权前动态改写 FIT 内的 FDT，将 UBI 固定为 `0x04700000` 起 185 MiB。
- **用户态启动**：保留官方 `base-files/lib/preinit`、`procd`、`mount_root` 核心逻辑，仅通过 `05_zte_ubi_overlay_prepare`（补建 `/dev/ubi0_*` 与缺失的 `rootfs_data`）和 `86_zte_wlan_caldata`（只读提取 Wi-Fi 校准）完成平台衔接。
- **注意事项**：不要尝试把原厂 `kernel1` 并入 UBI 或修改分区表；在线升级只写入 `ubi0:kernel` + `ubi0:rootfs`，`rootfs_data` 自动使用剩余空间。

---

## 3. 固件特性与裁剪

### 3.1 配置与软件裁剪

- **单一配置与守卫**：`configs/g7615av5.config` + `configs/check-g7615av5.sh`（GitHub Actions 与本机 Podman 构建共用）。
- **版本与横幅**：显示为 `ImmortalWrt 25.12-G7615AV5 (YYYY.MM.DD-<sha>) / LuCI openwrt-25.12 branch ...`，SSH 登录横幅保持官方 ImmortalWrt 风格。
- **预装**：`luci-theme-bootstrap`、`cpufreq`、`adguardhome`、`kmod-tcp-bbr`、`bind-dig`、`curl`、`htop`、`iperf3`、`openssh-sftp-server`。
- **排除**：`luci-theme-design`、`luci-app-cpufreq`、`luci-i18n-cpufreq-zh-cn`、`ttyd`、`usteer`、`wireguard-tools`、`luci-proto-wireguard`、`gre`、`luci-proto-gre`、`6in4`、`6rd`、`ds-lite`、`xfrm`、`luci-proto-xfrm`、`kmod-macsec`、`zte-fttrd`、`zte-meshd`、`kmod-nft-fullcone`、`zram-swap`、`kmod-zram`、`luci-app-fwupdate`、`fwupdate`（注：隧道类内核模块因被 `kmod-zte-fnoffload` 强依赖而保留在内核中）。
- **自定义界面**：仅保留极简只读 `luci-app-zte-npu-status`（`Status → NPU Offload` 中的 `Wi-Fi WOE NPU Offload (Zero-CPU)`、实时 SVG 吞吐图与 `Overview` 摘要卡片），直接读取内核 `debugfs`；不安装 `luci-app-zte-sqm`、`sqm-npu-policy`、`npu-qos`、`luci-app-zte-pon`(+i18n)、`luci-app-zte-fttr`、`luci-app-zte-mesh`。底层 NPU 硬件转发（`kmod-zte-npu` / `kmod-zte-fnoffload`）与 `zte-pon-tools` 保留。
- **软件源与时间**：`feeds.conf.default` 使用官方 `immortalwrt/luci`（`openwrt-25.12`，pin `3724a7e1`）与 `immortalwrt/packages`；默认 APK 镜像为 `downloads.immortalwrt.org`。`97-zte-ntp-defaults` 在缺失 `system.ntp.server` 时补入国内优先 NTP 列表，避免时钟停留在构建时间导致代理握手失败。

### 3.2 Wi-Fi / NPU / 网络核心优化

- **MT7916 WOE 零 CPU 卸载**：
  - M0–M6 融合加固、32 BAID 硬件重排、WA 自动 BA、Per-STA 硬件 AQL、WOE L1/full SER 时序修复。
  - IDM `Q16..Q23` NAPI 背压防丢帧，替代 `punt_q` 硬丢包。
  - ADDBA 绕过拥堵队列并停建无用 TID `1/4/6` BA 会话（上游 #584），防止 BAID 槽位耗尽。
  - 修复 WLTBL `wifi_bss_idx` 位域错位并阻止已删 AP 分配动态卸载口（上游 #576）。
  - WOE 重排卡死自动回退软件重排（`zte_woe_desync_ms=5000`、`MIN_AIR_US=8000`、误报秒回切降级 `dev_dbg`，`zte_woe_reorder_heal=0` 可关闭）。
- **双频漫游与 NPU 转发**：
  - `hostapd` 仅在认证通过后剪枝旧关联 + `mt7915` 清理旧 STA RX 搜索表（上游 #609）。
  - 桥接 FDB MAC 迁移自动淘汰旧的硬件卸载流表（上游 #585），减少双频切换后的短时断流。
  - 4-way DDR hash 流表 + companion 端口 pacing；纯 Wi-Fi 桥 SPA MAC 卸载（上游 #594）；tunnel netdev 作为 software-only flowtable 成员。
  - 仅在 XMAC `RX_IPC` 端口信任 RX checksum 并校验 TUN GSO（上游 #575）；TUN 下行改用 RCU 安全查询。
  - 直连 1G 口对齐原厂 SMAC 初始化，启用 802.3x RX PAUSE 与 `ethtool -r`（上游 #577/#596）；IPv6 路由 UDP checksum `0xffff` 保真。
  - conntrack 超时对齐原厂：`tcp_established=7500s`、`udp=30s`、`udp_stream=180s`（上游 #573）。
- **双核 IRQ 与中断调优**：
  - `zx279132-cpufreq` 静态分核：CPU0 承接 `ethernet` + `zx279133-idm-local` + `mt7915e-hif`，CPU1 承接 `mt7915e` + `zx-woe-tx/rx` + `zx279133-idm-wifi`。
  - ZX279133 WOE `CPU_DMAD` 完成中断合并（`THD=16`），`zx133_woe_tx_irq()` 合并锁/MMIO 清中断并跳过空闲 `hw_tx_doorbell` 端口，TKPLA 使用普通优先级 tasklet。
- **硬件加解密与升级**：
  - BTTL SEC cached arena / 0-IRQ PD0-mux、PD0 队列满 `MAY_BACKLOG` 自动排队（上游 #533）、NIC SG/GSO。
  - BootWeb 统一 UBI `sysupgrade`（上游 #403，含 FIT magic / rootfs 类型 / 容量预算校验）与 `base-files` 并发 `CONFFILES` 临时文件竞态修复。

### 3.3 安全基线

- 已回移 OpenWrt **25.12.7** 包级安全修复：
  - `dnsmasq` 补丁 028–036（DHCP/DHCPv6 OOB、DNSSEC validation、UDP upstream 等）
  - `odhcpd` 升级至 `2026-12-14`（`f2d9ebda`），保留本地 ZWRT 补丁 001–006 与默认配置
  - `hostapd` / `wpa_supplicant` 补丁 040–043（PMKSA/AKMP、SAE H2E、mesh AMPE、RADIUS Message-Authenticator）；移除 `050-Fix-OpenWrt-13156.patch` 修复跨 BSS 关联剪枝（上游 #609）
  - `procd` hotplug 沙箱逃逸修复、`ustream-ssl` 001/002、`iwinfo` 升级至 `2026-12-16`（`fddb864`）、`ca-certificates` 升级至 `20261130`
- `uhttpd` 固定为 `2026-11-05`（`93b05e0b`），修复 `/ubus` `list` 堆损坏（GHSA-788h-w5m4-j5xv）。
- `openssl` 3.5.10 / `mbedtls` 3.6.8 / `zlib` 1.3.2 / `dropbear` 2026.95 / `libubox` / `ucode` / `musl` 已与 25.12.7 对齐。

---

## 4. 编译与升级

### 4.1 GitHub Actions 云编译

```bash
gh workflow run build-g7615av5.yml \
  --repo oneshu/zwrt-g7615av5 \
  --ref next \
  -f publish_release=true
```

工作流 `.github/workflows/build-g7615av5.yml` 自动集成 [vhu231/ZWRT-G7615AV5](https://github.com/vhu231/ZWRT-G7615AV5) 的 `apply_bootweb_support.sh --with-userland`（含 `zte-boot`），使用 `--no-install-recommends` 精简构建依赖、`dl/` + `ccache` + `toolchain` 三层缓存（精确命中跳过重复保存）与 `ccache -s` 统计，并通过 `configs/check-g7615av5.sh` 校验 `.config` 与 `.manifest`。完成后约 20–25 分钟自动发布 `zwrt-zte-zx279133-zte_g7615av5-squashfs-sysupgrade.bin` 到 GitHub Releases。

### 4.2 路由器升级

- 首次从原厂刷入：按 ZTE-BootWeb / `vhu231/ZWRT-G7615AV5` 流程建立 185 MiB 统一 UBI 并刷入。
- 后续升级：LuCI（`System → Backup / Flash Firmware`）或 SSH `sysupgrade`，勾选保留配置即可。
- **不要**在 BootWeb 布局下使用 `sysupgrade -F` 强刷，也不要重新格式化原厂分区。
- 配置与 `/usr/local/bin/` 等持久化文件会保留；额外软件可用 `apk add` 补装（如 `shadowsocks-rust`）。

---

## 5. 上游同步策略

同步上游 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) `next` 时只挑选 G7615AV5 相关内容：

- **纳入**：`zx279133` 公共驱动（NPU/WOE/BA Reorder/IPsec/PHY `zx279051`）、`zx279133-zte-g7615av5.dts`、`package/kernel/mt76/`、G7615AV5 实际使用的 `package/zte/*` 底层包、`target/linux/zte/image/` 平台文件。
- **安全与 LuCI**：跟随官方 `immortalwrt/luci` / `immortalwrt/packages` 的 `openwrt-25.12` 分支；不重新引入 `fxfall/luci` 的自定义界面提交。
- **跳过**：其他板卡（F7615 系列、G7615V2/A、G7715V5、HX5-FM1Pro、ZX279131/128 等）、已移除的自定义 UI 包、`zmesh` 迁移、`luci-app-prism` / `lumen` / `iptv` 等未启用重型套件。
- **特别不合并**：`PON 光模块默认开启 / 自动 GPON`（与二级路由关光发射定位相反）、G7615V2 专用 FTTR 接收配置等。

---

## 6. 关键文件索引

```text
configs/
  ├── g7615av5.config                                     # G7615AV5 单一配置源
  └── check-g7615av5.sh                                   # defconfig / manifest 共享包守卫
.github/workflows/build-g7615av5.yml                      # 云编译与 Release 发布流水线
target/linux/zte/files/arch/arm64/boot/dts/zte/
  ├── zx279133-zte-g7615av5.dts                           # G7615AV5 板级设备树
  ├── zx279133-zte-g7615av5-thermal.dtsi                  # 85°C passive / 100°C critical 热保护
  ├── zx279133-xgpon-onu.dtsi                             # ZX279133 XG-PON ONU 公共模板
  └── zx279133.dtsi                                       # SoC 基础定义
target/linux/zte/image/
  ├── Config.in                                           # 目标平台依赖选择
  ├── Makefile                                            # 镜像打包公共规则
  └── boards/community/zte_g7615av5.mk                    # G7615AV5 镜像与默认包定义
target/linux/zte/patches-7.3/
  ├── 257-crypto-zx279133-ipsec.patch                     # BTTL SEC 硬件加解密
  ├── 258-crypto-zx279133-ipsec-ktls-opt.patch            # PD0 复用优化与 SEC 队列满 backlog 排队
  ├── 260-net-phy-zx279051.patch                          # ZX279051 2.5G PHY 驱动（含千兆降速修复）
  ├── 428-net-zx279133-wifi-woe-offload.patch             # WOE 零 CPU 卸载、TX IRQ 合并、M0–M6 加固、BA 重排
  ├── 431-net-zx279133-10gbaser-qmg32b-companion.patch    # ZX279201 10GBASE-R 伴生交换机通道
  ├── 737-net-zx279133-v3-zfp-debrand-phy-pon-tnl-mesh.patch # ZFP4/PPU、WLTBL、1G PAUSE/ethtool、pure Wi-Fi bridge
  ├── 739-net-zx279133-fttr-uni56-datapath.patch          # FTTR UNI56 数据路径（内核侧）
  └── 741-net-zx279132-g7615-wan-lan-up-port.patch        # WAN/LAN 多端口、硬件桥、FDB 迁移与 RCU 查询
package/kernel/mt76/                                      # MT7916 驱动、200-* WOE 卸载与 300-* 漫游 RX 搜索表修复
package/zte/luci-app-zte-npu-status/                      # 极简只读 Status -> NPU Offload 与首页摘要
package/zte/zte-wlan-caldata/                             # preinit / hotplug Wi-Fi 校准提取
target/linux/zte/zx279133/base-files/
  ├── etc/init.d/zx279132-cpufreq                         # 双核 ZX279133 / 四核 ZX279132 静态 IRQ 分核与调优
  ├── etc/sysctl.d/12-sr1010-conntrack.conf               # conntrack 超时（7500s / 30s / 180s）与流表老化
  └── etc/uci-defaults/97-zte-ntp-defaults                # 国内优先 NTP 服务器兜底
```

---

## 7. 已知正常的日志（排查排雷）

以下日志属于 G7615AV5 硬件特性或 ZWRT 预期机制，**并非故障**：

| 日志关键字 | 实际原因 |
| --- | --- |
| `mt7915e 0001:01:00.0: eeprom load fail, use default bin` | DTS 未写 `mediatek,eeprom-file`，驱动回退默认路径，而 `86_zte_wlan_caldata` 已将其软链到真实出厂校准文件 `/tmp/zte-wlan/mt7916_eeprom.bin` |
| `zx279133-ipsec ... dedicated PD1..PD3 unavailable; multiplexed ... onto shared PD0` | 原厂 SecBoot/TrustZone 锁定副队列，驱动自动复用 PD0（`1Q-Mux`） |
| `eth0 (uninitialized): fixed link full duplex 10000Mbps not recognised` | Linux `phylink` 解析 10G `fixed-link` 的常规日志噪音，随后正常以 `10Gbps/Full` 拉起 |
| `i2c i2c-1: Not I2C compliant: can't read SCL` | 辅助 GPON 光模块总线 `i2c-gpon-bob` 使用 `i2c-gpio,scl-output-only`（匹配原厂焊盘） |
| `hostapd: ACS: Survey for freq xxxx is missing noise floor` | 上游 `mt7915e` 在部分信道不上报底噪的常见现象，不影响 ACS 选道 |
| `mt7915-woe: wcid ... HW->SW reorder` / `SW->HW reorder` | WOE 硬件 BA 重排自愈保护机制：检测到窗口失步时临时切回 `mt76` 软件重排防断流，对齐后自动切回硬件重排 |

---

## 8. License

- 本仓库独立新增内容（文档、构建工作流、配置与脚本）采用 **MIT + NO CLAUDE License**（`MITNC-1.0`，`SPDX-License-Identifier: LicenseRef-MITNC-1.0`），完整条款见 [LICENSE](LICENSE)。
- 上游 OpenWrt / ImmortalWrt / ZWRT 及 Linux 内核原有组件遵循其原始许可证（见 [COPYING](COPYING) 与 `LICENSES/`）。
