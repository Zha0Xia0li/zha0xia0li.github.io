---
title: "iOS Backup 部署记：极空间 Z4Pro 跑 Docker，一根线备份 iPhone/iPad"
date: '2026-12-29 00:00:00'
slug: ios-backup-docker-sop
categories:
- 折腾
tags:
- 折腾
- Docker
- NAS
- iPhone
---

家里 iPhone/iPad 的备份一直靠 iCloud，这次在极空间 Z4Pro 上跑了个自托管工具 iOS Backup：回到家连上 Wi-Fi 就自动备份，USB 插线也能备，备份文件全在自己手里。部署过程整理成这份 SOP，下次换 NAS 直接照抄。

| 项目 | 内容 |
|---|---|
| 文档版本 | v1.0 |
| 编写日期 | 2026-12-29 |
| 适用项目 | iOS Backup（自托管 iPhone/iPad 备份工具） |
| 适用主机 | 极空间 Z4Pro（主机名 Z4Pro-TA5K，ZOS 系统，x86_64） |
| 部署方式 | Docker Compose（官方 `compose.yaml`） |
| 部署状态 | 已上线，容器 `iosbackup` 运行中，版本 v1.6.1 |

---

## 1. 项目概述

iOS Backup 是一个自托管的 iPhone/iPad 备份工具：通过浏览器操作，用 USB 或 Wi-Fi 把 iPhone/iPad 完整备份到自己的 Linux 主机或 NAS，支持定时备份、加密、通知和只读浏览备份内容。

**项目地址**

| 名称 | 地址 |
|---|---|
| GitHub 仓库 | https://github.com/razeencheng/iosbackup |
| 项目官网 | https://iosbackup.isw.app/ |
| 中文说明（README.zh-CN） | https://github.com/razeencheng/iosbackup/blob/main/README.zh-CN.md |
| 发布版本（Releases） | https://github.com/razeencheng/iosbackup/releases |
| 官方 compose 文件 | https://raw.githubusercontent.com/razeencheng/iosbackup/main/compose.yaml |
| 容器镜像 | `ghcr.io/razeencheng/iosbackup:latest` |
| 开源协议 | AGPL-3.0-only |

**官方文档**

- 快速上手：https://github.com/razeencheng/iosbackup/blob/main/docs/QUICKSTART.md
- 运维手册：https://github.com/razeencheng/iosbackup/blob/main/docs/OPERATIONS.md
- Linux 安装：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/installation.md
- Wi-Fi 备份：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/wifi.md
- 定时备份：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/scheduling.md
- 远程 USB 连接器：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/connector.md
- 配置参考：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/configuration.md

---

## 2. 部署架构与前置条件

### 2.1 运行方式

容器以 **特权模式（privileged）+ host 网络** 运行，内部运行 `libimobiledevice`、`usbmuxd`、`netmuxd`，因此：

- 需要挂载宿主机 USB 与 udev：`/dev/bus/usb`、`/run/udev:ro`
- Web 端口默认 **9000**（host 网络，直接监听宿主机所有网卡，无需 `ports` 映射）
- 应用为单管理员设计，网页登录只需输入管理员密码
- 仅适合在可信局域网内使用，**禁止把 9000 端口直接暴露到公网**

### 2.2 前置条件检查清单

| 检查项 | 要求 | 本机实测（2026-12-29） |
|---|---|---|
| Docker Engine | 已安装且可 `sudo docker` | 26.1.4 ✅ |
| Docker Compose 插件 | `docker compose version` 可用 | v2.21.0 ✅ |
| 设备挂载点 | `/dev/bus/usb`、`/run/udev` 存在 | 存在 ✅ |
| 9000 端口 | 未被占用 | 空闲 ✅ |
| 外网访问 | 能访问 `ghcr.io` 与 `raw.githubusercontent.com` | 正常（ghcr 返回 401 即连通）✅ |
| 磁盘空间 | 能容纳整机备份并有富余 | zfsv3 池剩余约 2.2～2.7 TB ✅ |
| 配置目录文件系统 | 支持硬链接、chmod 0700 | 共享池实测支持 ✅ |

---

## 3. 本次部署环境信息

| 项目 | 值 |
|---|---|
| NAS 型号/主机名 | Z4Pro-TA5K（极空间 Z4Pro） |
| 系统 | ZOS（基于 Debian），内核 `5.19.17-z4pro-generic x86_64` |
| 局域网 IP | `192.168.50.101` |
| SSH 端口 | `10000`（极空间设置 → SSH 中开启，仅局域网可连） |
| SSH 管理员账号 | `189XXXX3942`（属于 `sudo` 组，登录后 `sudo` 提权） |
| SMB 共享 | `\\Z4PRO-TA5K\sata11-189XXXX3942` → 本机映射为 `Z:` 盘 |
| 部署目录（NAS 路径） | `/tmp/zfsv3/sata11/189XXXX3942/data/iosbackup` |
| 部署目录（SMB 视角） | `Z:\iosbackup` |
| Docker 数据根目录 | `/data_n009/data/udata/real/zdocker`（NVMe） |

> 说明：部署目录放在共享存储池 `zfsv3`（即 Z 盘）上，而不是 `/home` 或 `/zspace`（只有 18G、4G 可用）。原因：备份体积大、需要多盘冗余，且放在 Z 盘后可以直接通过 SMB 查看和拷贝备份文件。

---

## 4. 部署步骤

以下命令全部在 NAS 的 SSH 会话中执行，以管理员账号登录。

### Step 1：登录 NAS SSH

登录方式 A（Windows 本机终端直接连）：

```powershell
ssh -p 10000 189XXXX3942@192.168.50.101
```

输入管理员密码登录（密码不写入文档）。

登录方式 B（本机无 ssh 交互条件时，用 Python paramiko 脚本执行单条命令）：

- 脚本位置：`C:\Users\xiaoli\AppData\Local\Temp\ssh_run.py`
- 通过环境变量传参：`NAS_USER`、`NAS_PASS`、`NAS_SUDO=1`（需要 root 时）
- 密码从 stdin 喂给 `sudo -S`，命令从命令行参数或标准输入传入

### Step 2：确认 Docker 环境和挂载点

```bash
sudo docker version --format '{{.Server.Version}}'
sudo docker compose version
ls -ld /dev/bus/usb /run/udev
ss -ltnp | grep -E ':9000\b' || echo "9000 free"
```

预期：Docker 版本号正常、Compose 版本号正常、两个挂载目录存在、9000 端口空闲。

### Step 3：创建部署目录

```bash
sudo mkdir -p /tmp/zfsv3/sata11/189XXXX3942/data/iosbackup
cd /tmp/zfsv3/sata11/189XXXX3942/data/iosbackup
```

确认目录在共享盘上且可写：

```bash
df -h .
touch .write_test && rm .write_test && echo "write ok"
```

在 Windows 资源管理器中对应 **`Z:\iosbackup`**。

### Step 4：下载官方 compose.yaml

```bash
curl -fsSL https://raw.githubusercontent.com/razeencheng/iosbackup/main/compose.yaml -o compose.yaml
```

### Step 5：校验 compose 文件

```bash
sudo docker compose config --quiet && echo "compose syntax OK"
```

（`--quiet` 只校验语法。不要截图或外发完整 `docker compose config` 输出，其中可能展开敏感变量。）

### Step 6：启动服务

```bash
sudo docker compose up -d
```

首次会从 `ghcr.io` 拉取 `ghcr.io/razeencheng/iosbackup:latest` 镜像（约 70 MB），随后创建并启动容器 `iosbackup`。

查看状态：

```bash
sudo docker compose ps
sudo docker compose logs --tail=40 iosbackup
```

### Step 7：获取初始管理员密码

首次启动时应用自动生成随机管理员密码，并保存在 `data/configs/admin_password`（仅 root 可读，权限 0600）：

```bash
sudo cat data/configs/admin_password
```

- 同样的密码也只在首次启动日志中出现一次（`event=auth.password_generated`）
- 主密钥保存在 `data/configs/secret_key`，不会打印到日志
- 两者都**不要外传**；重启、升级、重建容器都会复用这两个文件

### Step 8：验收

在 NAS 上：

```bash
curl -fsS http://127.0.0.1:9000/healthz
# 预期：{"status":"ok"}
```

在本机 Windows 上：

```powershell
Invoke-WebRequest http://192.168.50.101:9000/healthz -UseBasicParsing
# 预期：{"status":"ok"}

# 带认证查版本（用户名固定 iosbackup，密码为上一节查到的管理员密码）
$b64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("iosbackup:<管理员密码>"))
(Invoke-WebRequest http://192.168.50.101:9000/api/version -Headers @{Authorization="Basic $b64"} -UseBasicParsing).Content
# 预期返回 version、commit、build_date
```

浏览器打开 **http://192.168.50.101:9000/**，能看到登录页即部署完成。

---

## 5. 首次使用流程（Web 界面）

![iOS Backup 首次打开的空状态页：三步指引（接上设备 / 设备上点信任 / 回到这里点立即备份）](/assets/images/2026/12/iosbackup-empty-state.jpg)

1. 浏览器打开 `http://192.168.50.101:9000/`，输入 Step 7 查到的管理员密码，点 **Verify and continue**（登录框只有密码，没有用户名）。
2. 进入首次使用向导，可先选 **Skip for now, use USB only**。
3. 用数据线把 iPhone/iPad 插到 NAS 的 USB 口，解锁设备，手机上点 **信任（Trust）**。
4. 在网页里确认设备显示为 **USB**，点 **Back up now** 完成第一次 USB 备份（期间手机可能弹出锁屏密码确认，按提示输入）。

![备份任务进行中：设备已 USB 连接、87% 充电中，网页显示「等待手机处理」进度](/assets/images/2026/12/iosbackup-backup-running.jpg)

5. 首次 USB 备份成功后：
   - 无线备份：按 https://github.com/razeencheng/iosbackup/blob/main/docs/manual/wifi.md 配置 Wi-Fi 备份
   - 自动备份：按 https://github.com/razeencheng/iosbackup/blob/main/docs/manual/scheduling.md 配置定时任务
6. NAS 的 USB 口不方便时：v1.6.1 起**远程 USB 连接器默认启用**，可把手机插在局域网内的 Windows/macOS/Linux 电脑上，在网页「Add remote device」里桥接到 NAS（参考 docs/manual/connector.md）。

---

## 6. 日常运维

以下命令默认在部署目录执行：

```bash
cd /tmp/zfsv3/sata11/189XXXX3942/data/iosbackup
```

### 6.1 启停与状态

```bash
sudo docker compose ps                    # 查看状态
sudo docker compose logs --tail=100 iosbackup   # 查看日志
sudo docker compose restart iosbackup     # 重启
sudo docker compose stop                  # 停止
sudo docker compose start                 # 启动
sudo docker compose up -d                 # 创建/更新并后台运行
```

### 6.2 升级

```bash
# 1) 先备份 data 下三个目录（见 6.4）
# 2) 拉取最新镜像并重建容器
sudo docker compose pull
sudo docker compose up -d
# 3) 验收
curl -fsS http://127.0.0.1:9000/healthz
curl http://127.0.0.1:9000/api/version
```

如镜像固定在某个版本，需要把 compose 里的 `image` 改回 `ghcr.io/razeencheng/iosbackup:latest` 再升级。

### 6.3 回滚

1. 按官方 rollback 步骤确认目标旧版本能读当前数据：https://github.com/razeencheng/iosbackup/blob/main/docs/manual/upgrade.md#rollback-steps
2. 把 `compose.yaml` 的 `image` 改成要回滚的旧版本号/摘要，再 `sudo docker compose up -d`。
3. 不要盲目回滚数据卷：只有 Release Notes 说明磁盘格式不兼容时才恢复备份的卷。

### 6.4 数据备份（重要）

需要保留的三个目录（都在 `Z:\iosbackup\data\` 下）：

| 目录 | 内容 | 说明 |
|---|---|---|
| `data/backups` | 设备备份文件 | 体积最大，可定期拷走归档 |
| `data/configs` | 设置、管理员密码、`secret_key`、加密后的敏感信息 | **丢了无法解密旧配置，务必备份** |
| `data/lockdown` | 配对记录（容器内 `/var/lib/lockdown`） | 丢失需重新信任设备 |

升级、换机前备份这三个目录 + `compose.yaml`。最省事的方式：在 Windows 上直接复制整个 `Z:\iosbackup` 文件夹。

### 6.5 管理员密码

- 查看：`sudo cat data/configs/admin_password`
- 修改：按官方文档 https://github.com/razeencheng/iosbackup/blob/main/docs/manual/configuration.md#advanced-credential-configuration 创建独立密码文件并设置 `IOSBK_ADMIN_PASSWORD_FILE`，然后重建容器。
- **不要**直接编辑默认 `admin_password` 文件（会导致摘要不匹配、拒绝启动），也**不要删除 `/configs`**。

---

## 7. 故障排查

| 现象 | 排查与处理 |
|---|---|
| 容器反复退出 | `sudo docker compose logs iosbackup` 看报错，重点看密码/密钥/路径/端口 |
| 网页打不开 | 先在 NAS 上测 `curl http://127.0.0.1:9000/healthz`；若主机正常则查客户端网络、防火墙、代理和端口 |
| 找不到设备 | 重新插拔 USB，解锁手机并点「信任」，确认 `/dev/bus/usb` 与 `/run/udev` 挂载存在，刷新页面 |
| `mobilebackup2 (-4)` 或 Wi-Fi 断开 | 重新连接设备，先用 USB 重试，检查手机端授权提示和网络 |
| 设备锁屏/要求输入密码 | 连接 USB 或备份唤醒手机时，在手机的白色密码界面输入锁屏密码；出现信任弹窗则点「信任」 |
| 空间不足/只读/权限拒绝 | 检查 `data/backups`、`data/configs`、`data/lockdown` 的宿主机权限与 `df -h` |
| 提示不支持硬链接 | 配置目录需放在支持硬链接的文件系统（本项目 zfs 共享池实测支持） |
| 密码错误 | 确认打开的是正确的实例，密码来自 `data/configs/admin_password`；不要输入手机锁屏密码或备份加密密码 |
| 端口被占用 | 确认没有其他 host 网络实例或 mux 服务冲突，调整 compose 里的 `PORT` |

---

## 8. 安全注意事项

- 容器为 `privileged: true` + `network_mode: host`，等同宿主机 root 权限：只在可信主机、可信网络运行。
- Web UI 目前是 HTTP 明文（内网使用无加密传输），**不要做公网端口映射**；需要外网访问请走 VPN 或带认证的 HTTPS 反向代理。
- `data/configs` 下的 `admin_password`、`secret_key`、`auth_credentials.json` 权限为 root 仅读（0600/0700），不要放进截图、聊天或提交到 Git。
- 首次启动日志含明文密码，不要外发完整日志。
- 已开启的实验性功能（整机恢复、本地解包、本地删除）默认关闭，开启前先看 `docs/FEATURE_STATUS.md`。
- 修改 NAS 防火墙或路由规则时注意保持 9000 端口仅局域网可达。

---

## 9. 常用命令速查

```bash
# 进入部署目录
cd /tmp/zfsv3/sata11/189XXXX3942/data/iosbackup

# 基础状态
sudo docker compose ps
sudo docker compose logs -f --tail=100 iosbackup
curl -fsS http://127.0.0.1:9000/healthz

# 管理员密码
sudo cat data/configs/admin_password

# 升级
sudo docker compose pull && sudo docker compose up -d

# 重启
sudo docker compose restart iosbackup
```

---

## 10. 本次部署记录

| 项目 | 值 |
|---|---|
| 部署时间 | 2026-12-29 07:44（CST） |
| 镜像版本 | v1.6.1，build_date 2026-12-19，commit `3faf5b9b95384a151ea818b5849ec7e1275e9019` |
| 镜像 digest | `ghcr.io/razeencheng/iosbackup@sha256:5bf6d907f56ef987918a77c2d0165cf087b8dbdf7bb06a3a136a4d85064db777` |
| 镜像大小 | 约 72 MB |
| compose.yaml md5 | `4ba55aa275654c054137c397f1f6639d`（与官方 main 分支一致） |
| 容器名 / 容器 ID | `iosbackup` / `2367510096f2` |
| 容器状态 | Up，RestartCount=0，RestartPolicy=unless-stopped |
| 健康检查 | `/healthz` → `{"status":"ok"}`；`/api/version` → v1.6.1；首页 HTTP 200 |
| 监听端口 | 0.0.0.0:9000（host 网络） |
| 访问地址 | http://192.168.50.101:9000/ |

---

## 附录 A：compose.yaml（官方原文）

```yaml
services:
  iosbackup:
    image: ghcr.io/razeencheng/iosbackup:latest
    container_name: iosbackup
    network_mode: host
    privileged: true
    restart: unless-stopped
    stop_grace_period: 20s
    tmpfs:
      - /tmp:size=64m,mode=1777
      - /var/run:size=16m,mode=0755
    environment:
      PORT: "9000"
      LOG_LEVEL: "INFO"
      IOSBK_LISTEN_ADDR: "0.0.0.0"
      IOSBK_AUTH_ENABLED: "true"
      # 默认自动生成密码和主密钥；仅在需要自定义凭据时设置以下选项。
      IOSBK_ADMIN_PASSWORD_FILE: "${IOSBK_ADMIN_PASSWORD_FILE:-}"
      IOSBK_SECRET_KEY: "${IOSBK_SECRET_KEY:-}"
      IOSBK_SECRET_KEY_FILE: "${IOSBK_SECRET_KEY_FILE:-}"
      IOSBK_CONFIGS_DIR: "/configs"
      IOSBK_BACKUPS_DIR: "/backups"
      IOSBK_PLIST_MAX_MIB: "${IOSBK_PLIST_MAX_MIB:-64}"
      IOSBK_DEVICE_DISCONNECT_GRACE: "30s"
      IOSBK_ENABLE_EXPERIMENTAL_OPERATIONS: "false"
      # 可选：设备信任（记住当前浏览器，避免每次重新输入管理员密码）。默认关闭。
      # IOSBK_TRUST_DEVICE_ENABLED: "true"
      # IOSBK_TRUST_DEVICE_DAYS: "90"
    volumes:
      - ./data/backups:/backups
      - ./data/configs:/configs
      - ./data/lockdown:/var/lib/lockdown
      - /dev/bus/usb:/dev/bus/usb
      - /run/udev:/run/udev:ro
    logging:
      options:
        max-size: "10m"
        max-file: "3"
```

## 附录 B：目录结构（部署后）

```
/tmp/zfsv3/sata11/189XXXX3942/data/iosbackup     （= Z:\iosbackup）
├── compose.yaml
└── data
    ├── backups        设备备份文件（容器内 /backups）
    ├── configs        配置、admin_password、secret_key 等（容器内 /configs，0700）
    └── lockdown       配对记录（容器内 /var/lib/lockdown）
```