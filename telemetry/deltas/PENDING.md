# 未决事项（滚动队列）

> 每版由管线或人工对照分析维护（判读层写入、复核证实后转入已结案区）。格式：`- [<版本>] 疑点`。

## 队列

- [2.1.358] 新环境变量 `CLAUDE_CODE_SKIP_PROFILE` 在未缓存 `oauthAccount` 的 OAuth 订阅 + BYOK + `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` 组合下能否阻断直连 `api.anthropic.com` 的 `GET /api/oauth/profile` 请求，待补测（已实测在已缓存 `oauthAccount` 场景下，即使设置 `CLAUDE_CODE_SKIP_PROFILE=1`，`/v1/messages` 仍照常向 `messages[0]` 注入 `<system-reminder># userEmail`）
- [2.1.358] `telemetry/cli-mac.md` 其余旧主题细项（如 Datadog 批处理常量与全部 HIPAA 字段校验表）尚未逐条在 `2.1.358` AOT 基线上重核；Windows `win32-x64` 构建与原生注册表/凭据管理器实机行为亦未实测

## 已结案

- [2.1.358 已结案] `x-claude-code-wiggly-dove`（`anthropic-sampling-declaration`）线缆实测：在无外网回环中令模拟 GrowthBook 返回 `tengu_wiggly_dove=true` 后，`2.1.358` 立即在全部 `/v1/messages` 上实时发出 RFC 8941 编码头 `v=1, yw=jm, hg=wm, yl=qi, ob="2.1.358", ...`，与静态还原的 2 字母混淆字典逐键吻合（见 `telemetry/deltas/2.1.358.md` §4.1）

- [2.1.301 → 2.1.358 已结案] `host.id` 丢弃侧证据：**行为已变更**——`2.1.358` 新增显式开关 `OTEL_RESOURCE_INCLUDE_HOST`（默认关闭，离线抓包证实 OTel `/v1/logs` 与 `/v1/metrics` 100% 不含 `host.id`；显式开启 `OTEL_RESOURCE_INCLUDE_HOST=1` + OTel 时读取 `os.hostname()` 与 `/etc/machine-id` / `IOPlatformUUID` 并上报）。另两处 `/etc/machine-id` 读取仅限本地锁文件与本地 `pidDomain` 进程清扫（见 `telemetry/deltas/2.1.358.md` §2.1、`telemetry/cli.md` §3）
- [2.1.301 → 2.1.358 已结案] `anthropic-workspace-id` 语义与归属：仅在 Managed Agents Beta SDK（`managed-agents-2026-04-01`，显式 `params.workspace_id`）与 Console `user_oauth` 配置文件请求中发送，无自动环境变量读取，常规 `/v1/messages` 不发送（见 `telemetry/deltas/2.1.358.md` §2.2）
- [2.1.301 → 2.1.358 已结案] `ANTHROPIC_ENVIRONMENT_ID/KEY`、`ANTHROPIC_WORK_ID/SECRET` 读取链与去向：仅由 Managed Agents `environments-worker` 运行器（`handleItem`）读取，对 `ANTHROPIC_WORK_SECRET` base64url 解码取 `sessions_token` 以 Bearer 发往 `api.anthropic.com` 的 `/v1/environments/{id}/work/{id}`、`/v1/sessions/{id}` 与记忆/技能接口，常规本地 CLI 不触达（见 `telemetry/deltas/2.1.358.md` §2.3）
