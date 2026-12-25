# 变更日志（官方二进制发行版）

当前版本：**1.1.0**（2026-12-21，文件版本 1.1.0.0）。

> 本文件面向公开二进制分发仓库 `WanSay/beam-releases`，仅记录用户可见的功能更新、兼容范围与发行产物说明。许可协议见 [EULA.md](EULA.md)，第三方开源许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## 1.1.0 — 2026-12-21

文件版本 1.1.0.0。全量交付跨平台核心库与全端原生客户端体系。

### 全平台发行矩阵
- **Windows x64（安装版与绿色便携版）**：`Beam-Setup-1.1.0-x64.exe`、`Beam-1.1.0-windows-x64-portable.zip`（含 Session 0 系统服务，支持开机自启、UAC 与锁屏穿透及 `Ctrl+Alt+Del`；兼容 Windows 8 / Server 2012 R2 / Windows 10 / Windows 11）。
- **macOS（Universal 2 双向桌面端）**：`Beam-1.1.0-macos-universal.dmg`（Apple Silicon + Intel 双架构 Universal 2，兼容 macOS 12.3+，内置 `Beam.app` 与 `Applications` 拖拽安装入口，原生 AppKit + VideoToolbox + Metal / ScreenCaptureKit 薄壳）。
- **Linux x86_64（便携版与 Debian 安装包）**：`Beam-1.1.0-linux-x86_64-portable.tar.gz`、`beam_1.1.0_amd64.deb`（VA-API / OpenH264 + X11 / Wayland + PipeWire / PulseAudio）。
- **Android（含鸿蒙 3/4 主控）**：`Beam-1.1.0-android-unsigned.apk`（或已签名 `Beam-1.1.0-android.apk`，支持 `arm64-v8a` 与 `armeabi-v7a`，MediaCodec → SurfaceView 零拷贝硬件解码）。
- **iOS / iPadOS（二进制核心库）**：`Beam-1.1.0-ios-xcframework.zip`（自包含静态 `BeamCore.xcframework`，覆盖真机 `arm64` 与模拟器 `arm64`/`x86_64`；受 Apple 平台签名限制未直接提供免签 `.ipa`）。
- **HarmonyOS NEXT 说明**：纯血鸿蒙 5.0+ 客户端 `.hap` 需在华为 DevEco Studio / OHOS NDK 环境下构建签名，未随公开仓库直接分发。
- **跨平台自建服务端（Rust）**：`beam-server-1.1.0-linux-x86_64.tar.gz`、`beam-server-1.1.0-macos-arm64.tar.gz`、`beam-server-1.1.0-windows-x86_64.zip`。

### 核心能力升级
- **统一跨平台内核与安全传输**：全端共享统一核心库，强制 `Noise_IK` 端到端加密；非 Windows 平台原生支持基于 Mbed TLS 3.6.2 LTS 的 TLS 443 隧道与严格证书指纹校验；Windows 继续采用零外部依赖 Schannel。
- **自适应抗丢包与画质恢复**：针对支持长参考帧的硬件编码器保持 0-IDR 精准帧修复，对不支持长参考帧的编码后端自动启用带冷却窗口的限频关键帧恢复，避免网络抖动时画质雪崩。
- **跨桌面键鼠映射**：补齐 Windows / macOS / Linux / Android / HarmonyOS 键码双向映射，支持 `Cmd ↔ Ctrl` 智能互换与跨端自然滚动策略。
- **脱敏诊断导出**：所有平台均支持导出脱敏诊断包，自动抹除访问密码、密钥与设备标识，且绝不截屏。
- **配置持久化与安装包兼容性加固**：修复 Windows 11 服务托管与中文用户名场景下配置无法保存的问题（全链路 UTF-8 原子写入 + Session 0 控制管道安全代理同步）；macOS DMG 升级为 Universal 2（`arm64` + `x86_64`，`macOS 12.3+`）标准拖拽安装镜像，彻底消除旧版系统与 Intel 机型的灰色禁止符号问题。

---

## 1.0.9 — 2026-12-18

文件版本 1.0.9.0。

- **六级多路径 P2P 直连竞速**：自动探测并优选 `LAN/VPN` → `IPv6` → `PCP/NAT-PMP/UPnP 自动端口映射与静态端口映射` → `UDP 反射打洞` → `信令协调反向打洞` → `UDP 盲中继 / TLS 443 隧道`。
- **0-IDR 无感热切升级**：处于中继状态时后台持续探测直连路径，确认健康后平滑切换至直连，不中断画面与连接。
- **服务端双栈支持**：服务端支持 IPv4 / IPv6 双栈中继与反向打洞协调；客户端状态栏与 OSD 显示细粒度连接路径标签。

---

## 1.0.8 — 2026-12-18

文件版本 1.0.8.0。

- 统一全套 Windows 可执行文件与安装包版本元数据至 `1.0.8.0`，优化安装程序构建兼容性。

---

## 1.0.5 — 2026-12-16

文件版本 1.0.5.0。

- 默认访问密码升级为 16 位加密随机十六进制串（向后兼容旧 6 位密码），增强握手失败退避限流与服务配置目录权限隔离。
- 修复系统服务进程重启竞争、Winlogon 安全桌面输入投递稳定性及大尺寸远程光标传输问题。
- 大幅优化软件色彩转换（SSE2 向量化）与软件视频编码路径性能。

---

## 1.0.4 — 2026-12-10

- 支持完整传输大尺寸自定义远程光标形状。
