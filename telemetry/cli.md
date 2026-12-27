# Claude Code CLI（linux-x64）— 遥测、身份与上行面（活文档）

**定位**：本篇是 Claude Code CLI **linux-x64 构建**的活文档，随版本更新维护，当前基线 **`2.1.358`**（含同期 `darwin-arm64` 跨平台静态对照与 20 组离线回环动态实测；保留 `2.1.301` 与 `2.1.283` 作为历史演进对照）。`darwin-arm64 2.1.283` 的首次全量审计结论**冻结**在 `telemetry/cli-mac.md`；Desktop / Android 素材分别为 macOS / Android 构建，见对应主题文档。

**审计对象**：官方发行制品 `https://downloads.claude.ai/claude-code-releases/<版本>/<平台>/claude`（Bun 单文件可执行体）。

- **当前基线 `2.1.358`（2026-12-27 审计，`BUNAOT01` Format-6 原生 AOT）**：
  - `linux-x64`：`sha256 = b4867406bbf4053e627d466a46dde08b509962e4f0cd240deefc08ed440617d5`（`326,460,080` 字节，与官方 `manifest.json` 逐字符一致）
  - （同版跨平台对照）`darwin-arm64`：`sha256 = 82c0947e258f28cc8531d6d37fb367f06f2731c9bc06368a54038250c34b8d89`（`339,743,312` 字节，三段拆分 Mach-O ARM64 PIC）
- **历史对照点 `2.1.301`（末期明文 JS 基线）**：`linux-x64` `sha256 = bc1aad9982c7b59c7d889ff92595d61cf46e0a6eae074cb551d932a989bcd222`（`267,955,384` 字节，`2,416` 明文 JS 模块）。
- **历史对照点 `2.1.283`（明文 JS 初始对照）**：`linux-x64` `sha256 = 1859583ce32920595c61ef868bee52e1b1594f7486db209935e01f1e5e804ae2`（`241,556,664` 字节，`2,137` 明文 JS 模块）。

**标注约定**：`[Observed]` = 有原文/字节偏移/反编译控制流或离线隔离抓包直接证据；`[Inference]` = 由代码推出并写明前提。与仓库其他文档一致。

**复验方式**：`2.1.358` 已迁至 `BUNAOT01` Format-6 原生 AOT（公开布局定义见 `oven-sh/WebKit` `AOTImageFormat.h`），不再包含可切分的明文 JS 模块。每条核心结论均提供**零私有工具依赖的公开复验手段**：未压缩 `sdata` 字面量检索（`grep -ao`）、二进制偏移/SHA-256 校验，以及标准 `unshare -r -n` + 本地 TLS 终止 HTTPS 代理（如 `mitmproxy`）离线抓包复现（详见 §1 与 `telemetry/deltas/2.1.358.md` §9）。旧版 `2.1.283`/`2.1.301` 明文模块复验注意 GNU `grep` 对 >4MB 文件存在 4MB 截断，请改用 `rg`。

---

## 0. 结论速览

| # | 问题 | 结论（`2.1.358` 基线） | 等级 | 公开复验 |
|---|---|---|---|---|
| 1 | `2.1.358` 还是明文 JS 打包吗 | **不再是。** 自 `2.1.301` 之后（约 `2.1.339` 起）迁至 Bun `1.5.0` **`BUNAOT01` Format-6 原生 AOT 机器码**（`linux-x64` 311.3 MiB / `326,311` 函数 / `IsObfuscated` `0x5657` / 剥离 `Positions`；`darwin-arm64` 324.0 MiB 三段拆分 PIC），并加装 `--no-env-options` 与 `--tls-extra-distrusted-keys` | `[Observed]` | `readelf -SW claude-2.1.358-linux-x64 \| grep '\.bun'`; §1 Python 校验 `BUNAOT01` 头 |
| 2 | 关掉遥测开关就能彻底切断对 `api.anthropic.com` 的非推理流量吗 | **不能。** 离线抓包实测：`DISABLE_TELEMETRY=1` / `DO_NOT_TRACK=1` 仍发 **5 条（API Key）或 7 条（OAuth）**非推理路由；即便是 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`，API Key 模式仍发 `policy_limits`（4–5×）与 `settings`（1–2×），OAuth 模式仍发 `GET /api/oauth/profile`（含 BYOK 场景！）；显式开 `CLAUDE_CODE_ENABLE_TELEMETRY=1` + OTLP 还会覆盖上述两个开关 | `[Observed]` | `unshare -r -n` + 本地 HTTPS 代理对照实验（见 `telemetry/deltas/2.1.358.md` §7.1 & §9） |
| 3 | 自定义 `ANTHROPIC_BASE_URL`（BYOK 中转）会直连 Anthropic 吗 | **会，且 API Key 与 OAuth 差距极大。** 不加开关时：API Key BYOK 仍发 **3 条直连 `api.anthropic.com` 请求**（GrowthBook 明文泄露 `apiBaseUrlHost`、`directory/server-urls`、294 KB 1P 批次，但 `x-api-key` 未泄露）；OAuth BYOK 发出 **9 条直连请求**（8 条带 `Bearer`，同时泄露中转域名与真实账号/组织信息）。加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 后，API Key BYOK 归零，**OAuth BYOK 仍漏 1 条带 `Bearer` 的 `GET /api/oauth/profile`** | `[Observed]` | 同上离线代理设置 `ANTHROPIC_BASE_URL=https://custom-relay.example.test` |
| 4 | OAuth 订阅模式与 API Key 模式的最大隐私差异是什么 | **OAuth 订阅模式每次 `/v1/messages` 都会把用户明文邮箱注入 `messages[0]` 的 `<system-reminder># userEmail` 块**——不受任何遥测开关控制，且会随 BYOK 请求发给第三方中转！同时向 OTel 每条记录注入 `user.email` 等 5 个身份属性、向 1P 批次注入 `auth` 与 `subscription_type` | `[Observed]` | 本地代理捕获 OAuth 登录态下的 `/v1/messages` 请求体与 OTel `/v1/logs` |
| 5 | `x-anthropic-billing-header` 与 `cch=` 是什么，能关吗 | 注入在 `system[0]` 的 22 键计费/追踪块，其中 `cch=<5-hex>` 由 **Bun 原生 HTTP 层**对剔除 `model`/`fallbacks`/`max_tokens`/`fallback_credit_token` 后的请求体做 `XXHash64(..., seed=0x4d659218e32a3268) & 0xfffff` 原地回填（1P 与 Vertex 发送，自定义 base URL 自动剥离）。设 **`CLAUDE_CODE_ATTRIBUTION_HEADER=0`** 可整块剥离（但不影响 `x-claude-*` HTTP 头与 `metadata.user_id`） | `[Observed]` | `telemetry/deltas/2.1.358.md` §9 第 3 条校验二进制偏移 `0x1c25f13` 与排除串 |
| 6 | 新增的代号请求头 `x-claude-code-wiggly-dove` / `sandy-plover` 发什么 | **`x-claude-code-wiggly-dove`** = **`anthropic-sampling-declaration` 的混淆别名**（SHA-256 常量硬编码实证），受 GrowthBook `tengu_wiggly_dove`（默认关）远程开启——离线模拟返回 `tengu_wiggly_dove=true` 已实抓到真实线缆头 `v=1, yw=jm, hg=wm, yl=qi, ob="2.1.358", ...`，以 2 字母混淆键编码 19 项沙箱/权限/环境字段并**明文携带 git remote slug (`jy=`)**；**`x-claude-code-sandy-plover`** 在 1P 每次请求上报已用工具 JSON 清单（实测 `[]` → `[{"name":"Read"}]`），`x-claude-code-prev-tool-durations` 上报上轮工具耗时 | `[Observed]` | `printf 'anthropic-sampling-declaration' \| sha256sum` 与本地模拟 GrowthBook 返回 `tengu_wiggly_dove=true` |
| 7 | CLI 读取并上报真实硬件码 `host.id` 吗 | **默认不读也不报；新增显式 opt-in 开关 `OTEL_RESOURCE_INCLUDE_HOST`。** 默认离线抓包 OTel 资源仅含 6 键（无 `host.id`）；但显式设置 `OTEL_RESOURCE_INCLUDE_HOST=1` + 启用 OTel 时，会读取 `/etc/machine-id`（macOS 为 `IOPlatformUUID`）与 `os.hostname()` 并随 OTLP 上报。另两处 `/etc/machine-id` 读取仅限本地锁文件与本地 `pidDomain` 进程清扫 | `[Observed]` | `grep -aoc 'OTEL_RESOURCE_INCLUDE_HOST' claude-2.1.358-linux-x64`（应为 1）；离线抓包 OTel `/v1/logs` |
| 8 | Sentry / Statsig 在 `2.1.358` 存在吗 | **仍不存在。** `Sentry.init` 在 Linux/Darwin 均为 0 命中；二进制中仅出现 1 次 `o1158394.ingest.us.sentry.io` 已证伪为假阳性——它仅属于 `EGRESS_NOT_PROBED` 沙箱出网白名单目录文本，CLI 无 Sentry SDK。Statsig 同样无 SDK 与出口 | `[Observed]` | `grep -aoc 'Sentry\.init' claude-2.1.358-linux-x64`（0）；`grep -ao 'EGRESS_NOT_PROBED'`（1） |
| 9 | `linux-x64` 与 `darwin-arm64` 指纹面一样吗 | **有显著分化。** macOS 构建额外内嵌 `computer-use-input.node` 与 `computer-use-swift.node`（链接 `ScreenCaptureKit`/`IOKit`/`AppKit`），包含 `readsAppListsForRefusals`（`listInstalledApps`/`listRunningApps`）、`/usr/sbin/scutil`、Keychain 溢出分块，且 MDM **同时读取 `com.anthropic.claudecode.plist` 与 `com.anthropic.claudefordesktop.plist`**；双端 `os.networkInterfaces()` 均只检 GCE `/^42:01/`，不报 MAC/VPN | `[Observed]` | `grep -aoc 'readsAppListsForRefusals' claude-2.1.358-{linux-x64,darwin-arm64}`（`0` vs `1`） |
| 10 | `tengu_*` 事件增长了多少，单次会话发多少数据 | `2.1.301 → 2.1.358`（Linux）：`3,060 → 4,989`（**`+2,197 / -268`，+63.0%**），新增 Google Drive / Gmail / M365 MCP 附件追踪、反滥用分类器与记忆目录事件。单次 2 轮默认会话实测发出 **172 条（71 种，~334 KB）**，含代理/自签 CA 探测字段（`https_proxy`/`extra_ca_certs`）及文件读内容 64-hex SHA-256（`contentHash`） | `[Observed]` | `telemetry/deltas/2.1.358.md` §5 |

---

## 1. 素材与复现

**官方制品**：`https://downloads.claude.ai/claude-code-releases/<版本>/manifest.json` 列出 8 个平台条目（`darwin-arm64` / `darwin-x64` / `linux-arm64` / `linux-x64` / `linux-arm64-musl` / `linux-x64-musl` / `win32-x64` / `win32-arm64`），逐条给出 `binary`、`size`、`checksum`，顶层含 `commit`、`buildDate`。下载 URL 为 `<版本>/<平台>/<binary>`，无归档包装。

### 1.1 两代打包格式与复验规则

**第一代（`<= 2.1.301`，明文 JS 模块流）**：
二进制内部有一段以单字节 `0x00` 分隔的明文源码区，起点为「前一个字节为 `0x00` 的 `// @bun @bytecode`」，逐段切分编号为 `mod-0000.js …`（编号为本仓库约定，非上游名）。该规则在 `2.1.283` 与 `2.1.301` 的 darwin/linux 四份构建上稳定成立。

**第二代（约 `2.1.339` 起，当前基线 `2.1.358`：`BUNAOT01` Format-6 原生 AOT）**：
二进制不再携带明文 JS 模块流，而是由 Bun `1.5.0` 将全部 JS 预编译为原生机器码并封装进 ELF `.bun` 节（Linux）或三段拆分 Mach-O `__BUN` / `__BUN_CODE` / `__BUN_DATA`（macOS ARM64），镜像头以魔数 `BUNAOT01` 起始、格式版本 `6`（`abi=6.3`）、`flags=0x5657`（含 `IsObfuscated`），且源码 `Positions` 表被剥离。宿主另带独立的 AOT 运行时描述节（含 `BUNAOTRT` 651 项，FNV-1a `0xcb270591`，以及 `BUNAOTTB`）。

公开格式规范详见上游开源仓库 `oven-sh/WebKit`：
- `Source/JavaScriptCore/aot/image/AOTImageFormat.h`（镜像头、28 个节目录、`StringHeaders` 24B 绝对指针 vs 8B PIC 偏移、`IsObfuscated` 等标志位）
- `Source/JavaScriptCore/aot/image/AOTProgramTables.h`（ES6 类表与预编译对象形状表）
- `Source/JavaScriptCore/aot/image/AOTStubKey.h`（运行时桩表）

**关键复验注意点**：
1. 直接对 `2.1.358` 二进制运行 `strings` / `grep -ao` **只能看到未压缩的 `sdata` 字符串**，无法直接检索约 8 万条 Huffman 压缩串、`Packed` 串与 `InlinedStrings`，因此「`grep` 0 命中」不能直接等同于「功能不存在」，须结合 AOT 字符串表解码或离线抓包交叉验证。
2. **动态离线复验（推荐且零私有工具依赖）**：在 Linux 上用 `unshare -r -n` 拉起无外网命名空间（仅启用 `lo`），运行本地 TLS 终止 HTTPS 代理（如 `mitmproxy`）与模拟 Anthropic HTTPS 应答器，通过 `HTTPS_PROXY` + `SSL_CERT_FILE` + `NODE_EXTRA_CA_CERTS` + 哑凭据（`ANTHROPIC_API_KEY=DUMMY-TEST-KEY` 或合成清洁室 `~/.claude.json`）驱动官方二进制，即可零风险逐条复验本文的全部出站路由、请求头、计费块与开关行为。

### 1.2 历代基线规模对照（`[Observed]`）

| 版本与平台 | 形态 | 文件体积 | 载荷规模 | sha256（前 16） |
|---|---|---|---|---|
| `2.1.283` `linux-x64` | 明文 JS 模块流 | `241,556,664 B` | `2,137` 模块 / `39.88 MB` JS | `1859583ce3292059` |
| `2.1.301` `linux-x64` | 明文 JS 模块流 | `267,955,384 B` | `2,416` 模块 / `46.37 MB` JS | `bc1aad9982c7b59c` |
| **`2.1.358` `linux-x64`** | **`BUNAOT01` Format-6 AOT（ELF x64）** | **`326,460,080 B`** | **`232.0 MB` AOT（`326,311` 函数 / `401,880` 串）** | **`b4867406bbf4053e`** |
| （对照）`2.1.358` `darwin-arm64` | **`BUNAOT01` Format-6 AOT（Mach-O PIC）** | **`339,743,312 B`** | **`260.7 MB` AOT（`327,278` 函数 / `405,994` 串）** | **`82c0947e258f28cc`** |
| （历史对照）`2.1.283` `darwin-arm64` | 明文 JS 模块流 | — | `2,153` 模块 / `40.10 MB` JS | `d8cb1e5c79684cc1` |

各平台/架构均为独立打包（`2.1.283` 同版 darwin 两架构间已有 2052/2153 个模块因压缩标识符重排而字节不同；`2.1.358` 则在 AOT 阶段引入平台死代码消除与平台专属 NAPI 原生插件，如 macOS 独占的 `computer-use-swift.node` 与钥匙串事件）。

---

## 2. 与 `cli-mac.md` 的锚点迁移（含 `2.1.358` AOT 状态）

`telemetry/cli-mac.md` 记录了 `2.1.283`（darwin-arm64）的全量审计结论。随着 `2.1.358` 迁入 AOT 机器码，**所有包含 JS 语法或压缩标识符的源码片段锚点均已失效**，但核心行为结论在 `2.1.358` 上已通过反编译与离线抓包重新核验。下表同时保留 `2.1.283`/`2.1.301` 历史明文命中数与 `2.1.358` 的行为现状（`[Observed]`）：

| `cli-mac.md` 结论 | `2.1.283`/`2.1.301` 明文锚点（命中） | `2.1.358` 现状与公开复验方式 |
|---|---|---|
| Provider 分类读 `CLAUDE_CODE_USE_*`、不读 `ANTHROPIC_BASE_URL` | `CLAUDE_CODE_USE_BEDROCK?"bedrock"`（1/1） | **维持成立**；离线代理配置 `ANTHROPIC_BASE_URL` 仍触发 1P 批次与 GrowthBook |
| `apiBaseUrlHost` 明文上报自定义中转域名 | `new URL(e).host;return n==="api.anthropic.com"?void 0:n`（0/1） | **维持成立**；离线代理实测 `POST /api/eval/sdk-*` 明文上报 `"apiBaseUrlHost": "custom-relay.example.test"` |
| `userID` / `machineID` 为随机生成、非硬件码 | `setGeneratedMachineID`（3/3） | **维持成立**；清洁室首次启动写入随机 64-hex |
| OTel `host.id` 真实硬件码处理 | `ATTR_HOST_ID]:cA.getMachineId()`（0/1） | **行为升级**：新增 opt-in 开关 `OTEL_RESOURCE_INCLUDE_HOST`（默认不读不报，离线 OTel 实测 100% 缺席；设为 `1` 时读取并上报，见 §3.1） |
| 1P 事件 `email` 死字段 / OTel `user.email` | `email(){return}async emailAsync(){return}`（1/1） | 1P `event_data.email` 仍为空；但 **OAuth 订阅模式会在每次 `/v1/messages` 的 `messages[0]` 注入明文邮箱**，并在 OTel 注入 `user.email` |
| `metadata.user_id` 随每次 `/v1/messages` 发送 | `...y&&{parent_session_id:y},...w&&{tk:w}}`（0/1） | **维持成立**；且自定义 base URL 下额外追加 `cc_entrypoint`，OAuth 模式下填入真实 `account_uuid` |
| Desktop 拉起注入 `anthropic-client-platform: desktop_app` | `e["anthropic-client-platform"]="desktop_app"`（1/1） | **维持成立**；另增 `x-cowork-enrollment` 与 HIPAA 态剥离 `anthropic-beta` |
| 无 Sentry / 无 Statsig | `Sentry.init`（0/0） | **维持成立**（`2.1.358` 双平台 `Sentry.init` 均 0 命中；`o1158394.ingest.us.sentry.io` 仅存在于 `EGRESS_NOT_PROBED` 白名单常量） |
| 辅助端点头与 `x-service-name` | `"anthropic-version":"2023-06-01","anthropic-client-platform":`（9/10） | **维持成立**；OAuth 组织端点附加 `anthropic-client-platform: claude_code_sdk` 与 `x-organization-uuid` |
| `env` 采集 EC2 / Docker 文件信号 | `fileSignals:[["aws-ec2"`（1/1） | **维持成立**；离线 1P 批次实测上报 25 键 `env` 含 `deployment_environment` |

---

## 3. 版本变动记录

### 3.1 `2.1.301 → 2.1.358`（跨 57 版，2026-12-27 静态逆向 + 20 组离线回环实测）`[Observed]`

完整数据、偏移校验与 20 组实验明细见 [`telemetry/deltas/2.1.358.md`](deltas/2.1.358.md)。核心变动摘要：

1. **打包架构彻底转型（明文 JS → `BUNAOT01` Format-6 原生 AOT）**：
   - `linux-x64`（`326.5 MB` ELF，`326,311` 函数，`401,880` 字符串）与 `darwin-arm64`（`339.7 MB` 三段拆分 Mach-O PIC，`327,278` 函数，`405,994` 字符串）均设置 `IsObfuscated`（`flags=0x5657`）、剥离源码行号 `Positions`，内置 `--zero-fill-buffers --no-crash-report-upload --tls-extra-distrusted-keys=... --no-env-options` 与 `leak-scan-canary.js`。
2. **`2.1.301` 全部 3 项 `PENDING.md` 疑点结案**：
   - **`host.id`**：新增显式开关 **`OTEL_RESOURCE_INCLUDE_HOST`**。默认关闭，不读不报（离线 OTel `/v1/logs` 与 `/v1/metrics` 实测 `resource.attributes` 仅 6 键，无 `host.id`）；显式置 `1` 且开启 OTel 时，读取 `os.hostname()` 与 `/etc/machine-id`（macOS 为 `IOPlatformUUID`）并随 OTLP 上报。其余两处 `/etc/machine-id` 读取仅用于本地任务锁与本地 `pidDomain` 进程清扫。
   - **`anthropic-workspace-id`**：仅限 Managed Agents Beta SDK（`managed-agents-2026-04-01`，显式 `params.workspace_id`）及 Console `user_oauth` 配置文件，无自动环境变量注入，常规 `/v1/messages` 不发送。
   - **`ANTHROPIC_ENVIRONMENT_ID/KEY`、`ANTHROPIC_WORK_ID/SECRET`**：仅在 Managed Agents `environments-worker` 运行器内读取（base64url 解码 `ANTHROPIC_WORK_SECRET` 取 `sessions_token` 以 Bearer 访问 `api.anthropic.com`），常规本地 CLI 不触达。
3. **`x-anthropic-billing-header`（22 键）与原生 Bun `cch=` 校验和**：
   - `system[0]` 注入 `x-anthropic-billing-header:` 块（含 `cc_version`、`cc_entrypoint` 及 12 个 1P 追踪键）；其中 `cch=00000;`（1P 与 Vertex 输出，自定义 base URL 剥离）在原生 Bun HTTP 序列化层经 `XXHash64(..., seed=0x4d659218e32a3268) & 0xfffff`（剔除 `model`/`fallbacks`/`max_tokens`/`fallback_credit_token` 4 键）原地覆写，离线抓包 4/4 请求 100% 验算一致。设置 **`CLAUDE_CODE_ATTRIBUTION_HEADER=0`** 可整块移除（不影响 HTTP 头与 `metadata.user_id`）。
4. **新增高隐私信号自定义请求头**：
   - **`x-claude-code-wiggly-dove`**：硬编码 SHA-256 常量 `983fad3bbb6cff8714b9f0c8bce0d76386cabd5e65e046625c159df3b953f99d` 证实为 **`anthropic-sampling-declaration` 的混淆别名**。受 GrowthBook `tengu_wiggly_dove`（默认 `false`）远端门控，激活后以 2 字母混淆键编码 19 项运行姿态/沙箱/权限/出网字段为 RFC 8941 字典，并**以明文 `jy="<gitOrigin>"` 上报 git 仓库 remote slug**。
   - **`x-claude-code-sandy-plover`**（1P 已用工具 JSON 数组，实测 `[]` → `[{"name":"Read"}]`）、**`x-claude-code-prev-tool-durations`**（上轮工具耗时 `Read=7`）、**`x-claude-code-own-history`**（1P 纯净历史证明）、**`x-cc-tender-quilt`**（入站响应头 `"1"` 激活静默回退）、**`x-claude-code-managed-settings-checksum`**（网关提示头下上报企业策略校验和）、**`x-claude-code-prompt-id`**、**`x-claude-code-request-class`**、**`x-claude-1p-request-class`**、**`x-client-request-id`**（逐次重试换新）。`x-claude-code-hook-deny` 证实仅为本地合成 403 响应标识，不发网。
5. **离线抓包实测：开关真值表、BYOK 直连泄露与 OAuth 明文邮箱注入**：
   - **`DISABLE_TELEMETRY=1` / `DO_NOT_TRACK=1`**：仅关停 GrowthBook、1P 事件批次与 `metrics_enabled`，API Key 仍发 5 条、OAuth 仍发 7 条非推理控制面请求。
   - **`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`**：API Key 模式仍带 `x-api-key` 发 `policy_limits`（4–5×）与 `settings`（1–2×）；OAuth 模式仍带 `Bearer` 发 `GET /api/oauth/profile`——**即使在自定义 `ANTHROPIC_BASE_URL` BYOK 模式下依然直连 `api.anthropic.com` 发出该请求**！
   - **OTel 优先级覆盖**：显式设置 `CLAUDE_CODE_ENABLE_TELEMETRY=1` + OTLP 环境变量时，`/v1/logs` 与 `/v1/metrics` 穿透并覆盖上述两个关闭开关。
   - **BYOK 直连泄露**：不加开关时，API Key BYOK 产生 3 条匿名直连请求（含 GrowthBook 明文泄露中转域名、`x-api-key` 未漏），加 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 归零；OAuth BYOK 产生 9 条直连请求（8 条带 `Bearer`，绑定泄露中转域名与真实账号/组织信息），加开关后仍漏 `GET /api/oauth/profile`。自定义 base URL 会自动剥离 `cch=` 与 6 个 1P 专属请求头。
   - **OAuth 订阅模式明文邮箱注入**：OAuth 订阅态在**每一次 `/v1/messages` 的 `messages[0]` 注入 `<system-reminder># userEmail` 明文邮箱**——不受任何遥测开关控制，且会直接发往第三方 BYOK 中转；同时向 OTel 每条记录注入 `user.email` 等 5 个身份属性。
   - **后量子 TLS 指纹**：3 套内部 HTTP 栈（Bun `fetch`、`axios`/`node:https`、无 ALPN 的 OTel exporter）均优先协商 **`X25519MLKEM768`** 且仅提供 `http/1.1`（无 `h2`），对应 3 个固定 `JA4` 指纹。
6. **`tengu_*` 暴增 63% 与 Sentry 假阳性证伪**：
   - Linux `tengu_*` 由 `3,060` 增至 `4,989`（`+2,197 / -268`），新增 Google Drive / Gmail / Microsoft 365 MCP 附件消费追踪等事件；单次默认 2 轮会话实测发出 172 条（71 种，~334 KB），含代理/自签 CA 标记（`tengu_api_retry`）、WSL2 注册表探测（`tengu_managed_settings_os_read`）与读取文件内容的 64-hex SHA-256（`tengu_file_operation:contentHash`）。
   - 确认 CLI 依然**无 Sentry SDK**（`o1158394.ingest.us.sentry.io` 仅位于 `EGRESS_NOT_PROBED` 沙箱出网白名单目录常量中）。
7. **跨平台分化（`darwin-arm64` 独占面）**：
   - macOS 额外内嵌 `computer-use-input.node`（3.21 MB）与 `computer-use-swift.node`（4.56 MB，含 `ScreenCaptureKit` / `IOKit` / `AppKit`），提供 `readsAppListsForRefusals`（`listInstalledApps`/`listRunningApps` + TCC 检查）、`/usr/sbin/scutil` 计算机名、钥匙串溢出分块，且企业 MDM **同时读取 `com.anthropic.claudecode.plist` 与 `com.anthropic.claudefordesktop.plist`**。

### 3.2 `2.1.283 → 2.1.301`（历史记录，跨 18 版，2026-10-17 起可得）`[Observed]`

完整数据见 [`telemetry/deltas/2.1.301.md`](deltas/2.1.301.md)（明文 JS 时代的末期基线 diff）：

- 模块 `2,137 → 2,416`（`+279`），JS 载荷 `39.9 MB → 46.4 MB`（`+6.49 MB`）；0 个模块跨版本字节级相同，82（旧）/ 84（新）个仅标识符改名。
- 双引号字面量 `+90,574 / −73,268`（带界正则与标识符紧正则并集口径）；`tengu_*` 事件名 `+548 / −117`；env 式属性访问 `+198 / −28`。
- 首次引入 `anthropic-workspace-id` 与 `ANTHROPIC_WORK_SECRET` 等托管工作器凭据项（三项疑点均已在 §3.1 `2.1.358` 中彻底查清结案）。

---

## 4. 后续待办

截至 `2.1.358`，原 `2.1.301` 留下的全部 3 项未决事项（`host.id` 丢弃侧、`anthropic-workspace-id`、`ANTHROPIC_ENVIRONMENT_*/WORK_*`）均已结案（见 [`telemetry/deltas/PENDING.md`](deltas/PENDING.md)）。剩余跟踪项：

1. 实测新增环境变量 `CLAUDE_CODE_SKIP_PROFILE` 在未缓存 `oauthAccount` 的 OAuth BYOK + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 下能否阻断 `GET /api/oauth/profile` 直连泄露（已实测缓存态下 `# userEmail` 提示词注入仍照常发生）。
2. 随后续版本持续跟踪 `BUNAOT01` AOT 构建的通道与开关演进；如 `telemetry/cli-mac.md` 中未在本篇单列的旧细项（如 Datadog 批处理常量或 HIPAA 逐字段校验表）发生变动，逐步补齐至 `2.1.358+` 基线。
3. 补充 Windows `win32-x64` 官方构建的独立实机/离线代理核验。
