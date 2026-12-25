# 彼幕 · Beam

零拷贝高画质低延迟远程桌面系统（官方二进制发布仓库 / Official Binary Releases）。

> **说明**：本仓库（`WanSay/beam-releases`）为彼幕（Beam）的**官方闭源分发仓**，仅发布经检验的二进制安装包、校验摘要与许可声明，不包含源代码。

---

## 立即下载（v1.1.0）

前往 **[Releases 页面](https://github.com/WanSay/beam-releases/releases/latest)** 获取最新版本：

| 平台 | 文件 | 说明 |
| :--- | :--- | :--- |
| **Windows x64（安装版，推荐）** | `Beam-Setup-1.1.0-x64.exe` | 含 Session 0 系统服务（支持开机自启、UAC 与锁屏穿透、`Ctrl+Alt+Del`），兼容 Windows 8 / Server 2012 R2 / Win10 / Win11 |
| **Windows x64（绿色便携版）** | `Beam-1.1.0-windows-x64-portable.zip` | 解压即用，零 VC++ / Qt 运行时依赖（全静态 `/MT` 编译） |
| **macOS（Universal 2 双向桌面端）** | `Beam-1.1.0-macos-universal.dmg` | Universal 2（Apple Silicon + Intel，兼容 macOS 12.3+）原生 AppKit + VideoToolbox + Metal / ScreenCaptureKit 薄壳，由 `libbeam_core` 驱动（内置 `Beam.app` 与 `Applications` 快捷安装入口，ad-hoc 签名校验通过） |
| **Linux x86_64（便携版 / Debian）** | `Beam-1.1.0-linux-x86_64-portable.tar.gz`、`beam_1.1.0_amd64.deb` | 原生薄壳 + `libbeam_core.so`（VA-API/OpenH264 + X11/Wayland + PipeWire/PulseAudio） |
| **Android（含鸿蒙 3/4 主控）** | `Beam-1.1.0-android-unsigned.apk`（若配置签名密钥则为 `Beam-1.1.0-android.apk`） | 原生 Kotlin / Jetpack Compose + JNI + MediaCodec → SurfaceView 零拷贝解码 |
| **iOS / iPadOS（核心二进制库）** | `Beam-1.1.0-ios-xcframework.zip` | 自包含静态 `BeamCore.xcframework`（含公开 C11 ABI 头文件 `beam_core.h`，零私有实现源码；受 Apple 平台签名限制未直接附带免签 `.ipa`） |
| **跨平台服务端（Rust）** | `beam-server-1.1.0-linux-x86_64.tar.gz`、`beam-server-1.1.0-macos-arm64.tar.gz`、`beam-server-1.1.0-windows-x86_64.zip` | 独立轻量 Rust 信令、UDP 盲中继、TLS 443 隧道与匿名遥测服务端 |

> **HarmonyOS NEXT 说明**：纯血鸿蒙 5.0+ 客户端 `.hap` 需在华为 DevEco Studio / OHOS NDK 环境下构建签名，未随 GitHub Actions 公开产物直接分发。

### 全平台生态覆盖（v1.1.0 / M1–M3）
- **桌面端双向交叉互控（3×3）**：Windows 全版本（主控 + 被控 + Service）、macOS（Universal 2：Apple Silicon + Intel，macOS 12.3+）、Linux（X11 / Wayland）
- **移动端单向主控**：Android（含鸿蒙 3/4，MediaCodec → SurfaceView）、iOS / iPadOS（`BeamCore.xcframework` + VideoToolbox + AVSampleBufferDisplayLayer）、HarmonyOS NEXT（ArkUI + Node-API + AVCodec → XComponent）
- **统一纯 C11 核心库**：全端共享 `libbeam_core`（Noise_IK、六级多路径 P2P、RS-FEC、Mbed TLS / Schannel TLS 443、`supports_ltr_rfi` 自适应恢复与 USB HID 键码映射）

---

## 核心特性

- **零拷贝 GPU 视频链路**：DDA / WGC / GDI 自动降级采集 → HLSL 64×64 分块差分止发 → BT.709 Full Range 色彩转换 → NVENC / QSV / AMF / OpenH264 编码 → D3D11VA / MF 硬解 → Flip-Model 直出。
- **六级多路径 P2P 直连竞速 & 0-IDR 热切**：`LAN/VPN` → `IPv6` → `PCP/NAT-PMP/UPnP 端口映射` → `UDP 反射打洞` → `反向打洞` → `UDP 盲中继 / TLS 443 隧道`，中继态自动后台探测并无缝切回直连。
- **端到端强制加密**：全链路强制 `Noise_IK` + AEAD（100% 拒收明文包），支持 9 位设备 ID、Ed25519/X25519 密钥、16 位加密随机访问密码与客户端公钥白名单。
- **安全桌面穿透与多屏**：Session 0 守护服务 + 纯无窗口输入线程，锁屏与 UAC 界面全程可看可点；单会话多轨道原生多屏，无需虚拟显卡驱动。

---

## 下载完整性校验

所有二进制产物均附带统一校验摘要 `SHA256SUMS.txt`：

- **Windows PowerShell**：
  ```powershell
  Get-FileHash .\Beam-Setup-1.1.0-x64.exe -Algorithm SHA256
  ```
- **macOS**：
  ```bash
  shasum -a 256 Beam-1.1.0-macos-universal.dmg
  ```
- **Linux**：
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  ```

---

## 问题反馈与许可协议

- 问题与建议请直接在 [Issues](https://github.com/WanSay/beam-releases/issues) 提交（提交时请附带软件内置「导出脱敏诊断包」，诊断包已自动抹除密码/密钥/设备 ID 且不含截屏）。
- 本软件为闭源商业/专有软件，使用前请阅读 [最终用户许可协议（EULA.md）](EULA.md) 及 [第三方开源许可声明（THIRD_PARTY_NOTICES.md）](THIRD_PARTY_NOTICES.md)。
