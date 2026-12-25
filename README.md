# DSH 小鲸鱼记账挂件 Lite（dsh-whale-widget-lite）

![DSH 小鲸鱼记账挂件](assets/DSH2.png)

> 这是 [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) 的个人 fork 版，面向 DSH（DeepSeek Harness）桌面端。
>
> **本 fork 的主要目的：在第三方订阅套餐（Command Code、OpenCode Go、DeepRelay）里，监控 DeepSeek 最新模型（DeepSeek V4.1 Flash / V4 Pro）的用量与花费**。除 DeepSeek 最新模型外，其它模型不保证完整支持。
>
> 开发方式以 AI 辅助为主：需求由人提出，设计、编码、验证基本由 DSH 中的 AI 完成，人工只做验收。
>
> 上游 v0.4.2 的完整功能说明、截图与变更记录见 **[README.upstream.md](./README.upstream.md)**（fork 基点版本）。

## 相对上游 v0.4.2 的核心区别

| 改动 | 说明 |
|---|---|
| **新增 Command Code（GOAT 套餐）支持** | 上游没有这个厂商。本 fork 新增模板：`/alpha/billing/credits` 取美元余额（`monthlyCredits` + `purchasedCredits` + `freeCredits` 求和）与 5h / 周窗口 `used/cap`；`/alpha/billing/subscriptions` 取套餐档位（GOAT / Go / Pro / Max / Team）。点击气泡显示美元余额与 5h / 周已用%；轮末气泡自 v896 起对 DeepSeek 模型按官方人民币计价（此前为美元） |
| **轮末费用统一按 DeepSeek 官方人民币计价（v896）** | 所有供应商的 DeepSeek 模型（`deepseek-v4.1-flash` / `deepseek-v4-flash` / `deepseek-flash` 及旧别名、`deepseek-v4-pro`）在「上一轮对话消耗」里都只按 DeepSeek 官方**人民币**价目估算，**峰谷也只看 DeepSeek 官方时段**（北京时间工作日 09–12、14–18 为峰；其余时段、周末与法定节假日全天谷价），完全不考虑各供应商自己的峰谷定价或自定义单价——用来衡量「这些 token 按官方价要花多少钱、订阅省了多少」；输入 / 输出 / 缓存命中 token 仍按实际 usage 统计。宿主已不再保留任何厂商自己的轮末美元价目（CmdC / OpenCode Go 的 USD 表、DeepRelay 的 USD 表全部删除）。只在**整轮**（含并入的子智能体）全部由官方口径计价时，在**金额正下方居中**用小字标注 `(按官方计价)`（与下方 token 行同为小字档，字号不变）；含非 DeepSeek 模型（自定义价或隐藏金额）的轮次不标注 |
| **DeepRelay 订阅余额适配（v896，v897 调整点击气泡排版）** | 点击小鲸鱼主动查询时，从 `GET https://api.deeprelay.ai/v1/billing/subscription` 读取当前订阅套餐（如 Plus，4.99 美元/月）的**加权 token 余量**：自动识别 `DEEPRELAY_API_KEY`，无需手动添加模型。按计量类型显示大字：有效 token 套餐为 `余量：1500M`（月入剩余量的整数 `M`，四舍五入）；若订阅接口明确返回 `subscribed:false`（当前没有生效中的 token 订阅），宿主改查官方按量钱包 `/v1/billing/balance`，大字按钱包币种显示 `余额：$XX.XX`（官方接口为美元）；条目有宿主提供的 CNY 金钱余额时显示 `余额：￥XX.XX`，没有数值时显示 `—`。有效 token 订阅期间从不请求钱包。DeepRelay 不显示「月入剩余 tokens · Plus」副标题，下方只留三行紧凑小字：`输入   w · 249M   m · 1500M`（周输入 / 月输入剩余）、`输出   w · 59M   m · 240M`（周输出 / 月输出剩余）、`套餐时间   22d19h`（订阅周期倒计时）。**周余额在前、月余额在后**；只显示余量，单位统一为整数 `M`（四舍五入），不逐窗铺开上限与已用%。带 `余量：` / `余额：` 前缀的大字保持单行，不在冒号或币种符号后折行。API 无法返回订阅状态或完整用量时如实显示「无法获取」，不拿套餐上限或旧快照冒充剩余。按量钱包 `/v1/billing/balance` 不是 token 套餐额度：有效 token 订阅期间不请求；仅当订阅接口明确返回 `subscribed:false`（没有生效中的 token 订阅）时，宿主才查该钱包的 `balance_dollars` 作为按量计费的美元金钱余额 |
| 既有厂商保持不变（DeepSeek 官方仅调整点击气泡大字） | DeepSeek 官方点击气泡的大字由裸数字改为 `余额：￥12.34`（美元账户为 `余额：$12.34`），下方「今日已用」等其余显示不变。Command Code 的 `$ 14.50` + 5h / 周百分比窗口、OpenCode Go 的 `—` + 三个百分比窗口与「今日已用」继续按厂商接口原样显示。它们的轮末金额仍按上面的官方人民币口径（DeepSeek 模型只认官方价目与官方峰谷；原 CmdC / OpenCode Go / DeepRelay 自己的美元价目与 DeepRelay 自有峰谷判定均已删除），非 DeepSeek 模型仍按各自原逻辑（订阅网关上不显示金额、不记花费，token 照记） |
| 轮末气泡按厂商裁剪 | 官方 DeepSeek 与 OpenCode Go 不再显示「今日已用」，只显示本轮消耗、输入 / 输出、缓存命中率；CmdC 只显示本轮金额 + 5h 已用 / 剩余（以上为金额口径；v896 起 DeepSeek 家族一律改为官方人民币计价，CmdC 上的非 DeepSeek 模型仍不显示金额） |
| 厂商白名单 | 界面只暴露 DeepSeek 官方、Command Code、OpenCode Go、DeepRelay 四家；上游其余模板保留在代码表里但不下发（`LITE_PROVIDERS`，只过滤下发不删表，旧模型配置不会丢） |
| 面板账单口径 | 「近7天实际扣费」只统计官方渠道，按余额差观测（准确优先）单列展示；CmdC / OpenCode Go 的订阅额度不计入 |
| **气泡金额取整（v891）** | 每轮消耗气泡的金额固定 2 位小数；**不足 1 分按 1 分显示**（`$0.001` → `$0.01`），不再出现 4 位小数，也不会把「花了钱」显示成 `0.00` |
| **轮末气泡含子智能体（v893）** | 子智能体跑出来的金额与 token 会**并入**父会话那一轮：气泡里的「本轮消耗 / 输入 / 输出 / 缓存命中」都是主会话 + 所有子智能体之和，并在末尾多一行 `（含子智能体）`；那一轮没有子智能体就完全不显示这行 |

## 安装

### 桌面端（Electron 客户端）

桌面端读的是 `desktop` profile，而 `dsh plugin` 命令行**按设计拒绝**操作它（会报 `profile "desktop" is managed exclusively by the Electron application`）。正确做法是在桌面端的会话里让 agent 用宿主内置的 `plugin_manager` 安装，`target` 填下面任一规格：

| 装法 | `target` | 说明 |
|---|---|---|
| 从 GitHub 装（推荐） | `github:GiaLily/DeepSeek-Balance-Whale-Lite` | 无需本地克隆；装的是 `main` 当前状态，不跟随已发布版本 |
| 从本地源码装 | `link:D:/Coding/dsh-whale-widget-lite` | 开发用；改前端刷新即生效，改宿主需重启 |

装完**重启 DSH 桌面客户端**（改宿主 `lib/index.js` 必须重启才生效；只改 `assets/whale-widget.js` 刷新页面即可）。

### Web 端（`dsh web`）

```powershell
# 从 GitHub 安装
dsh plugin --profile web add github:GiaLily/DeepSeek-Balance-Whale-Lite

# 本地开发用 link 模式（路径换成你自己的克隆位置）
dsh plugin --profile web add "link:D:/path/to/dsh-whale-widget-lite"
```

装完重启 `dsh web`，浏览器按 `Ctrl+F5`。

> 本包**尚未发布到 npm**（`dsh-whale-widget-lite` 在 registry 上目前是 404），所以暂时没有「`dsh plugin add dsh-whale-widget-lite`」这条最短命令。

资源包（zip）/ 拷贝安装等其它方式见 [README.upstream.md](./README.upstream.md) 的「安装」一节，把包名换成 `dsh-whale-widget-lite` 即可。

> ⚠️ 不要与上游 `dsh-whale-widget` 同时启用：两者共用同一份状态文件与 `/dsh-whale/*` 路由，会互相抢。

## 接入 Command Code（第三方 provider 插件）

本插件的 CmdC 用量监控，是在社区维护的第三方 provider 插件 **`@mars-sea/dsh-commandcode-provider`** 下接入的：

- GitHub：<https://github.com/Mars-Sea/dsh-commandcode-provider>
- npm：<https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider>

桌面端同样用宿主内置的 `plugin_manager` 安装（`target` 填 `@mars-sea/dsh-commandcode-provider@latest`）；Web 端：

```powershell
dsh plugin --profile web add @mars-sea/dsh-commandcode-provider@latest
```

装好后在 **设置 → Models → Command Code** 卡片里填 API key（或网页登录获取），再选模型即可。该插件注册的 provider id 是 `commandcode`，所以会话事件里 `source.provider` 就是 `commandcode`——本插件正是按这个标识识别 CmdC，并通过 DSH 官方凭据读取 `COMMANDCODE_API_KEY`，显示美元余额、5h / 周窗口与本轮花费。

> 如果你在 DSH 里自己新建「自定义提供商」来接入 CmdC，provider 名字不再是 `commandcode`，本插件就识别不到——本轮不会显示美元金额，5h 窗口也不会出现。本插件只识别 `commandcode`、`command-code` 或名字里含 `cmdcode` 的 provider。CmdC 上只有 `deepseek-v4.1-flash` / `deepseek-v4.1-flash-fast` / `deepseek-v4-pro` 会显示金额。

## 接入 DeepRelay

DeepRelay 是 OpenAI 兼容的第三方模型聚合服务（`https://api.deeprelay.ai/v1`）。本插件的 DeepRelay 监控按 provider id **`deeprelay`** 识别：会话事件的 `source.provider` 是 `deeprelay` 时，读取 DSH 凭据 `DEEPRELAY_API_KEY`，调用 `GET https://api.deeprelay.ai/v1/billing/subscription`（`Authorization: Bearer …`）展示额度。

- 模板：`deeprelay`（`kind: 'quota'`，`matchIds: ['deeprelay']`）。**无需在面板手动添加**：只要本机凭据里有 `DEEPRELAY_API_KEY`，宿主会自动合成一个只读的「DeepRelay（订阅）」条目（不写入模型注册表），按当前实际使用的 `deeprelay/...` 模型展示订阅余量。想自定义名称或更换凭据时，也可以在「+ 添加模型」里选 DeepRelay（订阅）手动添加，此时不再显示自动条目。
- 四个额度窗口（**加权 token**，厂商按模型倍率折算，不是原始 token；彼此独立、不相加）：月入 `usage.weighted_input_tokens / quota.input_tokens_monthly`、月出 `usage.weighted_output_tokens / quota.output_tokens_monthly`、周入 `usage.weekly_weighted_input_tokens / quota.weekly_input_tokens`、周出 `usage.weekly_weighted_output_tokens / quota.weekly_output_tokens`。剩余量 = 上限 − 已用（最低为 0）；重置时间取 `usage.period_end` / `usage.week_resets_at`，套餐档位取 `plan.name`，订阅周期取 `current_period_end`。
- 当前 Plus 套餐（4.99 美元/月）实测返回的上限：月入 2.5B、月出 250M、周入 625M、周出 62.5M 加权 token（实际值以 API 响应为准）。
- **点击小鲸鱼的余额气泡**：按当前计量类型显示大字。按 token 计量的订阅套餐（如 Plus）为 `余量：1500M`（月入剩余量，整数 `M`，四舍五入，不再用「亿」等汉字单位）；若账号明确没有生效中的 token 订阅（`subscribed:false`），宿主查询官方按量钱包 `/v1/billing/balance` 并以美元返回，大字显示 `余额：$XX.XX`；若条目本身带宿主提供的 CNY 金钱余额，则按币种显示 `余额：￥XX.XX` / `余额：$XX.XX`。有效 token 订阅期间只查订阅接口、不请求钱包。有金钱余额、无 token 余量时不再额外显示「读取中…」「无法获取套餐余量」或一行空的 `--`；读取中或无法获取时只显示 `—`（错误原因在下方余量行给出）。DeepRelay **不再显示「月入剩余 tokens · Plus」副标题**，下方直接是**三行紧凑小字**（只显示余量，统一取整数 `M`，小数部分四舍五入；**周余额在前，月余额在后**）：
  - `输入   w · 249M   m · 1500M`：周输入余量 / 月输入余量；
  - `输出   w · 59M   m · 240M`：周输出余量 / 月输出余量；
  - `套餐时间   22d19h`：套餐周期倒计时。

  四个原始窗口的「上限 / 已用% / 重置倒计时」仍可在设置面板里的「查看」只读卡片看到（那里沿用亿/万口径的「剩…/上限」）。`w` = 周（week），`m` = 月（month）；四者是彼此独立的加权 token 配额，不跨窗口相加。取不到余量的窗口如实显示 `--`（不会显示成 `0M`）。大字的 `余量：` 仅用于 token 套餐，`余额：` 用于金钱余额；带这两种前缀的大字保持单行，不自动折行。Command Code 与 OpenCode Go 等其他既有厂商的点击气泡保持原样。
- **取不到时如实提示**：`subscribed !== true`（未订阅 / 字段缺失）、接口不返回完整 `usage`（防止把未计量当成 0 或把 `quota` 上限当成剩余）、HTTP 401/403（key 缺 `billing:read` 权限或无效）、网络错误或未配置 key 时，气泡显示「无法获取订阅套餐余量」及原因，不显示过期快照或臆造的余量。`/v1/billing/balance` 是按量预付费钱包，**不是**订阅套餐余量：有效订阅只显示订阅接口的 token 余量，从不请求钱包；仅在订阅接口明确返回 `subscribed:false`（没有生效中的 token 订阅）时，宿主才查 `/v1/billing/balance` 的 `balance_dollars` 作为按量计费的 `余额：$…`。订阅状态未知、已订阅但用量缺失或钱包查询失败时不回退钱包/旧快照，仍如实提示无法获取。
- **轮末「上一轮对话消耗」**：DeepRelay 上的 DeepSeek 模型（`deepseek-v4.1-flash-1214`、`deepseek-v4.1-flash`、`deepseek-v4-pro` 等）统一按 DeepSeek 官方人民币峰谷价估算并标注 `(按官方计价)`（标注显示在金额正下方居中，字号与 token 小字同一档）：时段判定用的是 DeepSeek 官方规则（含周末与法定节假日谷价），**不是** DeepRelay 自己的峰谷时段，也不是它的美元价；v895 的 DeepRelay 美元价目（USD × 7.2）已移除。DeepRelay 上的 Kimi / GLM 等非 DeepSeek 模型仍不显示金额、不计入花费（token 照常统计）。轮末金额是官方价目估算，与厂商订阅加权 token 余量是两个口径，互不相加。

## 支持的 DSH 版本

- 本插件最初在 **DSH 2.0.19-next（dsh 引擎 `0.2.1-rc.2`）** 上开发；当前 `package.json` 的 `engines.dsh` 为 `>=0.3.0-rc.3 <0.4.0`，与当前桌面端 **DSH NEXT 2.0.29-next（dsh 引擎 `0.3.0-rc.3`）** 对齐。
- v896 / v897 的改动以独立进程离线加载真实宿主/前端（含 Edge 无头浏览器渲染实际气泡）完成验证（见 PROVENANCE），未改动运行中的桌面端会话。v897 的点击气泡文案与顺序改动在 `assets/whale-widget.js`，**刷新页面即可生效**；此外宿主（`lib/index.js`）新增了仅 `subscribed:false` 时使用的 DeepRelay 按量钱包余额回退与版本字面量 `.21`，**这部分需要重启 DSH 桌面客户端才会加载**。宿主原有的官方计价、有效 token 订阅的额度适配逻辑不变。

## 版本

当前版本：`0.4.2-lite.21`

- 上游基线：`v0.4.2`（commit `5247dd6`）
- 同步上游：仓库保留 `upstream` remote 指向原仓库；上游发版后 rebase 到最新 tag，冲突集中在 `package.json` / `README` / `PROVENANCE.md` / `lib/index.js` / `assets/whale-widget.js` 五处。
- `0.4.2-lite.21`：**点击气泡余额口径清晰化**（v897）—— DeepRelay 月套餐的输入 / 输出小字改为**周余额在前**（`w · …   m · …`），删除「月入剩余 tokens · Plus」副标题；有效 token 套餐大字为 `余量：1500M`；按量计费（订阅接口明确 `subscribed:false`）时宿主查询官方钱包，大字为 `余额：$XX.XX`；条目带宿主提供的 CNY 金钱余额时显示 `余额：￥XX.XX`。DeepSeek 官方大字改为 `余额：￥XX.XX`（美元账户为 `余额：$XX.XX`），其余显示不变；带 `余量：` / `余额：` 前缀的大字保持单行，不在冒号或币种符号后折行。Command Code、OpenCode Go 等其他既有供应商不改。轮末官方计价与 `(按官方计价)` 标注位置不变。
- `0.4.2-lite.20`：**轮末统一官方人民币计价 + DeepRelay 订阅余量**（v896）—— 所有供应商的 DeepSeek 模型只按 DeepSeek 官方价目与官方峰谷（不看各厂商峰谷定价）以人民币显示并标注 `(按官方计价)`；点击小鲸鱼显示 DeepRelay 当前订阅四个加权 token 窗口的余量，大数字与三行小字统一用整数 `M`（四舍五入；大数字为月入余量如 `1610M`，小字为 `输入 m/w`、`输出 m/w`、`套餐时间`），取不到时如实提示「无法获取」。轮末 `(按官方计价)` 标注改为位于**金额正下方居中**（字号与颜色保持原样：`size: 1`、`#9fb0d9`）。点击流畅度沿 v894 的让出点击帧方案并进一步优化：气泡打开时不再逐行强制整页布局（改为估宽 + 挂完 DOM 后统一处理），入场动画期间后台刷新回来只记待重绘、不中途重建行。既有厂商的点击余额方式不变。
- `0.4.2-lite.19`：**DeepRelay 提供商支持**（v895）—— 订阅额度四窗口（月入 / 月出 / 周入 / 周出）、峰谷价目、按 `source.provider=deeprelay` 识别并入账（其轮末美元估算已由 v896 取代）。
- `0.4.2-lite.18`：点击鲸鱼不再「卡在压扁状态」——气泡渲染与取数让出点击帧，回弹动画立即起跑，气泡晚一帧出现（v894）。
- `0.4.2-lite.17`：轮末消耗气泡**并入子智能体开销**（金额与 token 都加总），该轮有子智能体时末尾多一行 `（含子智能体）`（v893）。
- `0.4.2-lite.16`：**撤销**「整体缩放」（v890 的 `uiScale`）—— 该功能多余，菜单回到只有「大小」一个缩放维度（v892）。
- `0.4.2-lite.15`：气泡金额固定两位小数 + 不足 1 分按 1 分显示（v891）。

## 目录结构

与上游一致：

- `lib/index.js` —— 宿主逻辑（余额/额度采集、会话事件记账、HTTP 路由）
- `assets/whale-widget.js` —— 前端挂件（气泡、面板、提醒、音效，无构建步骤）
- `cordis.patch.yml` —— DSH bundle 补丁
- `PROVENANCE.md` —— 与上游的差异记录
- `README.upstream.md` —— 上游原版 README（fork 基点版本）

## 许可

MIT，与上游一致；版权信息见 [`LICENSE`](LICENSE)。

## 致谢

- 上游作者 [MeteorNOX](https://github.com/MeteorNOX) 与 `DeepSeek-Balance-Whale-Widget` 的所有贡献者
- 小鲸鱼形象与音效素材的原作者
