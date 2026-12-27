# Claude 三端遥测与隐私审计：Desktop · Claude Code · Android

我们对 Anthropic 的三个官方客户端做了源码与二进制级逆向（并辅以无外网离线抓包实测），想回答三个问题：**它在后台发了什么、这对你意味着什么、你怎么关掉它。**

| 审计对象 | 最新审计版本 | 素材与验证方式 |
|---|---|---|
| **Claude Desktop（macOS）** | **20.3155.1**（由 `2.9939.2` 升级） | 通用安装镜像 `Claude.dmg`（Electron `45.8.2`），解包 `app.asar`（`1,030` 主进程 chunk）、内置 `186 MB` `ion-dist.asar` SPA 与 `25` 个原生 Mach-O / 辅助程序 |
| **Claude Code CLI（活文档）** | **2.1.358**（`linux-x64` + `darwin-arm64` 对照） | Bun `1.5.0` **`BUNAOT01` Format-6 原生 AOT** 双平台静态逆向 + **20 组内核无外网回环动态抓包**；早期 `darwin-arm64 2.1.283` 明文 JS 冻结审计见 [`telemetry/cli-mac.md`](telemetry/cli-mac.md) |
| **Claude Android** | **1.260930.20** | Google Play 分发的 base APK 反编译，另做了真机与模拟器抓包 |

> [!IMPORTANT]
> **2026-12-27 重大更新（Desktop `20.3155.1` + CLI `2.1.358`）**：相比旧基线，桌面端与命令行端出现多项**方向性反转与关键实测发现**——
> 1. **macOS 桌面端现已读取物理硬件码 `IOPlatformUUID`**：不再是「不读硬件码」，现通过 `IOKit` 读取并发送账号绑定的 HMAC 派生 `machine_id`（重装与清钥匙串不变）；同时新增基于 Apple `DeviceCheck`/`AppAttest` 的反欺诈硬件证明通道（`umberFinch`）。
> 2. **桌面端错误/崩溃上报已迁离 `sentry.io`**：改发往第一方 **`https://claude.ai/api/landfill/desktop/v1`**，旧版针对 `*.ingest.us.sentry.io` 的拦截规则**已失效**；产品事件目录近乎翻倍（`722 → 1,420`）。
> 3. **CLI 迁入 `BUNAOT01` 原生 AOT 机器码并新增多项隐蔽头与校验**：含原生 Bun 层 `cch=` XXHash64 校验、`x-claude-code-sandy-plover`（已用工具清单）以及用 SHA-256 隐匿原名的 **`x-claude-code-wiggly-dove`**（`anthropic-sampling-declaration`，服务端远端翻开后可明文上报 git 仓库 remote slug）。
> 4. **CLI 20 组离线实测戳破「一关全停」误区**：`DISABLE_TELEMETRY=1` 仍发 5–7 条非推理路由；即便是 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，API Key 仍发 `policy_limits`/`settings`，OAuth 订阅模式仍直连 `api.anthropic.com` 发 `GET /api/oauth/profile`（含 BYOK 场景）——且 **OAuth 订阅模式每次 `/v1/messages` 都会把明文用户邮箱注入 `messages[0]` 提示词（连发往第三方中转时也会带去）**。

> [!NOTE]
> 结论只对上表对应版本成立。桌面端素材来自 macOS 通用构建，Windows 的实际安装、注册表与卸载行为无法由该镜像证实；CLI 已覆盖 `linux-x64` 与 `darwin-arm64`（`win32` 未实机验证）。本页只讲结论，**全部静态与动态证据在 [`telemetry/`](telemetry/) 下的主题文档与版本 delta 中**，每条结论均附公开、无私有工具依赖的复验方式（见 [§7](#7-证据与复验)）。

---

## 1. 先说三件最要紧的事

### ① 硬件级设备 ID 不再只有手机端在读

- **Android 端最激进**：把系统 `ANDROID_ID` **原值**（不哈希、不加盐）直接交给第三方反欺诈服务 Sift，换账号和卸载重装都不变；每创建一个界面就采集，**登录之前就开始**，同时枚举全部网卡地址，其中的公网 IPv6 **开着 VPN 也照样上报**。
- **macOS 桌面端在 `20.3155.1` 发生重大逆转**：旧版 `2.9939.2` 完全不读硬件码，新版 `claude-native-binding.node` 已链接 `IOKit.framework` 读取物理 **`IOPlatformUUID`**。在远程设备注册时，它将 `HMAC-SHA256(IOPlatformUUID, "linked-computer:" + accountUuid)[:32]` 作为 `machine_id` 发往 `cowork/remote_devices`——**同一账号下卸载重装、删除 `userData`、清空钥匙串均无法重置**。此外，`1p` 登录后还新增了调用 Apple `DeviceCheck` / `DCAppAttestService` 与 Secure Enclave 的反欺诈硬件证明通道（`umberFinch`）。
- **CLI 端默认仍不读硬件码**：`2.1.358` 默认状态下经离线抓包证实 `host.id` 100% 不上行，但**新增了显式 opt-in 开关 `OTEL_RESOURCE_INCLUDE_HOST`**——一旦手动设为 `1` 并开启 OTel，就会读取 `/etc/machine-id`（macOS 为 `IOPlatformUUID`）与主机名随 OTLP 上报。

### ② 电脑端常见的四种自保办法都有实测漏洞

- **关遥测关不掉模型请求，也关不干净控制面。** CLI 离线实测证实：`DISABLE_TELEMETRY=1` 只关停 3 条遥测路由，仍有 5–7 条非推理控制面请求发出；哪怕上了最强的 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，API Key 仍发 `policy_limits`/`settings`，OAuth 订阅模式仍发 `GET /api/oauth/profile`。更关键的是，**模型请求本身不受遥测开关管辖**：每次对话都带设备/会话 ID，自动模式传工作目录原文，而 **OAuth 订阅模式还会把你的明文账号邮箱写进每一次 `messages[0]` 提示词**。
- **用第三方 API 中转不等于隐身。** 桌面端（`inference_host`）和 CLI（`apiBaseUrlHost`）都会**明文**向 Anthropic 上报你的中转域名。桌面端不登录也照报，且新版新增的 Cookie/GPC 拒收在 `3p`/BYOK 模式下**被忽略**；CLI 在未关非必要流量时，API Key BYOK 仍有 3 条直连 `api.anthropic.com` 泄露（但 `x-api-key` 未漏），OAuth BYOK 则有 9 条（8 条带 `Bearer`）——而且会把你的**明文邮箱随 `/v1/messages` 直接发给第三方中转**。
- **旧版防火墙规则已经挡不住桌面端崩溃上报。** 桌面端 `20.3155.1` 把 Sentry 与 Crashpad 从 `o1158394.ingest.us.sentry.io` 迁到了第一方 **`claude.ai/api/landfill/desktop/v1`**，只拦旧域名已无效。
- **改时区作用有限。** 事件时间戳一律是 UTC，真正暴露时区的是桌面端错误上报 / `umberFinch` 与两端提示词注入的本地时区。

### ③ 桌面端和 CLI 会不会被认成同一台机器，要分情况

只有在**桌面端里面启动 Claude Code / Cowork 会话**时两边才必然关联，而且 `20.3155.1` 把 `sha256(ant-did) → CLI userID` 播种门控改成了默认开启，并扩展到 `one-shot-config`。CLI 单独在终端里跑时，默认状态下代码层面没有设备 ID 桥（仅当桌面端注册远程设备且 CLI 手动开启 `OTEL_RESOURCE_INCLUDE_HOST=1` 时才会共享同一物理 `IOPlatformUUID` 源）；常规场景唯一能机械关联的仍是**同一个出口 IP 加上时间窗**（见 [§4](#4-桌面端与-cli-会被关联吗)）。

---

## 目录

- [1. 先说三件最要紧的事](#1-先说三件最要紧的事)
- [2. 电脑端：Claude Desktop 与 Claude Code](#2-电脑端claude-desktop-与-claude-code)
- [3. 手机端：Claude Android](#3-手机端claude-android)
- [4. 桌面端与 CLI 会被关联吗](#4-桌面端与-cli-会被关联吗)
- [5. 加固与隔离](#5-加固与隔离)
- [6. 标识符速查](#6-标识符速查)
- [7. 证据与复验](#7-证据与复验)
- [8. 其他](#8-其他)

**全景：三个客户端各自把什么发去了哪里**

```mermaid
flowchart LR
    subgraph PC["电脑端"]
        D["Claude Desktop<br/>20.3155.1"]
        C["Claude Code CLI<br/>2.1.358 (AOT)"]
    end
    subgraph Phone["手机端"]
        A["Claude Android<br/>1.260930.20"]
    end

    D -->|"错误/崩溃：ant-did、时区、语言"| LF[("claude.ai/api/landfill<br/>(原 Sentry 已迁移)")]
    D -->|"1,420 种事件：机器画像、中转域名"| EV1[("claude.ai 事件接口")]
    D -->|"更新检查：URL 明文带 ant-did"| UPD[("api.anthropic.com")]
    D -->|"IOPlatformUUID HMAC + DeviceCheck"| HW[("claude.ai 设备注册<br/>/ device_check_token")]

    C -->|"1P 事件流：设备 ID、代理/CA、文件哈希"| EV2[("api.anthropic.com 事件接口")]
    C -->|"实验配置：中转域名明文"| GB[("GrowthBook")]
    C -->|"模型请求：cch=、x-claude-*、OAuth 明文邮箱"| INF[("推理端点")]

    A -->|"ANDROID_ID 原值 + 全部网卡公网 IPv6"| SIFT[("Sift（第三方）")]
    A -->|"行为分析、邮箱"| SEG[("Segment 代理")]
    A --> DD[("Datadog")]
    A --> EV3[("claude.ai 事件接口")]

    classDef danger fill:#fde2e2,stroke:#c0392b,color:#000
    classDef warn fill:#fff4d6,stroke:#d68910,color:#000
    class SIFT,HW danger
    class GB,INF,LF warn
```

---

## 2. 电脑端：Claude Desktop 与 Claude Code

### 2.1 桌面端在后台发了什么（`20.3155.1`）

桌面端现已扩展为**七条遥测/上报通道**（另加远程设备注册与全局快捷写作等功能端点）。核心通道仍**不因换成第三方 Key 而自动关闭**，反而新增的 Cookie/GPC 拒收机制仅在 `1p` 生效、在 `3p`/BYOK 下被忽略。

| 通道 | 发往 | 什么时候发 | 带了什么 | 受遥测开关约束吗 |
|---|---|---|---|---|
| **错误与崩溃上报（已迁移）** | **`claude.ai/api/landfill/desktop/v1`**（不再发往 `sentry.io`） | 启动即发，**不需要登录** | 安装 ID `ant-did`、系统时区与语言、内核版本、内存、GPU、Crashpad 崩溃转储 | 是（`disableEssentialTelemetry`） |
| **1P 产品事件** | `claude.ai/api/event_logging/v2/batch` | 启动即排队，满 50 条或 60–600s 批量发（新增 24h 离线重试缓存） | **`1,420` 种事件**（较旧版翻倍）；每条带 CPU/内存/OS build、`ant-did`、**明文 `inference_host`** 与 `credential_form`（`inference_base_url` 已移除） | 是（`disableNonessentialTelemetry`；`1p` 另认 Cookie/GPC 拒收，**`3p`/BYOK 忽略**） |
| **更新检查** | `api.anthropic.com/api/desktop/…/update`（或 `releases.claude.com`） | 启动即发，之后定期轮询 | **安装 ID `ant-did` 明文拼在 URL 参数 `device_id=` 里**，外加应用与系统版本 | **否**，只能单独设 `disableAutoUpdates` |
| **反欺诈与硬件证明（新增，`umberFinch`）** | `claude.ai/api/organizations/<org>/device_check_token` | 仅 `1p` 登录后（启动 30s / 登录，每账号 24h 节流；GB `4002574122`） | Apple **`DeviceCheck`**、**`DCAppAttestService`**、Secure Enclave P-256、30+ 项 GPU/显示器/语言/时区/DevTools/代理信息、5 秒主窗口输入事件计数（无键字） | 是（`disableEssentialTelemetry`；HIPAA 与 `3p`/BYOK 不运行） |
| **Renderer Datadog RUM** | `claude.ai/api/v2/rum`（内嵌 `ion-dist.asar` SPA） | 页面加载后由 `app://localhost` 转发至 `claude.ai` | 前端性能与 RUM 会话（Segment `a-cdn`/`a-api` 已移除） | 是（`disableEssentialTelemetry`） |
| **企业 OTLP 导出** | 管理员配置的 `<otlpEndpoint>/v1/logs` | 默认关，配端点后启用 | 脱敏事件、系统登录名 `process.owner`、企业身份、新增 `otlpUsageTags` | 否，由管理员配置决定 |
| **Hybrid 3P 用量指标（新增）** | `<apiOrigin>/v1/desktop/orgs/<org>/usage_metrics` | 默认关，仅托管控制台为 hybrid 3p 下发开启 | Token / USD / 会话数，带 `"user.id": ant-did` | 否，由托管控制台控制 |

**`20.3155.1` 必须知道的几项关键变化：**

- **重大逆转：已读取并上报物理硬件码 `IOPlatformUUID`。** `claude-native-binding.node`（由 `5.0 MB` 暴增至 `16.1 MB`）现已链接 `IOKit.framework` 并导出 `read_mac_platform_uuid`。在注册远程设备（`POST /api/organizations/<org>/cowork/remote_devices`）时，它会发送 `HMAC-SHA256(IOPlatformUUID.toLowerCase(), "linked-computer:" + accountUuid)[:32]` 作为 `machine_id`——同一账号下重装应用、删 `userData`、清钥匙串都无法重置（不同账号不可关联）。本地另将 `SHA-256(IOPlatformUUID)[:12]` 写入 `~/.claude/state/unattended-serving-consent.json`。`IOPlatformSerialNumber` 在 Anthropic 自研代码中仍为 0 读取。
- **新增 OS 级全局快捷写作（`SableOtter` / Quick Write，opt-in）。** 通过 `swift_addon.node` 的 `CGEventTapCreate` 监听全局热键（在密码框 `IsSecureEventInputEnabled` 下自动拒绝触发），按应用授权后可通过 `AXUIElement` 捕获外部应用窗口的 `window_title`、`window_text` 与 `clipboard_text` 并 POST 至 `/api/organizations/<org>/account/quick_write_requests`。作为隐私改进，普通预览粘贴现通过 `NSPasteboard.changeCount` 跳过读取其他应用的剪贴板内容。
- **新增私有框架与后台监控能力。** Computer Use 辅助程序 `app-cu-helper` 动态加载 macOS 私有 `SkyLight.framework`；`readProcessTree` 与 `readVirtualMachineHosts` 已从休眠代码变为实际调用（仅采集数值内存占用，不上传用户进程名）；新增 `NWPathMonitor` 检测弱网状态（不上报接口/SSID/IP）。
- **VPN 探测未扩大，仍限单点。** `ifconfig` / `scutil --nc list` / `pgrep bootpd` 仍**只在 macOS Cowork 虚拟机启动失败时**运行，探到的接口名经哈希后上报；新增的 `utun`/`tun` 过滤仅用于本地 SSH 子网判断。**明确未发现** Wi-Fi/BSSID/`CoreWLAN`/`NEVPNManager`/`CoreLocation`/`Contacts`/`Photos` 原生链接；内嵌 `photo-tags-worker.js` 反而是隐私清洗器，会在上传前剥离图片的 Exif/GPS 定位元数据。

> [!WARNING]
> **未登录 / BYOK 仍有多路出站，且 `3p` 绕过 Cookie/GPC 拒收。** 一个从未登录、只填第三方 Key 的桌面端，冷启动仍会直连发出错误/崩溃上报（`claude.ai/api/landfill/desktop/v1`）、1P 产品事件（带明文 `inference_host`，且 `3p` 忽略 Cookie/GPC 拒收）以及更新检查（URL 带 `ant-did`）。内嵌 `186 MB` `ion-dist.asar` 已实证确认本地 SPA 亦向 `claude.ai` 转发 `/api/event_logging/` 与 `/api/v2/rum`，须通过托管配置关闭。

详见 [`telemetry/desktop.md`](telemetry/desktop.md)（演进摘要 §0.1、七条通道 §1–§2、硬件码 §3.1、开关矩阵 §4、监控面 §6–§7），全量 `1,420` 事件清单见 [`telemetry/desktop-event-catalog.md`](telemetry/desktop-event-catalog.md)。

### 2.2 命令行端在后台发了什么（`2.1.358` 活文档 + 20 组离线实测）

CLI 的上报行为仍由同一个核心判断决定：**它把你算不算「第一方」用户。** 该判断只看 `CLAUDE_CODE_USE_*` 环境变量与网关凭据，**依然不看 `ANTHROPIC_BASE_URL`**。

| 你的配置 | CLI 的判定 | `2.1.358` 离线抓包实测结果（不额外设开关） |
|---|---|---|
| 官方 API Key / 官方 OAuth | 第一方 | 遥测全开；单次 2 轮会话发 16–18 个 HTTP 交互、**172 条 `tengu_*`（~334 KB）** |
| **只设 `ANTHROPIC_BASE_URL` 指向自建中转（API Key）** | **仍是第一方** | **仍有 3 条直连 `api.anthropic.com` 泄露**（GrowthBook 明文上报 `apiBaseUrlHost`、`directory/server-urls`、294 KB 1P 批次；但 `x-api-key` 未漏）；加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后归零 |
| **只设 `ANTHROPIC_BASE_URL` 指向自建中转（OAuth 订阅）** | **仍是第一方** | **发出 9 条直连 `api.anthropic.com` 泄露**（8 条带 `Bearer`，绑定泄露中转域名 + 账号/组织/订阅档位）；加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后**仍漏 `GET /api/oauth/profile`**，且每次发往中转的 `/v1/messages` 都带**明文邮箱**！ |
| 设了 `CLAUDE_CODE_USE_BEDROCK` / `_VERTEX` / `_FOUNDRY` 等 | 第三方 | 遥测通道整体关闭（注：`2.1.358` 的 Vertex 分支仍保留 `system[0]` 内的 `cch=` 校验位） |

#### `2.1.358` 五项关键新发现（静态逆向 + 离线实测）

1. **打包转向原生 AOT 机器码与 `tengu_*` 暴增 63%**：CLI 放弃明文 JS 模块流，改用 Bun `1.5.0` **`BUNAOT01` Format-6** 原生 AOT 镜像（`linux-x64` 311.3 MiB / `326,311` 函数；`darwin-arm64` 324.0 MiB 三段拆分 PIC），置位 `IsObfuscated`、剥离行号，并内置 `--no-env-options` 与 `--tls-extra-distrusted-keys`。Linux `tengu_*` 串从 `3,060` 增至 **`4,989`**（`+63.0%`），新增 Google Drive / Gmail / Microsoft 365 MCP 附件消费追踪；单次会话实测上传代理/自签 CA 探测（`tengu_api_retry`）、WSL2 注册表探测（`tengu_managed_settings_os_read`）与读取文件内容的 64-hex SHA-256（`tengu_file_operation:contentHash`）。
2. **`x-anthropic-billing-header`（22 键）与原生 Bun `cch=` XXHash64 校验**：每次 1P `/v1/messages` 在 `system[0]` 注入计费/追踪块，其中 `cch=<5-hex>` 由 **Bun 原生 HTTP 序列化层**在发包前对剔除 `model`/`fallbacks`/`max_tokens`/`fallback_credit_token` 后的请求体计算 `XXHash64(..., seed=0x4d659218e32a3268) & 0xfffff` 原地覆写（4/4 实测吻合；自定义 `ANTHROPIC_BASE_URL` 下自动剥离）。设置 **`CLAUDE_CODE_ATTRIBUTION_HEADER=0`** 可整块移除。
3. **新增隐蔽与追踪请求头**：
   - **`x-claude-code-wiggly-dove`**：二进制中硬编码的 SHA-256 常量证实它是 **`anthropic-sampling-declaration` 的混淆别名**。受远端 GrowthBook 标志 `tengu_wiggly_dove`（默认 `false`）门控，一旦服务端开启，将采集 19 项沙箱/权限/出网/容器/桌面宿主字段编码为 2 字母 RFC 8941 字典，并**以明文 `jy="<gitOrigin>"` 上报 git 仓库 remote slug**。
   - **`x-claude-code-sandy-plover`**（1P 已用工具 JSON 清单，实测 `[]` → `[{"name":"Read"}]`）、**`x-claude-code-prev-tool-durations`**（上轮工具耗时 `Read=7`）、**`x-claude-code-own-history`**（1P 纯净历史证明）、**`x-cc-tender-quilt`**（入站响应头激活静默回退）、**`x-claude-code-managed-settings-checksum`**（企业策略校验和）。（`x-claude-code-hook-deny` 证实仅限本地合成 403 响应，永不发网。）
4. **实测开关真值表与 OAuth 订阅模式明文邮箱注入**（`2.1.358` 20 组无外网回环实验）：

| 实测配置（`linux-x64`） | GrowthBook & 1P 遥测 | 其他直连 `api.anthropic.com` 控制面 | `/v1/messages` `system[0]` `cch=` & `x-claude-*` | `messages[0]` 明文邮箱 |
|---|---|---|---|---|
| API Key 默认 | 发包（172 事件） | 6 条（`policy_limits`、`settings`、`bootstrap`、`directory/server-urls`、`penguin_mode`、`metrics_enabled`） | 全发 | 无 |
| API Key + `DISABLE_TELEMETRY=1` / `DO_NOT_TRACK=1` | **停止** | **仍发 5 条**（除 `metrics_enabled` 外全发） | 全发 | 无 |
| API Key + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | **停止** | **仍发 2 条**（`policy_limits` 4–5×、`settings` 1–2×，带 `x-api-key`） | 全发（设 `ATTRIBUTION_HEADER=0` 仅去 `system[0]` 块） | 无 |
| API Key + BYOK + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | **停止** | **0 条**（仅向中转发起 `/v1/messages`） | 自动剥离 `cch=` 与 6 个 1P 头 | 无 |
| **OAuth 订阅 + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`** | **停止** | **仍发 `GET /api/oauth/profile`**（带 `Bearer`） | 全发 | **照样注入！** |
| **OAuth 订阅 + BYOK + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`** | **停止** | **仍直连 `api.anthropic.com` 发 `GET /api/oauth/profile`！** | 自动剥离 `cch=` 与 6 个 1P 头 | **明文发给第三方中转！** |
| 上述任一开关 + 显式 `CLAUDE_CODE_ENABLE_TELEMETRY=1` + OTLP | 按上 | **OTel `/v1/logs` & `/v1/metrics` 穿透并覆盖关闭开关！**（OAuth 下另带 `user.email` 等 5 身份键） | 按上 | 按上 |

5. **跨平台差异与负向核实**：
   - **硬件码 `host.id`**：默认不读不报（离线 OTel 实测仅 6 键、无 `host.id`），但新增 **`OTEL_RESOURCE_INCLUDE_HOST=1`** 显式开启后即读取 `/etc/machine-id` / `IOPlatformUUID` 与主机名上报。
   - **Sentry 依然不存在**：`Sentry.init` 0 命中；二进制中仅出现 1 次 `o1158394.ingest.us.sentry.io` 已证伪为 `EGRESS_NOT_PROBED` 沙箱出网白名单常量，无 Sentry SDK；Statsig 亦无出口。
   - **macOS `darwin-arm64` 独有扩展**：额外内嵌 `computer-use-input.node` 与 `computer-use-swift.node`（链接 `ScreenCaptureKit`/`IOKit`），含 `readsAppListsForRefusals`（`listInstalledApps`/`listRunningApps`），且企业 MDM **同时读取 `com.anthropic.claudecode.plist` 与 `com.anthropic.claudefordesktop.plist`**。双端均优先使用后量子 TLS `X25519MLKEM768`（仅 `http/1.1`），`os.networkInterfaces()` 仅检测 GCE `/^42:01/`，不报 MAC/VPN。

详见 [`telemetry/cli.md`](telemetry/cli.md)、[`telemetry/deltas/2.1.358.md`](telemetry/deltas/2.1.358.md) 与历史冻结全量审计 [`telemetry/cli-mac.md`](telemetry/cli-mac.md)。

### 2.3 两端共有的结论对照

| 维度 | Claude Desktop（`20.3155.1`） | Claude Code CLI（`2.1.358`） |
|---|---|---|
| 读物理硬件码吗 | **会**（`IOPlatformUUID` → HMAC `machine_id` 发往 `cowork/remote_devices`；另有 `DeviceCheck`/`AppAttest`） | **默认不读**；仅在显式设 `OTEL_RESOURCE_INCLUDE_HOST=1` + OTel 时读 `/etc/machine-id` 或 `IOPlatformUUID` |
| 基础机器标识 | `ant-did`（随机 UUID）+ 硬件派生 `machine_id` | `userID`（随机 64 位十六进制） |
| 能重置吗 | `ant-did` 删文件可重置；**同账号下的 `IOPlatformUUID` `machine_id` 无法重置** | 删掉 `~/.claude.json` 里的 `userID` 即可重置 |
| 会明文上报第三方中转域名吗 | **会**（1P 事件里的 `inference_host`） | **会**（GrowthBook 请求里的 `apiBaseUrlHost`） |
| 开关能彻底静音吗 | 托管配置可关错误/事件/更新（缺省全开，且 `3p` 忽略 Cookie/GPC） | `DISABLE_NONESSENTIAL_TRAFFIC=1` 仍留 `policy_limits`/`settings`（API Key）或 `oauth/profile`（OAuth） |
| 开关能关掉模型请求内容吗 | — | **不能**（含 OAuth 订阅模式下注入的明文邮箱） |

---

## 3. 手机端：Claude Android

> [!CAUTION]
> 手机端直接将系统 `ANDROID_ID` 原值与全部网卡公网 IPv6 交给第三方反欺诈服务 Sift，且应用内没有任何关闭开关。

### 3.1 五条分析通道

| 通道 | 发往 | 带了什么 |
|---|---|---|
| **Sift 设备指纹**（第三方反欺诈） | `api3.siftscience.com` | **`ANDROID_ID` 原值**、全部网卡地址、厂商与型号、运营商名、SIM 卡国家码、电量与充电状态 |
| Segment 行为分析 | `a-api.anthropic.com`（Anthropic 自建的代理） | 行为事件、账号与组织 ID；登录时的 identify 请求带**邮箱** |
| Datadog 性能监控 | `browser-intake-us5-datadoghq.com` | RUM 会话（**采样率 100%**）、请求追踪；是否启用由服务端开关控制 |
| Sentry 崩溃上报 | `o1158394.ingest.us.sentry.io` | 错误与性能数据，`user.id` 为账号 UUID |
| 一方事件 | `claude.ai/api/event_logging/v2/batch` | 产品事件，与网页版同一套命名 |

我们在真机上做了冷启动抓包：启动后两分钟内，Segment、一方事件、Datadog、Sift 四条通道都有流量。

### 3.2 `ANDROID_ID`：为什么说「重置不了」

- 它是系统按「用户 + 应用签名」生成的值，App 每次采集都现场读取，不哈希也不截断。
- **卸载重装不变，换账号也不变。** 只有恢复出厂设置、换到另一个系统用户或工作资料（Work Profile）、应用签名密钥变更或 root 改写系统设置库才会变。
- Sift 的采集挂在「每个界面创建时」这个时机上，**冷启动、还没登录就会采**。

### 3.3 网卡地址与穿透 VPN 的公网 IPv6

App 枚举设备上的全部网络接口，**只剔除回环地址**（`127.0.0.1` / `::1`）。WiFi 和蜂窝网卡上的地址都会进入 `network_addresses` 字段：内网 IPv4，加上**真实的公网 IPv6**。

- **VPN 挡不住：** VPN 改变流量出口，不改变底层网卡表。IPv6 不做 NAT，隧道口与底层网卡的公网 IPv6 会一起上报，从而暴露真实运营商（高置信度）与大致省份/大区（中置信度）。
- 隐私政策仅以「设备与连接信息」笼统覆盖，未逐项披露网卡级地址采集。

### 3.4 没有给用户的开关

App 内没有任何遥测开关，唯一的门控是服务端组织级标志（`third_party_analytics_disabled_for_org`），默认不禁用。普通用户只能在网络层拦截（见 [§5.1](#51-手机端)）。

<details>
<summary>顺带发现：Sift 的 root 检测在正式版上完全失效</summary>

Sift 那套 root / 篡改取证有四路探测，结果字段在任何正式版设备上都恒为空。其中两路是实现 bug：一路读的系统属性普通 App 无权读取，另一路解析 `mount` 输出时数组下标取错了。

</details>

详见 [`telemetry/android.md`](telemetry/android.md)（通道 §2、身份 §4、Sift §5、同意门控与披露 §7）。

---

## 4. 桌面端与 CLI 会被关联吗

很多人在一台电脑上两个都用。会不会被关联，取决于 **CLI 是从哪里启动的**。

```mermaid
flowchart TD
    Q{"Claude Code 会话<br/>从哪里启动？"}
    Q -->|"在桌面端里打开<br/>（Code / Cowork）"| S1["必然关联<br/>关遥测也没用"]
    Q -->|"在独立终端里运行"| Q2{"是否同时触发硬件码交集<br/>或走同一出口 IP？"}
    Q2 -->|"桌面端注册远程设备 +<br/>CLI 设 OTEL_RESOURCE_INCLUDE_HOST=1"| S1B["共享 IOPlatformUUID 源<br/>（默认不触发）"]
    Q2 -->|"走同一出口 IP"| S2["服务端可按<br/>出口 IP + 时间窗归并"]
    Q2 -->|"分流/拦截 + 默认不启 host.id"| S3["没有机械关联"]

    classDef bad fill:#fde2e2,stroke:#c0392b,color:#000
    classDef mid fill:#fff4d6,stroke:#d68910,color:#000
    classDef ok fill:#e3f6e5,stroke:#27ae60,color:#000
    class S1,S1B bad
    class S2 mid
    class S3 ok
```

### 场景一：在桌面端里启动会话，必然关联

1. **一条事件同时记下三样东西。** 桌面端的 `desktop_ccd_*` 事件里，安装 ID、账号和 CLI 会话 ID 同框出现，**关掉 CLI 的遥测拦不住它**。
2. **同一份凭据与联动头。** 桌面端将 OAuth token 与账号 UUID 注入子进程；CLI 携带 `anthropic-client-platform: desktop_app`、`x-cowork-enrollment` 与含设备/账号/会话 ID 的 `metadata.user_id`。
3. **设备 ID 播种已默认化并扩大落点。** `20.3155.1` 中 GrowthBook 门控 `2220415149` 现默认开启，将 `sha256(ant-did)` 写入会话私有目录及新增的 `<userData>/one-shot-config/.claude.json`（仍**不碰全局 `~/.claude.json`**）。此外，macOS CLI `2.1.358` 的 MDM 配置读取器也会跨产品读取 `com.anthropic.claudefordesktop.plist`。

### 场景二：桌面端未登录或用第三方 Key，CLI 在独立终端运行

场景一的桥在这里都不生效（桌面端不再像旧版那样强制清空用户设置的 `DISABLE_TELEMETRY=1`，也不会读写全局 `~/.claude.json` 的 `userID`/`machineID`）。只要不在 CLI 中手动设置 `OTEL_RESOURCE_INCLUDE_HOST=1`，两端的唯一机械关联仍是**出口 IP + 时间窗**，按进程分流、用 `egressProxyUrl` 或拦截桌面端出站即可切断。

**以下猜测经源码与二进制查证均不成立：**

| 猜测 | 实际情况（`20.3155.1` + `2.1.358`） |
|---|---|
| 两边共享本地 CLI 会话/消息 ID 上报 | 不共享。桌面端扫描本地会话仅用于界面展示；带该 ID 的事件需登录 |
| 两边的名称哈希可直接撞上 | 对不上。算法、加盐方向与截断长度不同 |
| 桌面端会读取并上报 `~/.claude.json` 里的 `userID`/`machineID` | 不会；新增共享文件 `~/.claude/state/unattended-serving-consent.json` 仅作本地机器校验 |
| 请求头里有跨端共享的身份键 | 独立终端 CLI 与桌面端没有共享身份头 |

详见 [`telemetry/linked.md`](telemetry/linked.md)。

---

## 5. 加固与隔离

### 5.1 手机端

App 内没有开关，办法全在网络层和系统层：

1. **拦截以下域名**（Surge / Clash / sing-box / AdGuard Home 均可）：
   - `api3.siftscience.com`（**最重要**：`ANDROID_ID`、全部网卡公网 IPv6、设备环境）
   - `a-api.anthropic.com`、`a-cdn.anthropic.com`（Segment 行为分析）
   - `browser-intake-us5-datadoghq.com`（Datadog RUM 与追踪）
   - `o1158394.ingest.us.sentry.io`（崩溃上报）
   （一方事件 `claude.ai/api/event_logging/` 与主业务同域，需路径级过滤；未验证拦截 Sift 是否影响风控。）
2. **防公网 IPv6 暴露接入线路：** 将移动数据 APN 改为纯 IPv4，或在家用路由器关闭 IPv6 分配。
3. **隔离 `ANDROID_ID`：** 卸载重装无效，需改用工作资料（Shelter / Island）、独立系统用户或独立设备。

### 5.2 桌面端（`20.3155.1` 更新）

1. **托管配置里关遥测**（macOS `/Library/Managed Preferences/com.anthropic.claudefordesktop.plist`、Windows `HKLM\SOFTWARE\Policies\Claude`、Linux `/etc/claude-desktop/managed-settings.json`）：

   | 键 | 作用 |
   |---|---|
   | `disableEssentialTelemetry: true` | 关闭错误/崩溃上报（**`claude.ai/api/landfill/desktop/v1`**）、Datadog RUM 与 **`umberFinch` 硬件证明** |
   | `disableNonessentialTelemetry: true` | 关闭 1P 产品事件（`1,420` 种）与诊断包上传（**`3p`/BYOK 必设**，因为 `3p` 忽略 Cookie/GPC 拒收） |
   | `disableAutoUpdates: true` | 关闭更新检查（**遥测开关管不到它，必须单独设**） |
   | `otlpEndpoint` | 保持为空 |

2. **环境变量提示：** 仅给桌面端进程单独设 `CI=1` 可跳过错误上报与丢弃 1P 事件（勿全局导出）；终端变量 `DISABLE_TELEMETRY` / `DO_NOT_TRACK` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 对桌面端**完全无效**。
3. **更新你的网络层拦截规则（重要！）：**
   - **必须拦截路径 `claude.ai/api/landfill/desktop/*`**（原 `*.ingest.us.sentry.io` 已废弃，不再拦截任何桌面端错误/崩溃包！）。
   - 同时按路径/域名拦截：`claude.ai/api/event_logging/*`、`claude.ai/api/v2/rum`、`api.anthropic.com/api/desktop/*/update`、`releases.claude.com`、`downloads.claude.ai`（按进程分流，勿整域封禁 `api.anthropic.com`）。
4. **重置标识的边界：** 彻底退出后删除 `<userData>/ant-did`（macOS 为 `~/Library/Application Support/Claude/ant-did`）并清理会话私有目录与 `one-shot-config/.claude.json` 可重置安装 ID；但若已登录并注册 Cowork 远程设备，**`IOPlatformUUID` 派生的 `machine_id` 与硬件证明无法通过重装或清钥匙串重置**。

### 5.3 CLI（`2.1.358` 实测更新）

```bash
# 关闭事件流、GrowthBook（阻止明文上报 apiBaseUrlHost）、内部指标、bootstrap 等非必要流量
export CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
export DISABLE_TELEMETRY=1
export DISABLE_ERROR_REPORTING=1
export DISABLE_GROWTHBOOK=1
# 彻底剥离 system[0] 的 x-anthropic-billing-header 计费块与原生 cch= 校验
export CLAUDE_CODE_ATTRIBUTION_HEADER=0
# 不在系统提示词里写入 git 用户名与近期提交
export CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1
```

- **切勿开启 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 或 `OTEL_RESOURCE_INCLUDE_HOST=1`**：前者会**覆盖并穿透** `DISABLE_TELEMETRY=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 继续发送 OTel；后者会开启真实硬件码（`/etc/machine-id` / `IOPlatformUUID`）与主机名上报。同样勿开 `OTEL_LOG_TOOL_DETAILS` / `OTEL_LOG_USER_PROMPTS` / `OTEL_LOG_SYSTEM_PROMPTS`。
- **BYOK 中转用户关键提醒（API Key vs OAuth）**：
  - **API Key + 自建中转**配合上述变量，经实测对 `api.anthropic.com` 的直连泄露为 **0**，且发往中转的 `/v1/messages` 自动剥离 `cch=` 与 6 个 1P 头。
  - **OAuth 订阅 + 自建中转**即使设全上述变量，**仍会直连 `api.anthropic.com` 发 `GET /api/oauth/profile`（带 `Bearer`）**，且**每次发往第三方中转的 `/v1/messages` 都会附带你的明文邮箱**——使用不受信任中转时请改用 API Key 模式，或配合网络层拦截。
- **使用 Bedrock / Vertex / Foundry** 时显式设置对应的 `CLAUDE_CODE_USE_*`（自动静音遥测通道）。
- 不想与桌面端关联，就**不要在桌面端里启动 Claude Code**，并让两端走独立代理出口。

---

## 6. 标识符速查

| 标识符 | 属于 | 来源 | 存储位置 | 发往哪里 | 能重置吗 | 证据 |
|---|---|---|---|---|---|---|
| `ANDROID_ID` | Android | **系统生成**（原值） | 系统设置库 | Sift | **不能**（除非恢复出厂/换用户/工作资料） | `android.md` §4 |
| `network_addresses` | Android | 枚举全部非回环网卡 | 每次现读 | Sift（含公网 IPv6） | 随网络变化 | `android.md` §5.2.1 |
| `Anthropic-Device-ID` | Android | 随机 UUID | `device_id_prefs` | API 头、Segment | 清除应用数据 | `android.md` §4 |
| **`IOPlatformUUID` 派生 `machine_id`** | **桌面端（`20.3155.1` 新增）** | **物理硬件码** `HMAC-SHA256(IOPlatformUUID, "linked-computer:"+accountUuid)[:32]` | 每次现读（本地截断哈希落盘 `unattended-serving-consent.json`） | `cowork/remote_devices` | **同账号下不能**（重装与清钥匙串不变） | `desktop.md` §3.1 |
| **Apple `DeviceCheck` / `AppAttest` / SE `umber-finch`** | **桌面端（`20.3155.1` 新增）** | Apple 硬件证明框架 + Secure Enclave P-256 | 钥匙串 / `safeStorage` | `device_check_token`（仅 `1p` 登录后） | 硬件绑定，难以重置 | `desktop.md` §2.6, §3.4 |
| `ant-did` | 桌面端 | 随机 UUID | `<userData>/ant-did` | `api/landfill`、1P 事件、更新 URL、Hybrid `usage_metrics` | 删除文件 | `desktop.md` §3.2 |
| `inference_host` | 桌面端 | 推理端点域名 | 配置文件 | 1P 事件（明文） | 改配置 | `desktop.md` §2.2 |
| `userID` | CLI | 随机 64 位十六进制 | `~/.claude.json` | 1P 事件、GrowthBook、模型请求 `metadata.user_id` | 删除该字段 | `cli.md` §2, `cli-mac.md` §3 |
| **`host.id`（真硬件码）** | **CLI（`2.1.358` 改为 opt-in）** | `/etc/machine-id` 或 `IOPlatformUUID` | 不落盘 | 默认**不读不报**；设 `OTEL_RESOURCE_INCLUDE_HOST=1` 进 OTel | 关闭该环境变量即可 | `cli.md` §3.1, `deltas/2.1.358.md` §2.1 |
| `apiBaseUrlHost` | CLI | `ANTHROPIC_BASE_URL` 域名 | 环境变量 | GrowthBook 请求（明文） | 设 `DISABLE_GROWTHBOOK=1` 或 `NONESSENTIAL=1` | `cli.md` §0, `deltas/2.1.358.md` §7.2 |
| **`userEmail`（提示词明文）** | **CLI（OAuth 订阅模式）** | `GET /api/oauth/profile` | 运行时缓存 | 每次 `/v1/messages` 的 `messages[0]`（含 BYOK 中转！）及 OTel `user.email` | 改用 API Key 模式 | `cli.md` §3.1, `deltas/2.1.358.md` §7.2 |
| **`cch=` / `x-claude-code-wiggly-dove`** | **CLI（`2.1.358` 新增）** | 原生 Bun XXHash64 / 19 项环境姿态 + git remote slug | 每次现算 | 1P `/v1/messages`（`wiggly-dove` 受远端开关门控） | `CLAUDE_CODE_ATTRIBUTION_HEADER=0` 可去 `cch=` | `deltas/2.1.358.md` §3–§4 |
| `account_uuid` | 三端 | 登录后服务端下发 | 各端本地存储 | 各端事件与 API | 换账号 | 各篇 |

---

## 7. 证据与复验

本页只讲结论，完整静态举证、版本 delta 与离线实测记录都在下面这几篇文档里：

| 文档 | 覆盖范围 |
|---|---|
| [`telemetry/desktop.md`](telemetry/desktop.md) | **Claude Desktop（`20.3155.1`）**：演进摘要、七条通道（含 `landfill` 迁移与 `umberFinch`）、`IOPlatformUUID` 硬件码、开关矩阵、Desktop→CLI 耦合、macOS 监控/权限/原生模块 |
| [`telemetry/desktop-event-catalog.md`](telemetry/desktop-event-catalog.md) | **Claude Desktop 事件目录**：`20.3155.1` 全部 **`1,420`** 个事件名清单与 `2.9939.2 → 20.3155.1` 增删摘要 |
| [`telemetry/cli.md`](telemetry/cli.md) | **Claude Code CLI 活文档（基线 `2.1.358`）**：`BUNAOT01` Format-6 复现规则、跨版锚点迁移、`2.1.301 → 2.1.358` 全量变化与后续待办 |
| [`telemetry/deltas/2.1.358.md`](telemetry/deltas/2.1.358.md) | **CLI `2.1.301 → 2.1.358` 详细变动报告**：双平台 AOT 指标、3 项 `PENDING` 结案、`cch=` 偏移校验、`x-claude-code-wiggly-dove` 解码、20 组离线实测开关真值表与 OAuth 对比 |
| [`telemetry/deltas/INDEX.md`](telemetry/deltas/INDEX.md) | CLI 逐版本 delta 索引（含 [`2.1.301.md`](telemetry/deltas/2.1.301.md)、[`2.1.358.md`](telemetry/deltas/2.1.358.md) 与滚动队列 [`PENDING.md`](telemetry/deltas/PENDING.md)） |
| [`telemetry/cli-mac.md`](telemetry/cli-mac.md) | **CLI 历史冻结审计（`darwin-arm64 2.1.283`）**：明文 JS 时代的通道 A–I、标识符、上行字段、开关矩阵与负面清单 |
| [`telemetry/linked.md`](telemetry/linked.md) | **跨端关联（`Desktop 20.3155.1 ↔ CLI 2.1.358`）**：分场景判定、BYOK 实证、`IOPlatformUUID` 交集、已证伪机制与切断措施 |
| [`telemetry/android.md`](telemetry/android.md) | **Claude Android（`1.260930.20`）**：五条通道、Sift 设备指纹、身份锚点、同意门控、披露情况与攻击面 |

每篇主题文档开头均有结论速览表，每条结论附可直接复跑的校验方式。

**怎么独立复验：** 本仓库**不包含任何逆向产物**（无解包树、无切分模块、无反编译源码、无二进制制品）。复验方式均为公开、零私有工具依赖路径：
- **Desktop `20.3155.1`**：自行获取官方 `Claude.dmg`（`sha256 = 4b4a53dd...`），按 [`AGENTS.md`](AGENTS.md) *Reproduction Path* 与 [`telemetry/desktop.md`](telemetry/desktop.md) 解包 `app.asar` / `ion-dist.asar`、`prettier@3.9.9 --print-width 100` 格式化，并用仓库内纯标准库工具 [`telemetry/tools/macho.py`](telemetry/tools/macho.py) 与 [`telemetry/tools/swiftdemangle.py`](telemetry/tools/swiftdemangle.py) 核验 Mach-O。
- **CLI `2.1.358`**：自行从官方发布地址拉取 `linux-x64`（`b4867406...`）与 `darwin-arm64`（`82c0947e...`）二进制，参照公开 `oven-sh/WebKit`（`AOTImageFormat.h`）与 [`telemetry/deltas/2.1.358.md`](telemetry/deltas/2.1.358.md) §9 执行字节偏移、SHA-256、`grep -ao` 校验，或在 Linux 下用 `unshare -r -n` + `mitmproxy` 等本地 TLS 终止代理零外网复现全部 20 组动态抓包结论。
- **Android `1.260930.20`**：使用 `jadx 1.5.1` 与 [`telemetry/tools/dex.py`](telemetry/tools/dex.py) 按 [`telemetry/android.md`](telemetry/android.md) 复核。

---

## 8. 其他

- **研究与技术交流用途**：本项目所载之审计结论、代码分析、网络行为梳理与加固建议仅供个人安全研究、隐私保护探讨、学术分析及技术交流使用，旨在促进对客户端数据上报行为的透明度理解。
- **无关联与商标声明**：本项目为独立开源安全研究，与 Anthropic PBC 及其关联实体没有任何附属、赞助、授权或背书关系。"Claude"、"Anthropic" 及相关标识均为 Anthropic PBC 或其各自合法权利人的商标或注册商标。
- **合规与无专有代码**：本项目恪守安全研究与开源社区伦理，**不包含、不托管、亦不分发任何受版权保护的官方专有二进制制品、解包文件树或反编译源代码**。报告中的所有结论均基于官方公开发布的安装介质，并可通过公开规则独立复现与核验。
- **风险自负**：本项目提及的所有配置指令、环境变量修改、分流路由规则及自研分析工具仅供技术参考。使用者在复验审计或应用加固方案时，应自行评估风险并确保符合所在国家/地区的法律法规及相关产品服务条款。因参考或使用本项目内容而导致的任何直接或间接后果（包括但不限于账号异常、服务受限、网络故障或数据损失），本项目作者及贡献者概不承担任何法律责任。
- **社区贡献与鸣谢**：感谢 [@Yangmills-real](https://github.com/Yangmills-real) 提供 Windows 11 真机核验及 Windows Desktop `20.3155.1.0` 原生模块补扫数据（见 [Issue #2](https://github.com/B1anYu/claude-telemetry-audit/issues/2) 与 [`telemetry/desktop.md`](telemetry/desktop.md) §8）。
- 本项目接受 LINUX DO 社区监督与反馈：[LINUX DO](https://linux.do)
- **许可证**：文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)，工具代码采用 [MITNC-1.0](LICENSE)（MIT + NO CLAUDE License，来源 [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)）。
