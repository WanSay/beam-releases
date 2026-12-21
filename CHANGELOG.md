# 变更日志

当前版本：**1.0.9**（2026-12-18，文件版本 1.0.9.0）。  
1.0.0 至 1.0.5 的历史发版说明保持原文件，不在本版重写。

本包未做 Authenticode 签名，也未附带 IDD 驱动。公网入口与 1.0.5 相同。

## 1.0.9 — 2026-12-18

文件版本 1.0.9.0。

### 六级多路径 P2P 直连竞速与 0-IDR 热切升级

- **六级候选路径并行竞速（P0–P5）**：按优先级自动探测并优选 `P0`（LAN / VPN IPv4 & IPv6）→ `P1`（IPv6 Global Unicast `2000::/3`）→ `P2`（PCP / NAT-PMP / UPnP 自动端口映射与 `static_port_map` 静态映射）→ `P3`（UDP 反射打洞 `BMPH`）→ `P4`（信令协调反向打洞）→ `P5`（UDP 盲中继 / TLS 443 兜底）。
- **Make-Before-Break 0-IDR 热切升级**：中继态每 5 秒后台探测直连候选，连续 2 次健康响应后在不断开 GOP、不强制插入 IDR 的前提下平滑热切至直连（切换窗口短时降码率、提 FEC、保留旧路径缓冲并重发参数集）。
- **服务端双栈与反向打洞协调**：Rust 服务端新增 `--udp-relay-v6` 双栈 UDP 反射中继，信令层新增 `WATCH` / `PUNCH_REQ` / `PUNCH_GO` / `RELAY_FALLBACK` 协调指令。
- **客户端状态与脱敏可观测性**：主控工具栏与 GPU OSD 支持细粒度路径标签（`LAN`、`VPN`、`IPv6`、`PortMap`、`UDP-P2P`、`Rev-P2P`、`RELAY`、`TLS443`）与脱敏探测摘要 `path_probe_summary`（不含 IP 与凭据）；诊断导出同步脱敏 `static_port_map`。

### 安全基线与界面体验

- 延续 16 位加密随机十六进制访问密码基线（兼容校验旧 6 位密码），统一客户端密码输入框文案与 `--self-test` 校验逻辑。
- 延续对称多屏单会话多轨道（无 IDD 驱动）、远程光标大包重组、Winlogon 安全桌面无窗口输入与一键停止/恢复共享能力。

### 版本与打包

- 全仓 Windows PE 版本资源（`beam.exe`、`beam-host.exe`、`beam-client.exe`、`beam-service.exe`）、应用清单（`beam_app.manifest`）与 Inno Setup 脚本（`packaging/DeskRemote.iss`）统一递增至 `1.0.9` / `1.0.9.0`，并补充 `VersionInfoVersion=1.0.9.0` 使安装包 PE 文件版本同步。

### 验收

- `build.bat` 0 错误 0 警告；`tests\verify_all.ps1` 17/17 阶段全绿（C++ `desk_tests.exe` 163/163 + Rust 18/18 + Stage 0 三防线与 Stage 1b PE 导入表门禁全通过）；`packaging\build_package.ps1 -DryRun` 通过（12 项产物 / 7.31 MB 便携包）。

## 1.0.8 — 2026-12-18

文件版本 1.0.8.0。

### 版本与打包

- 全仓 Windows PE 版本资源（`beam.exe`、`beam-host.exe`、`beam-client.exe`、`beam-service.exe`）、应用清单（`beam_app.manifest`）与 Inno Setup 脚本（`packaging/DeskRemote.iss`）统一递增至 `1.0.8` / `1.0.8.0`。
- `packaging/build_package.ps1` 补充 `Inno Setup\ISCC.exe` 标准安装路径探测，兼容无版本号后缀的 Inno Setup 7 安装目录。

## 1.0.5 — 2026-12-16

文件版本 1.0.5.0。说明见 [docs/RELEASE_1.0.5.md](docs/RELEASE_1.0.5.md)。安装包 `Beam-Setup-1.0.5-x64.exe`，4,070,154 字节，SHA-256 `cb47468f84500dce2ed02b48e8102a019a235813e7a841dcc4be8da976a21735`。

### 安全与访问控制

- 默认访问密码升级为 16 位加密随机十六进制串（兼容校验旧 6 位密码）；主控启动被控端凭据仅通过 `--config` 传递。
- 新增按源 IP 握手失败退避限流（`src/host/handshake_throttle.h`）与被控端监听鉴权门禁（`src/host/listen_auth.h`）。
- 收紧 `%ProgramData%\Beam` 服务配置目录与 `config.ini` DACL；诊断导出包不再嵌入原始 `.dmp` 转储。

### 服务、输入与光标修复

- `BeamService` 启动新 Worker 前强制等待旧进程退出并探测 UDP 47997 独占可用性，`AssignProcessToJobObject` 失败即终止孤儿进程。
- `Win32InputSink` 在 `SendInput` 前按对象校验活动桌面，防止 Winlogon 与陈旧 Default 桌面错投。
- 新增客户端本地光标策略（`src/client/cursor_local_policy.h`）、安全桌面可见标准箭头回退与大光标可靠分片发送辅助（`src/host/cursor_blob_tx.h`）。

### 性能优化

- 客户端 WARP / 无 NV12 SRV 路径实现 BT.709 Full-Range `I420 → BGRA32` SSE2 向量化（防 `int16_t` 溢出定点公式，65,536 组 `(U,V)` 穷举 0-LSB 一致），1080p 转换 `6.028 → 1.236 ms/frame`（**4.88x / -79.5%**）。
- 被控端 `OpenH264Encoder` 引入水平缩放查表缓存与单层码流零拷贝直通，1080p→720p 60 帧编码 `49.164 → 39.606 ms/frame`（**-19.4%**）。

### 验收

- `build.bat` 0 错误 0 警告；`tests\verify_all.ps1` 17/17 阶段全绿（C++ `desk_tests.exe` 117/117 + Rust 16/16 + Stage 0/1b 全通过）；`packaging\build_package.ps1` `-DryRun` 与 `-AllowUnsigned` 均通过。

## 1.0.4 — 2026-12-10

相对 1.0.3 安装包，这一版的用户可见变化是远程光标。1.0.3 已交付的三项（端到端延迟超过 5 秒的样本丢弃、硬解启动最多先缓冲 6 帧、探测回包沿来路返回）留在 [docs/RELEASE_1.0.3.md](docs/RELEASE_1.0.3.md)。

### 缺陷修复

- 被控端大于 1300 字节的光标形状可以完整送出。
- 主控按 `shape_id` 把分片拼成完整形状后再提交。换成另一种形状、收到明文新形状、标准光标或隐藏包时，未拼完的半包作废。同一形状的位置包不打断正在进行的拼包。

### 体验

- 标准系统光标走 `IDC_*` 快路径。
- 未命中系统光标时直接读取彩色位图和掩码位图，反色和半透明边缘保留。
- 热点与位图来自同一次形状。边长超过 256 像素时，热点随位图一起缩小。
- 新形状到达后立即换上光标，鼠标停着不动也会换形。

### 协议

- `CursorShapeHeader` 仍为 32 字节。
- `pixel_format`：`0` = BGRA32，`1` = Monochrome，`2` = MaskedColor，`3` = StandardId。原保留字段改为 `std_cursor_id`。
- 大光标走可靠通道 `CursorBlob`。每一片都是完整可靠消息，单片载荷上限 1200 字节。同一 `shape_id` 的区间 `[0, total_bytes)` 收齐后才提交。

### 实现边界

- 光标缓存为 64 项，按最近使用淘汰。
- 系统共享光标句柄保持不动。`CreateIconIndirect` 创建的句柄在淘汰时销毁。界面类光标销毁的是 `CopyIcon` 得到的副本。
- 形状编码不使用 RLE。

### 工程

- `tests/test_t2b.cpp` 覆盖分片重组，以及换形状时丢掉半包。
- `tests/test_main.cpp` 增加 `--name=`，可以只跑光标用例。

### 随封板入库、不计入本版新变化

去掉 Qt、中英文界面与「彼幕」、遥测、诊断环、崩溃转储、Media Foundation H.264、自适应引擎、Session 0 服务管理、`src/platform/` 时钟与路径拆分，以及 UDP 套接字迁到 `src/net/udp_socket.cpp`，已经写在 1.0.0–1.0.3 的发版说明或 2026-12-06 工作区快照里。这些代码随第一次源码提交入库，不作为 1.0.4 的新增特性展开。

### 验收

终验关（`build.bat`、`tests\verify_all.ps1`、`packaging\build_package.ps1 -DryRun`）的结果由封板验收补记。本文不预填通过结论。

## 1.0.3 — 2026-12-09

文件版本 1.0.3.0。说明见 [docs/RELEASE_1.0.3.md](docs/RELEASE_1.0.3.md)。安装包 `Beam-Setup-1.0.3-x64.exe`，4,127,414 字节，SHA-256 `b56d946935a3b42050decb707958c892921fca46e79316726083b93216812071`。

相对 1.0.2：超过 5 秒的延迟样本丢弃；硬解启动最多先缓冲 6 帧；探测回包沿来路返回。

## 1.0.2 — 2026-12-05

文件版本 1.0.2.0。说明见 [docs/RELEASE_1.0.2.md](docs/RELEASE_1.0.2.md)。

相对 1.0.1：安装目录只留三个程序和许可说明；界面语言跟随系统，中文用「彼幕」；重连时清掉过期的键鼠序号；桌面按对象重新绑定。

## 1.0.1 — 2026-12-04

文件版本 1.0.1.0。说明见 [docs/RELEASE_1.0.1.md](docs/RELEASE_1.0.1.md)。

相对 1.0.0：空的公网线路回填内置地址并保存；内置线路不显示在界面上；访问密码与身份公钥常态显示为星号。

## 1.0.0 — 2026-12-04

文件版本 1.0.0.0。说明见 [docs/RELEASE_1.0.0.md](docs/RELEASE_1.0.0.md)。
