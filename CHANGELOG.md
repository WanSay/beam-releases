# 变更日志（官方二进制发行版）

当前版本：**1.1.0**（2026-12-29，文件版本 1.1.0.0）。

> 本文件面向公开二进制分发仓库 `WanSay/beam-releases`，仅记录用户可见的功能更新、兼容范围与发行产物说明。许可协议见 [EULA.md](EULA.md)，第三方开源许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## 1.1.0 — 2026-12-29

文件版本 1.1.0.0。全平台商用消费级升级与完整跨平台发行。

### 全平台发行矩阵

#### 直接安装包（开箱即用 / Direct Install）
- **Windows x64（安装版与绿色便携版）**：`Beam-Setup-1.1.0-x64.exe`、`Beam-1.1.0-windows-x64-portable.zip`（含 Session 0 系统服务，支持开机自启、UAC 与锁屏穿透及 `Ctrl+Alt+Del`；兼容 Windows 8 / Server 2012 R2 / Windows 10 / Windows 11）。
- **macOS（Universal 2 双向桌面端）**：`Beam-1.1.0-macos-universal.pkg`（推荐，Apple Silicon + Intel 双架构 Universal 2，兼容 macOS 12.3+，禁止包重定位确保安装至 `/Applications/Beam.app`，自动注册 Aqua `LaunchAgent` 菜单栏后台常驻服务并附带一键卸载工具）与 `Beam-1.1.0-macos-universal.dmg`（带拖拽引导背景与卸载工具的免安装镜像）。
- **Linux x86_64（单文件 AppImage 与 Debian 安装包）**：`Beam-1.1.0-linux-x86_64.AppImage`（真正单文件可执行 AppImage，兼顾老发行版 glibc 兼容）与 `beam_1.1.0_amd64.deb`（含 `systemd --user` 后台被控服务与卸载自动清理）。
- **Android（含鸿蒙 3/4 主控）**：`Beam-1.1.0-android.apk`（固定发布密钥签名，支持覆盖升级；未配置发布密钥时为 `Beam-1.1.0-android-selfsigned.apk`；清理 `.apk.idsig` 副产物，支持 `arm64-v8a` 与 `armeabi-v7a`）。

#### 自签侧载包（需自行重签安装 / Sideload & Self-Sign）
- **iOS / iPadOS（未签名安装包）**：`Beam-1.1.0-ios-unsigned.ipa`（arm64 原生 SwiftUI 主控端，支持 AltStore / Sideloadly / Xcode / 开发者证书重签侧载；已移除开发副产物 `ios-xcframework.zip`）。
- **HarmonyOS NEXT（未签名安装包）**：`Beam-1.1.0-ohos-unsigned.hap`（`arm64-v8a` 原生 ArkUI + Node-API 主控端，内置自包含静态 `libbeam_core` + `libbeam_napi.so`，支持 DevEco Studio / 鸿蒙签名工具重签安装）。

#### 跨平台自建服务端（Rust）
- `beam-server-1.1.0-linux-x86_64.tar.gz`、`beam-server-1.1.0-macos-x86_64.tar.gz`、`beam-server-1.1.0-macos-arm64.tar.gz`、`beam-server-1.1.0-windows-x86_64.zip`。

### 商用消费级核心升级
- **全平台操控底盘做实**：
  - 根治跨端控制 macOS 被控端时因逻辑点/像素/归一化坐标系不一致导致「只能点到左上角苹果图标、其余区域不可达」的硬伤；协议新增自描述归一化坐标标志位，Windows / macOS / Linux / 移动端全向控制精准可达。
  - Windows / macOS / Linux 补齐侧键（X1/X2）、仅观看模式输入拦截、跨屏多显示器坐标精准路由与中英/深浅色主题联动。
- **全平台消费级界面统一**：
  - 全端彻底淘汰工程调试界面，切换为一致的正式用户界面，移除内部技术标签，OSD 默认关闭。
  - Windows / macOS / Linux 远程控制窗口取消下方独立工具栏，与顶部标题栏合二为一做成一体化自定义标题栏（保留拖动区与窗口控制按钮），原有功能控件收敛至 1–3 个精简下拉菜单且层级至多三级，把空间还给远程画面。
  - 全端按系统语言自动适配中文/英文，颜色方案跟随主窗体同步变化。
- **移动端体验全面补齐（Android / iOS / HarmonyOS NEXT）**：
  - 补齐横屏沉浸模式与右上角可折叠悬浮工具栏、1×–4× 捏合缩放与放大后平移精准逆映射、快速双击防吞抬起、以及原生实时中文拼音输入法上屏（Android `BaseInputConnection`、iOS 完整 `UITextInput`、HarmonyOS NEXT 实时 IME 代理）。
  - 修复 Android MediaCodec 并发锁与关键帧门控、iOS AVAudioSession 重复配置与路由恢复、HarmonyOS NEXT XComponent 画面拉伸与 NAPI 生命周期安全问题。
- **统一跨平台内核与安全传输**：
  - 全端共享 `libbeam_core`，强制 `Noise_IK` 端到端加密；非 Windows 平台采用 Mbed TLS 3.6.2 LTS TLS 443 隧道与严格证书指纹校验，Windows 保持零依赖 Schannel。
  - 自适应抗丢包（支持 LTR 硬件编码器 0-IDR 修复，不支持时限频关键帧恢复）、双向文件传输（SHA-256 校验）、脱敏诊断导出（绝不截屏）。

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
