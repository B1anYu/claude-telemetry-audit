# Claude Code CLI（linux-x64）— 遥测、身份与上行面（活文档）

**定位**：本篇是 Claude Code CLI **linux-x64 构建**的活文档，随版本更新维护，当前基线 **2.1.301**。darwin-arm64 2.1.283 的一次性审计结论**冻结**在 `telemetry/cli-mac.md`，不再随版本更新；两篇的锚点迁移关系见 §2。Desktop / Android 素材分别为 macOS / Android 构建，与本文无关。

**审计对象**：官方 linux-x64 制品 `https://downloads.claude.ai/claude-code-releases/<版本>/linux-x64/claude`（bun 单文件 ELF）。

- 基线 **2.1.301**：`sha256 = bc1aad9982c7b59c7d889ff92595d61cf46e0a6eae074cb551d932a989bcd222`（与官方 manifest 逐字符一致；npm `@anthropic-ai/claude-code@2.1.301` 的 `bin/claude.exe` 与该制品逐字节相同，267,955,384 字节）。
- 对照点 **2.1.283**：`sha256 = 1859583ce32920595c61ef868bee52e1b1594f7486db209935e01f1e5e804ae2`（241,556,664 字节）。

**标注约定**：`[Observed]` = 有原文/定位串证据；`[Inference]` = 由代码推出并写明前提。与仓库其他文档一致。

**复验方式**：模块树在本地 `cli-linux/<版本>/modules/`（gitignore，重建规则见 AGENTS.md *Reproduction Path* 与本文 §1）。模块多为单行大文件，先 `rg` 定位串再小范围读取；GNU `grep` 对 >4MB 文件只扫前 4MB、尾段静默丢失，勿用 `grep` 对整目录盲跑下「0 命中」结论。

---

## 0. 结论速览

| # | 问题 | 结论 | 等级 | 复验 |
|---|---|---|---|---|
| 1 | win / mac / linux 是同一份 bundle 吗 | **不是。** 官方 manifest 列 8 个平台条目（含 win32-x64/arm64 的 `claude.exe`），尺寸与校验和互不相同；同版本不同平台的内嵌 JS 也不同——2.1.283 上 darwin-arm64 2153 模块 vs linux-x64 2137 模块，且 2052/2153 个模块在 darwin 两架构间即字节级不同（多为仅压缩标识符改名） | `[Observed]` | 比对 `manifest.json` 各条目；`rg -c '@bun @bytecode' cli-linux/2.1.283/modules/` |
| 2 | `cli-mac.md` 的锚点在 linux 构建上还能用吗 | **分三类**：纯字面量锚点直接平移（§2 表 A，19 条抽测中 10 条在 283/301 双命中）；含压缩标识符的锚点全部失效（表 B，8 条 0 命中）；个别短名锚点版本间漂移（表 C）。**引用 cli-mac.md 结论前先过 §2 的表** | `[Observed]` | §2 各行自带命中数 |
| 3 | 每次 CLI 更新 bundle 变化多大 | 2.1.283→2.1.301（跨 18 版）：模块 2137→2416，JS 载荷 39.9MB→46.4MB；字面量 +54,376/−42,243，其中 `tengu_*` 事件名 +578/−206；env 式属性访问 +198 | `[Observed]` | §3 首条记录 |
| 4 | Sentry / Statsig 在 linux 构建里存在吗 | **不存在**（同 mac 审计）。`Sentry.init` 在 283/301 均为 0 命中 | `[Observed]` | `rg -c 'Sentry\.init' cli-linux/2.1.301/modules/`（应为 0） |
| 5 | linux 构建的模块切分规则与 mac 相同吗 | **相同**：`\x00` + `// @bun @bytecode` 起切、按单字节 `\x00` 分隔。该规则已在 darwin-arm64 / darwin-x64 / linux-x64 2.1.283 / linux-x64 2.1.301 四个构建上验证稳定 | `[Observed]` | §1 切分规则 |

---

## 1. 素材与复现

**制品**：`https://downloads.claude.ai/claude-code-releases/<版本>/manifest.json` 为官方清单，含 8 个平台条目（darwin-arm64 / darwin-x64 / linux-arm64 / linux-x64 / linux-arm64-musl / linux-x64-musl / win32-x64 / win32-arm64），逐条目给 `binary`（darwin/linux 为 `claude`、win32 为 `claude.exe`）、`size` 与 `checksum`，另有顶层 `commit`、`modsCommit`、`buildDate`。下载 URL 为 `<版本>/<平台>/<binary>`，无归档无包装。

**切分规则**（与 `cli-mac.md` 的 mac 规则相同）：二进制内部有一段明文源码区。可靠起点是「**前一个字节为 `0x00` 的那个 `// @bun @bytecode`**」，从该处起按单字节 `0x00` 切分，直到出现不以该注释开头的片段为止。banner 在运行时代码字符串里另有假阳性，不可用全文计数。切分产物按顺序编号 `mod-0000.js …`，编号是本仓库约定，非上游名字，跨版本不对应。

**规模**（`[Observed]`）：

| 版本 | 模块数 | JS 载荷字节 | sha256（前 16） |
|---|---|---|---|
| 2.1.283 linux-x64 | 2137 | 39,883,741 | `1859583ce3292059` |
| 2.1.301 linux-x64 | 2416 | 46,374,474 | `bc1aad9982c7b59c` |
| （对照）2.1.283 darwin-arm64 | 2153 | 40,103,366 | `d8cb1e5c79684cc1` |
| （对照）2.1.283 darwin-x64 | 2153 | 40,095,714 | `c896d2aee12ff4d9` |

**各构建相互独立的证据**（结论速览 #1 的展开）：同版本 2.1.283 的 darwin-arm64 与 darwin-x64 之间，2153 个模块有 2052 个字节级不同，其中 1971 个**长度完全相同**——差异是 minifier 分配的短标识符（如 `Mr`→`Dr`、`Le`→`Me`）与重打包的 content-hash 文件名（`chunk-020tq8de.js`→`chunk-004kc92e.js`）；linux-x64 与 darwin 连模块数都不同（2137 vs 2153），模块组成与顺序均有增删。**推论**：每个平台/架构是独立的一次打包，`cli-mac.md` 的标识符级锚点不适用本平台，纯字面量锚点可平移（§2）。

---

## 2. 与 `cli-mac.md` 的锚点迁移

对 `cli-mac.md` 结论速览表的 19 条复验锚点在两棵 linux 树上批量回放（2026-10-24，`[Observed]`；表中 N/N 为 2.1.283/2.1.301 命中次数）：

**A. 直接平移（双版命中，可直接引用）**

| 锚点 | 283/301 | 对应 cli-mac.md 结论 |
|---|---|---|
| `CLAUDE_CODE_USE_BEDROCK?"bedrock"` | 1/1 | provider 分类读 `CLAUDE_CODE_USE_*` |
| `setGeneratedMachineID` | 3/3 | `machineID` 为随机生成、非硬件码 |
| `email(){return}async emailAsync(){return}` | 1/1 | `email` 字段为空实现（死字段） |
| `fileSignals:[["aws-ec2"` | 1/1 | `env` 采集的 EC2/docker 文件信号 |
| `ErrorTrackingCapReached: per-process cap of` | 1/1 | Datadog 错误追踪 100 条上限哨兵 |
| `TOKEN_URL:"https://platform.claude.com/v1/oauth/token"` | 1/1 | OAuth 端点常量 |
| `isLocalAgentMode:process.env.CLAUDE_CODE_ENTRYPOINT==="local-agent"` | 1/1 | 入口类型标记 |
| `Claude Code on ` | 67/55 | 主机名上行仅 display_name 两处 |
| `function r(n){return n` | 2/2 | 本 build 脱敏函数为恒等函数（短名 `r`/`n` 碰巧稳定，引用时以表 C 为戒） |
| `Sentry.init` | **0/0** | 负面锚点：无 Sentry，结论维持 |

**B. 标识符绑定 → 已在 linux 301 基线重定位（2026-10-24，`[Observed]`）**

mac 构建的压缩名在 linux 上全部更换，但下列结论均在 301 树找到对应实现；下表为重定位后的锚点（N/N = 2.1.283/2.1.301 命中数；标 0/1 者含 301 的压缩名，属**版本绑定**锚点，换版须重定位——正是 §3 逐版「锚点健康检查」要复跑的对象）：

| cli-mac.md 结论 | linux-x64 重定位锚点 | 283/301 | 备注 |
|---|---|---|---|
| provider 分类读 `CLAUDE_CODE_USE_*`（原 `Ie()`） | `?"bedrock":a.CLAUDE_CODE_USE_FOUNDRY?"foundry"` | 1/1 | 301 中分类函数为 `xe()`；旁证 `xe()!=="firstParty"` |
| `apiBaseUrlHost` = `ANTHROPIC_BASE_URL` 的 host | `new URL(e).host;return n==="api.anthropic.com"?void 0:n` | 0/1 | host 提取器对 `api.anthropic.com` 显式返回空——**只有非第一方 host 会上报**，与 mac 结论一致 |
| OTel `hostDetector` 读硬件码 | `ATTR_HOST_ID]:cA.getMachineId()` | 0/1 | 「读后在资源合并处被丢弃」的另一半证据尚未在 linux 复验 |
| 模型请求 `metadata.user_id`（512 上限） | `...y&&{parent_session_id:y},...w&&{tk:w}}` | 0/1 | 组装处带回退链 `_(v).length>el)v=S}return{user_id:_(v)}`（超限逐级丢字段） |
| GrowthBook 用户属性（含 `apiBaseUrlHost`） | `...e.apiBaseUrlHost&&{apiBaseUrlHost:e.apiBaseUrlHost}` | 0/1 | 属性含 `id`/`sessionId`/`deviceID`/`platform`/`apiBaseUrlHost`/`organizationUUID`… |
| 错误文本归一化器（截 500 + 替换） | `return e.slice(0,500).replace(/https?:\/\/\S+/gi,"<url>")` | 1/1 | 301 中为 `cJe()`，正则替换链开头 |
| 辅助端点头构造（原 `Nw()`） | `"anthropic-version":"2023-06-01","anthropic-client-platform":` | 9/10 | 301 中构造函数为 `B$t()` |
| Desktop 拉起注入 `desktop_app` 头 | `e["anthropic-client-platform"]="desktop_app"` | 1/1 | **结论在 linux 成立**；mac 锚点 0 命中只因写法不同（赋值式 vs 对象字面量式） |

**命名陷阱**：压缩名跨构建不唯一——mac 构建里 `Tx(` 是 `metadata.user_id` 的组装调用，301 linux 里 `Tx(` 却是辅助端点的 User-Agent 头包装（`function Tx(e){return{"User-Agent":gs(),...`）。**锚点里永远不要依赖压缩名**；上表含名字的条目均已标注版本绑定。

**C. 版本间漂移（曾命中、后失效——短名锚点不稳定的实证）**

| 锚点 | 283/301 | 说明 |
|---|---|---|
| `live_cwd:o(oe())` | 1/**0** | 2.1.283 命中、2.1.301 失效：压缩名随版本重排。教训：**锚点一律优先纯字面量**；本表 A/B 的命中数本身也需随版本复跑 |

---

## 3. 版本变动记录

每版更新追加一条；自动产出机制设计中（见仓库讨论），首条为手工全量 diff：

### 2.1.283 → 2.1.301（跨 18 版，2026-10-17 起 npm 可得）

`[Observed]`（全量字面量 diff + 标识符规范化比对，方法见 §1）：

- 模块 2137→2416（+279），JS 载荷 +6.49MB；0 个模块跨版本字节级相同，85 个在标识符规范化后相同（仅改名）。
- 字面量 +54,376 / −42,243。`tengu_*` 事件名 **+578 / −206**（新增如 `tengu_api_custom_529_overloaded_error`、`tengu_auto_mode_tool_check_verdict_held`、`tengu_bg_allow_bypass_unconsented_ignored`）。
- env 式属性访问 +198 / −28，新增含 `ANTHROPIC_ENVIRONMENT_ID`、`ANTHROPIC_ENVIRONMENT_KEY`、`ANTHROPIC_WORK_ID`、`ANTHROPIC_WORK_SECRET`、`CCR_AGENT_PROXY_{CA_CERT_B64,CA_WATCH_ENABLED,STANDALONE_URL,TOKEN_FILE_DESCRIPTOR}`、`CLAUDE_CODE_AUTO_MODE_TIER` 等（含文档/补全类噪声，逐条语义待基线移植时确认）。
- 新字面量样本：疑似新头 `anthropic-workspace-id`、`session_transition`、新模型名 `claude-sonnet-5-5` 与 `VERTEX_REGION_CLAUDE_*`。
- **注意**：以上为 18 版累积差，不代表单版变化量；逐版相邻 diff 的噪声会小一到两个数量级。

---

## 4. 基线移植待办

§2 表 B 的 8 条标识符绑定结论已于 2026-10-24 在 301 树重定位完毕（上表）。剩余工作：

1. `cli-mac.md` 主题章节（通道 A–I、标识符、上行字段、开关矩阵、负面清单）的整章移植——以 §2 锚点为入口，在 301 树逐条核验后再标 `[Observed]`。
2. `host.id`「读后在资源合并处被丢弃」的丢弃侧证据（表 B 第 3 行只覆盖读取侧）。
3. §2 各表命中数与 §3 记录随每版更新复跑（自动化管线规划中，见 §3 引言）。

移植完成前，CLI 的完整行为结论以 `telemetry/cli-mac.md` 为准（其逻辑层结论按 §1 的独立性证据可作 `[Inference]` 参考）。
