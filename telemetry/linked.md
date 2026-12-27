# Desktop ↔ CLI 联动：两端能否被关联成同一台机器 / 同一个人

**本篇回答的问题**：在同一台机器上同时使用 Claude Desktop 与 Claude Code CLI 时，服务端是否存在可用数据将两端关联；哪些机制成立、哪些常被误认为成立；以及需要切断时应采取哪些措施。

**素材与版本基线**：
- **A 端（Desktop）**：Claude Desktop **20.3155.1**（macOS 通用 Electron `45.8.2` 构建，官方 `Claude.dmg` `sha256 = 4b4a53ddcb87600bd85201cc1c5a4bc753b8c41355cef050890aa7fb9c8d127e`，主进程格式化基准 `prettier@3.9.9 --print-width 100`，chunk 别名 `EXN = index.chunk-exn09lut.js`、`O4S = index.chunk-o4sgrbzk.js`、`PRE = index.pre.js`，含随包内嵌本地 SPA `ion-dist.asar`）。
- **B 端（CLI）**：Claude Code CLI **2.1.358**（官方 Bun `1.5.0` `BUNAOT01` AOT 制品：`linux-x64` `sha256 = b4867406bbf4053e627d466a46dde08b509962e4f0cd240deefc08ed440617d5` 与 `darwin-arm64` `sha256 = 82c0947e258f28cc8531d6d37fb367f06f2731c9bc06368a54038250c34b8d89`，结合本地回环代理隔离实测抓包；旧 `2.1.283` 冻结审计见 [telemetry/cli-mac.md](cli-mac.md)，活文档见 [telemetry/cli.md](cli.md)）。
- 两端各自的完整通道与标识符详见 [telemetry/desktop.md](desktop.md) 与 [telemetry/cli.md](cli.md)。

**标注约定**：`[Observed]` = 有原文、行号、二进制字面量或本地回环抓包实测证据；`[Inference]` = 由 `[Observed]` 前提推出并写明依赖；`[不可静态判定]` = 依赖服务端下发的门控状态或运行时网络规则。

---

## 0. 结论速览

| 场景 | 能否关联 | 依据 |
|---|---|---|
| Desktop 已登录，且在 Desktop 内拉起 Code/Cowork 会话 | **能够关联；不受遥测开关限制（且较旧版更紧密）** | 同一条 `desktop_ccd_*` 事件同时带 `install_id`、`account_uuid` 与 `cli_session_id`；同一 OAuth token 热注入子进程；`20.3155.1` 的 GB 门 `2220415149` 现已有静态默认 `value: !0`，且新增向 `<userData>/one-shot-config/.claude.json` 播种 `sha256(ant-did)`；CLI `2.1.358` 侧带 `anthropic-client-platform: desktop_app` 与 **`x-cowork-enrollment`**，并在 `/v1/messages` 请求体 `metadata.user_id` 携带 `device_id` + `account_uuid` `[Observed]` |
| Desktop 已登录（Cowork 设备注册）+ 独立终端 CLI **且用户显式开启 `OTEL_RESOURCE_INCLUDE_HOST=1`** | **可经同一物理 `IOPlatformUUID` 关联（非默认）** | Desktop `20.3155.1` 新增读取 macOS 物理 `IOPlatformUUID` 并上报 `machine_id = HMAC-SHA256(IOPlatformUUID.toLowerCase(), "linked-computer:" + accountUuid)[:32]`；CLI `2.1.358` 新增 opt-in 开关 `OTEL_RESOURCE_INCLUDE_HOST=1`，开启后 macOS 读同一 `IOPlatformUUID` 进 OTel `host.id`（默认关闭，实测线缆上 `host.id` 100% 缺席）`[Observed]` |
| Desktop BYOK / 未登录 + CLI 在独立终端运行（默认配置） | **唯一机械 join 仍是出口 IP 加时间窗**（但两端的默认出站漏流比旧版更明确） | 仍无共享硬件/账号/安装键；但 Desktop `20.3155.1` 的崩溃/错误已迁往 `claude.ai/api/landfill/desktop/v1`（旧 `sentry.io` 分流规则失效），且 CLI `2.1.358` 在 **OAuth 订阅 BYOK** 下即便设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 仍直连 `api.anthropic.com/api/oauth/profile` 并向第三方中继注入明文 `userEmail` `[Observed]` |
| Desktop 部署形态为 hybrid、3p + provider=anthropic + interactive，或托管配置 `deploymentOrganizationUuid` 填成真实 org UUID | **账号级 / 组织级关联** | `auth.organization_uuid` 为真实 org UUID，可与 CLI 的 org 对齐；hybrid 3p 下 `20.3155.1` 还新增 `/v1/desktop/orgs/<org>/usage_metrics` 携带 `install_id` `[Observed]` |
| Desktop 已登录，且两端同时存在同名插件 / 技能 / 市场 | **条件式；需服务端计算** | CLI `2.1.358` 实测仍明文上报 `plugin_name`/`marketplace_name`/`skill_name`，Desktop 仍用无盐 31 乘子滚动哈希（`Roe`），服务端可按同一 org 前缀重算比对（§3.6）`[Observed]` |

### 0.1 相比旧基线（`Desktop 2.9939.2 + CLI 2.1.283`）的五项核心变化

1. **物理硬件码逆转但默认仍不跨端直连**：Desktop `20.3155.1` 现已读取 macOS `IOPlatformUUID`（`claude-native-binding.node` 链接 `IOKit`）并派生 `machine_id` 上行 `cowork/remote_devices`；CLI `2.1.358` 新增 `OTEL_RESOURCE_INCLUDE_HOST=1` 才上行 `IOPlatformUUID`/`/etc/machine-id` 到 OTel `host.id`（默认关闭且实测 0 上行）。因此**默认独立终端 + BYOK 未登录 Desktop 仍不存在硬件码直连**，但在登录后/开启 OTel host 属性时已出现共享物理根。
2. **BYOK 本地 SPA 出站升级为 `[Observed]`**：Desktop `20.3155.1` 随包内嵌 `186 MB` `ion-dist.asar`，静态实证其确会调用 `/api/event_logging/v2/batch` 与 `/api/v2/rum`，经主进程 `app://localhost` 处理器转发到 `claude.ai`（除非托管开关关闭）。
3. **防火墙分流面变化**：Desktop 弃用 `*.ingest.us.sentry.io`，全部错误与崩溃直连 **`https://claude.ai/api/landfill/desktop/v1`**；Desktop 新增 1p 网页同意拒收（`anthropic-consent-preferences`/GPC）但**在 3p/BYOK 下完全无效**。
4. **CLI `2.1.358` OAuth 订阅 BYOK 存在不可关断漏流**：本地回环抓包实证显示，API Key BYOK 设 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后直连 `api.anthropic.com` 降为 **0**；但 **OAuth 订阅 BYOK** 即使同时设该开关，仍强发 `GET https://api.anthropic.com/api/oauth/profile`（带 `Authorization: Bearer`），且在每条发往第三方中继的 `/v1/messages` 首条消息中注入明文 `<system-reminder># userEmail`！
5. **macOS 跨产品配置耦合新增**：CLI `2.1.358`（`darwin-arm64`）会直接读取 Desktop 的 MDM 文件 `/Library/Managed Preferences/com.anthropic.claudefordesktop.plist`（用于 Cowork 云会话策略），且 Desktop `20.3155.1` 新增 `~/.claude/state/unattended-serving-consent.json`（含本机主机名与 `IOPlatformUUID` 截断哈希）。

关于「Desktop 上传的第三方 provider 明文（`inference_host`）能否与 CLI 官方账号关联」：`20.3155.1` 虽删除了 `inference_base_url`，但仍每条一方事件明文发送 `inference_host` + `install_id` + 硬件画像；在未登录 BYOK 场景下，代码中依然没有任何字段把 `install_id` 与独立终端 CLI 的 `account_uuid` 直接连接。成立的桥限于：出口 IP + 时间窗、在 Desktop 内启动 CLI、`sha256(ant-did) → userID` 种子（仅写入 Desktop 私有会话目录与 `one-shot-config`，独立终端读不到），以及登录后才存在的名称哈希重算或 `IOPlatformUUID` 交集。

---

## 1. 未登录 BYOK 的 Desktop 仍会发出的请求

| # | 请求 | 携带标识符 | 门控（默认值 = 发送） |
|---|---|---|---|
| 1 | `POST https://claude.ai/api/event_logging/v2/batch` | `install_id`(=ant-did)、`app_session_id`、`os_version/os_release/os_build/cpu_model/total_memory/device_class`、**`inference_provider` / `inference_host`（明文）/ `inference_host_kind`**、`credential_form`、`user_id="anonymous"`（注：`inference_base_url` 在 `20.3155.1` 已删除） | `!telemetry.disableNonessential`（默认 false）；**1p 同意拒收/GPC 在 3p 下跳过（`hy()===false`）**；3p 下凭据门恒返回 `{kind:"none"}` 无凭据发送；失败会缓存最多 20 批 / 24h 重试 |
| 2 | `GET https://api.anthropic.com/api/desktop/<platform>/<arch>/<feed>/update?device_id=<ant-did>&version=…&os_version=…` | `device_id` = `ant-did`，明文置于 URL | `disableAutoUpdates`（默认 false），无视所有遥测开关 |
| 3 | **`POST https://claude.ai/api/landfill/desktop/v1`**（`20.3155.1` 取代旧 `*.ingest.us.sentry.io`） | `user.id` = `ant-did`、`contexts.culture{locale, timezone}`、`os.kernel_version`、内存/GPU 上下文、breadcrumbs、Crashpad 原始 minidump | `!telemetry.disableEssential && !CI`；3p 下闸门默认 `open` 立即发送（无 1p `held` 阶段） |
| 4 | 经 `app://localhost` 转发至 `https://claude.ai/api/event_logging/` 与 `https://claude.ai/api/v2/rum`（本地 SPA `ion-dist.asar`） | 无 claude.ai 登录 cookie；Datadog RUM 会话上下文 | `disableNonessentialTelemetry`（前者）与 `disableEssentialTelemetry`（后者）；**本版已由内嵌 `ion-dist.asar` 静态实证 `[Observed]`** |
| 5 | `GET https://downloads.claude.ai/model-catalog/v1/catalog.json`（+ `.raw-sig.json`，5–15 分钟轮询） | 无标识符（`credentials:"omit"`） | 3p 专属，默认启用 |

**本场景下明确不触发的新通道 `[Observed]`**：
- **`umberFinch`（`POST /api/organizations/<org>/device_check_token`）**：要求 `deployment_mode === "1p"` 且已登录有 `orgUuid`，BYOK / 未登录绝不触发。
- **`IOPlatformUUID` 派生 `machine_id`（`POST /api/organizations/<org>/cowork/remote_devices`）**：要求已登录账号并注册远程设备，未登录 BYOK 不触发。
- **Hybrid 3P `usage_metrics`（`/v1/desktop/orgs/<org>/usage_metrics`）**：要求 hybrid 3p 且远端托管控制台下发 `usageMetricsEnabled`，独立 BYOK 不触发。
- **`/cdn-cgi/trace`**（设备桥时钟采样）与 **`SableOtter`**（`/account/quick_write_requests`）：均要求登录态。
- **自托管 session host 例外**：在自托管 session host 配置下，`disableEssentialTelemetry`、`disableNonessentialTelemetry` 与 `disableNonessentialServices` 自动视为 `true`（bootstrap 前的早期错误上报与未关断的自动更新除外）。

同时对照 **B 端（CLI `2.1.358`）在自定义 `ANTHROPIC_BASE_URL`（BYOK）下的直连漏流（本地回环抓包实证 `[Observed]`）**：
- **API Key BYOK（仅设 `ANTHROPIC_BASE_URL`，未设关断变量）**：仍直连 `api.anthropic.com` 发 **3 路**（`POST /api/eval/sdk-zAZezfDKGoZuXXKe` **明文泄露 `apiBaseUrlHost`**、`GET /api/directory/server-urls`、`POST /api/event_logging/v2/batch` 约 294 KB；三者均无鉴权头，不泄露 `x-api-key`）。加上 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后，对 `api.anthropic.com` 请求降为 **0**。
- **OAuth 订阅 BYOK（仅设 `ANTHROPIC_BASE_URL`）**：直连 `api.anthropic.com` 发 **9 路**（其中 8 路带 `Authorization: Bearer`，GrowthBook 明文泄 `apiBaseUrlHost` + `accountUUID` + `organizationUUID` + `subscriptionType`）。**即便加上 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，仍强制向 `https://api.anthropic.com/api/oauth/profile` 发带 `Bearer` 的请求**——无法仅靠环境变量彻底静默！

---

## 2. 唯一的机械 join：出口 IP 加时间窗

- **A 端（Desktop）**经 Electron `45.8.2` Chromium 网络栈发包，默认跟随系统代理；若托管配置下发 `egressProxyUrl`/`egressProxyPacUrl`，则固定走该代理并忽略系统代理。**注意域名变化**：A 端的错误/崩溃流量现与一方事件同落 `claude.ai`（`/api/landfill/desktop/v1`），不再经过 `*.ingest.us.sentry.io`。
- **B 端（CLI `2.1.358`）**通过 shell `HTTPS_PROXY` 走代理。本地回环抓包实证显示，同一单文件二进制内部存在 **3 套 HTTP/TLS 栈**，全部只通告 `http/1.1`（不提 `h2`），且全部优先通告抗量子混合密钥交换 **`X25519MLKEM768`**（`['X25519MLKEM768', 'x25519', 'secp256r1', 'secp384r1']`）：
  1. Bun 原生 `fetch`（`/v1/messages`、GrowthBook、`/api/event_logging/v2/batch`）：`JA4 = t13d1713h1_5b57614c22b0_cede769a2fb3`（ALPN `http/1.1`）；
  2. `axios` / `node:https`（`policy_limits`、`settings`、`bootstrap`、`oauth/profile` 等辅助端点）：`JA4 = t13d1811h1_5d04281c6031_be631e386201`（ALPN `http/1.1`）；
  3. OTel OTLP 导出器（`/v1/logs`、`/v1/metrics`）：`JA4 = t13d181000_5d04281c6031_be631e386201`（无 ALPN）。
- **同 IP 成立条件**：代理处于系统代理或 TUN 模式，且将 A 的 `claude.ai`、`api.anthropic.com`、`downloads.claude.ai`、`releases.claude.com` 与 B 的 `api.anthropic.com`、`platform.claude.com` 导向同一出站节点。两端仍共同无鉴权拉取 `https://downloads.claude.ai/model-catalog/v1/catalog.json`，仅可作同 IP 旁证。
- **传输层方向为分离而非合并 `[Observed]`**：A 走 Chromium/BoringSSL（支持 h2），B 的三套 Bun/node 栈均固定 `http/1.1` 且具备上述独立 JA4，同一出口 IP 上在 TLS/ALPN 层即可拆成两个独立客户端；但共享同一出口 IP 本身仍是最强的网络层归并面。

---

## 3. 关联路径逐条

### 3.1 从 Desktop 内启动 Code/Cowork 会话 —— 最强的关联路径，不受遥测门控限制

- A 端的 `desktop_ccd_*` 事件同时含 `install_id`、`account_uuid` 与 `cli_session_id`，且将 OAuth token 热注入子 CLI（`CLAUDE_CODE_OAUTH_TOKEN`）。
- **CLI `2.1.358` 侧耦合面进一步显性化 `[Observed]`**：
  - 当 Desktop 注入 `CLAUDE_CODE_DESKTOP_APP_VERSION` 或 Cowork 启动选项时，CLI `2.1.358` 在请求头中主动附加 `anthropic-client-platform: desktop_app`、`anthropic-client-version: <ver>` 与 **`x-cowork-enrollment`**（在 HIPAA taint 激活时还会主动剥离 `anthropic-beta`）。
  - 每次 `/v1/messages` 请求体仍含 `metadata.user_id`（`device_id` + `account_uuid` + `session_id`），在 Desktop 播种生效时将 `sha256(ant-did)` 与 `account_uuid` 直接绑定在推理主通道上，任何遥测开关均无法阻止。
  - CLI `2.1.358` 在 1p `/v1/messages` 上还新增了 `system[0]` 计费块（`x-anthropic-billing-header`，含 `cc_version`/`cc_entrypoint`/原生 XXHash64 `cch=`/`cc_prompt_id`/`cc_prev_req` 等，共 22 键）及 `x-claude-code-sandy-plover`、`x-claude-code-prev-tool-durations`、`x-claude-code-prompt-id`、`X-Claude-Code-Session-Id` 等头；这些在自定义 `ANTHROPIC_BASE_URL` 下大多自动剥离，但 `X-Claude-Code-Session-Id` 与 `metadata.user_id` 始终保留。

### 3.2 `sha256(ant-did)` → CLI `userID` 种子 —— 较旧版默认化并新增落点

- **重大变化（`2.9939.2 → 20.3155.1`）**：
  1. GrowthBook 门 **`2220415149`** 不再是「无静态默认」，在 `EXN:231717` 显式写有 **`{ rule: "remote", value: !0 }`**（默认开启）；
  2. 除原有会话私有目录 `<userData>/local-agent-mode-sessions/<accountId>/<orgId>[/agent]/<sessionId>/.claude/.claude*.json` 外，Desktop `20.3155.1` 新增向 **`<userData>/one-shot-config/.claude.json`**（`index.chunk-0tgssxg8.js:141-148`）写入 `userID = sha256(ant-did)`，并向子进程传 `CLAUDE_CONFIG_DIR` 与 **`CLAUDE_CODE_HOST_OWNED_CONFIG_DIR`**。
- **边界保持不变**：Desktop 仍**从不**向全局 `~/.claude.json` 写 `userID`。独立终端启动的 CLI 读取 `join(CLAUDE_CONFIG_DIR || homedir(), ".claude<suffix>.json")`，与上述两个私有目录无交集，因而仍自行生成独立随机 64-hex `userID`。`[Observed]`

### 3.3 Desktop 内登录官方账号

`auth.account_uuid` / `organization_uuid` 与 `install_id` 同现于一方事件；`20.3155.1` 在 1p 登录后还会额外触发 `umberFinch`（`POST /api/organizations/<org>/device_check_token`，带 Apple `DeviceCheck`/`AppAttest` 与 Secure Enclave 证明）与 `DeviceRegistry`（现含 ML-DSA 与 `IOPlatformUUID` 派生 `machine_id`）。本条在「从不登录」场景不成立。`[Observed]`

### 3.4 真实 org 出现的形态（含新增 Hybrid 3P `usage_metrics`）

以下三种形态仍使 Desktop 上报真实 Anthropic `organization_uuid`（可与 CLI org 对齐）：① `hybrid`；② `3p + provider=anthropic + interactive`；③ 托管配置 `deploymentOrganizationUuid` 填入真实 org UUID。
- **`20.3155.1` 新增**：在 `hybrid` 3p 形态下，若托管控制台启用 `usageMetricsEnabled`（`public-undocumented`），Desktop 会额外向 `/v1/desktop/orgs/<orgUuid>/usage_metrics` 上报带 `"user.id": ant-did` 的用量指标，进一步绑定真实 org 与安装 ID。
- 其余 3p 形态仍使用确定性派生的 UUIDv8 或占位全零，以及同一进程先 1p/hybrid 后切 3p 时的内存缓存残留风险（重启消失）。`[Observed]` / `[Inference]`

### 3.5 物理硬件码（新增交集）与主机名窄口

这是 `Desktop 20.3155.1 + CLI 2.1.358` 最值得注意的新结构性交集：

1. **物理硬件码 `IOPlatformUUID`（macOS）**：
   - **Desktop `20.3155.1`**：`claude-native-binding.node` 经 `IOKit` 读取 `IOPlatformUUID`，向 `POST /api/organizations/<org>/cowork/remote_devices` 发送 `machine_id = HMAC-SHA256(IOPlatformUUID.toLowerCase(), "linked-computer:" + accountUuid)[:32]`（**跨卸载重装与清 Keychain 持久**），并向共享目录 `~/.claude/state/unattended-serving-consent.json` 写入 `SHA-256(IOPlatformUUID.toLowerCase())[:12]`。
   - **CLI `2.1.358`**：新增 opt-in 开关 **`OTEL_RESOURCE_INCLUDE_HOST=1`**（默认关闭；本地回环抓包已证实默认配置下 `/v1/logs` 与 `/v1/metrics` 中 `host.id` 100% 缺席）。当用户同时启用 OTel 与 `OTEL_RESOURCE_INCLUDE_HOST=1` 时，macOS 经 `/usr/sbin/ioreg -rd1 -c IOPlatformExpertDevice` 读取同一 **`IOPlatformUUID`**（Linux 读 `/etc/machine-id`）与 `os.hostname()`，作为 `host.id` 与 `host.name` 上传至 OTLP collector。
   - **关联判定**：默认配置下 CLI 不发 `IOPlatformUUID`，且 Desktop 仅在登录后注册远程设备时发 HMAC 派生值，因此**默认 BYOK 场景仍无物理硬件码关联**；但在「已登录 Desktop + 开启 `OTEL_RESOURCE_INCLUDE_HOST=1` 的 CLI」环境下，任何同时持有 OTLP `host.id` 与账号信息的后端/企业 collector 都能对同一 `IOPlatformUUID` 确定性重算 Desktop 的 `machine_id` 并完成跨端物理机对齐。`[Observed]` / `[Inference]`
2. **主机名窄口（延续）**：
   - CLI 的 `POST /api/auth/trusted_devices`（受 `tengu_sessions_elevated_auth_enforcement` 控制）与 Cowork 远程设备注册（`cowork/remote_devices`）均携带 `display_name: "Claude Code on <hostname> · macOS"`（Desktop 侧优先 `scutil --get ComputerName` 兜底 `os.hostname()`）；Desktop 写入 `~/.claude/state/unattended-serving-consent.json` 亦含本地 `hostname`。

### 3.6 名称哈希：服务端可重算的一路（维持成立）

- Desktop `20.3155.1` 仍使用无盐 31 乘子滚动哈希 `Roe`（`EXN:59196-59219`，**非 djb2**）加 org 前缀生成 `plugin_uid`、`plugin_id_hash`、`cli_hash`、`skill_name_hash`（要求已登录且存在 org 上下文）。
- CLI `2.1.358` 经本地回环抓包实证，仍在 `/api/event_logging/v2/batch` 中**明文上报** `plugin_name`、`marketplace_name`、`skill_name`。
- 两端合流后，服务端仍可在登录后用 CLI 明文名称 + org 前缀按 31 乘子重算并比对 Desktop 哈希；在未登录 BYOK 场景下不发射。`[Observed]` / `[Inference]`

### 3.7 （新增）macOS 跨产品 MDM 读取与 CLI OAuth 订阅暴露面

- **macOS CLI 直接读取 Desktop MDM**：静态审计证实 CLI `2.1.358`（`darwin-arm64`）不仅读 `/Library/Managed Preferences/com.anthropic.claudecode.plist`，还会读取 **`/Library/Managed Preferences/com.anthropic.claudefordesktop.plist`**（用于 Cowork 云会话策略），使 Desktop 的企业配置直接作用于独立 CLI。`[Observed]`
- **CLI `2.1.358` OAuth 订阅模式向每条 `/v1/messages` 注入明文 `userEmail`**：静态反编译与本地回环抓包双重证实，OAuth 订阅模式下 CLI 从 `GET /api/oauth/profile` 取回账号邮箱，并在**每一次 `/v1/messages` 请求**的 `messages[0].content[0]` 中自动前置 `<system-reminder># userEmail` 明文邮箱块——**即使设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，也即使将 `ANTHROPIC_BASE_URL` 指向第三方 BYOK 中继，该明文邮箱仍会原样发往中继**！同时，开启 OTel 时每条 `/v1/logs` 与 `/v1/metrics` 亦附带明文 `user.email`、`user.account_uuid`、`user.account_id`、`organization.id`、`anthropic.plan`。`[Observed]`

---

## 4. 已证伪的关联机制

以下机制在 `Desktop 20.3155.1 + CLI 2.1.358` 上经复核仍不成立（含对新版变化的精确限定）：

| 猜测的关联机制 | 判定 | 依据 |
|---|---|---|
| 默认独立终端的硬件 ID 直连 | **不成立（默认配置下）** | CLI `2.1.358` 对 `/etc/machine-id` 与 `IOPlatformUUID` 的本地调用（`[ScheduledTasks]` 锁文件与 `pidDomain` 存活扫描）均为 100% 本地；OTel `host.id` 须显式设 `OTEL_RESOURCE_INCLUDE_HOST=1` 才发（默认抓包实测 0 上行）。Desktop `20.3155.1` 的 `IOPlatformUUID` 派生 `machine_id` 仅在登录后注册远程设备时发送，BYOK 未登录不触发 `[Observed]` |
| CLI 内嵌 Sentry 与 Desktop 共用错误通道 | **不成立（误报已证伪）** | CLI `2.1.358` 字符串池中的 `o1158394.ingest.us.sentry.io` 仅存在于沙箱出口白名单目录（`EGRESS_NOT_PROBED`），CLI 仍 **0 Sentry SDK**；且 Desktop `20.3155.1` 自身也已迁离 `sentry.io` 改走 `claude.ai/api/landfill/desktop/v1` `[Observed]` |
| 共享 session / message / request id（独立终端） | **不成立** | Desktop 仍只把独立终端 `~/.claude/projects/**/*.jsonl` 用于本地扫描展示，未登录 BYOK 下不产生导入事件；Desktop 会话删除虽已拆分为 `/api/account/{cowork,claude_code_desktop}/session_deletions`，但仅提取 Desktop 自己持有的会话 `msg_*`，不涉及独立终端转录 `[Observed]` |
| 哈希同构（两端产出等值字节串） | **不成立** | Desktop 用 31 乘子滚动哈希（`Roe`）或带每安装随机盐的 `folderTelemetryId`，CLI 用 `sha256` 截断（含 `tengu_file_operation` 的 `filePathHash` 与 64-hex `contentHash`），无等值输出（服务端重算一路见 §3.6）`[Observed]` |
| 账号 / 组织同值（未登录 BYOK） | **不成立** | A 侧 `user_id="anonymous"`、无 `auth` 块、org 为派生 v8 或全零占位；B 侧为真实 `account_uuid`/`organization_uuid` `[Observed]` |
| 共享 `~/.claude.json` 内容级桥 | **内容不上行** | Desktop 仍不读 CLI 的 `machineID` 或 `oauthAccount`，且仍不向全局 `~/.claude.json` 写 `userID`；仅剩原有弱文件时序旁路（`desktop_ccd_config_reparse` vs `tengu_config_stale_write`）`[Observed]` |
| Desktop `readMacClipboardCounts` 偷偷窃取其他应用剪贴板 | **不成立** | `20.3155.1` 新增 `readMacClipboardCounts` 恰恰用于比对 `NSPasteboard.changeCount`，避开读取他应用剪贴板；剪贴板原文仅在用户主动触发 `SableOtter` Quick Write 或授权 Computer Use `read_clipboard` 时读取 `[Observed]` |
| 曾登录官方账号的残留（重启后独立 3p 进程） | **不成立** | `current-account` 为纯内存存储，重启即空；3p 走 `app://localhost` 读不到 claude.ai cookie（同进程内切换时序残留见 §3.4）`[Observed]` |

---

## 5. 两端指纹面逐项对照（`Desktop 20.3155.1` vs `CLI 2.1.358`）

| 项 | Desktop `20.3155.1` | CLI `2.1.358` | 判定 |
|---|---|---|---|
| `User-Agent` | `Claude/20.3155.1 … Electron/45.8.2` | `claude-cli/2.1.358 (external, cli/sdk-cli)`、`claude-code/2.1.358`、部分批发为 `Bun/1.5.0` | 客户端判别器，非 join |
| TLS / ALPN 指纹 | Chromium/BoringSSL（支持 h2） | 3 套栈均优先 **`X25519MLKEM768`**、固定 `http/1.1`（不提 h2），3 个固定 JA4（§2） | **分离而非归并** `[Observed]` |
| `Accept-Language` | 系统 locale（如 `zh-CN`，Electron 默认） | 不发 | 单侧 |
| `anthropic-client-device-class` / `-total-memory-gb` / `-os-*` | 发送（含 `-os-platform`/`-os-version`） | 仅 Bearer API 带 `anthropic-client-os`；无 device-class / memory | 单侧 / 值域不同 |
| `anthropic-client-platform` / `x-cowork-enrollment` | `desktop_app`（仅 API 族） | 独立 CLI 为 `claude_code_cli` / `claude_code_sdk`；Desktop 拉起时变为 `desktop_app` 并附加 `x-cowork-enrollment` | 仅宿主拉起时形成显式耦合 |
| 新增 1P 遥测/采样头 | 无 | `x-claude-code-wiggly-dove`（`anthropic-sampling-declaration` 的 SHA-256 混淆别名，受 GB `tengu_wiggly_dove` 门控，默认关，含明文 git remote slug）、`x-claude-code-sandy-plover`（已用工具清单）、`x-claude-code-prev-tool-durations`、`x-claude-code-own-history`、`x-claude-code-managed-settings-checksum`（均在自定义 `ANTHROPIC_BASE_URL` 自动剥离） | CLI 单侧 |
| `x-service-name` | `claude_desktop` | `claude-code` | 同名不同值 |
| `cf_ray` | 剥掉 `-XXX` 机房后缀 | 保留 `-XXX` 后缀（暴露出口边缘机房） | 两端归一化不对称 |
| 代理感知字段 | 一方事件不报；`umberFinch`（1p 登录后）含 `resolveProxy(claude.ai)` | `tengu_api_retry` 报 `https_proxy`、`extra_ca_certs`、`has_client_cert` + `intermediary_headers[]`；`tengu_feature_ok` 报 `cert_count` | 单侧 |
| 时区 / 语言 | `landfill` `contexts.culture` + `umberFinch` + 提示词 `{{currentTimezone}}` | 遥测载荷无；仅远程/桥接端点带 `anthropic-client-timezone` | 不能作常规 join |
| 提示词邮箱注入 | 模板支持 `{{accountName}}` / `{{emailAddress}}` | OAuth 订阅模式向**每条 `/v1/messages`** 注入明文 `<system-reminder># userEmail`（含 BYOK 中继！） | 账号级内容暴露（API Key 模式无） |
| `device_id` / 硬件码 | `ant-did`、`rowPk`、**`IOPlatformUUID` HMAC `machine_id`**（登录后）、Apple `DeviceCheck`/`AppAttest` | 随机 64-hex `userID`；仅 `OTEL_RESOURCE_INCLUDE_HOST=1` 时报 `IOPlatformUUID`/`/etc/machine-id` | 默认不重叠；显式开 OTel host 时同源 |

事件信封时间戳两端仍均为 UTC ISO 串，与系统时区设置无关。

---

## 6. 切断措施（按代价从低到高）

1. **避免在 Desktop 内启动 Code / Cowork 会话**。这是唯一无视遥测开关的强关联路径，且 `20.3155.1` 已把 `2220415149` 种子门设为静态默认开启并新增 `one-shot-config` 播种（§3.1–§3.2）。
2. **更新网络层拦截与分流规则（关键变更）**：
   - **必须拦截 `claude.ai/api/landfill/desktop/v1`**——仅拦 `*.ingest.us.sentry.io` 在 `20.3155.1` 上已完全失效。
   - 对 Desktop 进程或域（`claude.ai`、`api.anthropic.com`、`downloads.claude.ai`、`releases.claude.com`、`browser-intake-*.datadoghq.com`）设为 REJECT 或分配与 CLI 完全独立的出口节点/ASN。
3. **Desktop 应用层关断（勿依赖网页拒收）**：
   - 网页 `anthropic-consent-preferences` / GPC 仅挡 1p 一方事件，在 3p/BYOK 下无效且不挡 `landfill`/更新/`umberFinch`。
   - 须通过托管配置 / MDM（`/Library/Managed Preferences/com.anthropic.claudefordesktop.plist` 等）同时设置 `disableEssentialTelemetry: true`、`disableNonessentialTelemetry: true`、`disableNonessentialServices: true`、`disableAutoUpdates: true`，并保持 `otlpEndpoint` 为空。
   - **注意 macOS 联动**：CLI `2.1.358` 也会读 `com.anthropic.claudefordesktop.plist`，配置 MDM 时需一并核对策略项。
4. **CLI `2.1.358` 侧精确关断（基于实测抓包真值表）**：
   - 仅设 `DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` **不够**（API Key 模式仍发 5 个非推理端点，OAuth 模式仍发 7 个）。
   - 必须设 **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`** + `DISABLE_GROWTHBOOK=1` + **`CLAUDE_CODE_ATTRIBUTION_HEADER=0`**（剥离 `system[0]` 计费块与 `cch=`）。
   - **切勿同时设置 `CLAUDE_CODE_ENABLE_TELEMETRY=1`**（实测显式开启 OTel 会覆盖 `DISABLE_TELEMETRY=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`），且**切勿设置 `OTEL_RESOURCE_INCLUDE_HOST=1`**（会暴露 `IOPlatformUUID`/`/etc/machine-id` 与 `os.hostname()`）。
   - **OAuth 订阅 BYOK 硬限制**：若 CLI 使用 OAuth 订阅凭据连第三方 `ANTHROPIC_BASE_URL`，即使开全上述关断变量，仍无法阻止直连 `https://api.anthropic.com/api/oauth/profile` 与向第三方中继注入明文 `userEmail`——严格隔离场景下必须改用独立 `ANTHROPIC_API_KEY`（实测配 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 可使直连 `api.anthropic.com` 降为 **0**）。
5. **物理硬件码与主机名隔离**：不在匿名/隔离账号上启用 Cowork 远程设备注册（避免上行 `IOPlatformUUID` 派生的 `machine_id` 与 `ComputerName`），并避免开启 CLI 的 trusted-device 注册。
6. **已上报数据不可撤回**：将 Desktop 侧已明文上传的 `inference_host` 视为既成事实；高隔离要求下保证两端不共享出口 IP / ASN。

---

## 7. 静态不可判定项

相比旧基线，三项历史未决项已在本版关闭：`2220415149` 已查明静态默认开启、`ion-dist.asar` 本地 SPA 转发已由随包产物静态实证、CLI `host.id` 默认缺席已获本地回环抓包实证。当前剩余不可静态判定项如下：

- **远端 GrowthBook 门控的实时生产取值**：包括 Desktop 的 `4002574122`（控制 `umberFinch` 硬件证明）与 CLI `2.1.358` 的 `tengu_wiggly_dove`（控制 `x-claude-code-wiggly-dove` 及明文 git remote slug 上传，默认 `false`）、`tengu_gb_eval_authed_enable` 等，服务端可随时面向特定群体灰度开启而无需更新客户端。
- **`umberFinch` 挑战向量与 `resources/umber-finch.bin` 最终动态载荷**：实际启用的设备画像字段子集取决于服务端实时下发的挑战向量。
- **运行时网络分流状态**：两端是否命中同一出口 IP 取决于本机代理/VPN 规则。
- **服务端侧离线聚合行为**：服务端是否把 `sha256(ant-did)` 与 CLI `device_id`、`IOPlatformUUID` 派生 `machine_id` 或 `device_check_token` 做跨表关联，以及是否根据 UTC 请求到达时间分布反推用户真实时区（`[Inference]`，依赖「信封时间戳为 UTC 且服务端记录到达时间」前提），均属服务端黑盒，静态分析无法证实。
