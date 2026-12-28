---
title: "智能电视与 Win11 动态壁纸记：ADB、FFmpeg、csc 一次记全"
date: '2026-12-28 00:00:00'
slug: zhi-neng-dian-shi-yu-win11-dong-tai-bi-zhi
categories:
- 折腾
tags:
- 折腾
- Android
- Windows
- 动态壁纸
---

前阵子折腾安卓电视：本来只是想给电视换个动态壁纸，顺手把 Windows 11 的桌面也一并改了。一路 adb、ffmpeg、csc 敲下来，坑不多但碎，整理成这份 SOP，下次再折腾直接照抄。

## 一、适用范围与前置准备

- **目标设备**：
  - 局域网 Android TV（实测机型：TCL Android 9 / `armeabi-v7a` / 1920×1080，运行 Aerial 桌面 `app.orchard.tv`）
  - Windows 11 PC（适配 24H2 / 25H2 / 26H1 新版 Raised Desktop 架构，内置 `.NET Framework 4.8`）
- **基础工具**：
  - `adb.exe`（Android Platform-Tools）
  - `ffmpeg.exe`（静态编译版，用于图片超分与 1080p MP4 视频合成）
  - `csc.exe`（Windows 系统自带，路径：`C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`）
- **网络要求**：PC 与 Android TV 处于同一局域网，且电视已开启「USB 调试 / 网络 ADB 调试」。

---

## 二、Android TV 动态壁纸制作与部署流程

### 1. 连接电视并检查桌面环境
1. 通过 ADB 连接电视 IP（默认端口 `5555`）：
   ```powershell
   adb.exe connect <电视IP>:5555
   adb.exe devices
   ```
2. 若状态显示 `unauthorized`，需在电视屏幕上使用遥控器勾选「一律允许使用这台计算机进行调试」并确认。
3. 查询电视分辨率、架构与当前桌面：
   ```powershell
   adb.exe -s <电视IP>:5555 shell "getprop ro.product.model; getprop ro.build.version.release; getprop ro.product.cpu.abi; wm size"
   adb.exe -s <电视IP>:5555 shell "dumpsys activity activities | grep -E 'mResumedActivity|mFocusedActivity'"
   ```
   - 确认运行 **Aerial 桌面（`app.orchard.tv`）** 后，可在电视进入「控制中心 → 个性化」，在右侧读取局域网伴侣管理地址（格式如 `http://<电视IP>:8790/<随机路径>/`）。

### 2. 准备角色素材与合成无缝循环 MP4
1. **素材筛选与预处理**：
   - 准备 16:9 横屏高清原图（确保人物面部位于画面中上区域，底部预留约 20% 空间以避开 Aerial 桌面底部应用栏遮挡）。
   - 使用 FFmpeg 对原图裁去微弱黑边并 Lanczos 超分锐化至 `2304×1296`（为镜头推拉预留裁切余量）：
     ```powershell
     ffmpeg.exe -y -i input.jpg -vf "crop=iw-12:ih-12:6:6,scale=2304:1296:force_original_aspect_ratio=increase:flags=lanczos,crop=2304:1296,unsharp=3:3:0.45:3:3:0.0,eq=contrast=1.03:saturation=1.05" -pix_fmt bgr24 out.bmp
     ```
2. **渲染 1080p 动态壁纸成片**：
   - 推荐规格：`1920×1080`、30fps、H.264 (`yuv420p`)、`-profile:v high -level 4.1 -movflags +faststart`。
   - 动效规范：单角色展示 6.5s，转场 1.0s（采用非对称淡出/淡入的柔雾转场避免双脸重影），叠加缓慢推拉运镜与周期性闭环的灵气光粒，确保首尾帧无缝衔接。

### 3. 通过 Aerial 伴侣 API 推送并启用
无需替换桌面，直接调用电视端 `8790` 端口 HTTP 接口完成部署：

1. **查询当前状态**：
   ```powershell
   curl.exe -s "http://<电视IP>:8790/<随机路径>/api/state"
   ```
2. **上传 MP4 视频**：
   ```powershell
   curl.exe -s -X POST -H "Content-Type: application/octet-stream" --data-binary "@wallpaper_1080p.mp4" "http://<电视IP>:8790/<随机路径>/api/videos/send?name=动态壁纸.mp4"
   ```
   - 从返回的 JSON `videos` 数组中获取新视频的 `id`。
3. **设为当前动态壁纸并开启「一直播放」**：
   ```powershell
   curl.exe -s -X POST -d "id=video:<视频ID>" "http://<电视IP>:8790/<随机路径>/api/wallpaper"
   curl.exe -s -X POST -d "key=wallpaperAlwaysMoves&on=1" "http://<电视IP>:8790/<随机路径>/api/setting"
   curl.exe -s -X POST -d "mode=videos" "http://<电视IP>:8790/<随机路径>/api/screensaver"
   ```
4. **（可选）删除旧视频**：
   ```powershell
   curl.exe -s -X POST -d "id=<旧视频ID>" "http://<电视IP>:8790/<随机路径>/api/videos/delete"
   ```

### 4. 实机验证与分享打包
1. 遥控器退回主屏幕，间隔 7 秒截取两次电视屏幕并拉取到本地核验轮播与构图：
   ```powershell
   adb.exe -s <电视IP>:5555 shell "screencap -p /sdcard/v1.png; sleep 7; screencap -p /sdcard/v2.png"
   adb.exe -s <电视IP>:5555 pull /sdcard/v1.png .
   adb.exe -s <电视IP>:5555 pull /sdcard/v2.png .
   adb.exe -s <电视IP>:5555 shell "rm -f /sdcard/v1.png /sdcard/v2.png"
   ```
2. 将成片 MP4、`Aerial桌面.apk`、原图集与 `使用说明.txt` 打包为 `.zip` 即可分发。

---

## 三、Windows 11 原生动态壁纸开发与打包流程

### 1. 桌面架构适配原理（Win11 24H2+ Raised Desktop）
Windows 11 24H2 及以上版本重构了桌面合成器：`Progman` 带有 `WS_EX_NOREDIRECTIONBITMAP`（`0x200000`），`SHELLDLL_DefView`（桌面图标层）与底层 `WorkerW` 同为 `Progman` 的子窗口。传统顶层 `WorkerW` 挂载方案会失效或被遮挡，必须按以下顺序注入：

1. 向 `Progman` 发送 `0x052C`（`wParam = 0xD`, `lParam = 1`）触发桌面子窗口初始化。
2. 宿主窗口必须启用 `WS_EX_LAYERED`（推荐 WinForms `Form` + `ElementHost` 承载 WPF 硬件渲染，避免纯 WPF 窗口样式被覆盖）。
3. **关键 Win32 调用顺序**：
   - `SetParent(childHwnd, progman)`
   - 设置窗口样式为 `WS_CHILD | WS_VISIBLE | WS_CLIPSIBLINGS`，扩展样式保留 `WS_EX_LAYERED | WS_EX_TOOLWINDOW | WS_EX_NOACTIVATE`
   - 调用 `SetLayeredWindowAttributes(childHwnd, 0, 255, LWA_ALPHA)` 确保 DWM 正常合成
   - 通过 `SetWindowPos` 将桌面图标层 `SHELLDLL_DefView` 置顶、自定义壁纸窗口紧贴其下、系统 `WorkerW` 置于更底层。

### 2. 核心功能模块
- `DesktopHost.cs`：开启 `PerMonitorV2` 高分屏 DPI 感知，自动识别 Win11 Raised Desktop 与传统 Win10/Win11 23H2 模式；检测前台全屏应用/游戏以自动暂停渲染。
- `WallpaperWindow.cs`：基于 WPF `CompositionTarget.Rendering` 实现硬件加速渲染（镜头呼吸缓推、柔雾转场、`DrawingVisual` 灵气光粒、鼠标 3D 视差微动）。
- `HeroineCatalog.cs`：从程序集内嵌资源（`GetManifestResourceStream`）读取全部 1080p 图片，实现单文件零外部依赖。
- `TrayManager.cs` & `SettingsStore.cs`：提供托盘菜单（切换/锁定角色、轮播间隔、特效开关、全屏暂停、`HKCU\...\Run` 开机自启）及 `%AppData%\FanrenLiveWallpaper\settings.ini` 持久化。

### 3. 免 VS 单文件编译与实机验证
1. 使用 PowerShell 调用系统自带 `csc.exe` 将源码、清单文件（`app.manifest`）及 10 张 1080p 图片打包编译为单个 `.exe`：
   ```powershell
   & "C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe" /nologo /utf8output /target:winexe /platform:x64 /optimize+ `
     /win32manifest:app.manifest /out:动态壁纸.exe `
     /r:PresentationCore.dll /r:PresentationFramework.dll /r:WindowsBase.dll /r:WindowsFormsIntegration.dll `
     /r:System.Xaml.dll /r:System.Drawing.dll /r:System.Windows.Forms.dll `
     /res:assets_1080p\01.jpg,01.jpg ... src\*.cs
   ```
2. 运行生成的 `.exe`，切换至桌面（`Win+D`）验证图标置顶可点击、全屏无黑边、跨时间间隔角色转场正常，以及托盘退出后壁纸恢复正常。

---

## 四、Android TV 官方客户端校验、推送与清理流程

### 1. 环境与安装包核验
1. 核对电视可用空间与 CPU ABI（如 `armeabi-v7a`）：
   ```powershell
   adb.exe -s <电视IP>:5555 shell "getprop ro.product.cpu.abi; df -h /data"
   ```
2. 从官方或可信大屏应用源获取 APK 后，务必在本地校验两点：
   - **架构匹配**：解压检查 `lib/` 目录包含 `armeabi-v7a` 或 `armeabi`（避免纯 `arm64-v8a` 无法安装）。
   - **数字签名**：读取 `META-INF/*.RSA` 证书主体（`Subject`），确认来自对应厂商官方签名（如奇艺、Tencent、youku、startcor、newtv 等）。

### 2. 推送与常见权限拦截处理
1. 尝试静默安装：
   ```powershell
   adb.exe -s <电视IP>:5555 install -r -g <app.apk>
   ```
2. **拦截处理**：若系统返回 `Get install_switch_flag: 0` / `install apk has be disabled from pm by system default!`，说明厂商固件默认禁用了 ADB 静默安装：
   - 严禁尝试绕过系统安全限制。
   - **规范处理**：将已校验签名的 APK 推送至 `/sdcard/download/` 后，引导用户在电视「设置 → 安全/安装权限」开启授权再重试 ADB 安装，或由用户在电视端媒体中心/U 盘手动点击安装。

### 3. 临时文件清理
若用户选择自行安装并要求清理临时安装包，执行双端清理并关闭 ADB 服务：
```powershell
# 1. 清理电视端临时目录并断开 ADB
adb.exe -s <电视IP>:5555 shell "rm -rf /sdcard/download/OfficialTVApps"
adb.exe kill-server

# 2. 清理本地临时下载目录
Remove-Item -Recurse -Force <本地临时APK目录>
```