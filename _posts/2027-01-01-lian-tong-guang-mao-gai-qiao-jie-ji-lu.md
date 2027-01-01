---
title: 联通光猫 SG651H 改桥接记：拿回动态超密，让 OpenWrt 自己 PPPoE 拨号
date: '2027-01-01 00:00:00'
slug: lian-tong-guang-mao-gai-qiao-jie-ji-lu
categories:
- 折腾
tags:
- openWRT
- 路由器
- 光猫
- 联通
- 折腾
---

先说结论：联通「联通智家」SG651H 光猫，用超级管理员进后台 → 新建一条桥接 WAN 连接（VLAN 1495）→ 删掉原来的路由连接 → 到 OpenWrt 把 WAN 协议从 DHCP 改成 PPPoE、填上网账号密码，搞定。`tracert 223.5.5.5` 第二跳直接就是联通的 100.83.x.x，中间那层 192.168.1.1 没了，双层 NAT 消除。

上次[《家庭网络改造记》](/posts/jia-ting-wang-luo-gai-zao-ji-lu/)把 OpenWrt 做成了主路由，但 WAN 还是 DHCP 蹭光猫的，光猫自己在拨号。当时联通师傅说桥接不管，就先凑合用；这回决定自己动手。

## 一、动手前的状态

| 项 | 值 |
|---|---|
| 光猫 | 中国联通「联通智家」SG651H（星网锐捷），管理地址 `192.168.1.1`，LAN 网段 `192.168.1.0/24` |
| OpenWrt | NAS 里的 25.12.7 虚拟机，LAN `192.168.50.1`，WAN = `eth1`（DHCP，拿到 `192.168.1.4`） |
| 下游 | 小米 AX6000 有线中继 AP（`192.168.50.2`） |

光猫里原有 3 条 WAN 连接：

| 连接名 | 类型 | VLAN | 备注 |
|---|---|---|---|
| `1_TR069_R_VID_999` | TR069 远程管理 | 999 | 别动 |
| `2_IPTV_B_VID_282` | IPTV 桥接 | 282 | 绑 LAN2（ETH2），别动 |
| `3_INTERNET_R_VID_1495` | 路由 PPPoE | 1495 | 就是它：光猫自己在拨号，OpenWrt 的 WAN 是 DHCP → 双层 NAT |

原端口绑定：LAN1 / LAN3 / LAN4 / WLAN1 都归 `3_INTERNET_R_VID_1495`，LAN2 归 IPTV。

## 二、先拿超级管理员密码

登录页有三个入口：**管理员账户 / 其它账户 / 设备注册**（超管入口也可以直接开 `http://192.168.1.1/cu.html`）。网上教程说的默认超密试了进不去——联通后台早把密码改成了下发的动态超密。

### 2.1 隐藏命令页

这类星网锐捷代工的光猫（同厂 SG631Z 同款口子）有个隐藏页面，**不用登录**就能跑 root 命令：

- 地址：`http://192.168.1.1/hidden_cmd.gch?pwd=********`
- POST 表单：`IF_ACTION=ExecuteCommand`、`submit_cmds=<要执行的命令>`
- 输出在返回 HTML 的 `<textarea id="cmd_result">` 里（空输出会显示 “cmd result is null”）

读超密的命令（解密配置 → 找 `DevAuthInfo` 段）：

```bash
sidbg 1 DB decry /userconfig/cfg/db_user_cfg.xml; cat /tmp/debug-decry-cfg | grep -A 12 DevAuthInfo
```

PowerShell 调用示例：

```powershell
$cmd  = 'sidbg 1 DB decry /userconfig/cfg/db_user_cfg.xml; cat /tmp/debug-decry-cfg | grep -A 12 DevAuthInfo'
$body = 'IF_ACTION=ExecuteCommand&submit_cmds=' + [uri]::EscapeDataString($cmd)
$r = Invoke-WebRequest -Uri 'http://192.168.1.1/hidden_cmd.gch?pwd=********' -Method Post -Body $body -ContentType 'application/x-www-form-urlencoded'
$r.Content
```

读出来：超管 `********` / `********`，普通用户 `********` / `********`。宽带 PPPoE 账号密码也在配置里：`********` / `********`（MTU 1492）。

### 2.2 这个小口子的坑

- 命令字符串里**不能带引号**（单、双都 403）；
- 输出太大会请求超时，甚至把光猫 httpd 打挂几分钟（会自己恢复）→ 用 `head` / `cut` / `grep -m 1` 限制输出；
- `/tmp/debug-decry-cfg` 在两次请求之间会消失 → `sidbg ... decry` 和 `grep` 必须写在**同一条命令**里；
- `db_user_cfg.xml` 是磁盘上已提交的配置，Web 改完不一定马上看得到。

⚠️ 这是免登录 root 执行的口子，**别把光猫 80 端口映射到公网**。

## 三、光猫后台改桥接

### 3.1 登录

浏览器打开 `http://192.168.1.1` → 选「管理员账户」→ 用户名 `********`、密码 `********`。

### 3.2 新建桥接连接

顶部「**基本配置**」→ 左侧「**上行线路配置 → Internet连接**」（页面 `net_ethwan_conf_t.gch`）→「连接名称」选「新建WAN连接」：

| 字段 | 值 |
|---|---|
| 模式 | 桥模式 |
| 桥类型 | PPPoE_Bridged |
| VLAN 模式 | 改写（tag） |
| VLAN ID | 1495 |
| 802.1p | 0 |
| 业务模式 | INTERNET |
| IP 协议版本 | IPv4/v6 |
| 启用 | 勾上 |

点「创建」，得到新连接 `4_INTERNET_B_VID_1495`。创建时「端口绑定」4 个框是灰的——旧连接还占着端口，先不用管。

### 3.3 给新连接勾端口绑定

选 `4_INTERNET_B_VID_1495` → 点「修改」→ 端口绑定勾 **LAN1、LAN3、LAN4**（LAN2 留给 IPTV，别勾）→ 保存。

### 3.4 删掉旧的路由连接

选 `3_INTERNET_R_VID_1495` → 页面拉到最底 →「删除」。提交完网络立刻断（光猫不拨号了，正常现象）。

> 光猫里「模式」在编辑旧连接时是**灰色不可改**的——不能直接把路由改成桥接，只能「新建桥接 + 删旧连接」两步走。

### 3.5 别动的那两条

`1_TR069_R_VID_999`（联通远程管理）和 `2_IPTV_B_VID_282`（IPTV，绑 LAN2）保持原样。

## 四、OpenWrt 改 PPPoE 拨号

1. `http://192.168.50.1` → 网络 → 接口 → `wan` → 修改；
2. 「协议」从 DHCP 客户端改成 **PPPoE** → 页面会弹“确定要切换协议？” → 点「切换协议」；
3. 填宽带账号 `********` / 密码 `********`；「设备」保持 `eth1`，「开机自动连接」保持开；
4. 保存 → 回到接口页点「保存并应用」，等 20–30 秒。

## 五、验收

在台式机 PowerShell 里：

```powershell
tracert.exe -d -h 4 223.5.5.5
#   1  192.168.50.1
#   2  100.83.116.1
#   3  10.255.201.41

curl.exe -s --noproxy "*" http://myip.ipip.net
#   当前 IP：220.205.x.x  来自于：中国 安徽 合肥 联通

curl.exe -s --noproxy "*" -o NUL -w "%{http_code}" https://www.baidu.com
#   200
```

第一跳 OpenWrt，第二跳直接就是联通 BRAS，再也不见 `192.168.1.1` —— 双层 NAT 消除，PPPoE 拨号成功。

## 六、坑汇总

| # | 坑 | 原因 | 解决 |
|---|---|---|---|
| 1 | 默认超密登不上 | 联通下发动态超密 | 用 hidden_cmd 页面读出当前超管账号密码 |
| 2 | 旧连接「模式」改不了 | 编辑已有连接时下拉框是 disabled | 新建桥接连接，再删旧连接 |
| 3 | 新建桥接时端口绑定是灰的 | 端口还被旧连接占用 | 建完连接后「修改」里补勾 LAN1/3/4 |
| 4 | 删完旧连接立刻断网 | 光猫不再拨号 | 正常，去 OpenWrt 把 WAN 改 PPPoE |
| 5 | hidden_cmd 命令带引号 403 | 过滤规则 | 引号去掉，能不用就不用 |
| 6 | 大输出把光猫打挂几分钟 | httpd 响应不过来 | head/cut 限制输出，耐心等它恢复 |
| 7 | `/tmp/debug-decry-cfg` 找不到 | 每次请求后 tmp 文件消失 | decry 和 grep 放同一条命令 |
| 8 | 改完桥接后 192.168.1.1 打不开 | OpenWrt WAN 成了 PPPoE，没有 1.x 地址了 | 电脑网线直插光猫 LAN 口，IP 手设 192.168.1.100/24 再访问 |

## 七、回滚到路由模式（备用）

原配置留档：

| 连接 | 参数 |
|---|---|
| `3_INTERNET_R_VID_1495` | 路由 PPP；VLAN 1495（改写，802.1p 0）；业务 INTERNET；IPv4/v6；NAT 开；DHCP 开；端口 LAN1/3/4（+WLAN1）；账号 `********` / `********`；认证自动；自动连接；MTU 1492 |
| `1_TR069_R_VID_999` | VLAN 999，IPoE，TR069 |
| `2_IPTV_B_VID_282` | VLAN 282，802.1p 1，MCVLANID 281，桥接，绑 LAN2 |

回滚：光猫删 `4_INTERNET_B_VID_1495` → 新建路由连接按上表填 → OpenWrt wan 协议改回 DHCP 客户端。

## 八、遗留

- **IPv6**：改完台式机以太网只拿到 ULA（`fdc1:...`），没公网 IPv6 → 后续看 OpenWrt 的 `wan6` 有没有挂在 `pppoe-wan` 上走 DHCPv6/RA。
- 超密是动态下发的，哪天又被 TR069 改掉，用第二节的方法重读一次。
- 光猫自己的 Wi-Fi 桥接后也没网了，反正家里用小米做 AP，无所谓。

---

折腾到此结束。家里链路现在是：**光猫（桥接）→ OpenWrt（PPPoE 拨号）→ 小米 AX6000（AP）**，干干净净一层 NAT。
