# PingMe 签到 + 视频奖励（Loon 插件）

给 **PingMe** App 自动签到、自动看视频赚 Coins。

- 插件：`PingMe.plugin`
- 脚本：`pingme.js`（本仓库内置，**移植自上游 `ZenmoFeiShi/Qx` 的 `pingme.js` v1.0.1，2026-12-22**，只替换宿主 API 为 Loon 官方接口）

> R1.0.0 时这里只是引用 `fmz200/wool_scripts` 的外壳。上游作者 2026-12 重写了脚本，
> fmz200 的移植版仍停在 2026-04（奶思改版），功能落后较多，所以 R1.1.0 起改为仓库内维护 Loon 适配版。

---

## 一、R1.1.0 相比旧版（fmz200 移植版）的变化

| 项目 | 旧版（fmz200 PingMeSignin.js，2026-04） | 新版（移植 ZenmoFeiShi v1.0.1） |
|---|---|---|
| 抓凭证 | 另用通用 `get_cookie.js`，只监听 `queryBalanceAndBonus` | 同一脚本自带 request 钩子，监听 `queryBalanceAndBonus` / `getProfile` / `getInviteCode` / `queryInviteInfo` |
| 多账号 | 单账号（后抓的覆盖前一个） | **多账号**，按 `MD5(callpin\|uniquedeviceid)` 存，每个账号独立跑 |
| 邀请码 | 无 | response 钩子从 `getInviteCode` 抓邀请码存下；账号 `canSetInviter` 时自动 `setInviter` 回填 |
| 签到前判断 | 直接发 `checkIn` | 先看 `isallowcheckin` / `notallowcheckinreason` |
| 看视频 | 固定发 5 次，间隔 8 秒 | 先看 `isallowvideobonus`，不可领直接跳过；间隔 30 秒（接近真实观看时长） |
| 异常处理 | 只报 `retmsg` | `retcode 100008` 自动改直连重试并记住；区分「网络失败」与「CK 失效」 |
| 通知 | 余额 / 签到 / 视频条目 | 上述内容 + 出口策略 + 前后余额差值 |
| 出口策略 | 跟随 Loon 当前路由 | 新增插件参数 `policy`（Loon `$httpClient` 的 `node` 选项） |

签名算法/密钥/接口与上游一致（`signDate` 取 UTC，参数按 key 排序后 `MD5(明文 + SECRET)`）。

## 二、安装

Loon → 配置 → 插件 → `+`，填：

```
https://raw.githubusercontent.com/onshine/ScriptHubs/main/pingme/PingMe.plugin
```

装好后：

1. 打开 **MitM**（插件用 `%APPEND%` 追加 `api.pingmeapp.net`，不会覆盖你自己的列表）
2. 确认 MitM 证书已安装且被信任
3. **打开 PingMe App 并登录**，随便点一下余额 / 奖励页 —— 抓包钩子会把凭证存下来（首次抓到弹「CK 已获取」，之后静默更新）
4. 之后每天按 `cron` 自动签到，不用再管

> **从 R1.0.0 升级**：脚本和钩子都变了，请**删除旧插件再重新添加**（或确认 Loon 已刷新到 `pingme.js?v=R1.1.0`）。
> 旧版存的 `pingme_capture_v3` 会在第一次跑任务时自动迁移成新存储，不用重新抓包；
> 当然打开 App 走一遍也会直接写入新存储。

## 三、配置项

| 参数 | 默认 | 说明 |
|---|---|---|
| `PingMe` | **开** | 总开关。关掉后抓凭证、邀请码回填与定时签到都不执行 |
| `cron` | `30 8,20 * * *` | 签到时间（`分 时 日 月 周`）。当日已完成时再跑会显示「今日已完成」并跳过视频 |
| `policy` | 留空 | 出口策略，传给 Loon `$httpClient` 的 `node` 选项：留空 = 当前路由；可填策略组名（如 `节点选择`）、节点名或 `DIRECT` |

> 多账号时每个账号最多跑 5 个视频 × 30 秒 ≈ 2 分钟，脚本超时已设为 600 秒（约 4 个账号），账号更多可自行调大 `timeout`。

## 四、存储键与工作流程

| 键 | 内容 |
|---|---|
| `pingme_accounts_v3` | 账号表（JSON）：`raw` 原始参数、`headers`、`ua`、`label`(邮箱)、`policy`(仅直连回退时) |
| `pingme_inviter` | 从 `getInviteCode` 响应里抓到的邀请码 |
| `pingme_capture_v3` | 旧版 `get_cookie.js` 的凭证，仅用于首次迁移（只读兼容） |

钩子：

```
request  /app/(queryBalanceAndBonus|getProfile|getInviteCode|queryInviteInfo)  → 存/更新凭证
response /app/getInviteCode (requires_body)                                    → 存邀请码
cron     ${cron}                                                               → 查询 → 签到 → 视频 ×5 → 回填邀请码 → 再查询
```

若通知出现「需要重新获取 CK」或「CK 获取失败」，多半是凭证过期或 App 换了接口 ——
**打开 PingMe App 再走一遍就会自动刷新**。网络类错误会单独提示「非 CK 失效」。

## 五、与上游的 Loon 适配差异

- `$task.fetch` → `$httpClient.get`（`opts.policy` → 官方 `node` 选项；不再有 QX 的 `hints/redirection`）
- `$prefs.valueForKey / setValueForKey` → `$persistentStore.read / write`
- `$notify` → `$notification.post`，并同时写 Loon 日志
- `$environment.variables.policy` / 存储的 `pingme_qx_policy` → 插件参数 `policy`
- 去掉 QX 专属的 `require-devices`（Loon 不需要）
- 存储键改名 `pingme_qx_accounts_v3` → `pingme_accounts_v3`、`pingme_qx_inviter` → `pingme_inviter`；
  新增老键 `pingme_capture_v3` 自动迁移
- 函数名、签名、请求流程与上游保持一致，方便以后对照上游升级

## 六、⚠️ 风险提示（用之前请读）

1. **封号风险**：这类「看视频赚 Coins」脚本会**伪造设备号、UA 和 IP** 来绕过风控。
   服务端是有能力识别这种模式的。**请自行评估账号价值再决定用不用。**
2. **版权**：脚本原版作者为 `TG@ZenMoFeiShi`（`ZenmoFeiShi/Qx`），本目录的 `pingme.js` 只是 Loon 适配版，
   逻辑与上游一致；上游更新后本仓库再跟进。
3. 仅限学习交流，请勿用于商业或滥用。

## 七、版本记录

- **R1.1.0**（2026-12-22）对照上游 `pingme.js` v1.0.1（2026-12-22）重做：
  - 新增内置 `pingme.js`（Loon 适配）：多账号、邀请码抓取+自动回填、跳过无效视频请求、
    100008 自动直连重试、网络失败不误报 CK 失效、30 秒视频间隔
  - 插件：request 条件扩到 4 个接口，新增 `getInviteCode` response 钩子、`policy` 出口参数、cron 超时 600 秒
  - 旧版 `pingme_capture_v3` 自动迁移；`#!loon_version` 升到 3.5.1(983)（v2 Script 语法要求）
- **R1.0.0**（2026-10-14）首版。把流传的 PingMe Loon 配置整理成可安装插件：
  `cron` 改为 Argument 可自定义、补上 `PingMe` 开关声明、超时放宽到 300 秒。

---

仅供学习交流。脚本版权归原作者所有。
