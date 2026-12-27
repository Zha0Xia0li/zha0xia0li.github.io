---
title: 小米 AX6000 刷机记：OpenWrt、Nikki 透明代理、MaoFan 主题一次记全
date: '2026-12-27 00:00:00'
slug: xiao-mi-ax6000-shua-ji
categories:
- 折腾
tags:
- openWRT
- 路由器
- 小米
- 折腾
---

先说结论：刷机本身不难，XMiR-Patcher 一个菜单工具下去就完事。真正花时间的是三件事——两台「AX6000」认错型号、固件太新 SSH 固化不住、改 IP 把自己搞失联，最后这个坑我踩了三次。刷机只是开头，刷完装 Nikki 透明代理和 MaoFan 主题又踩了十几个坑，最离谱的是自制了一个 GeoIP 库，结果全网流量连百度都送进了代理。下面一次记全。

## 一、先认机型

小米有两台「AX6000」，硬件完全不同，固件不通用：

- **小米 AX6000（RA72）**，高通 IPQ5018，本文就是它；
- **红米 AX6000（RB06）**，联发科 MT7986A，不适用。

动手前看底部标签，或登录后台读硬件代号，确认是 RA72。刷错固件直接变砖，没有商量。

## 二、要准备的东西

| 文件 | 用途 |
|---|---|
| 小米原厂 1.0.122 固件 `miwifi_ra72_firmware_87010_1.0.122.bin` | 降级 / 将来恢复原厂 |
| `openwrt-25.12.7-qualcommax-ipq50xx-xiaomi_ax6000-initramfs-factory.ubi` | OpenWrt 过渡系统 |
| `openwrt-25.12.7-qualcommax-ipq50xx-xiaomi_ax6000-squashfs-sysupgrade.bin` | OpenWrt 正式系统 |
| XMiR-Patcher | 开 SSH、备份、刷机一体，自带 run.bat，不用装 Python 环境 |

下载完先校验再动手：OpenWrt 官方有 sha256sums，原厂固件 MD5 是 `78b862f02b9010796b0da587b8b87010`。

## 三、刷机五步

### 1. 降级到 1.0.122

初始固件 1.0.140 太新，社区报告过「开 SSH 成功但重启失效」，降级到已验证的 1.0.122 最稳。原厂后台「常用设置 → 系统状态 → 手动升级」上传即可；若提示禁止降级，把升级页面地址栏末尾的 `0` 改成 `1` 绕过。

### 2. 开 SSH + 完整备份（最重要的一步）

双击 `run.bat`，菜单输入：`2` 连接设备 → `3` 读设备信息（确认 RA72、分区表）→ **`4` 创建完整备份** → `6` 装永久 SSH（重启仍有效）→ `9` 重启。

备份会把 25 个分区全部 dump 到 `backups\`，其中 **ART（无线校准，含 MAC）、bdata、Bootloader 是救砖唯一凭据**。备份没确认完整之前，绝对不要往下刷；窗口别关。

### 3. 刷过渡系统（initramfs）

把 `.ubi` 单独复制到 `firmware\` 目录（该目录只放这一个文件），菜单 `7` 安装固件。工具会刷非当前启动分区、切启动标志、重启。期间 SSH 断开、网卡重连、指示灯乱跳都正常，但**不要断电、拔网线、关窗口**。重启后浏览器开 `192.168.1.1`，看到 LuCI 就成功。

### 4. 装正式系统（sysupgrade）

进临时 OpenWrt 的 LuCI，`System → Backup / Flash Firmware` 上传 `.bin`，**不要勾 Keep settings**。等写入重启，页面断开正常，别反复刷新。重启后设 root 密码，刷机完成。

### 5. 刷机后配置

| 项目 | 配置 |
|---|---|
| LAN IP | 192.168.50.1（避开光猫 1.x 和 NAS 31.x） |
| WAN | DHCP，光猫拨号 |
| 主 5G | 启用 radio2（QCN9074，4x4，可跑 160MHz），禁用 radio0（QCA9887，IoT 辅助 5G） |

WiFi 名密码、root 密码自己设，不在这里贴。

## 四、刷完当天先做三件事

### 4.1 修「能连上但上不了网」

手机能关联 WiFi，但打不开网页、DHCP 拿不到地址。根因是 `wireless.wifinet3`（2.4G）缺 `option network 'lan'`——AP 起来了但没加入 br-lan，DHCP/转发都不通。

```sh
cp /etc/config/wireless /etc/config/wireless.bak
uci set wireless.wifinet3.network='lan'
uci commit wireless
wifi reload
```

### 4.2 开 5G SSID

原配置只有 radio1 上的 2.4G 接口，在 radio2 上新建 `wifinet4`：与 2.4G 同名、`network='lan'`、country CN、ch149、HE80。`wifi reload` 后 phy2-ap0 上线加入 br-lan。

### 4.3 LuCI 中文化

```sh
apk add luci-i18n-base-zh-cn luci-i18n-firewall-zh-cn \
        luci-i18n-package-manager-zh-cn luci-i18n-attendedsysupgrade-zh-cn
uci set luci.main.lang='zh_cn'
uci commit luci
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd reload
/etc/init.d/uhttpd reload
```

## 五、Nikki 透明代理（mihomo）

目标：装 Nikki 插件，让局域网透明代理生效，设备不用设任何代理。

### 5.1 找包、下载（坑：GitHub 直连极慢）

OpenWrt 官方源里没有 nikki，去 GitHub Release 找 `nikkinikki-org/OpenWrt-nikki`，本机架构对应 `nikki_aarch64_cortex-a53-openwrt-25.12.tar.gz`（约 40MB）。直连只有几十 KB/s，下不完；用 gh-proxy.com / ghproxy.net 双镜像加 8 线程 Range 分片，下完拼回。

### 5.2 上传（坑：没有 sftp-server）

paramiko 的 `open_sftp()` 报 EOF——路由器没装 sftp-server。改用 SSH exec 通道直接写文件：`ssh.exec_command("cat > /tmp/nikkipkg/xxx.apk")`，往 channel 里 sendall，二进制安全。`/tmp` 是内存盘，不占 flash。

### 5.3 安装（坑：官方源拉 yq 卡死 → 换清华镜像）

```sh
apk add --allow-untrusted /tmp/nikkipkg/mihomo-meta-1.19.35.apk
```

装完主体后 `apk add` 其余包时，apk 会顺带去 downloads.openwrt.org 拉依赖，卡在 `yq` 半天没动静。kill 掉，本机从清华镜像 `mirrors.tuna.tsinghua.edu.cn/openwrt/releases/25.12.7/` 下 9 个依赖（yq、curl、libcurl4、libnghttp2-14、kmod 的 tproxy/socket 五件套），上传后 `apk add --allow-untrusted /tmp/nikkipkg/*.apk` 本地装齐。

### 5.4 部署配置

YAML 配置放到 `/etc/nikki/profiles/`，UCI 关键几行：

```sh
uci set nikki.config.enabled='1'
uci set nikki.config.profile='file:<你的配置>.yaml'
uci set nikki.mixin.ipv6='0'          # 路由器无 IPv6 WAN，关掉
uci commit nikki
```

mixin 其余用默认值：TCP 透明代理 7891、UDP 走 tun、DNS 劫持监听 1053、fake-ip 198.18.0.1/16。mixin 合并后的最终运行配置在 `/etc/nikki/run/config.yaml`，每次启动重新生成。

### 5.5 首次启动（坑：卡在下载 geoip.metadb）

启动后 core.log 显示 mihomo 自己去 GitHub 下 `geoip.metadb`，5KB/s，8.6MB 下不完。kill 掉，本机从 jsdelivr 下好上传到 `/etc/nikki/run/geoip.metadb`（文件存在就不会再去下）；顺手把 UCI 里 4 个 geo 下载地址全指到 jsdelivr，以后重下不再卡 GitHub。

### 5.6 验证

app.log 关键行：`Mixin... → Check passed → [Core] Start → [Proxy] Enabled → TUN device is online → Hijack successful`。路由器上 `curl -x http://<账号>:***@127.0.0.1:7890 https://www.google.com/generate_204` 回 204；局域网 PC 不设任何代理，Google/YouTube/GitHub/ChatGPT 全通，百度走直连，DNS 解析返回 fake-ip。

### 5.7 面板（坑：UI 下载 EOF）

第一次启动 core.log 报 `Error downloading UI ... EOF`——节点还没就绪，直连拉 zip 超时。重启 Nikki（这时节点已就绪），自动经代理下好；我从镜像下官方 zip 解压后与路由器上 323 个文件逐一 MD5 比对，全部一致。访问 `http://192.168.50.1:9090/ui/`，或 LuCI 里「打开面板」按钮带参数直接跳。

## 六、腾空间

优化前 overlay 已用 45.1MB / 60MB，只剩 11.8MB。要装主题，得先腾地方。

### 6.1 GeoIP（先踩了一个坑：自制库不认）

我想着「更完美」，用 `mmdb_writer` 从完整库自己导出一个只含 CN 的 mmdb（85KB）。结果 mihomo 不认：日志看着正常，但 `GEOIP,CN` 一条都不匹配，连百度都走了代理。立刻回滚。可行方案是官方精简库 `geoip-lite.metadb`（0.4MB），换上后规则命中正常（baidu → `GeoIP(cn) using DIRECT`），省约 3.6MB。

### 6.2 面板字体

UI 自带 289 个字体文件共 7.9MB，全删，字体回退系统字体，功能无影响。⚠️ 别在 LuCI 里点「更新面板」，否则 12.5MB 的 UI 连字体一起下回来；误点了再删一次就行。

### 6.3 结果

overlay 剩余 11.8MB → 21.8MB。没动 mihomo 的 57MB（ELF 里没调试符号可裁，UPX 又吃内存，路由器总内存才 463MB，不值得）和 yq 的 12.8MB（Nikki 必需依赖）。

## 七、MaoFan 主题

先评估再动手：三个 `.ipk` 解压实测合计约 0.79MB；依赖（ucode、rpcd、luci-base）全部现成，`nf_conntrack_acct` 已开，不用补装任何包。占空闲的不到 4%，可行。

安装就是官方 `install.sh`：检测包管理器是 apk，下载到 `/tmp`（不占 flash），sha256 校验，因为不是 opkg 而走「通用兼容解包」模式（tar 释放到根文件系统，40 个文件写进 `/etc/maofan/installed-files.list` 清单，不进 apk 数据库），enable collector 服务，`uci set luci.themes.Maofan` 切主题。

验证：登录页引用 maofan 的 css，登录后后台 200，ubus 接口注册、collector 在跑。装完 overlay 剩余 21.2MB，实际只增加约 0.6MB（UBIFS 压缩后比预估还小）。运行数据全写 `/tmp` 内存盘，不占 flash。

切回原版主题：`uci set luci.main.mediaurlbase='/luci-static/bootstrap' && uci commit luci`。卸载用官方脚本 `--uninstall`。装完首次进后台若提示权限不足，退出重登即可。

## 八、刷机篇的 8 个坑

| # | 坑 | 现象 | 根因 / 解决 |
|---|---|---|---|
| 1 | 机型混淆 | 教程把两台 AX6000 混着讲 | RA72 / RB06 硬件不同，先读代号确认 |
| 2 | 固件太新 SSH 固化不住 | 开 SSH 成功、重启失效 | 先降级 1.0.122 再刷 |
| 3 | 改 IP 反复失联（踩了 3 次） | ARP 通、ping/SSH/HTTP 全不通 | 见下面展开 |
| 4 | reset 后 SSH 密码不同步 | LuCI 能登、SSH 一直认证失败 | dropbear 密码库没同步；用 LuCI 重设 root 密码统一 |
| 5 | 脚本登不上 LuCI | Python/HTTP 脚本登录返回 403 | 新版 LuCI CSRF 防护，别跟脚本较劲，网页手动更可靠 |
| 6 | 主 5G 默认被禁用 | 5G 不是满血 | 恢复出厂默认启用 IoT 5G、禁用主 5G；手动启 radio2 关 radio0 |
| 7 | 误判刷错固件 | LuCI 显示 25.12.1、ipq80xx | 页面缓存显示错乱，以 `cat /etc/openwrt_release` 为准 |
| 8 | NAS Docker OpenWrt 网段干扰 | 排查失联时多台设备干扰判断 | AX6000 LAN 避开 31.x，用 50.x 隔离 |

坑 3 展开说，这是本次最大的坑，「二层活、三层死」——ARP 能回应，ping/SSH/HTTP 全不通，只能 reset。最后定位是两个原因叠在一起：

1. **电脑网卡没跟上**：改了路由器 IP，电脑网卡还停在旧网段，两边对不上，自然连不上；
2. **网段撞车**：光猫管理地址也是 192.168.1.1，跟 OpenWrt 默认 LAN 同网段，双重 NAT 加潜在冲突。

解决三件套：改路由器 IP 后**立刻**把电脑网卡改到同一新网段；LAN 选一个全新未占用的网段（本机最终用 192.168.50.1）；改 IP 在**拔掉光猫 WAN 线**的状态下做，能登录后再插回。

## 九、怎么恢复原厂

前提：原厂固件在手、`backups\` 完整备份在。

- **方法 A（推荐）**：XMiR-Patcher 菜单 `7`，原厂固件单独放 `firmware\` 目录，工具识别后刷入，重启回到小米原厂系统，管理地址恢复 192.168.31.1。
- **方法 B**：能进原厂后台或 Recovery 就直接上传 `.bin`；部分情况要进 tftp 救砖模式。
- **方法 C（极端砖机）**：U-Boot / 串口进救援环境，用备份的 `mtd*.bin` 逐个写回（nandwrite / mtd）。风险高，非必要不碰。

## 十、收尾

常用命令一张表：

```sh
# Nikki 状态 / 重启 / 日志
/etc/init.d/nikki status
/etc/init.d/nikki restart
tail -20 /var/log/nikki/app.log

# 看 overlay 空间
df -h /overlay

# 切回原版主题 / 再切回来
uci set luci.main.mediaurlbase='/luci-static/bootstrap' && uci commit luci
uci set luci.main.mediaurlbase='/luci-static/maofan'   && uci commit luci

# 误点「更新面板」后重新删字体
rm -f /etc/nikki/run/ui/assets/*.woff2 /etc/nikki/run/ui/assets/*.woff /etc/nikki/run/ui/assets/*.ttf
```

网段规划：光猫 192.168.1.x、AX6000 192.168.50.x、NAS Docker OpenWrt 192.168.31.x，三层隔离，双重 NAT 也顺手消除了。

最后提醒：25 个分区备份是命根子，另存一份到网盘或移动硬盘。机器可以没有，备份不能没有。

之前写过一篇[《ImmortalWrt的基本设置》](/posts/ImmortalWrt-de-ji-ge-ji-ben-she-zhi/)，那篇是旁路由，这篇是换主路由，可以对着看。