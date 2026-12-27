# Claude Desktop — 遥测、身份与上行面

**审计对象**：Claude Desktop **20.3155.1**（macOS 通用 Electron `45.8.2` 构建，官方 `Claude.dmg` 大小 `436,325,091` 字节，`sha256 = 4b4a53ddcb87600bd85201cc1c5a4bc753b8c41355cef050890aa7fb9c8d127e`，卷标 `Claude-20.3155.1-universal`，提交 `36341367c8cb1f07dc05a61b28902830e86018f4`，构建时间 `2026-12-24T17:32:24.000Z`；前次基线为 **2.9939.2**，`sha256 = db9d09eda0131576960e5d5a4569335dc700664b8ffde534ef541cc8635aa587`）。

**复现与行号基准**：按仓库复现规则以 `7zz` 抽出 `app.asar` 与同级 `app.asar.unpacked/`，另解包随包分发的本地 SPA `Contents/Resources/ion-dist.asar`（`186,141,150` 字节，`6,678` 文件）与 Cowork 虚拟机辅助镜像 `Contents/Resources/smol-bin.{arm64,x64}.img`；主进程 `.vite/build/` 下全部 `1,030` 个 `.js` 文件以 **`bunx prettier@3.9.9 --write --print-width 100 --log-level warn ./*.js`** 格式化（总计 `1,412,213` 行），下文行号均为 per-file 1-based。chunk 别名：`EXN = index.chunk-exn09lut.js`（`394,841` 行，接替 2.9939.2 的 `DZ`）、`O4S = index.chunk-o4sgrbzk.js`（`136,114` 行，接替 `9hg`）、`PRE = index.pre.js`（`24,860` 行）、`MCS = managedConfigSchemas.js`（`20,844` 行）、`MV = mainView.js`（`11,997` 行）。渲染进程与 `ion-dist.asar` bundle 为压缩单行文件，引用使用文件名与原文片段。全镜像 `25` 个 Mach-O 二进制经 [telemetry/tools/macho.py](tools/macho.py) 与 [telemetry/tools/swiftdemangle.py](tools/swiftdemangle.py)（输出排序去重）静态分析；全镜像对 Bun AOT 魔数 `BUNAOT01` 检索 **0 命中**。

**平台范围（macOS 与 Windows 边界）**：本 DMG 仅包含 macOS 通用构建；跨平台 Electron JS 与托管配置 schema 中可见 Windows 分支（GPO 注册表 `SOFTWARE\Policies\Claude`、`SyncRootManager`、`user_dpapi_*` 等），但 Windows 原生二进制、安装/卸载行为与硬件 ID 实现无法从 macOS 镜像证实（详见 §8）。

**关联文档**：CLI 见 [telemetry/cli.md](cli.md)（linux-x64 活文档，当前基线 2.1.358）与 [telemetry/cli-mac.md](cli-mac.md)（darwin-arm64 2.1.283 冻结审计）；两端关联见 [telemetry/linked.md](linked.md)；1,420 个事件全量清单见 [telemetry/desktop-event-catalog.md](desktop-event-catalog.md)；Android 见 [telemetry/android.md](android.md)。

**标注约定**：`[Observed]` = 有原文、行号、plist 或 Mach-O 转储证据；`[Inference]` = 由 `[Observed]` 前提推出并写明依赖。

---

## 0. 结论速览

| # | 问题 | 结论 | 等级 | 复验 |
|---|---|---|---|---|
| 1 | 有没有抓物理硬件码 | **有（2.9939.2 → 20.3155.1 重大逆转）。** `claude-native-binding.node` 现已链接 `IOKit.framework`，新增 `read_mac_platform_uuid`（`readMacPlatformUuid()`）读取 `IOPlatformUUID`。两处活跃用法：① 计算 `HMAC-SHA256(IOPlatformUUID.toLowerCase(), "linked-computer:" + accountUuid)[:32]` 作为 `machine_id` 发往 `POST /api/organizations/<org>/cowork/remote_devices`（**跨卸载重装与清除 Keychain 持久**，按账号隔离）；② 计算 `SHA-256(IOPlatformUUID.toLowerCase())[:12]` 写入本地 `~/.claude/state/unattended-serving-consent.json`。仍**不读** `IOPlatformSerialNumber` | `[Observed]` | `rg -n 'readMacPlatformUuid\|linked-computer:' main-process-readable/index.chunk-exn09lut.js`；`python3 telemetry/tools/macho.py strings claude-native-binding.node \| grep -E 'IOPlatformUUID\|read_mac_platform_uuid'` |
| 2 | 其他机器/硬件级标识是什么 | ① 安装级 `ant-did`（随机 UUIDv4，base64 落盘 `<userData>/ant-did`）；② `DeviceRegistry` 硬件密钥（Secure Enclave P-256 + **新增抗量子 ML-DSA**，服务端行主键 `rowPk`）；③ **新增 `umberFinch` 反欺诈硬件证明**（Apple `DeviceCheck` `DCDevice` + `DCAppAttestService` + Secure Enclave `umber-finch` + `safeStorage` 令牌，1p 专属） | `[Observed]` | `rg -n 'ant-did\|isMlDsa' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'device_check_token' main-process-readable/index.chunk-hcs3dkoj.js` |
| 3 | 错误上报与崩溃还走 `sentry.io` 吗 | **不再走。** `o1158394.ingest.us.sentry.io` 全仓 0 命中；SDK DSN 改为占位 `@sentry.invalid`，自定义传输层与 Crashpad 均直接发往 **`https://claude.ai/api/landfill/desktop/v1`**。仅拦截 `*.ingest.us.sentry.io` 的旧规则已失效 | `[Observed]` | `rg -n 'api/landfill/desktop/v1\|sentry\.invalid' main-process-readable/index.pre.js` |
| 4 | 不登录会发数据吗 | **会。** 冷启动即初始化错误上报（`claude.ai/api/landfill/desktop/v1`，带 `ant-did`、时区/语言、内存/GPU）；自动更新把 `device_id=<ant-did>` 明文拼进 URL；一方事件冷启动即排队（`user_id="anonymous"`）。`umberFinch` 与 `IOPlatformUUID` `machine_id` 均要求登录后才触发 | `[Observed]` | `rg -n 'device_id=' main-process-readable/index.chunk-exn09lut.js` |
| 5 | 会把第三方 provider 报出去吗 | **会，明文域名仍在。** `inference_base_url` 已彻底删除（0 命中），但每条一方事件 metadata 仍原样带 `inference_provider`、**`inference_host`**、`inference_host_kind`（及新增 `credential_form`） | `[Observed]` | `rg -n 'inference_host_kind\|credential_form' main-process-readable/index.chunk-exn09lut.js` |
| 6 | 有用户级分析拒收 / GPC 开关吗 | **新增，但仅限 1p 一方事件。** 主进程新增 `anthropic-consent-preferences` cookie 解析与 `reportAnalyticsChoice` IPC，响应网页拒收与 `navigator.globalPrivacyControl`（GPC）；但在 **3p / BYOK 下直接跳过**（`hy()` 要求 `type==="1p"`），且不阻断 `landfill`、更新检查、`umberFinch` 或 `DeviceRegistry` | `[Observed]` | `rg -n 'reportAnalyticsChoice\|anthropic-consent-preferences' main-process-readable/index.chunk-exn09lut.js` |
| 7 | 会把时区/语言/主机名报出去吗 | 时区与语言经 `landfill`（Sentry `contexts.culture`）和 `umberFinch` 上报；主机名仍**不进** `landfill`（`includeServerName:!1`）与一方事件 metadata，仅在 `cowork/remote_devices` 的 `display_name`（`scutil --get ComputerName` 兜底 `os.hostname()`）与企业 OTLP 的 `process.owner`（用户名）出现 | `[Observed]` | `rg -n 'includeServerName' main-process-readable/index.pre.js`；`rg -n 'ComputerName' main-process-readable/index.chunk-exn09lut.js` |
| 8 | 事件规模与本地 SPA 变化多大 | 事件清单由 `722` 翻倍至 **`1,420`**（`1,412` Desktop + `8` 内嵌 CLI `tengu_*`，`+794`/`-94`）。随包新增 `186 MB` `ion-dist.asar` 本地 SPA，实证确认 BYOK `app://localhost` 会把 `/api/event_logging/` 与 `/api/v2/rum` 转发至 `claude.ai`（除非托管开关阻断）；Segment（`a-cdn`/`a-api.anthropic.com`）已正式移除 | `[Observed]` | 见 [telemetry/desktop-event-catalog.md](desktop-event-catalog.md)；`rg -n 'api/v2/rum' main-process-readable/index.chunk-exn09lut.js` |
| 9 | 有没有全局键盘/窗口/剪贴板监控 | **新增 `SableOtter`（Quick Write 全局听写/改写，opt-in）。** `swift_addon.node` 用 `CGEventTapCreate` 监听全局长按热键（遇 `IsSecureEventInputEnabled` 密码框拒启），按应用授权（`sableOtterWindowApps`）读取聚焦应用的 `window_title`、`window_text`（AXUIElement）与 `clipboard_text` 发往 `/account/quick_write_requests`。另 `umberFinch` 在主窗口挂 5 秒 `input-event` 计数（不记按键内容） | `[Observed]` | `rg -n 'quick_write_requests\|sableOtterWindowApps' main-process-readable/`；`python3 telemetry/tools/macho.py imports swift_addon.node \| grep CGEventTapCreate` |
| 10 | 有 VPN / Wi-Fi / 代理探测吗 | VPN 探测仍限 macOS Cowork VM 启动失败窄路径（`lam_vm_startup_failed`）；SSH 局域网检测新增本地 `utun`/`tun` 排除（不上行）；新增 `NWPathMonitor` 仅判低数据/连网状态（不报 SSID/IP）。`CoreWLAN`/Wi-Fi/BSSID/`NEVPNManager`/`SCNetworkReachability` 全 **0 命中**。代理：`CFNetworkCopySystemProxySettings` 仅转发给 VM 不进一方事件，但 `umberFinch` 会调 `resolveProxy(claude.ai)` 进反欺诈载荷 | `[Observed]` | `rg -n 'lam_vm_startup_failed\|resolveProxy' main-process-readable/` |
| 11 | CLI 的 `DISABLE_TELEMETRY` 能关 Desktop 吗 | **仍不能。** `DISABLE_TELEMETRY`/`DO_NOT_TRACK`/`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 对 Desktop 自身 0 效；须用托管配置 `disableEssentialTelemetry`/`disableNonessentialTelemetry`/`disableAutoUpdates` | `[Observed]` | `rg -n 'disableEssentialTelemetry\|disableNonessentialTelemetry' main-process-readable/managedConfigSchemas.js` |
| 12 | 向 CLI 子进程注入什么变化 | ① 3p 分支**不再**把用户自设的 `DISABLE_TELEMETRY=1` 清成空串；② GrowthBook 门 `2220415149` 现已有静态默认 `{ rule: "remote", value: !0 }`，且 `sha256(ant-did)` 新增写入 `<userData>/one-shot-config/.claude.json`（仍不写全局 `~/.claude.json`） | `[Observed]` | `rg -n '2220415149\|one-shot-config\|CLAUDE_CODE_HOST_OWNED_CONFIG_DIR' main-process-readable/` |

---

### 0.1 版本演进摘要（`2.9939.2 → 20.3155.1`）

| 维度 | `2.9939.2` 基线 | `20.3155.1` 现状 | 隐私/安全方向 |
|---|---|---|---|
| 物理硬件码 | `IOPlatformUUID` 全树 0 命中；`claude-native` 不链接 `IOKit` | `claude-native-binding.node` 链接 `IOKit`，`read_mac_platform_uuid` 读 `IOPlatformUUID` 并以 HMAC-SHA256 形式作为 `machine_id` 上行 `remote_devices` + 落盘 `~/.claude/state/unattended-serving-consent.json` | **恶化（重大逆转）** `[Observed]` |
| 错误/崩溃通道 | `o1158394.ingest.us.sentry.io` | 迁至一方端点 **`https://claude.ai/api/landfill/desktop/v1`**（SDK DSN 改为 `@sentry.invalid`）；增加 `__nativeCrashDumpJudge` 与 HIPAA 队列清除 | **架构变更（旧域名封堵失效）** `[Observed]` |
| 反欺诈/硬件证明 | 无 | 新增 **`umberFinch`**（`POST /api/organizations/<org>/device_check_token`，1p 专属、GB `4002574122`、`!disableEssential`）：Apple `DeviceCheck` + `AppAttest` + Secure Enclave + 30+ 硬件/GPU/多屏/DevTools/代理画像 + 5 秒主窗口输入计数 + `umber-finch.bin` | **显著扩大（仅 1p 登录后）** `[Observed]` |
| 1P 事件清单 | `722`（`712` Desktop + `10` 内嵌 `tengu_*`） | **`1,420`**（`1,412` Desktop + `8` 内嵌 `tengu_*`，`+794` / `-94` / `626` 保留）；离线改为可缓存 20 批 / 500 条 / 24h | **翻倍扩大** `[Observed]` |
| 用户级同意门控 | 无 | 新增 `anthropic-consent-preferences` + GPC（`reportAnalyticsChoice`），可阻断 **1p** 一方事件，**3p/BYOK 无效** | **1p 改善 / 3p 缺口** `[Observed]` |
| Segment 与 `inference_base_url` | 出口表含 Segment；事件带 `inference_base_url` | Segment 正式移除；`inference_base_url` 已删；明文 **`inference_host`** 仍保留 | **小幅收窄** `[Observed]` |
| Hybrid 3P 通道 | 无 | 新增 `usageMetricsReporter`（`/v1/desktop/orgs/<org>/usage_metrics`，带 `user.id = ant-did`，`public-undocumented`） | **新增通道（hybrid 3p）** `[Observed]` |
| 全局输入/窗口捕获 | 仅 Computer Use / `@`-提及 | 新增 **`SableOtter`** Quick Write（`CGEventTapCreate` + AX `window_title`/`window_text` + `clipboard_text` → `/quick_write_requests`）；`readMacClipboardCounts` 避免误读他应用剪贴板 | **新增 opt-in 捕获面** `[Observed]` |
| 本地 SPA 实证 | 未随 DMG 分发（原标 `[Inference]`） | 新增 `186 MB` **`ion-dist.asar`**，静态实证 BYOK `app://localhost` 经主进程转发 `/api/event_logging/` 与 `/api/v2/rum` | **证据升级为 `[Observed]`** `[Observed]` |
| Desktop → CLI 耦合 | `2220415149` 无静态默认；3p 清空 `DISABLE_TELEMETRY=""` | `2220415149` 静态默认 `value: !0`；新增 `one-shot-config/.claude.json` 播种 `userID`；3p 不再清用户 `DISABLE_TELEMETRY`；新增 `smol-bin.{arm64,x64}.img` | **播种默认化 / 3p 止损改善** `[Observed]` |
| 原生二进制与辅助件 | `app.asar.unpacked/` 10 个件 | `app.asar.unpacked/` 9 件（`claude-native` `5.0M → 16.1M`、`usernet.node` `18.95M` 独立拆分）+ `Contents/Helpers/` 11 件（含调私有 `SkyLight.framework` 的 `app-cu-helper`、沙箱 `Claude Opal Newt.app`）+ `libScriptText.dylib`（86.7M）+ `libPointerGuard.dylib` | **原生层大幅扩张（0 `BUNAOT01`）** `[Observed]` |
| 企业合规/安全 | 单一 `CoworkSessionDeletionEvent` | 拆分为 `cowork` 与 `claude_code_desktop` 两路 `session_deletions`；新增 MDM 专属 `coworkEDRIntegration` 与 `coworkFileReadCheck` | **企业控制增强** `[Observed]` |

---

## 全景：按使用场景看上行数据

§0 按问题列出结论，下文各节按通道与机制展开证据。本节按实际使用方式重组同一批事实，说明每种使用方式下哪些数据会离开本机。

与 CLI 的核心差异仍在：Desktop **不会**因为切换到 BYOK / 第三方 provider 而停止遥测；各通道由独立开关控制，互不牵连。`20.3155.1` 新增了三条需要特别留意的边界：① 错误与崩溃已迁入 `claude.ai/api/landfill/desktop/v1`，不再经 `sentry.io`；② 登录后在 1p 下会触发 `umberFinch` 硬件与环境证明，在 Cowork 远程设备注册时会发送由物理 **`IOPlatformUUID`** 派生的 `machine_id`；③ 网页同意拒收（`anthropic-consent-preferences` / GPC）**只在 1p 生效**，在 3p/BYOK 下完全不起作用。

**场景 1：安装后首次启动（未登录）**
三条通道立即工作：① 错误上报（`claude.ai/api/landfill/desktop/v1`）携带 `ant-did`、系统时区/语言与内存/GPU 上下文（1p 先 `held` 待合规裁决，3p 直接 `open`）；② 一方事件（`claude.ai/api/event_logging/v2/batch`）携带完整硬件/OS 画像与 `inference_provider`/`inference_host`（1p 须等待 `reportAnalyticsChoice`，3p 直接发送）；③ 自动更新检查把 `device_id=<ant-did>` 明文拼进查询串。此阶段**不会**触发 `umberFinch`、**不会**发送 `IOPlatformUUID` 派生的 `machine_id`，也**不会**触发 `SableOtter` 或 `usage_metrics`（§2.1–§2.3、§6.2）。

**场景 2：登录官方 1p 账号**
一方事件带入账号与组织 UUID，错误上报补充 `organization_id`。在非 HIPAA、非 `customerKey` 且 GrowthBook 门 `4002574122` 开启且未设 `disableEssentialTelemetry` 时，启动 30 秒后、登录或授权时触发 **`umberFinch`**（`POST /api/organizations/<org>/device_check_token`），采集 Apple `DeviceCheck`/`AppAttest`、Secure Enclave 密钥、GPU PCI 信息、所有显示器参数、时区语言、DevTools/代理状态与主窗口 5 秒输入事件计数（§2.6）。若用户已在网页端通过 cookie 或 GPC 拒绝分析，1p 一方产品事件会被拦截，但 `landfill`、更新检查与 `umberFinch` 照常运行（§2.2、§4）。

**场景 3：日常聊天**
一方事件按批（满 50 条或 60–600 秒）上传操作、渲染内存与生命周期指标，不含聊天正文；离线或网络失败时现会缓冲最多 20 批 / 500 条 / 24 小时后重试（不再像 2.9939.2 那样失败即丢）（§2.2）。

**场景 4：改为 BYOK 或第三方（3p）部署**
三条基线通道（`landfill`、一方事件、自动更新）与 `downloads.claude.ai/model-catalog/v1/catalog.json` 轮询均不停止；`inference_base_url` 已删，但明文 **`inference_host`** 与 `inference_host_kind` 仍随每条一方事件发出。内嵌本地 SPA（`ion-dist.asar`，运行在 `app://localhost`）会发出 `/api/event_logging/` 与 `/api/v2/rum`，主进程 `app://` 处理器会将其转发到 `claude.ai`，除非托管配置置位 `disableNonessentialTelemetry`/`disableEssentialTelemetry`（§2.7）。若为 hybrid 3p 且远端控制台启用 `usageMetricsEnabled`，还会额外向 `/v1/desktop/orgs/<org>/usage_metrics` 上报携带 `install_id` 的 token/费用指标（§2.5）。在自托管 session host 形态下，三个遥测/服务禁用标志会自动生效（§4）。

**场景 5：在 Desktop 内启动 Claude Code 会话**
仍是跨端关联最强的路径：单条 `desktop_ccd_*` 事件同时携带 `install_id`、`account_uuid` 与 `cli_session_id`，且 Desktop 向子进程注入 OAuth token 并新增将 `sha256(ant-did)` 播种到 `<userData>/one-shot-config/.claude.json` 与会话私有 `.claude.json`（GrowthBook 门 `2220415149` 现已有静态默认 `value: !0`）（§3.3、§5）。积极变化：3p 分支下 Desktop **不再**把用户自设的 `DISABLE_TELEMETRY=1` 清为空串（§4、§5）。

**场景 6：使用 Cowork、远程设备注册或本地代理**
远程设备注册（`POST /api/organizations/<org>/cowork/remote_devices`）现已把由物理 **`IOPlatformUUID`** 派生的 32 位 hex `machine_id` 与 `display_name`（本机电脑名）一同上行，并在本地 `~/.claude/state/unattended-serving-consent.json` 记录 `SHA-256(IOPlatformUUID)[:12]`（§3.1）。`DeviceRegistry` 在 P-256 之外新增抗量子 ML-DSA 与锁屏守卫（§3.4）。Cowork VM 仅在启动失败（`lam_vm_startup_failed`）时探测 `utun`/VPN 服务，正常使用不探测；新增企业 MDM 专属 `coworkEDRIntegration` 可在 VM 内安装 EDR 代理（§6.2）。

**场景 7：启用全局 Quick Write / 听写（`SableOtter`）**
仅在用户主动启用并触发热键时运行：通过 `CGEventTapCreate` 捕获全局热键（密码框自动阻断），对用户授权的应用（`sableOtterWindowApps`）读取聚焦窗口的 `window_title`、`window_text`（AXUIElement）与剪贴板文本 `clipboard_text`，发往 `/api/organizations/<org>/account/quick_write_requests`；配套遥测事件 `desktop_sable_otter` 仅报枚举与统计，不含原文（§6.3）。

**场景 8：连接 Chrome 扩展、内置浏览器预览或 Computer Use / 模拟器**
Chrome 扩展配对时扫描本机浏览器目录以写 Native Messaging manifest，若遭 macOS TCC 阻拦会上报 `chrome_browser_scan_blocked`（含浏览器名）。内置浏览器自动化事件新增金融/隐私/登录等站点风险类别计数（`desktop_ccd_browser_card_lapsed_*`）。Computer Use 经 `app-cu-helper` 调用私有 `SkyLight.framework` 与 `ScreenCaptureKit` 驱动界面（§6.3、§7.3）。

**场景 9：崩溃、报错或删除会话**
崩溃转储（Crashpad minidump）与错误信封统一发往 `claude.ai/api/landfill/desktop/v1`；新增 `__nativeCrashDumpJudge` 对 HIPAA/受限组织剥离或清除队列，但普通用户的 minidump 仍以原始字节上传，脱敏钩子无法触及（§2.1、§6.4）。旧的 `cowork_3p_diagnostic_bundle` 事件已移除；删除 Cowork 或 Code 会话改为分别向 `/api/account/cowork/session_deletions` 与 `/api/account/claude_code_desktop/session_deletions` 报告 `sessionId` 与 `msg_*` 列表（§2.2）。

**场景 10：自动更新与完整关闭方式**
自动更新继续游离于所有遥测与同意开关之外（并新增 `post-update-check` 检查 `com.apple.quarantine`）。**完整关闭方式**：在托管配置中同时设置 `disableEssentialTelemetry: true`、`disableNonessentialTelemetry: true`、`disableNonessentialServices: true`、`disableAutoUpdates: true`，保持 `otlpEndpoint` 为空；若在 1p 环境下无法下发 3p 作用域的托管配置，须在网络层直接阻断 `claude.ai/api/landfill/desktop/v1`、`claude.ai/api/event_logging/v2/batch`、`claude.ai/api/v2/rum`、`api.anthropic.com/api/desktop/` 与 `releases.claude.com`（§4）。

---

## 1. 出站通道全景

Desktop `20.3155.1` 共维护七类遥测/证明/更新通道，外加若干功能性一方端点：

```
Claude Desktop 20.3155.1 (Electron 45.8.2 主进程 + ion-dist.asar SPA)
 ├── 1. 错误与崩溃（Landfill / Sentry）→ POST https://claude.ai/api/landfill/desktop/v1      [较 2.9939.2 迁离 sentry.io；默认开，冷启动即发]
 ├── 2. 一方产品事件（non-essential）  → POST https://claude.ai/api/event_logging/v2/batch   [默认开，1,420 事件；新增 1p 同意/GPC 门]
 ├── 3. 自动更新检查                   → GET  https://api.anthropic.com/api/desktop/.../update?device_id=<ant-did> [默认开，无视遥测开关]
 ├── 4. 企业 OTLP                      → POST <otlpEndpoint>/v1/logs                         [默认关，需托管配置 otlpEndpoint]
 ├── 5. Hybrid 3P 用量指标（新增）     → POST <apiOrigin>/v1/desktop/orgs/<org>/usage_metrics [默认关，hybrid 3p 控制台下发，带 ant-did]
 ├── 6. 反欺诈硬件证明 umberFinch（新增）→ POST https://claude.ai/api/organizations/<org>/device_check_token [1p 专属，GB 4002574122，!disableEssential]
 ├── 7. 渲染层 Datadog RUM（ion-dist） → POST https://claude.ai/api/v2/rum (+ datadoghq.com) [受 disableEssentialTelemetry 控制；Segment 已删]
 └── 8. 功能性一方端点                 → cowork/remote_devices（现带 IOPlatformUUID 派生 machine_id）、
                                         quick_write_requests（SableOtter）、session_deletions（双路径）、
                                         voice_stream WS、downloads.claude.ai（CLI/catalog/opal-newt）、
                                         bridge.claudeusercontent.com、claude_cli_feedback/bundle、cdn-cgi/trace
```

---

## 2. 通道逐条

### 2.1 错误与崩溃：迁离 `sentry.io` → `https://claude.ai/api/landfill/desktop/v1`

- **端点迁移（重大变化）**：`o1158394.ingest.us.sentry.io` 在 `20.3155.1` 全包 **0 命中**。`@sentry/electron` 的初始化 DSN 被改为占位假域名 `https://2f98127cbffe4740b1f767a2de77d23b@sentry.invalid/4507368973008896`（`PRE:24688`），由常量 `Yq = "https://claude.ai/api/landfill/desktop/v1"`（`PRE:23247`）与自定义传输层 `hJ`（`PRE:23336-23340`）将全部 Sentry 信封与原生 minidump 重写并 POST 到该一方端点，同时剥离鉴权头。Electron 原生崩溃上报 `crashReporter.start({ submitURL: Yq, uploadToServer: r, compress: !0, globalExtra: { sentry___initialScope: ... installId: GG() } })`（`PRE:24642-24656`）也直指同一 URL；出口要求表 `EXN:64276-64282` 将 `"crash-reports"` 明确登记为 `host: "claude.ai"`、`path: "/api/landfill/desktop/"`、`toggleKey: "disableEssentialTelemetry"`。
- **防火墙影响**：只屏蔽 `*.ingest.us.sentry.io` 的旧规则在 `20.3155.1` 上**不再阻断**任何错误或崩溃上报。
- **触发与门控**：冷启动即初始化，条件 `!telemetry.disableEssential && process.env.CI == null`，**不要求登录**。三态出站闸门仍为 `open / held / blocked`（1p 默认 `held` 待组织合规裁决，3p 默认 `open`）。禁用 `disableEssential` 时，Crashpad 被重定向至无效地址 `submitURL: "https://f.a.k/e"` 且 `uploadToServer: !1`（`PRE:24670`）。
- **HIPAA 崩溃转储裁决（新增）**：新增 `__nativeCrashDumpJudge`（取值为 `"leave" | "strip" | "later"`，`PRE:23356-23374`）及崩溃标记检查（`PRE:24596-24610`），当运行中检测到 HIPAA/受限组织标记时可剥离或清除离线队列。但普通用户场景下，minidump 仍以原始字节上传，JS 脱敏钩子无法触及。
- **标识与指纹字段（延续）**：`initialScope.user.id = ant-did`；运行期补充 `organization_id`；`includeServerName: !1`、`captureWindowTitles: !1`、`sendDefaultPii: !1`。SDK 自动附加 `contexts.os/culture`（含原值 `locale` 与 `timezone`，如 `zh-CN` / `Asia/Shanghai`）、内核版本、内存、GPU 与启动时间；`AdditionalContext` 仍保留 `system_profiler SPHardwareDataType -json` / `Win32_ComputerSystem` 分支且默认关闭（`deviceModelManufacturer: false`）。代理仍受固定出口代理（`proxy-server`/`proxy-pac-url`）覆盖。

`[Observed]`（复验：`rg -n 'api/landfill/desktop/v1|sentry\.invalid|__nativeCrashDumpJudge' main-process-readable/index.pre.js`）

### 2.2 一方产品事件（`POST https://claude.ai/api/event_logging/v2/batch`）

- **端点、重试与批量**：`POST https://claude.ai/api/event_logging/v2/batch`（`EXN:80319`），头含 `x-service-name: claude_desktop`，单批 50 条、60–600 秒抖动（GB `2654621331`），凭据加挂仍受 GB `3043546415`、1p 校验、单账号/单 org 校验与 401/403 停用 6 小时退避约束。**变化**：`2.9939.2` 失败即丢；`20.3155.1` 新增离线重试缓冲（上限 `20` 批 / `500` 事件 / `2 MiB` / `24h`，`EXN:80204-80220`），丢弃时记 `desktop_telemetry_upload_lost`。
- **新增 1p 分析同意 / GPC 拒收门（`EXN:26010-26080`、`80117-80175`、`357162`）**：
  - 判定函数 `hy() = !process.env.CI && N().type === "1p"`。在 `1p` 下，每条事件经 `p4n(e) → Aje(origin, accountUuid)` 返回 `"send" | "hold" | "drop"`，状态由渲染端 `reportAnalyticsChoice` IPC（`MV:4106`）回传，综合网页 cookie `anthropic-consent-preferences` 与 `navigator.globalPrivacyControl`（GPC，`ion-dist` `assets/v1/index-CjixvTRs.js`）。
  - **关键缺口**：在 **`3p` / BYOK 模式**下 `hy()` 恒为 `false`，`p4n(e)` 无条件返回 `"send"`——用户同意拒收与 GPC **在 3p/BYOK 下完全不生效**；在 1p 下该拒收也只拦一方产品事件，不拦 `landfill`、更新检查、`umberFinch` 或 `DeviceRegistry`。
- **固定 metadata 字段变化（`EXN:80702-80783`）**：
  - **已删除**：`inference_base_url` 全主进程 **0 命中**。
  - **仍原样保留（`skipKeys` 白名单，不脱敏）**：`inference_provider`、**`inference_host`**、`inference_host_kind`（`unconfigured | anthropic | localhost | private | other`）、`app_version`、`commit_hash`、`platform`、`arch`、`installer_variant`、`running_under_translation`、`os_version`、`os_release`、`os_build`（macOS 取 `SystemVersion.plist` `ProductBuildVersion`；Windows 取注册表 `BuildLabEx`）、`cpu_model`、`total_memory`、`device_class`（`le4|8|16|gt16`）、`free_memory`、`available_memory`、`app_session_id`、`install_id`（`ant-did`）、`app_uptime_seconds`、`window_count`、`organization_id`、`hipaa_origin_organization_id`。
  - **新增固定字段**：`credential_form`、`...autoModeServerChecksFields()`、`system_commit_limit_bytes`、`system_commit_available_bytes`、`process_main_footprint_bytes`、`process_main_commit_bytes`、`process_renderer_footprint_sum_bytes`、`process_footprint_sample_age_ms`、`process_renderer_main_view_heap_executable_bytes`、`process_renderer_main_view_blink_total_bytes`。
- **新增脱敏与屏蔽**：新增 `withholdSessionText`（`Awt()`）；`d4n`（`EXN:80139-80146`）剥离非 `lam_remote_*` 事件中的 `error_message`；`R4n`（`EXN:80307-80315`）在 3p、HIPAA 或 taint 状态下直接丢弃一组浏览器/预览/账本事件（`L4n`）。关联标识 `request_id`、`switch_id`、`backend_error_code` 与 HIPAA `hipaa_redacted` 归零逻辑延续。
- **事件规模翻倍**：由 `722` 增至 **`1,420`**（`1,412` Desktop + `8` 内嵌 CLI `tengu_*`），净增 `+698`（`+96.7%`），按族见 [telemetry/desktop-event-catalog.md](desktop-event-catalog.md)。`desktop_ccd_*` 仍携带 `cli_version`、`cli_session_id`、`model`、`permission_mode`、`tool_calls[].tool_name`、token 计数与逐段脱敏的 `session_cwd`。
- **会话删除事件拆分**：`2.9939.2` 的单一 `CoworkSessionDeletionEvent`（0 命中）被 `index.chunk-hti407ye.js` 替换为两条独立端点：**`/api/account/cowork/session_deletions`** 与 **`/api/account/claude_code_desktop/session_deletions`**，上报 `sessionId` 与匹配 `^msg_[A-Za-z0-9_-]{1,60}$` 的 `inferenceLogIds`；Code 标签页删除新增显式 HIPAA/ZDR 组织校验。

`[Observed]`（复验：`rg -n 'reportAnalyticsChoice|credential_form|desktop_telemetry_upload_lost' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'session_deletions' main-process-readable/index.chunk-hti407ye.js`）

### 2.3 自动更新检查

- **端点与暴露不变（`EXN:120396-120402`）**：
  ```js
  `device_id=${encodeURIComponent(cp())}&version=${encodeURIComponent(u.app.getVersion())}&os_version=${encodeURIComponent(process.getSystemVersion())}`
  ```
  向 `https://api.anthropic.com/api/desktop/<platform>/<arch>/<feed>/update`（`viaUpdatesHost` 开启时改走 `releases.claude.com`）明文发送 `device_id=<ant-did>`，冷启动即发、无需登录。
- **关断边界不变**：仅受 `disableAutoUpdates`（`scopes: ["3p", "1p"]`）控制，**无视** `disableEssentialTelemetry`、`disableNonessentialTelemetry` 与 `anthropic-consent-preferences`/GPC。
- **新增更新后校验**：`Contents/Helpers/post-update-check` 通过 `fgetxattr` 检查 `com.apple.quarantine` 并上报 `desktop_update_post_install_check`（`index.chunk-g6fr433e.js:104`）。

`[Observed]`（复验：`rg -n 'device_id=\$\{encodeURIComponent' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'desktop_update_post_install_check' main-process-readable/`）

### 2.4 企业 OTLP（`<otlpEndpoint>/v1/logs`）

- 仍是手写 OTLP/HTTP-JSON 日志导出器（`scope.name = "claude-desktop.events"`，无 `@opentelemetry/*` 依赖），默认关闭，须配置 `otlpEndpoint`；默认级别 `error`。自身仍不从 `process.env` 读 `OTEL_*`。
- resource 仍含两项明文身份：`process.owner`（OS 用户名）与 `enduser.id`（企业网关身份），不含 `ant-did`/`account_uuid`。鉴权仍支持 `otlpHeaders`、`otlpAuthMode: "inference-credential"`（将推理 Bearer token 发给 collector）与 `otlpHeadersHelper`（外部脚本，2 秒超时，需用户同意）。
- **新增配置键 `otlpUsageTags`**（`EXN:244236-244255`、`MCS:12222`）：将空间/项目标签同时以 `claude.project.<key>` 写入 OTLP 属性，并在 `3p` 模式下作为自定义头附加到模型请求。

`[Observed]`（复验：`rg -n 'otlpUsageTags' main-process-readable/index.chunk-exn09lut.js main-process-readable/managedConfigSchemas.js`）

### 2.5 （新增）Hybrid 3P 用量指标通道（`usageMetricsReporter`）

- **端点**：`POST <apiOrigin>/v1/desktop/orgs/<orgUuid>/usage_metrics`（`EXN:64561-64563`、`index.chunk-otphyo2p.js:254,457,468`），使用 OIDC Bearer 鉴权。
- **门控与隐藏属性**：受托管配置 `usageMetricsEnabled`（`MCS:16559-16580`）控制，标注 `scopes: ["3p"]`、`visibility: "public-undocumented"`、`remotePolicy: { hybrid: { scope: "only", derived: !0 }, hotApplied: !0 }` 且 `predicates: { show: () => !1 }`——**不在 UI 展示，仅在 hybrid 3p 部署下由 Anthropic 托管控制台热下发启用**。
- **上行载荷**：OTLP 形态指标（`claude_code.token.usage`、美元费用、会话计数），resource/数据点属性携带 **`"user.id": installId()`（即 `ant-did`）**、哈希后的 `"session.id"`、`"app.surface"`、`"terminal.type": "claude-desktop"`、`model`、`cost.basis`，每次刷新记 `desktop_hybrid_usage_metrics_flush`（`index.chunk-otphyo2p.js:647`）。

`[Observed]`（复验：`rg -n 'usage_metrics|usageMetricsEnabled|desktop_hybrid_usage_metrics_flush' main-process-readable/`）

### 2.6 （新增）反欺诈与硬件证明通道（`umberFinch` → `device_check_token`）

`20.3155.1` 新增一条面向 1p 官方账号的深度设备画像与苹果硬件证明通道，源码中自述为反欺诈与账号接管防护（`index.chunk-hcs3dkoj.js:211`）。本节仅记录其可观测的数据采集范围、端点与门控。

- **端点与请求头**：`POST https://claude.ai/api/organizations/<orgUuid>/device_check_token`（`index.chunk-hcs3dkoj.js:388`，`ion-dist.asar` 的 `assets/v1/ce8f0d266-BzrzpPbR.js` 亦可触发）；头含 `content-type: application/json`、账号凭据头及（若存在）`anthropic-device-id` cookie。
- **触发与完整门控（`EXN:362529-362541`、`index.chunk-hcs3dkoj.js:353-380`）**：
  - 触发时机：`launch`（启动 30 秒后，按账号哈希在 `umber-finch` 存储中限频每 24 小时一次）、`sign_in` 或 `grant`。
  - **同时满足全部条件才执行**：`deployment_mode === "1p"`、GrowthBook 门 **`4002574122`** 为开、`!telemetry.disableEssential`、已登录且有 `orgUuid`、组织非 HIPAA（`hipaa === "not_regulated"`）且无 `customerKey`、且未处于 taint 状态。**未登录与 3p/BYOK 下完全不触发。**
- **采集字段（由服务端挑战向量 `v` 与标志位 `u` 决定具体启用项）**：
  1. **硬件与系统深度画像（`d1–d13`、`d22`、`d40`、`d59`、`d68`）**：OS 版本与 build、架构、是否 Rosetta 转译、CPU 型号与核数、总内存 MiB、**GPU PCI `vendorId:deviceId`（最多 4 张 GPU）与活跃 GPU `driverVersion`**（`app.getGPUInfo("basic")`）、软件渲染标记（`d10`）、**全部已连接显示器（`WxH:refreshHz:scale:i|e`，最多 8 块，排序后）**（`d11`）、主屏色深（`d12`）、系统开机分钟数（`d13`）、电池供电（`d22`）、是否 root UID（`d40`）、家目录所在卷总 GB（`d59`）、macOS 控制台会话标记（`readMacSessionState().onConsole`，`d68`）。
  2. **区域、调试与代理环境（`d18–d21`、`d23–d25`、`d28–d29`、`d31`、`d222`、`d224–d226`）**：系统 locale、国家码、前 4 首选系统语言、IANA 时区、空闲/锁屏状态（`d23`/`d24`）、**DevTools 是否打开与 Node `inspector.url()` 状态（`d25`）**、是否自定义 `userData`（`d28`）、安装位置（`translocated`/`applications`/`other_mac`，`d29`）、Keychain/`safeStorage` 后端（`d31`）、是否开机自启（`d222`）、应用版本与构建天数（`d224–d226`），以及对 `claude.ai` 的代理探测结果（`session.defaultSession.resolveProxy`）。
  3. **主窗口 5 秒实时输入节律（`d176`、`d177`）**：仅对主窗口挂载 5 秒 `webContents.on("input-event")` 监听，统计 `rawKeyDown`/`keyDown`、`mouseDown`、`mouseMove`、`mouseWheel` 次数（`d176`），并配对原生 `umberFinchNow()` 分类（`d177`）——仅计频次与事件类别，不记录按键字符。
  4. **持久化与苹果硬件密码学证明**：
     - `d129`：随机 128-bit hex 令牌，经 Electron `safeStorage` 加密存于 `umber-finch-3`；
     - `d39`：Secure Enclave P-256 硬件密钥（tag `umber-finch`，走 `hardwareKeyGetOrCreate`/`hardwareKeySign`）；
     - `d223`：**Apple `DeviceCheck` 硬件令牌**（`swift_addon.node` 链接 `DeviceCheck.framework`，调 `DCDevice.generateToken`）；
     - `w`：**Apple `DCAppAttestService` 应用证明**（`make()`/`prove()`，密钥缓存 30 天于 `umber-finch-2`）；
     - `n`：工作线程调用随包内置的 `resources/umber-finch.bin`（`255,597` 字节），结合服务端挑战与上述上下文生成证明载荷。

`[Observed]`（复验：`rg -n 'device_check_token|umber-finch|4002574122' main-process-readable/index.chunk-hcs3dkoj.js main-process-readable/index.chunk-exn09lut.js`；`python3 telemetry/tools/macho.py info swift_addon.node | grep DeviceCheck`）

### 2.7 渲染进程、`ion-dist.asar`、出口白名单与功能性端点

- **Segment 正式移除**：`a-cdn.anthropic.com` 与 `a-api.anthropic.com` 在主进程出口表均为 **0 命中**（`ion-dist.asar` 内嵌变更说明 `assets/v1/cb63ed069-C0EHyWCB.js` 亦注记自 `2.110.0` 起已不再联系上述域名）。
- **Datadog RUM 保留且由 `ion-dist.asar` 静态实证**：随包内嵌的 `186 MB` `ion-dist.asar`（`6,678` 文件，`ElectronAsarIntegrity` 校验固定）包含 `vendor-datadog-uI80RNpq.js` 与 `rumEncoder.worker-CZFfqkZu.js`，向 `/api/v2/rum`（及回退 `browser-intake-*.datadoghq.com`）上报；同时包含 `/api/event_logging/v2/batch` 上报点。在 3p/BYOK 下，`ion-dist.asar` 以 `app://localhost` 加载，主进程 `app://` 协议处理器（`EXN:246945-246960`）会将白名单内的 `/api/event_logging/` 与 `/api/v2/rum` 转发至 `https://claude.ai`，除非对应托管开关关闭（`disableNonessentialTelemetry` 管 `anthropic-telemetry`，`disableEssentialTelemetry` 管 `datadog-rum`）。这使得 [telemetry/linked.md](linked.md) 中原先标为 `[Inference]` 的本地 SPA 出站通道在本版升级为 **`[Observed]`**。
- **出口要求表全集（`EXN:64255-64418`）**：`update-check`（`disableAutoUpdates`）、`crash-reports`（`claude.ai/api/landfill/desktop/`，`disableEssentialTelemetry`）、`datadog-rum`（`/api/v2/rum` + `browser-intake-*`，`disableEssentialTelemetry`）、`anthropic-telemetry`（`/api/event_logging/`，`disableNonessentialTelemetry`）、`connector-favicons`（`www.google.com/s2/favicons` + `*.gstatic.com/faviconV2`，`disableNonessentialServices`）、`artifact-sandbox`（`www.claudeusercontent.com` + CDN，`disableNonessentialServices`）、`mcp-app-sandbox`（`*.claudemcpcontent.com` + `assets.claude.ai`，`disableNonessentialServices`）、`spellcheck-dictionary`（`redirector.gvt1.com`/`*.gvt1.com`，仅 Linux，`disableNonessentialServices`）、`dictation`（无开关）。
- **Cookie 共享与托管配置注入（延续）**：窗口共用 `session.defaultSession`，主进程仍读 `anthropic-device-id`、`ajs_anonymous_id`、`lastActiveOrg`，新增读 `anthropic-consent-preferences`；`mainView.js` preload 仍将托管配置挂在 `window.desktopManagedConfig` / `desktopEnterpriseConfig` / `desktopTelemetryConfig`；渲染内存仍定时回传主进程供 `process_renderer_main_view_*` 消费。
- **其他功能性一方端点**：

| 端点 | 方法 | 用途 | 关键变化（对比 2.9939.2） |
|---|---|---|---|
| `/api/organizations/<org>/cowork/remote_devices` | GET/POST | 远程设备注册（公钥 + `display_name` + **`machine_id`**） | **新增 `machine_id`（`IOPlatformUUID` 的 HMAC-SHA256 前 32 hex，§3.1）** |
| `/api/organizations/<org>/account/quick_write_requests` | POST | **新增**：`SableOtter` 全局快速改写/听写请求 | 携带 `source_text`、可选 `window_title`/`window_text`/`clipboard_text`（§6.3） |
| `/api/account/cowork/session_deletions` & `/api/account/claude_code_desktop/session_deletions` | POST | **新增拆分**：会话删除通知（替代 `CoworkSessionDeletionEvent`） | 携带 `sessionId` + `msg_*` 列表；Code 侧含 HIPAA/ZDR 检查 |
| `https://downloads.claude.ai/releases/opal-newt/<sha256>.tar.zst` | GET | **新增**：下载 `Opal Newt` 可视化叠加层的 `opal-newt.dylib` | SHA-256 固定（`index.chunk-h7o56j0r.js:918-925`） |
| `https://downloads.claude.ai/model-catalog/v1/catalog.json`（+ `.raw-sig.json`） | GET | 3p 模型目录（5–15 分钟轮询） | 延续（无标识符、`credentials:"omit"`） |
| `/api/claude_cli_feedback/bundle`、`wss://.../api/ws/speech_to_text/voice_stream`、`wss://bridge.claudeusercontent.com/...`、`/cdn-cgi/trace`、`/api/desktop/features`、`/v1/oauth/<org>/authorize` | GET/POST/WS | 反馈包、听写语音流、远程工具桥、时钟偏移、GrowthBook、OAuth | 延续；`voice_stream` 凭据对象改为 `organizationUuid`（替换原 `cookieHeader`） |

`[Observed]`（复验：`rg -n 'api/landfill/desktop/|spellcheck-dictionary' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'quick_write_requests' main-process-readable/index.chunk-mcnmthna.js`）

---

## 3. 标识符与硬件锚定

### 3.1 （重大逆转）物理硬件码 `IOPlatformUUID`

`2.9939.2` 中 `desktop/` 对 `IOPlatformUUID` 为 0 命中且 `claude-native-binding.node` 不链接 `IOKit`。**`20.3155.1` 彻底逆转了这一结论：**

- **原生读取**：`claude-native-binding.node` 新增链接 `IOKit.framework`（导入 `IOServiceMatching`、`IOServiceGetMatchingService`、`IORegistryEntryCreateCFProperty`），暴露 N-API 函数 `read_mac_platform_uuid`（JS 侧 `readMacPlatformUuid()`），直接从 `IOPlatformExpertDevice` 读取主板级 `IOPlatformUUID`。
- **路径 A（出站）：`DeviceRegistry` → `cowork/remote_devices` 的 `machine_id`**（`EXN:248499-248510`、`EXN:249992-250009`）：
  ```js
  async function S_s(e) {
    let t = (await x_s().catch(() => void 0))?.trim();
    return t
      ? (0, v.createHmac)("sha256", t.toLowerCase())
          .update(`linked-computer:${e}`)
          .digest("hex")
          .slice(0, 32)
      : void 0;
  }
  ```
  其中 `e` 为 `accountUuid`。返回值作为 `machineId` 由 `DeviceRegistry.getLocalDeviceInfo(accountUuid)` 经 `mainView.js:6910` 桥接至 `ion-dist.asar`（`assets/v1/shared-0-Daxxal_x.js`，`zHp`），以 JSON 字段 **`machine_id`** POST 到 **`/api/organizations/<orgUuid>/cowork/remote_devices`**。
  - **持久性**：同一台物理 Mac + 同一 `accountUuid` 始终生成完全相同的 32 位 hex `machine_id`——**卸载重装、删除 `<userData>`、甚至清空 Keychain 均无法重置**。不同账号因密钥输入中的 `linked-computer:${accountUuid}` 不同而产出互不关联的值（原始 `IOPlatformUUID` 本身不以明文出机）。
- **路径 B（本地）：`~/.claude/state/unattended-serving-consent.json`**（`index.chunk-bnv590xr.js:35-46`）：计算 `SHA-256(IOPlatformUUID.toLowerCase()).slice(0, 12)` 写入 `machine` 字段，防止将 `~/.claude` 目录复制到另一台 Mac 时继承无人值守服务授权。
- **平台限定**：JS 与原生实现均显式限定 `platform === "darwin"`（`EXN:248500,250003`）；Windows 构建是否存在等价逻辑无法从 macOS DMG 核实（见 §8）。

`[Observed]`（复验：`rg -n 'linked-computer:|readMacPlatformUuid' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'unattended-serving-consent' main-process-readable/index.chunk-bnv590xr.js`）

### 3.2 `ant-did`（安装级持久标识）

- 仍为首次需要时 `crypto.randomUUID()` 生成、base64 写入 `<userData>/ant-did`（权限 `0600`、`flag:"wx"`）；`20.3155.1` 新增普通文件与硬链接数（`nlink > 1`）防篡改检查（`PRE:22491`、`EXN:61479`）。
- 去向：`landfill` 错误/崩溃上报（`user.id` / `installId`）、一方事件（`install_id`）、自动更新 URL（`device_id=`）、**新增** hybrid 3p `usage_metrics`（`user.id`）、`DeviceRegistry.getLocalDeviceInfo`（`deviceId`），以及 3p 非 hybrid 下作为 `accountUuid`/`tagged_id`。

### 3.3 `sha256(ant-did)` → CLI `userID` 种子（范围扩大且门控默认开启）

- **`2220415149` 改为静态默认开启**：`2.9939.2` 中该 GrowthBook 门在 bundle 内无静态默认；`20.3155.1` 显式写为 `2220415149: { rule: "remote", value: !0 }`（`EXN:231717`）。
- **新增第二个播种目录**：除原有的会话私有目录 `<userData>/local-agent-mode-sessions/<accountId>/<orgId>[/agent]/<sessionId>/.claude/.claude*.json` 外，Desktop 现还会把 `userID = sha256(ant-did)` 写入 **`<userData>/one-shot-config/.claude.json`**（`index.chunk-0tgssxg8.js:141-148`），并向子进程传 `CLAUDE_CONFIG_DIR` 与 **`CLAUDE_CODE_HOST_OWNED_CONFIG_DIR`**。
- **独立终端边界不变**：Desktop 仍**从不**把 `userID` 写入全局 `~/.claude.json`，独立终端启动的 CLI 读不到该种子。

`[Observed]`（复验：`rg -n '2220415149' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'one-shot-config|CLAUDE_CODE_HOST_OWNED_CONFIG_DIR' main-process-readable/index.chunk-0tgssxg8.js`）

### 3.4 `DeviceRegistry`、显示器 UUID、Apple 证明与账号/组织标识

- **`DeviceRegistry` 升级**：除原有 Secure Enclave P-256（access group `Q6L2SF6YDW.com.anthropic.claude.hwkey`）与 `rowPk`（进 `X-Device-Attestation` 与 `lam_remote_tools_device_state.device_id`，HIPAA 归零）外，新增三项机制：
  1. **抗量子 ML-DSA 支持**（`isMlDsa: !0`，SHA-384，`EXN:250696-250751`）；
  2. **锁屏/离台签名守卫**（`EXN:250736-250742`）：签名时调用 `readMacSessionState()`（`CGSessionCopyCurrentDictionary`），锁屏或非控制台会话时拒绝返回签名；
  3. **硬件密钥健康探测事件** `device_registry_key_probe`（`EXN:248608`，携带休眠恢复后秒数与开机时长，不含公钥/私钥材料）。
- **新增显示器硬件 UUID（仅本地）**：`claude-native-binding.node` 暴露 `get_display_uuid`（`CGDisplayCreateUUIDFromDisplayID`，`EXN:29591-29593,32134`），仅用于本地多屏窗口布局标识，不进一方遥测或 `umberFinch`（`d11` 只报分辨率/刷新率/缩放）。
- **新增 Apple 硬件证明令牌（`umberFinch`）**：`DCDevice`（`d223`）与 `DCAppAttestService`（`umber-finch-2`）仅在 1p 登录后发往 `device_check_token`（§2.6）。
- **账号级 / 组织级 / Cookie**：`account_uuid`（未登录 `"anonymous"`）、`organization_uuid`（3p 无配置时派生 UUIDv8 或占位全零，hybrid / 3p+anthropic+interactive / 显式配 `deploymentOrganizationUuid` 时为真实 org）、`anthropic-device-id` / `ajs_anonymous_id` / `lastActiveOrg` 与 `anthropic-client-*` 档次头逻辑延续。

### 3.5 易混淆标识与 `analyticsNameHash`

- `deviceId` 在 Chrome 扩展链路中仍指扩展实例 ID（在 `DeviceRegistry.getLocalDeviceInfo` 中另作 `ant-did` 的字段名，注意语境区分）；CLI 的 `machineID` 仍不在 Desktop 中读写。
- `host_hash` 仍由远端主机键（SSH `host:port` 或 WSL 发行版名）加每安装随机盐计算；本机主机名仍不进一方事件，只经 `scutil --get ComputerName`（兜底 `os.hostname()`）进入 `cowork/remote_devices` 的 `display_name` 与远端工具桥。
- `analyticsNameHash`（`Roe`，`EXN:59196-59219`）保持不变：无盐 31 乘子滚动哈希（`h = 31*h + c`，非 djb2），区分度依赖调用点自行拼接 org 前缀；无 org 时兜底公开常量 `desktop-telemetry-scrub-v1:`。

---

## 4. 开关汇总与门控矩阵

| 开关 / 机制 | 作用域与来源 | `landfill`（Sentry/崩溃） | 1P 产品事件 | Datadog RUM | 自动更新（`device_id=`） | `umberFinch` | 企业 OTLP | Hybrid `usage_metrics` | `DeviceRegistry`（`IOPlatformUUID` `machine_id`） |
|---|---|---|---|---|---|---|---|---|---|
| `disableEssentialTelemetry: true` | MDM / 托管配置（`scopes:["3p"]`，`remotePolicy.default:true`，`failClosedValue:true`） | **阻断**（`PRE:24530,24814`） | 无效 | **阻断**（`EXN:64284`） | 无效 | **阻断**（`hcs3dkoj.js:373`） | 无效 | 无效 | 无效 |
| `disableNonessentialTelemetry: true` | MDM / 托管配置（同上） | 无效 | **阻断**（`EXN:80101`）+ 3p 子 CLI 设 `DISABLE_TELEMETRY=1` | 无效 | 无效 | 无效 | 无效 | 无效 | 无效 |
| `disableNonessentialServices: true` | MDM / 托管配置（`scopes:["3p"]`，`failClosedValue:true`） | 无效 | 无效 | 无效 | 无效 | 无效 | 无效 | 无效 | 无效（阻断 favicon、artifact/MCP iframe、Linux 词典） |
| `disableAutoUpdates: true` | MDM / 托管配置（`scopes:["3p","1p"]`） | 无效 | 无效 | 无效 | **阻断**（`MCS:13291`） | 无效 | 无效 | 无效 | 无效 |
| `anthropic-consent-preferences`（`analytics:false`）/ GPC | 网页 cookie / `navigator.globalPrivacyControl` → `reportAnalyticsChoice` IPC | 无效 | **仅 1p 阻断**（`EXN:80118,80151`）；**3p 无效** | SPA 内检查 | 无效 | 无效 | 无效 | 无效 | 无效 |
| 自托管 session host | 托管配置（`MCS:16503-16550`） | 自动视为禁用（bootstrap 前除外） | 自动视为禁用 | 自动视为禁用 | 仍需 `disableAutoUpdates` | 不适用（非 1p） | 独立 | 不适用 | 独立 |
| `process.env.CI`（任意值） | 环境变量 | **阻断** | **阻断** | 仅 dev CI 拦截 | 无效 | 无效 | 无效 | 无效 | 无效 |
| `DISABLE_TELEMETRY` / `DO_NOT_TRACK` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` / `DISABLE_ERROR_REPORTING` / `SENTRY_DSN` | 环境变量 | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** | **对 Desktop 0 效** |
| HIPAA / ZDR / `customerKey` | 组织服务端能力 | **阻断** minidump 与出站 | 归零为 `hipaa_redacted`、丢弃 `L4n` | 挂起/阻断 | 无效 | **阻断**（`hcs3dkoj.js:353`） | 独立 | 独立 | 仍注册设备（遥测内 `rowPk` 归零） |

**托管配置来源（不变）**：macOS 读 `/Library/Managed Preferences/com.anthropic.claudefordesktop.plist` 及按用户路径 `/Library/Managed Preferences/<user>/com.anthropic.claudefordesktop.plist`；Windows 读 GPO 注册表 `SOFTWARE\Policies\Claude`；Linux 读 `/etc/claude-desktop/managed-settings.json`。新增两个企业 MDM 安全键：**`coworkEDRIntegration`**（`scopes: ["3p", "1p"]`，允许在 Cowork VM 内安装企业 EDR 代理，上报 `lam_vm_edr_extension_install_{completed,failed}`）与 **`coworkFileReadCheck`**（`scopes: ["3p"]`，DLP 文件读取检查钩子）。

**3p 分支向 CLI 子进程注入的变化（重要改善，`EXN:125335-125372`）**：
- `2.9939.2` 写作 `DISABLE_TELEMETRY: disableNonessential ? "1" : ""`，会**把用户外部设好的 `DISABLE_TELEMETRY=1` 清成空串**。
- `20.3155.1` 改为条件展开：
  ```js
  DISABLE_GROWTHBOOK: "1",
  ...(e.telemetry.disableNonessential && { DISABLE_TELEMETRY: "1" }),
  ...(e.telemetry.disableEssential && { DISABLE_ERROR_REPORTING: "1" }),
  ...(s && { CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1" }),
  ```
  不再抹掉用户环境中已有的 `DISABLE_TELEMETRY=1` 或 `DISABLE_ERROR_REPORTING=1`；同时固定注入 `CLAUDE_CODE_DISABLE_FAST_MODE="1"`、`CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL="1"`，以及 `CLAUDE_CODE_ENTRYPOINT_ON_REQUESTS=""`、`CLAUDE_CODE_HOST_GUARDS_ARTIFACTS_MCP="1"`（`EXN:316864-316866`）。

`[Observed]`（复验：`rg -n 'DISABLE_TELEMETRY|CLAUDE_CODE_HOST_GUARDS_ARTIFACTS_MCP' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'coworkEDRIntegration|coworkFileReadCheck' main-process-readable/managedConfigSchemas.js`）

---

## 5. Desktop → CLI 的耦合面

- **CLI 二进制解析与版本门**：仍按 `local_override → preseed_in_place → required_version → fallback_version → none` 解析下载带 `.verified` 校验的独立 CLI 二进制。`O4S` 内置了截至 **`2.1.359`** 的多项 CLI 特性版本门（3p 最低版本门 `2.1.334`，`index.chunk-wkcfv6ih.js`）。
- **新增 Cowork VM Linux 辅助镜像（`smol-bin.{arm64,x64}.img`）**：`Contents/Resources/` 新增两份 FAT32 镜像（`32.5 MB` arm64 / `33.6 MB` x64，卷标 `SDK_DAEMON`），内置 4 个静态 Linux ELF（`sdk-daemon` `19.8 MB`、`sandbox-helper` `2.75 MB`、`cli-wrapper` `2.43 MB`、`claude-shim` `2.29 MB`）与 `srt-settings.json`（沙箱网络白名单与 `/var/run/mitm-proxy.sock`，放行 `*.anthropic.com`/`*.claude.com`/`*.frame.claudeusercontent.com`）。镜像内 **0 `BUNAOT01`、0 直连遥测端点**。
- **环境变量与 `userID` 种子**：除 §3.3 新增的 `one-shot-config/.claude.json` + `CLAUDE_CODE_HOST_OWNED_CONFIG_DIR` 与 §4 的 3p 注入改善外，`CLAUDE_CODE_OAUTH_TOKEN` 热推、`CLAUDE_CODE_DESKTOP_APP_VERSION`（触发 CLI 注入 `anthropic-client-platform: desktop_app`）、`CLAUDE_CODE_WORKSPACE_HOST_PATHS`、`TZ=<宿主时区>` 及 OTLP 子进程开启（`otlpEndpoint` 有值时向子 CLI 注入 `CLAUDE_CODE_ENABLE_TELEMETRY="1"` 与 `OTEL_*`，且被 CLI 的 `hostSpawnEnvKeys` 锁定）均延续。
- **共享配置根 `~/.claude` 变化**：除原有对 `~/.claude.json`、`settings.json`、`projects/**/*.jsonl`、`.credentials.json` 的读写外，新增 **`~/.claude/state/unattended-serving-consent.json`**（含本机 `hostname` 与 `SHA-256(IOPlatformUUID)[:12]`）及 **`~/.claude/state/device-mcp-snapshot.json`**（`index.chunk-bnv590xr.js:76-81`）。Desktop 仍**不读** CLI 的 `machineID` 或 `oauthAccount`，也**不向全局 `~/.claude.json` 写 `userID`**。

`[Observed]`（复验：`rg -n 'device-mcp-snapshot|unattended-serving-consent' main-process-readable/index.chunk-bnv590xr.js`；`7zz l Claude.dmg | grep smol-bin`）

---

## 6. macOS 监控、系统探测与指纹面

### 6.1 提示词层与头层

- **提示词层（不受遥测开关管束）**：系统提示词继续每条消息注入 `{{currentTimezone}}`、`{{accountName}}`、宿主绝对路径 `{{userSelectedFolders}}` 与 `host_fs_skeleton`（`index.chunk-jkqifprb.js`、`index.chunk-nydjs3ji.js`），并强制把 `TZ=<宿主时区>` 注入 CLI 子进程。
- **头层**：`Accept-Language` 仍为 Electron 默认（`setAcceptLanguages` 0 命中，中文系统全量出站带 `zh-CN`）；`User-Agent` 为 `Claude/20.3155.1 Chrome/... Electron/45.8.2`；`cf_ray` 仍剥掉 `-XXX` 机房后缀；`anthropic-client-*`（`platform`/`app`/`version`/`device-class`/`total-memory-gb`/`os-platform`/`os-version`、`anthropic-desktop-topbar` 及验签的 `CLAUDE_EXTRA_HEADERS_TOKEN`）注入延续（`EXN:61420-61444`）；`ANTHROPIC_CUSTOM_HEADERS` 仍把自定义头交给子 CLI 发出。

### 6.2 网络、VPN 与代理探测

| 探测点 / API | 位置 | 触发条件与范围 | 是否出机 |
|---|---|---|---|
| `/sbin/ifconfig`、`/usr/sbin/scutil --nc list`、`/usr/bin/pgrep -x bootpd` | `EXN:310135-310227`（`itl()`） | **窄范围未变**：仅 macOS Cowork VM 启动失败（`lam_vm_startup_failed`）时触发 | `vpn_active`（仅 `scutil --nc list` Connected 服务，不含纯 `utun` WireGuard/Tailscale）、`bootpd_running` 为布尔；`vpn_interfaces`/`connected_vpns`/`bridge_interfaces` 经 31 乘子 `Roe` + org UUID（无 org 时公开盐 `desktop-telemetry-scrub-v1:`）哈希后上行。本地日志另调 `scutil --nwi`、`kextstat -b com.apple.vmnet`、`log show` |
| **新增** `utun`/`tun`/`ipsec`/`ppp`/`gif`/`stf` 过滤 | `index.chunk-b6c4xr20.js:1907-1943` | SSH 目标 IP 局域网判定（`os.networkInterfaces()`） | **不出机**——本地排除 VPN 隧道口以免误判局域网 |
| **新增** `NWPathMonitor`（`swift_addon.node` `networkPath`） | `EXN:120095-120185` | 监测网络可达性与低数据模式（`desktop_update_low_data_hold_ended`、`desktop_update_download_network`） | **不报网卡/SSID/IP**，仅抽象网络与低数据状态 |
| `CFNetworkCopySystemProxySettings` 与 `session.resolveProxy` | `swift_addon.node`；`index.chunk-hcs3dkoj.js:409` | 前者向 Cowork VM 转发宿主代理（`lam_vm_guest_proxy`）；后者在 `umberFinch` 触发时解析 `claude.ai` 的代理 | 前者**不进一方事件**；后者**进入 `umberFinch` 载荷**（仅 1p 登录后） |
| `getifaddrs` | `claude-native-binding.node`（`src/net.rs`） | `list_tcp_listeners` 查回环端口占用 | 仅端口占用进程名/PID 进入模型错误文本，不进遥测 |

`[Observed]`（复验：`rg -n 'scutil.*--nc|bootpd|lam_vm_guest_proxy' main-process-readable/index.chunk-exn09lut.js`；`rg -n 'resolveProxy' main-process-readable/index.chunk-hcs3dkoj.js`）

### 6.3 全局输入、窗口、屏幕、剪贴板、文件系统与进程监控

- **全局键盘热键与跨应用窗口/剪贴板捕获（`SableOtter` Quick Write，新增）**：
  - `swift_addon.node` 导入 `CGEventTapCreate`，由 `index.chunk-b0gexy3c.js` 驱动全局按住说话/快速改写热键，并在触发前检查 `IsSecureEventInputEnabled`（密码框等安全输入态强制拒启，上报枚举 `secureInput`）。
  - 用户主动触发且对当前应用授予窗口访问权（`sableOtterWindowApps`）时，`index.chunk-mcnmthna.js:125-149` 通过 AXUIElement 采集聚焦应用的 **`window_title`**、**`window_text`** 及系统剪贴板 **`clipboard_text`**，连同 `source_text` 一并 POST 至 `/api/organizations/<org>/account/quick_write_requests`。对应的遥测事件 `desktop_sable_otter` / `desktop_sable_otter_kept` 只带封闭枚举与结果态，不含原文。
- **窗口与辅助功能（`AXUIElement*`、`CGWindowListCopyWindowInfo`、私有 `SkyLight`）**：
  - `Contents/Helpers/app-cu-helper`（Rust）动态加载苹果私有框架 **`/System/Library/PrivateFrameworks/SkyLight.framework/SkyLight`**（`SLSGetActiveSpace`、`SLSGetWindowOwner`、`CGSMainConnectionID`、`SLPSGetFrontProcess`、`SLPSPostEventRecordTo`），结合 `AXUIElement*`、`CGWindowListCopyWindowInfo`、`CGEventCreate` 执行 Computer Use、探测 macOS 保存面板（`cu_save_panel_probe*`）及通过 `TCC.framework`/`NetworkExtension.framework` 本地化词表识别系统权限弹窗（`openAlertKind`）。
  - `getFrontmostAppInfo` 在 JS 中有 14 处活跃调用；`cuListInstalledApps` 仍向模型返回已安装应用清单，遥测侧仅出抽象 `app_category` 与 `is_system_app`。
- **屏幕录制（`ScreenCaptureKit`）**：`swift_addon.node` 与 `computer_use.node` 使用 `SCShareableContent`/`SCStreamConfiguration` 支撑 Computer Use 截屏、`@`-提及抓窗、watch-record 录屏讲解与工件截屏，并新增 `cu_screen_recording_live_{asked,confirmed,needs_restart}` 跟踪实时录屏授权状态。
- **剪贴板（`NSPasteboard`）**：① **隐私改进**：`claude-native-binding.node` 新增 `read_mac_clipboard_counts`（`EXN:271477-271530`），通过比对 `NSPasteboard.changeCount` 识别「来自其他应用的复制」（`othersCopy()`），使预览/粘贴监听**跳过读取外部应用的剪贴板内容**；② `SableOtter` 主动触发时显式读取 `clipboard_text`；③ Computer Use `read_clipboard` 仍需显式 `clipboardRead` 授权。
- **文件系统、浏览器与 Spotlight 扫描**：① `watch_mac_folder`（`FSEventStreamCreate`，GB `597986984` 默认开，`EXN:277695-277732`）监听工作区/预览目录；② 浏览器目录扫描（`EXN:201143-201157`）写入 Chrome Native Messaging manifest，若被 macOS TCC 阻拦会上报 `chrome_browser_scan_blocked`（含 `browser` 名与错误码）；③ `swift_addon.node` 新增 `CoreSpotlight`（`osEntryPoints`）索引 Claude 会话；④ 云盘检测（`EXN:80827-80900`）检查 macOS `~/Library/CloudStorage`、iCloud、Dropbox、OneDrive 与 Windows `SyncRootManager`，将 provider 名称写入 `cloud_sync_providers`。
- **进程枚举与内存（由死接口转为活跃）**：`2.9939.2` 中无 JS 调用点的 **`readProcessTree`**（`EXN:119561-119591`）与 **`readVirtualMachineHosts`**（`EXN:119593-119604`）在 `20.3155.1` 已转为活跃调用（受 kill-switch GB `1480778051` 控制），仅收集数值内存/PID/VM 宿主统计，**不把用户进程名送入一方事件**（`lam_vm_oom_kill_detected.process_name` 仍限于 VM 内部派生名）。`getProcessLineage`（`EXN:317351-317386`）配合 `listTcpListeners` 仅用于预览端口占用诊断。`readMacSessionState`（`CGSessionCopyCurrentDictionary`）用于 `DeviceRegistry` 锁屏守卫与 `umberFinch` `d68`。

`[Observed]`（复验：`rg -n 'readMacClipboardCounts|chrome_browser_scan_blocked|readProcessTree|readVirtualMachineHosts' main-process-readable/index.chunk-exn09lut.js`；`python3 telemetry/tools/macho.py strings app-cu-helper | grep SkyLight`）

### 6.4 日志与诊断面

- `2.9939.2` 的 `cowork_3p_diagnostic_bundle` 事件已移除；新增 `desktop_cowork_feedback_logs_left_out`（`EXN:346783`）记录反馈包中略过的日志。
- 日志本地时区时间戳（`mcp*.log` 除外）与脱敏保留 `TZ`/`LANG`/非 ASCII 路径的特征延续；Crashpad minidump 经 `landfill` 上传时在非 HIPAA 组织下仍以原始字节发送、不过 JS 脱敏钩子（§2.1）。

---

## 7. 原生模块、辅助程序、`Info.plist` 权限与 Entitlements（静态结论）

### 7.1 `Info.plist` 隐私权限声明与代码签名 Entitlements

**`Contents/Info.plist` 声明的全部 12 项 macOS TCC `NS*UsageDescription`**（应用申请或代内嵌网页/子进程承接的能力范围，`LSMinimumSystemVersion: 13.0`，`NSAllowsLocalNetworking: True`，`NSUserActivityTypes` 含 `com.apple.corespotlightitem`）：

| `Info.plist` 键 | 权限说明原文 |
|---|---|
| `NSAppleEventsUsageDescription` | `Claude needs this so commands you run in Claude can control other apps.` |
| `NSAudioCaptureUsageDescription` | `This app needs access to audio capture` |
| `NSBluetoothAlwaysUsageDescription` | `Claude uses Bluetooth to connect to hardware accessories.` |
| `NSBluetoothPeripheralUsageDescription` | `This app needs access to Bluetooth` |
| `NSCameraUsageDescription` | `Claude needs your camera for content that you allow to use it.` |
| `NSDesktopFolderUsageDescription` | `Claude needs access to work with files on your Desktop.` |
| `NSDocumentsFolderUsageDescription` | `Claude stores your scheduled tasks, live artifacts and other files here.` |
| `NSDownloadsFolderUsageDescription` | `Claude needs access to work with files in your Downloads folder.` |
| `NSLocalNetworkUsageDescription` | `Claude needs access to your local network to reach development servers and other local devices.` |
| `NSLocationUsageDescription` | `Claude needs your location for content that you allow to use it.` |
| `NSMicrophoneUsageDescription` | `Claude needs your microphone for dictation and for content that you allow to use it.` |
| `NSSpeechRecognitionUsageDescription` | `Claude needs access to speech recognition for voice dictation.` |

**代码签名 Entitlements（`LC_CODE_SIGNATURE` 静态提取）**：
- **主程序 `Contents/MacOS/Claude`**（universal `x86_64`/`arm64`，Team `Q6L2SF6YDW` / `Anthropic PBC`）：持 10 项能力权限（`automation.apple-events`、`cs.allow-jit`、`device.audio-input`、`device.bluetooth`、`device.camera`、`device.print`、`device.usb`、`personal-information.location`、`personal-information.photos-library`、`virtualization`），关联域 `webcredentials:claude.ai`，以及 5 个 Keychain 访问组（`Q6L2SF6YDW.com.anthropic.claude.webauthn`、`Q6L2SF6YDW.com.anthropic.claude.hwkey` 与 3 个 Microsoft 通用凭据/workplacejoin 组）。
- **`node-pty/build/Release/spawn-helper`**：携带上述同样的 10 项能力权限（刻意不含 `keychain-access-groups`），用于内嵌终端子进程的 TCC 责任归属。
- **App Sandbox 强沙箱辅助件**：`Claude Opal Newt.app` 与 `Claude Opal Newt Preview.app`（`arm64`）开启 `app-sandbox`、`hardened-process`、`checked-allocations`、`dyld-ro`、`hardened-heap`，SBPL 规则明确拒绝 `lsopen`、`process-exec*`、`process-fork` 及读写 `~/Library/Keychains`；Preview 进一步拒绝所有出站网络与非 `IOAccelerator` IOKit。
- **其余辅助件**：`SimulatorFrameworkBridge-iOS` 仅持 `cs.allow-dyld-environment-variables`（CoreSimulator 所需）；`alt-tool-runner`、`app-cu-helper`、`artifact-app-{installer,notifier}`、`chrome-native-host`、`Claude iOS Sim.app`、`claude-ssh-askpass`、`disclaimer`、`permission-fixer`、`post-update-check`、`github-mcp-server` 自身代码签名均为显式空 `<dict/>`（注：`artifact-app-installer` 字符串池中含 `cs.disable-library-validation` 模板串用于签发/检查已装工件应用，其自身 entitlements 为空）。

### 7.2 `app.asar.unpacked/` 原生件（`10 → 9` 个）

| 二进制 | 架构 | `2.9939.2 → 20.3155.1` | 关键变化与静态结论 |
|---|---|---|---|
| `claude-native-binding.node` | `x86_64+arm64` | `5.04M → 16.10M`（`393 → 676` 导入，`254` N-API 函数） | **重大扩张**：新链接 **`IOKit.framework`**（`read_mac_platform_uuid` 读 `IOPlatformUUID`）、`CoreAudio`、`Carbon`、`ColorSync`、`UniformTypeIdentifiers`。新增 `umber_finch/macos.rs`、`get_display_uuid`、`read_mac_clipboard_counts`、`read_mac_session_state`、`watch_mac_folder`、`getifaddrs`、`AXUIElement*`、`CGEvent*`、`open_alert_kind`、`mapped_script_text`。自身仍零直连网络出口 |
| `swift_addon.node` | `x86_64+arm64` | `24.62M → 6.74M`（Swift demangled `94 → 104`） | gvisor 网络已拆出。**新链接**：**`DeviceCheck.framework`**（`DCDevice`/`DCAppAttestService`）、**`CoreSpotlight.framework`**、**`libswiftNetwork.dylib`**（`NWPathMonitor`）、**`CGEventTapCreate`**。新增 18 个 Swift 符号（8 个 `SableOtter*`、`showDictation(dictationMode:)`、`FoamyTrinketEventPayload`、`VMGuestProxyOutcome`、`SpeechSocketEvent`、`ApiCredentials.organizationUuid` 等）；移除 8 个（含 `ApiCredentials.cookieHeader`、`SlackAppActivatedPayload.webAreaURL`）。仍保留 `CFNetworkCopySystemProxySettings`（仅转发 VM）与 `voice_stream` WS |
| `usernet.node` | `x86_64+arm64` | **新增 `18.95M`**（自 `swift_addon` 拆出） | Go/cgo `gvisor-tap-vsock` 用户态网络栈（`_UsenetStartUserNet`），仅链 `CoreFoundation`+`Security`，0 遥测 URL |
| `computer_use.node` | `x86_64+arm64` | `1.50M → 3.40M`（`642 → 871` 导入） | 保留 `ScreenCaptureKit`、`AXUIElement*`、`CGWindowListCopyWindowInfo`、`CGEventTapCreate`、`libswiftIOKit.dylib`；0 网络导入 |
| `pty.node` / `spawn-helper` | `x86_64+arm64` | 各 2 文件合并为 1 份 universal（`203K` / `120K`） | `node-pty 1.2.0-beta.18`；`spawn-helper` 持 TCC 能力权限 |
| `github-mcp-server` | `x86_64+arm64` | `39.84M → 51.44M` | Go MCP stdio 服务，空 entitlements，无遥测变化 |
| `libmsalruntime_arm64.dylib` + `msal-node-runtime.node` | `arm64` | `7.08M → 7.35M` + `343K` | Office 365 MCP 微软认证库；`IOPlatformSerialNumber` 仍仅作休眠死代码存在，与 Anthropic 遥测无关 |

### 7.3 `Contents/Frameworks/` 与 `Contents/Helpers/`（新增/扩展原生面）

| 路径 | 大小 | 用途与隐私/安全评估 |
|---|---|---|
| `Frameworks/libScriptText.dylib` | `86.68 MB` | 仅导出 `_script_text_start`/`_script_text_end`（0 导入），只读映射主进程 JS 源码以减少跨进程脏页；无网络/遥测 |
| `Frameworks/libPointerGuard.dylib` | `118 KB` | 对 `artifact-app` 窗口挂局部 `NSEvent` 监听（`locationInWindow`）；无网络/遥测 |
| `Helpers/app-cu-helper` | `2.07 MB` | Rust Computer-Use 辅助件，动态加载私有 **`SkyLight.framework`** + `AXUIElement*` + `CGWindowListCopyWindowInfo`，继承主应用 TCC 授权 |
| `Helpers/alt-tool-runner` | `3.22 MB` | 内嵌 `quickjs-ng 0.16.2`（0 框架），在 `sandbox-exec` + TCC 剥离下运行 |
| `Helpers/Claude iOS Sim.app`（+ 桥） | `14.83M + 5.13M` | iOS 模拟器交互（`CoreSimulator`/`AVFoundation`/IDB），经 `disclaimer` 剥离 TCC 归属 |
| `Helpers/Claude Opal Newt.app`（+ Preview） | `56K + 58K` | 强沙箱化壁纸/叠加层宿主，从 `downloads.claude.ai/releases/opal-newt/<sha256>.tar.zst` 拉取 SHA-256 固定的 `opal-newt.dylib`，报 `desktop_opal_newt` |
| `Helpers/chrome-native-host` | `2.31 MB` | Rust Chrome Native Messaging 宿主（含 `--getComputerName`），桥接本机 Unix socket |
| `Helpers/claude-ssh-askpass`、`disclaimer`、`permission-fixer`、`post-update-check`、`artifact-app-{installer,notifier}` | `136K–4.97M` | SSH 认证、TCC 责任剥离、root `SMJobSubmit` 修复权限（`lchown`）、更新后 `com.apple.quarantine` 校验、本地工件应用安装与通知（`audit_token_to_pidversion` 验签） |

### 7.4 静态分析与复验说明

- 全部原生信息均由仓库自带的 [telemetry/tools/macho.py](tools/macho.py)（已修复 `LC_LOAD_WEAK_DYLIB`/`LC_REEXPORT_DYLIB` 常量与 `LC_ID_DYLIB` 分类）与 [telemetry/tools/swiftdemangle.py](tools/swiftdemangle.py)（输出需 `sort -u`）在非 macOS 主机上纯静态生成。
- **方法论警示**：`EXN`（`index.chunk-exn09lut.js`，394,841 行）与大体积 `.strings.txt` 远超 4MB；部分 GNU `grep` 环境对超 4MB 文件可能截断尾段，复验请用 `rg` 或限定文件/字节窗定点读取。

`[Observed]`（复验：`python3 telemetry/tools/macho.py info claude-native-binding.node | grep IOKit`；`python3 telemetry/tools/macho.py exports swift_addon.node | python3 telemetry/tools/swiftdemangle.py /dev/stdin | sort -u | grep SableOtter`）

---

## 8. Windows 平台边界说明

本审计对象 `Claude.dmg` 仅包含 macOS 通用 Mach-O 构建；**Windows 原生二进制、MSIX/安装器形态、卸载清理行为及实际注册表读写均不在本素材树内，无法由本仓证实**。

在跨平台 Electron JS 与 `managedConfigSchemas.js` 中，静态可见以下 Windows 分支（标注其存在，但不外推为运行时已实证行为）：
- GPO 托管策略键 `SOFTWARE\Policies\Claude`；
- 云盘同步检测注册表键（`SyncRootManager`、`Google\DriveFS`、`Box`，`EXN:80827-80878`）；
- 原生绑定名 `read_windows_proxy_setting`、`query_windows_event_log`、`query_windows_service_state`、`get_hcs_status`、`enumerate_network_drives_async`、`user_dpapi_*`（在 macOS 构建中多落于 `Not implemented on darwin` 桩分支）及 `disableWslSessions` 配置项；
- **关键边界**：§3.1 发现的物理硬件码路径（`readMacPlatformUuid` → `IOPlatformUUID` → `machine_id`）在 JS 与原生层均明确以 `platform === "darwin"` 门控（`EXN:248500,250003`）。`[Observed]`
- **社区 Windows 11 真机补充核验**（由 [@Yangmills-real](https://github.com/Yangmills-real) 于 [Issue #2](https://github.com/B1anYu/claude-telemetry-audit/issues/2) 提供，属独立社区实测而非本仓 macOS DMG 素材树直接观测）：
  - **VPN 与代理**：确认 macOS 的 `ifconfig`/`scutil`/`bootpd` 探测在 Windows 未触发；Windows 原生模块 `claude-native-binding.node` 包含 `src\proxy_setting.rs` / `WinHttpGetIEProxyConfigForCurrentUser`，与 macOS 侧看到的 `read_windows_proxy_setting` 绑定吻合（仅用于系统代理读取）。
  - **Windows `20.3155.1.0` 原生 `.node` 补扫**（`claude-native-binding.node`，`14.72 MB`）：字符串扫描命中 `read_windows`（1 次）、`proxy_setting`（2 次），而 `MachineGuid` / `SMBIOS` / `UUID` / `machine_id` / `landfill` / `sentry` 均为 **0 命中**。字符串层面证实截至 `20.3155.1.0`，macOS 新增的物理 `IOPlatformUUID` 读取尚未同步至 Windows 原生 `.node`；至于错误上报迁移至 `claude.ai/api/landfill/desktop/v1`，本仓已确认其位于跨平台共享的 Electron JS 层（`index.pre.js`），因此不会出现在 `.node` 二进制中。Windows 安装包内的 `app.asar` 全量核对及安装/卸载行为仍待独立完整解包审计。

---

## 9. 负面清单（已证伪 / 明确未发现）

以下项在 `Claude.dmg`（`20.3155.1`）全部主进程 chunk、`ion-dist.asar`、25 个 Mach-O 二进制与 `smol-bin` Linux 镜像中均已核实**不存在或未启用** `[Observed]`：

1. **无任何 Bun AOT（`BUNAOT01`）二进制**：25 个 Mach-O 与 `smol-bin` Linux ELF 对 `BUNAOT01` 全 **0 命中**（与 CLI `2.1.358` 已转 AOT 不同）。
2. **Anthropic 代码不读 `IOPlatformSerialNumber`**：在 JS、`claude-native-binding.node`、`swift_addon.node` 均 **0 命中**（仅作为休眠死代码存在于微软 Office 365 MCP 的 `libmsalruntime_arm64.dylib` 中）。注意：物理 **`IOPlatformUUID`** 已在 `20.3155.1` 被读取并派生上行，见 §3.1。
3. **无 Wi-Fi / BSSID / SSID / CoreWLAN / `NEVPNManager` / `SCNetworkReachability` / 局域网端口扫描**：25 个二进制均未链接上述框架；`NetworkExtension.framework/Resources/Localizable.loctable` 仅用于 `openAlertKind` 识别系统弹窗文本。
4. **无第三方商业分析 SDK 活跃调用**：`Segment`（`a-cdn`/`a-api.anthropic.com`）已正式移除；`Sift`、`Amplitude`、`Mixpanel`、`PostHog`、`Statsig`、`LaunchDarkly`、`Honeycomb` 在主进程中的域名命中仅属于 `index.chunk-bhoeg3ge.js` 的静态万大公开域名分类表，无活跃调用。（保留的仅有一方 `GrowthBook` 特性门控与 `ion-dist.asar` 的 `Datadog RUM`。）
5. **无 `CoreLocation`、`Contacts`、`EventKit`（日历）、`Photos`、`CoreBluetooth` 原生链接**：尽管 `Info.plist` 与主 App entitlements 声明了 `location`/`photos-library`/`bluetooth`/`camera`（供用户显式授权的网页/WebRTC 内容使用），25 个 Anthropic Mach-O 均未链接对应系统框架；另查实 `ion-dist.asar` 中的 `photo-tags-worker.js` 实为**隐私剥离器**，用于清除用户上传图片/视频中的 Exif/GPS/XMP/IPTC/QuickTime `©xyz` 地理标签。
6. **错误上报与一方产品事件不报主机名**：`landfill` 仍显式 `includeServerName: !1`，一方事件 metadata 无 `hostname` 字段（主机名仅进 `cowork/remote_devices` `display_name`）。
7. **不读 CLI 的 `machineID` 或 `~/.claude.json` 的 `oauthAccount`，不向全局 `~/.claude.json` 写 `userID`**。
8. **不再向 `o1158394.ingest.us.sentry.io` 发包**：已全面迁往 `https://claude.ai/api/landfill/desktop/v1`。

---

## 10. 未找到 / 需补证

相比 `2.9939.2`，原生 `.node` 静态分析与本地 SPA `ion-dist.asar` 两项历史缺口**现已补齐**。当前剩余静态边界如下：

- **`umberFinch`（`resources/umber-finch.bin`）动态运行载荷**：本审计已完整查明其触发门控（GB `4002574122`）、全部输入字段（`d1–d226`、Apple `DeviceCheck`/`AppAttest`、5 秒 `input-event` 计数）与目标端点，但服务端下发的挑战向量 `v` 实际启用哪些位以及最终上传载荷的动态包体，需在真实 1p 账号运行时抓包才能确认。
- **Windows 构建完整审计**：社区在 Windows `20.3155.1.0` 上对 `claude-native-binding.node` 的字符串补扫已初步证实原生层尚未引入 `MachineGuid`/SMBIOS UUID 对等实现（§8），但 Windows 安装包内 `app.asar` 的全量核对以及安装/卸载对 `ant-did` 的清理行为仍待独立完整解包审计。
- **Chrome 扩展源码**：不在本 DMG 内，扩展实例 `deviceId` 的生成逻辑未核实。
- **服务端数据关联**：服务端是否跨表关联 `machine_id`（`IOPlatformUUID` HMAC）、`device_check_token` 与 `ant-did`，属服务端黑盒，静态分析不可判定。
