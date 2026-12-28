# 彼幕 · Beam

零拷贝高画质低延迟远程桌面系统（官方二进制发布仓库 / Official Binary Releases）。

> **说明**：本仓库（`WanSay/beam-releases`）为彼幕（Beam）的**官方闭源分发仓**，仅发布经检验的二进制安装包、校验摘要与许可声明，不包含源代码。

---

## 立即下载（v1.1.0）

前往 **[Releases 页面](https://github.com/WanSay/beam-releases/releases/latest)** 获取最新版本。为便于区分安装方式，以下按「直接安装包」与「自签侧载包」分类列出：

### 一、直接安装包（开箱即用 / Direct Install）

| 平台 | 文件 | 说明 |
| :--- | :--- | :--- |
| **Windows x64（安装版，推荐）** | `Beam-Setup-1.1.0-x64.exe` | 含 Session 0 系统服务（支持开机自启、UAC 与锁屏穿透、`Ctrl+Alt+Del`），兼容 Windows 8 / Server 2012 R2 / Win10 / Win11 |
| **Windows x64（绿色便携版）** | `Beam-1.1.0-windows-x64-portable.zip` | 解压即用，零 VC++ / Qt 运行时依赖（全静态 `/MT` 编译） |
| **macOS（安装版，推荐）** | `Beam-1.1.0-macos-universal.pkg` | Universal 2（Apple Silicon + Intel，兼容 macOS 12.3+），禁止重定位确保安装至 `/Applications/Beam.app`，自动注册 Aqua `LaunchAgent` 菜单栏后台常驻服务并附带一键卸载工具 `beam-uninstall` |
| **macOS（拖拽镜像，免安装）** | `Beam-1.1.0-macos-universal.dmg` | Universal 2 标准拖拽引导镜像（内置 `Beam.app`、`Applications` 快捷入口与 `Uninstall Beam` 卸载工具），原生 AppKit + VideoToolbox + Metal / ScreenCaptureKit 薄壳 |
| **Linux x86_64（单文件 AppImage，推荐）** | `Beam-1.1.0-linux-x86_64.AppImage` | 真正的单文件可执行 AppImage，兼顾老发行版 glibc 兼容；内置静态 OpenH264 / VA-API + X11/Wayland + PipeWire/PulseAudio，双击或命令行直接运行 |
| **Linux x86_64（Debian / Ubuntu）** | `beam_1.1.0_amd64.deb` | 原生 `.deb` 安装包，内置 `systemd --user` 后台被控服务，卸载时自动停止并清理用户态服务 |
| **Android（含鸿蒙 3/4 主控）** | `Beam-1.1.0-android.apk`（未配置发布密钥时为 `Beam-1.1.0-android-selfsigned.apk`） | 原生 Kotlin / Jetpack Compose + JNI + MediaCodec → SurfaceView 零拷贝解码，支持横屏沉浸全屏、全功能手势/捏合缩放与中文输入法实时上屏；采用固定发布密钥签名支持覆盖升级（自签名版切换正式签名版前需先卸载旧包） |

### 二、自签侧载包（需自行重签安装 / Sideload & Self-Sign）

> 受 iOS 与 HarmonyOS NEXT 平台签名机制限制，以下安装包为未签名官方完整构建，需通过侧载工具或个人/企业开发者证书重签后安装。

| 平台 | 文件 | 说明 |
| :--- | :--- | :--- |
| **iOS / iPadOS（未签名 `.ipa`）** | `Beam-1.1.0-ios-unsigned.ipa` | 原生 SwiftUI + VideoToolbox + AVSampleBufferDisplayLayer + CoreAudio 薄壳（arm64，支持横屏折叠工具栏、捏合缩放与完整中文拼音输入法），使用 AltStore / Sideloadly / Xcode / 开发者证书重签后侧载安装 |
| **HarmonyOS NEXT（未签名 `.hap`）** | `Beam-1.1.0-ohos-unsigned.hap` | 原生 ArkUI + Node-API + AVCodec → XComponent + OHAudio 薄壳（`arm64-v8a`，零拉伸画面与实时中文 IME），使用 DevEco Studio 或鸿蒙签名工具重签后通过 `hdc install` 安装 |

### 三、跨平台自建服务端（Rust / Self-Hosted Server）

| 平台 | 文件 | 说明 |
| :--- | :--- | :--- |
| **Linux x86_64** | `beam-server-1.1.0-linux-x86_64.tar.gz` | 独立轻量 Rust 信令、UDP 盲中继（支持热切后槽位即时释放）、TLS 443 隧道与匿名遥测服务端 |
| **macOS Intel / Apple Silicon** | `beam-server-1.1.0-macos-x86_64.tar.gz`、`beam-server-1.1.0-macos-arm64.tar.gz` | macOS 12.3+ 原生服务端二进制 |
| **Windows x64** | `beam-server-1.1.0-windows-x86_64.zip` | 静态 CRT 无依赖 Windows 服务端二进制 |

### 全平台生态覆盖（v1.1.0）
- **桌面端双向交叉互控（3×3）**：Windows 全版本（主控 + 被控 + Service）、macOS（Universal 2：Apple Silicon + Intel，macOS 12.3+）、Linux（X11 / Wayland）
- **移动端单向主控**：Android（含鸿蒙 3/4）、iOS / iPadOS、HarmonyOS NEXT
- **统一纯 C11 核心库**：全端共享 `libbeam_core`（Noise_IK、六级多路径 P2P、RS-FEC、Mbed TLS / Schannel TLS 443、归一化跨端坐标映射与 USB HID 键码映射）

---

## 核心特性

- **统一商用消费级界面**：全桌面端远程控制窗口采用一体化自定义标题栏，功能控件收敛进精简下拉菜单，最大化画面空间；全端自动按系统语言适配中/英文，并支持深浅色主题主副窗体联动。
- **零拷贝 GPU 视频链路**：DDA / WGC / GDI / ScreenCaptureKit 自动降级采集 → HLSL 64×64 分块差分止发 → BT.709 Full Range 色彩转换 → NVENC / QSV / AMF / VideoToolbox / VA-API / OpenH264 编码 → 硬解直出。
- **六级多路径 P2P 直连竞速 & 0-IDR 热切**：`LAN/VPN` → `IPv6` → `PCP/NAT-PMP/UPnP 端口映射` → `UDP 反射打洞` → `反向打洞` → `UDP 盲中继 / TLS 443 隧道`，中继态自动后台探测并无缝切回直连。
- **端到端强制加密**：全链路强制 `Noise_IK` + AEAD（100% 拒收明文包），支持 9 位设备 ID、Ed25519/X25519 密钥、16 位加密随机访问密码与客户端公钥白名单。
- **安全桌面穿透与多屏**：Session 0 守护服务 + 纯无窗口输入线程，锁屏与 UAC 界面全程可看可点；单会话多轨道原生多屏，无需虚拟显卡驱动。

---

### 平台安装与首次打开引导

- **macOS（`.pkg` / `.dmg` 安装、Gatekeeper 与干净卸载）**：
  1. 若安装包为 ad-hoc / 未经 Apple Developer ID 公证构建，双击可能提示「无法验证开发者」。请**右键点击 `Beam-1.1.0-macos-universal.pkg` → 选择「打开」**，或在弹出提示后前往「**系统设置 → 隐私与安全性**」底部点击「**仍要打开**」。
  2. `.pkg` 安装完成后将自动安装至 `/Applications/Beam.app` 并在登录会话注册 Aqua `LaunchAgent`（`com.beam.remote.agent`），以菜单栏图标常驻后台；可在主界面或菜单栏随时启停后台服务。
  3. 如需作为**被控端**共享本机画面与键鼠，请在「系统设置 → 隐私与安全性」中为 `Beam` 勾选「**屏幕录制**」与「**辅助功能**」。
  4. **干净卸载**：运行 DMG 中的 `Uninstall Beam` 或执行 `/Applications/Beam.app/Contents/Resources/beam-uninstall`，即可完整停止并移除后台服务与应用程序。
- **Linux（单文件 `.AppImage` 与 `.deb`）**：
  - **单文件 AppImage（通用发行版）**：
    ```bash
    chmod +x Beam-1.1.0-linux-x86_64.AppImage
    ./Beam-1.1.0-linux-x86_64.AppImage
    ```
  - **Debian / Ubuntu 安装包**：
    ```bash
    sudo apt install ./beam_1.1.0_amd64.deb
    # 启用当前桌面用户的后台无人值守被控服务（推荐 Xorg 会话）
    systemctl --user enable --now beam-host.service
    # 卸载（自动清理用户态服务）：
    sudo apt remove beam
    ```
- **iOS / iPadOS（未签名 `.ipa` 侧载说明）**：
  - 使用 AltStore、Sideloadly、Xcode 或企业/个人开发者证书对 `Beam-1.1.0-ios-unsigned.ipa` 重签后即可安装至 iOS / iPadOS 15.0+ 设备。
- **HarmonyOS NEXT（未签名 `.hap` 签名安装说明）**：
  - 使用华为 DevEco Studio 或鸿蒙签名工具（`hap-sign-tool`）对 `Beam-1.1.0-ohos-unsigned.hap` 重签后，通过 `hdc install` 安装至 HarmonyOS NEXT（`arm64-v8a`）设备。

---

## 下载完整性校验

所有二进制产物均附带统一校验摘要 `SHA256SUMS.txt`：

- **Windows PowerShell**：
  ```powershell
  Get-FileHash .\Beam-Setup-1.1.0-x64.exe -Algorithm SHA256
  ```
- **macOS**：
  ```bash
  shasum -a 256 Beam-1.1.0-macos-universal.pkg Beam-1.1.0-macos-universal.dmg
  ```
- **Linux**：
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

---

## 问题反馈与许可协议

- 问题与建议请直接在 [Issues](https://github.com/WanSay/beam-releases/issues) 提交（提交时请附带软件内置「导出脱敏诊断包」，诊断包已自动抹除密码/密钥/设备 ID 且不含截屏）。
- 本软件为闭源商业/专有软件，使用前请阅读 [最终用户许可协议（EULA.md）](EULA.md) 及 [第三方开源许可声明（THIRD_PARTY_NOTICES.md）](THIRD_PARTY_NOTICES.md)。
