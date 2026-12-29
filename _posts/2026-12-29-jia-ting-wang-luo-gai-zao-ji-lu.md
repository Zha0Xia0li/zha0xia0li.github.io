---
title: 家庭网络改造记：NAS 里的 OpenWrt 当主路由，小米 AX6000 当有线中继 AP
date: '2026-12-29 00:00:00'
slug: jia-ting-wang-luo-gai-zao-ji-lu
categories:
- 折腾
tags:
- openWRT
- 路由器
- 小米
- 折腾
---
- 日期：2026-12-29
- 目标：光猫 → NAS 里的 OpenWrt 虚拟机（**主路由**：负责 DHCP + 科学上网）→ 小米 AX6000 路由器（**有线中继 AP**：只做无线 + 有线交换机）
- 最终网段：`192.168.50.0/24`（光猫 `192.168.1.1`、小米原厂 `192.168.31.1` 都不再用）

---

## 0. 一句话结果

现在家里是：**光猫 → NAS 里的 OpenWrt（主路由 + Nikki 科学上网）→ 小米 AX6000（有线中继 AP）**。
所有设备（手机、AppleTV、台式机、米家设备、摄像头……）统一从 OpenWrt 拿 `192.168.50.x` 的地址；PC 实测百度 200（直连）、Google 200、YouTube 200（走代理）。

> 关于「刷回官方固件」：这台小米 AX6000（型号 RA72）当天**没有下载固件包刷机**，它跑的一直是官方固件（1.0.140）。实际做的是**长按 Reset 恢复出厂**（IP 回到 192.168.31.1、Wi‑Fi 设置清空），然后重新走官方的「上网向导」，最后切成「有线中继」。

---

## 1. 最终拓扑

```
光猫（192.168.1.1，LAN 口，别插 IPTV 口）
  │  网线①
  ▼
┌───────────────── NAS Z4Pro-TA5K（192.168.50.101） ─────────────────┐
│  eth1（MAC 24:97:ed:2c:a3:4b）                                 │
│    └─ kvmbr1 ── vnet7 ──► OpenWrt eth1 = WAN（DHCP，拿到 192.168.1.4）│
│                                                               │
│  OpenWrt 虚拟机：4 vCPU / 4 GiB / 20 GB                        │
│    主路由 192.168.50.1/24 ｜ DHCP 100–249 ｜ Nikki 透明代理      │
│                                                               │
│  eth0（MAC 24:97:ed:2c:7c:3b）                                 │
│    └─ kvmbr0 ── vnet6 ──► OpenWrt eth0 = LAN（静态 192.168.50.1）  │
└───────────────────────────────────────────────────────────────┘
  │  网线②：NAS eth0 → 小米的 WAN 口（千兆口）
  ▼
小米 AX6000（RA72，有线中继 AP，自身 DHCP 关闭）
  ├─ Wi‑Fi：手机 / iPad / 笔记本 / 米家设备 / 摄像头 …
  └─ LAN 口：台式机等有线设备（网线③）
```

---

## 2. 设备与地址表

| 设备 | 地址 | 说明 |
|---|---|---|
| 光猫 | `192.168.1.1` | 上游；OpenWrt WAN 从它 DHCP 拿到 `192.168.1.4` |
| OpenWrt LAN（eth0） | `192.168.50.1/24` | 静态 |
| OpenWrt WAN（eth1） | `192.168.1.4`（DHCP） | 网关 192.168.1.1 |
| OpenWrt DHCP 池 | `192.168.50.100–249` | start=100、limit=150、租期 12h、`force=1` |
| NAS Z4Pro‑TA5K | `192.168.50.101` | 静态保留，MAC `24:97:ed:2c:7c:3b` |
| 台式机 DESKTOP‑98I2LVG | `192.168.50.103` | 静态保留，MAC `6c:72:b8:22:26:7f` |
| AppleTV | `192.168.50.102` | 静态保留，MAC `c0:95:6d:6a:51:27` |
| iPhone | `192.168.50.100` | 静态保留，MAC `7e:0d:0c:56:fb:0e` |
| 小米 AX6000（RA72） | **现在 `192.168.50.130`**，保留里已改成 `192.168.50.2`（未生效，见第 12 节） | MAC `c8:bf:4c:70:79:28`，主机名 MiWiFi‑RA72 |

日常入口：

| 用途 | 地址 |
|---|---|
| LuCI 后台 | http://192.168.50.1 （`root` / `密码不写入文档`，已中文 + MaoFan 主题） |
| Nikki 控制面板（Zashboard） | http://192.168.50.1:9090/ui （密钥 `***`） |
| 小米路由器后台 | http://192.168.50.130 （密码是向导里自己设的） |
| OpenWrt SSH | `ssh root@192.168.50.1` |
| NAS | `192.168.50.101`，SSH 端口 10000，账号 `189XXXX3942` |

---

## 3. 前置：NAS 上的 OpenWrt 虚拟机

| 项 | 值 |
|---|---|
| 虚拟机名 | `openwrt-router`（开机自启） |
| CPU / 内存 | 4 vCPU / 4 GiB（4194304 KiB） |
| 磁盘 | 20 GB qcow2：`/data_n009/data/udata/real/virt/vms/openwrt-router.qcow2` |
| 虚拟机配置 | `/data_n009/data/udata/real/virt/config/openwrt-router.xml` |
| 网卡 1（LAN） | `52:54:00:7a:50:01` → `kvmbr0` → 客机 `eth0` |
| 网卡 2（WAN） | `52:54:00:7a:50:02` → `kvmbr1` → 客机 `eth1` |
| 系统 | OpenWrt 25.12.7 `r33553-be3d18fc70`，x86/64，内核 6.12.122，**apk** 包管理（apk‑tools 3.0.5） |

NAS 宿主机的网络（`/etc/netplan/eth0.yaml`、`eth1.yaml`，渲染器 NetworkManager）：

- `eth0` ↔ `kvmbr0` → NAS 自己 `192.168.50.101`（DHCP 保留）
- `eth1` ↔ `kvmbr1` → 从光猫 DHCP 拿 `192.168.1.3`（WAN 侧，正常）

> 两个网桥的命名容易记反：**kvmbr0 = LAN 侧（接小米）**，**kvmbr1 = WAN 侧（接光猫）**；对应 NAS 物理口 eth0 = LAN 侧、eth1 = WAN 侧。

---

## 4. 第一步：规划 IP —— 为什么是 192.168.50.1

- 光猫占了 `192.168.1.0/24`，小米出厂默认 `192.168.31.0/24`，OpenWrt 主路由的 LAN 必须避开这两个 → 选了 **`192.168.50.0/24`**，OpenWrt 自己 `.1`。
- DHCP 池 `100–249`，100 以下留给静态设备（.100–.103 之前就定好了）。
- **走过的弯路**：一开始按「旁路由」设计，把 OpenWrt 设成 `192.168.31.2`、关了 DHCP、删了 WAN 接口；后来明确要「光猫 → NAS 里的 OpenWrt → 小米」的**主路由**方案，又改回 `192.168.50.1` + WAN DHCP + 开 DHCP。
  → 教训：**先定角色（主路由/旁路由）再定 IP**，旁路由和主路由的整套配置（接口、DHCP、防火墙）完全不一样。

---

## 5. 第二步：OpenWrt 主路由配置（uci 关键项）

```bash
# LAN（eth0，连小米一侧）
uci set network.lan.device='eth0'
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.50.1'
uci set network.lan.netmask='255.255.255.0'

# WAN（eth1，连光猫一侧）
uci set network.wan.device='eth1'
uci set network.wan.proto='dhcp'

# DHCP
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='150'
uci set dhcp.lan.leasetime='12h'
uci set dhcp.lan.force='1'     # 关键：见下面「坑」

uci commit
/etc/init.d/network reload
/etc/init.d/dnsmasq restart
```

**坑（必踩）：dnsmasq 不肯发 DHCP。** 小米还没切成 AP 时，LAN 上存在第二个 DHCP 服务器（就是小米自己），dnsmasq 探测到之后默认拒绝开 DHCP，日志里会提示另一台 DHCP 服务器。加上 `dhcp.lan.force='1'` 强制开启后才正常下发 `192.168.50.100–249`。

静态租约（`/etc/config/dhcp`，`dhcp.@host[n]`）：

| 主机名 | MAC | IP |
|---|---|---|
| Z4Pro‑TA5K | `24:97:ed:2c:7c:3b` | 192.168.50.101 |
| DESKTOP‑98I2LVG | `6c:72:b8:22:26:7f` | 192.168.50.103 |
| XiaolisAppleTV | `c0:95:6d:6a:51:27` | 192.168.50.102 |
| iPhone | `7e:0d:0c:56:fb:0e` | 192.168.50.100 |
| Xiaomi‑RA72 | `c8:bf:4c:70:79:28` | **192.168.50.2**（原 .130，待生效） |
| reserved‑130（临时占位） | `02:00:00:00:00:01` | 192.168.50.130 |

防火墙（默认 uci 结构即可）：

- **lan 区**：input/output/forward = ACCEPT，**masq = 0**
- **wan 区**：input REJECT、output ACCEPT、forward DROP，**masq = 1**，mtu_fix = 1
- **forwarding**：lan → wan

验证（在 OpenWrt 里）：

```bash
ip -4 -br addr          # eth0=192.168.50.1/24，eth1=192.168.1.4/24
ping -c 2 223.5.5.5     # 出外网通
cat /tmp/dhcp.leases    # 能看到各终端租约
```

---

## 6. 第三步：物理接线

| # | 从 | 到 | 说明 |
|---|---|---|---|
| ① | 光猫的 **LAN 口**（别插 IPTV 口） | NAS **eth1**（kvmbr1 侧，MAC …a3:4b） | 上游，OpenWrt WAN 从这里 DHCP |
| ② | NAS **eth0**（kvmbr0 侧，MAC …7c:3b） | 小米 AX6000 的 **WAN 口**（**千兆口**，不是 2.5G 口） | 下行，小米 AP 的上行 |
| ③ | 电脑 / 电视等有线设备 | 小米路由器的 **LAN 口** | 小米当交换机用 |

> 小米做有线中继时，上联必须插 **WAN 口**；而且这台 AX6000 的 2.5G 口没插线，所以向导会先报「2.5G 未检测到入户网线」——点「检测 1G 网口」就行。

---

## 7. 第四步：小米 AX6000 恢复官方状态 → 有线中继 AP

### 7.1 「刷回官方固件」实际上做的是恢复出厂

- 机器原本就是官方固件（RA72，固件版本 1.0.140），**没有刷任何固件包**。
- 操作：长按机身 Reset 键恢复出厂 → IP 回到 `192.168.31.1`、自己开 DHCP 发 `192.168.31.x`、Wi‑Fi 名和密码清空 → 重新走官方「上网向导」。
- ⚠️ 重置会把原来配好的 Wi‑Fi 名称/密码、管理密码全部清掉，所有无线设备都要重连一次。

### 7.2 坑：重置后小米在 192.168.31.1，电脑在 192.168.50.103 访问不到它

- 原因：PC 从 OpenWrt 拿到 50 段地址，OpenWrt 到 `192.168.31.0/24` 没有路由。
- 临时解法（访问完就删）：在 OpenWrt 的 LAN 口临时加一个 31 段地址 + 一条到 31 段的 SNAT，之后电脑就能打开 http://192.168.31.1 进小米后台：

```bash
ip addr add 192.168.31.250/24 dev eth0
nft add rule inet fw4 srcnat ip saddr 192.168.50.0/24 ip daddr 192.168.31.0/24 masquerade comment "temp-access-31"
```

访问完清理（当时这条规则的 handle 是 90，可以用 `nft -a list chain inet fw4 srcnat` 查）：

```bash
nft -a list chain inet fw4 srcnat          # 找到 temp-access-31 那条的 handle
nft delete rule inet fw4 srcnat handle 90
ip addr del 192.168.31.250/24 dev eth0
```

清理后验证：`ip -4 addr show eth0` 只剩 `192.168.50.1/24`，`nft list chain inet fw4 srcnat` 里没有 `temp-access-31`。

### 7.3 最终成功的操作路径（推荐照这个顺序）

1. 电脑/手机连小米 Wi‑Fi，浏览器打开 **http://192.168.31.1**（重置后直接进「上网向导」）。
2. 向导首页提示 **「2.5G 未检测到入户网线」** → 点 **「检测 1G 网口」**。
3. 「选择配置类型」→ 选 **「自动获取 IP（DHCP）」**（⚠️ 不要选「有线中继」）。
4. 按提示设好 **Wi‑Fi 名称 / 密码** 和 **管理密码**，走完向导。
5. 进到后台后：**常用设置 → 工作模式切换 → 有线中继模式** → 确认，等它重启（约 1 分钟）。
6. 成功后它会自动关掉自己的 DHCP，`192.168.31.1` 不再响应，自己向 OpenWrt 申请到 **192.168.50.130**（主机名 MiWiFi‑RA72，MAC `c8:bf:4c:70:79:28`）。
7. 验证：其它设备陆续从 OpenWrt 拿到 `192.168.50.x` 的租约；浏览器打开 http://192.168.50.130 能看到「小米路由器」后台。

### 7.4 坑：向导里直接选「有线中继」会卡在「正在配置中…」转圈（踩了两次）

- 现象：在「选择配置类型」直接点「有线中继」→ 页面一直「有线中继模式 — 正在配置中，请等待……」；之后 `192.168.31.1` 和 `192.168.50.1` 都不通、PC 拿不到 DHCP，连小米的 Wi‑Fi 都不广播了（它自己的网口被隔离在配置态）。
- 叠加的几个原因：
  1. 网线插在 1G WAN 口，但向导先检测 2.5G 口 → 必须先点「检测 1G 网口」；
  2. 中途把网线拔了再去选有线中继 → 没有上游，必定失败（页面会提示把网线插回）；
  3. 这个固件（1.0.140）向导里的「有线中继」分支容易卡死。
- 解法：**断电重启小米（拔电源等 10 秒再插，等 1–2 分钟）→ 回到上网向导 → 点「检测 1G 网口」→ 选「自动获取 IP（DHCP）」把基本设置走完 → 进后台「工作模式切换」里切「有线中继模式」。**
- 卡死后的恢复：拔电源 10 秒再插上，1–2 分钟后会重新回到上网向导。

### 7.5 收尾

- 删掉临时 `192.168.31.250` 和 `temp-access-31` 规则（见 7.2）。
- 在 OpenWrt 给小米加静态保留（`dhcp.@host[4]` = Xiaomi‑RA72）。
- 其它设备（Redmi 手机、iPad、Watch、米家、摄像头、音箱等）自动从 OpenWrt 拿到 50 段租约。

---

## 8. 第五步：NAS 主机自己从 192.168.31.223 换到 192.168.50.101

- 换网段后，NAS 的 `kvmbr0` 上还留着旧的 `192.168.31.223`（netplan 静态/dhcp 旧状态），要让它重新向 OpenWrt 拿 DHCP。
- 因为 SSH 进 NAS 走的就是这个网桥，**重连网络时 SSH 会当场断**，所以在 NAS 后台延迟执行：

```bash
setsid sh -c 'sleep 2; nmcli connection up netplan-kvmbr0' >/dev/null 2>&1 &
```

- 之后 NAS 拿到 `192.168.50.101`，旧的 `192.168.31.223` 消失；`eth1/kvmbr1` 从光猫拿 `192.168.1.3` 属于 WAN 侧，正常。

---

## 9. 第六步：Nikki（mihomo）科学上网

### 9.1 安装

OpenWrt 25.12 用的是 **apk**，不是 opkg。Nikki 官方源（`/etc/apk/repositories.d/customfeeds.list`）：

```
https://nikkinikki.pages.dev/openwrt-25.12/x86_64/nikki/packages.adb
```

```bash
apk update
apk add nikki luci-app-nikki luci-i18n-nikki-zh-cn
```

装完版本：`nikki 2026.12.12-r1`、`mihomo-alpha 2026.12.12`、`luci-app-nikki 1.27.0-r1`。

配置文件：我整理的 `miora-nikki-config-20261225.yaml` 放到 `/etc/nikki/profiles/main.yaml`，`nikki.config.profile='file:main.yaml'`。

### 9.2 当前生效的关键参数（`uci show nikki`）

| 项 | 值 |
|---|---|
| 运行模式 | `rule` |
| 端口 | HTTP 8080 / SOCKS 1080 / mixed 7890 / redirect **7891** / tproxy **7892** |
| DNS | `[::]:1053`，`fake-ip`，网段 `198.18.0.1/16` |
| 透明代理 | `tcp_mode=redirect`、`udp_mode=tun`、`ipv4_dns_hijack=1`、`ipv6_dns_hijack=0` |
| 入口设备 | `lan_inbound_device = eth0`（只劫持 LAN 口来的流量） |
| 控制 API | `[::]:9090`，`api_secret=***` |
| 面板认证 | `authentication=1`，用户名 `nikki` / 密码 `***` |

`nft list table inet nikki` 里能看到 `lan_dns_hijack`（eth0 来的 53 端口 → redirect 到 1053）、`lan_redirect`（TCP → 7891）、`lan_tun` 等。

### 9.3 坑：Zashboard 面板提示「密码不对，后端拒绝了这次请求」

- 不是密码错，是填的地方要填 **API 密钥（api_secret）= *****（请求头 `Authorization: Bearer ***`）。
- 「修改后端配置」弹窗正确填法：后端类型 **Clash**、协议 **HTTP**、主机 **192.168.50.1**、端口 **9090**、二级路径**留空**、密码 ******* → 点 **「重试」**（变绿）→ 再点 **「保存」**。改完密码不点重试直接保存是灰的。
- 服务端自测：`curl -H "Authorization: Bearer ***" http://192.168.50.1:9090/version` → 200，返回 `{"meta":true,"version":"alpha-af0c8cd"}`；不带鉴权是 401。

### 9.4 验证结果（台式机走以太网）

| 测试 | 结果 |
|---|---|
| `curl http://www.baidu.com` | 200，0.03s（直连） |
| `curl https://www.google.com` | 200（走代理） |
| `curl https://www.youtube.com` | 200（走代理） |
| `nslookup` | 返回 `198.18.x.x` 的 fake‑ip |
| 路由优先级 | 以太网 metric 25 < WLAN 30（WLAN 连着 iPhone 热点 172.20.10.x，不影响） |

### 9.5 插曲：小米还卡在配置态时，PC 的 DNS 一度不通

- 现象：PC 对 `192.168.50.1:53` 的 UDP DNS 无响应；`nft` 里 `lan_dns_hijack` 计数器不涨；`tcpdump` 看不到 UDP 53 的包，但到 9999/5353 的 UDP 和 ICMP 都通；OpenWrt 本机 `nslookup 127.0.0.1:1053` 正常（返回 fake‑ip）。
- 当时 PC 上发现 `FlClashHelperService` 在跑（系统代理 `ProxyEnable=0`）。
- 小米 AP 化成功之后，PC 的 DNS 经 50.1 自动恢复正常 → 没再追查。

---

## 10. 第七步：LuCI 美化、中文、手机 App 组件

### 10.1 MaoFan 主题（huladabang/luci-theme-maofan）

```bash
wget -qO /tmp/maofan-install.sh https://mao.fan/openwrt/theme/install.sh
sh /tmp/maofan-install.sh
```

- 装的是 **MaoFan 1.3.4-r1**（`maofan-data` / `luci-app-maofan` / `luci-theme-maofan`），脚本自动识别 apk、走 mao.fan CDN、校验 SHA256，并自动启用主题。
- `uci get luci.main.mediaurlbase` → `/luci-static/maofan`。
- 内置 `maofan-stun`（`/usr/libexec/maofan-stun`）；没装 `nlbwmon`，自动改用内核 conntrack 做单设备流量统计；`/etc/init.d/maofan-collector status` → running。

### 10.2 中文界面

```bash
apk update
apk add luci-i18n-base-zh-cn luci-i18n-firewall-zh-cn luci-i18n-package-manager-zh-cn luci-i18n-attendedsysupgrade-zh-cn
uci set luci.main.lang='zh_cn'
uci commit luci
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/uhttpd reload
```

### 10.3 手机 App「添加 OpenWrt」要求装的组件（apk 方式）

```bash
apk update
apk add luci-mod-rpc luci-lib-ipkg luci-compat
/etc/init.d/uhttpd restart
```

装完 14 个包（版本 26.362.59581~231d1eb），`ubus list` 里有 `luci`、`luci-rpc`、`rpc-sys`，`/ubus` JSON‑RPC 接口响应正常。

---

## 11. 坑汇总表

| # | 现象 | 原因 | 解法 |
|---|---|---|---|
| 1 | 按旁路由配好（192.168.31.2、关 DHCP、删 WAN）又推倒重来 | 一开始定位不清：旁路由 vs 主路由 | 改回主路由：LAN 192.168.50.1 + WAN DHCP + 开 DHCP；**先定角色再定 IP** |
| 2 | dnsmasq 不起 DHCP | LAN 上还有小米这个 DHCP 服务器，dnsmasq 默认拒绝 | `dhcp.lan.force=1` |
| 3 | 重置后打不开 192.168.31.1 | PC 在 50 段，OpenWrt 没有 31 段路由 | 临时加 `192.168.31.250/24` + fw4 srcnat masquerade（temp-access-31），用完删 |
| 4 | 小米向导「2.5G 未检测到入户网线」 | 网线插在 1G 口 | 点「检测 1G 网口」 |
| 5 | 向导里选「有线中继」转圈「正在配置中…」（两次） | 向导的有线中继分支对插口敏感 + 拔过线 | 断电重启 → 检测 1G → 选「自动获取 IP（DHCP）」走完 → 后台「工作模式切换」→ 有线中继 |
| 6 | 拔网线后再选有线中继 | 没有上游、拿不到地址 | 网线插回 WAN 口再走 |
| 7 | 卡配置态后 31.1 / 50.1 全不通、Wi‑Fi 不广播 | 小米网口被隔离在配置中 | 拔电源 10 秒重启，重新走向导 |
| 8 | NAS 不换到 50.101 | kvmbr0 上还留着旧 31.223 | `setsid` 延迟执行 `nmcli connection up netplan-kvmbr0` |
| 9 | Zashboard 弹「密码不对」 | 密码框要填 api_secret ***（Bearer），并先「重试」再「保存」 | 见 9.3 |
| 10 | 小米地址改 .2 不生效（断电重启仍是 .130） | 有线中继模式下它记住了旧地址，重启后不发 DHCP 请求 | 见第 12 节 |
| 11 | 阶段性 PC DNS 不通 | 小米还在配置态 + PC 上有 FlClash 服务 | 小米 AP 成功后自愈 |

---

## 12. 未收尾 / 待办：小米地址改成 192.168.50.2

**已做：**

- `uci set dhcp.@host[4].ip='192.168.50.2'` + commit + dnsmasq reload；
- 把 `/tmp/dhcp.leases` 里小米的旧租约行删掉（备份在 `/tmp/dhcp.leases.bak`）、重启 dnsmasq；
- 加了临时占位 `dhcp.@host[5]` = `reserved-130`（`02:00:00:00:00:01` → 192.168.50.130），防止这期间别的设备拿到 .130 跟小米撞。

**结果：** 断电重启后小米还是 .130，查 dnsmasq 日志**它根本没再发 DHCP 请求**；租约表里已经没有它了，但 `.130` 照样 ping 通、ARP 是小米的 MAC → 有线中继模式下它把 .130 当静态地址记住了。

**待做（二选一）：**

- a) 浏览器进 http://192.168.50.130 → 把上网方式改成「自动获取 IP（DHCP）」（或手动把 LAN 地址设为 192.168.50.2）；
- b) 后台「工作模式切换」切回路由模式，再切回有线中继，逼它重新走一遍 DHCP。

改成功后，把临时占位删掉：

```bash
uci delete dhcp.@host[5]
uci commit dhcp
/etc/init.d/dnsmasq reload
```

---

## 13. 常用检查命令

```bash
# —— OpenWrt 上 ——
ubus call system board | head -20
uci show network | grep -vE 'loopback|globals'
uci show dhcp | grep -E 'dhcp\.lan|host'
cat /tmp/dhcp.leases
nft list table inet nikki
/etc/init.d/nikki status
logread -e dnsmasq | tail -20

# —— 在 PC 上 ——
ipconfig
nslookup www.google.com 192.168.50.1
curl -I http://www.baidu.com
curl -I https://www.google.com
```

---

## 14. 备份 / 回滚提示

- OpenWrt 配置备份：LuCI → 系统 → 备份/升级 → 生成备份；或 SSH 里 `sysupgrade -b /tmp/backup.tar.gz`。
- 小米想回到「路由模式」：浏览器开小米后台 → 常用设置 → 工作模式切换 → 路由模式；恢复出厂按 Reset 10 秒。
- 想停用 OpenWrt 主路由：把光猫出来的线插回小米 WAN 口、NAS 那两根线拔掉即可，家里就回到「光猫 → 小米路由」的原始接法。