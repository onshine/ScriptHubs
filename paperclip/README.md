<p align="center">
  <img src="https://raw.githubusercontent.com/MaYIHEI/pin/refs/heads/main/app/paperclip-checkin.png" width="80" alt="Paperclip 签到合集" />
</p>

# Paperclip 签到 + Cookie 合体（Loon 外壳）

给 **Paperclip** 全套签到脚本用的 Loon 插件，**一个插件搞定签到和 Cookie 抓取**。脚本本体不是本仓库的，全部引用上游 [`MaYIHEI/paperclip`](https://github.com/MaYIHEI/paperclip)，作者更新这里自动跟上。

```
https://raw.githubusercontent.com/onshine/ScriptHubs/main/paperclip/Paperclip.lpx
```

需 **Loon 3.5.1(983)** 或更高。

---

## 一、规则怎么排的

**成对排布**：每个脚本「签到」一条，紧跟其下就是它自己的「Cookie 抓取」一条。

```ini
# ---- 【微博超话】签到 ----
cron ${weibotalk_cron} then script("…/weibotalk.js", {${merge}}) with tag="微博超话签到", enable=${weibotalk}
request if ${url} ~= /…api\.weibo\.cn…/i then script("…/weibotalk.cookie.js") with enable=${weibotalk_cookie}, tag="微博超话 Cookie"
```

开关也成对：

| 设置项 | 默认 | 作用 |
|---|---|---|
| `【XXX】签到` | **开** | 那个脚本的定时签到（没抓 Cookie / 没配账号的会自动跳过） |
| `　└ 取 Cookie` | **关** | 那个脚本的抓 Cookie 规则；要抓时才开，抓完关掉 |
| `　└ 签到时间` | 见下 | **已按 05:00 起每 3 分钟错峰排好**，可自行改 |

### 默认签到时间（05:00 起每 3 分钟一个，互不重叠）

| 脚本 | 时间 | 脚本 | 时间 |
|---|---|---|---|
| 微博超话 | `00 5` | 123社区 | `54 5` |
| 腾讯视频 | `03 5` | AgentRouter | `57 5` |
| 米游社 | `06 5` | 网上国网 | `00 6` |
| 一点万象 | `09 5` | 百度网盘 | `03 6` |
| 小米商城 | `12 5` | 徕芬 | `06 6` |
| 小米抽奖 | `15 5` | 泡泡玛特 | `09 6` |
| 小米有品 | `18 5` | 途虎养车 | `12 6` |
| 龙湖天街 App | `21 5` | 海底捞 | `15 6` |
| QQ音乐·每日任务 | `24 5` | 惠省红包墙 | `18 6` |
| QQ音乐·定时金币 | `27 5` | 名创优品 | `21 6` |
| QQ音乐·红包雨 | `30 5` | 龙德广场 | `24 6` |
| 万达电影 | `33 5` | 龙湖天街 | `27 6` |
| 听听FM | `36 5` | 味多美 | `30 6` |
| WPS | `39 5` | 北京华联 | `33 6` |
| 扫描全能王 | `42 5` | 林里 | `36 6` |
| 追觅 | `45 5` | 特来电 | `39 6` |
| 灵狐灵购 | `48 5` | 松山棉店 | `42 6` |
| NodeSeek | `51 5` | 笔笔省 | `45 6` |
| | | CASETiFY | `48 6` |

汇总时间默认 `0 7 * * *`（最后一个签到 06:48 之后）。

### 需要账号密码的两个脚本

在插件设置里直接填，不用去 BoxJS：

**AgentRouter**

> ⚠️ 参数名必须与脚本一致：`username` / `password` / `accounts` / `debug`。

| 设置项 | 参数名 | 说明 |
|---|---|---|
| `　└ 账号` | `username` | 网站账号或邮箱（单账号时填） |
| `　└ 密码` | `password` | 网站登录密码 |
| `　└ 多账号 JSON` | `accounts` | 选填，**填了优先用列表** |
| `　└ 调试日志` | `debug` | 在 Loon 日志里打印请求状态与签到判定 |

多账号 JSON 格式（**必须是数组，键名是 `username` / `password`**）：

```json
[{"username":"a@b.com","password":"x"},{"username":"c@d.com","password":"y"}]
```

单账号就填「账号 + 密码」，多账号 JSON 留空。
**两者都不填会报「🚫 未配置账号」**。

**网上国网**

| 设置项 | 说明 |
|---|---|
| `　└ 手机号` | 国网登录手机号 |
| `　└ 密码` | 登录密码 ⚠️ 连错 5 次锁 30 分钟 |
| `　└ 短信验证码` | 仅首次登录（新设备验证）填，填完手动运行一次 |
| `　└ 调试日志` | 打印服务器返回 |
| `　└ 会话被挤掉时自动恢复` | 默认开。签到回 RK001 且本次复用旧会话时，自动重登一次再签到；**每天最多一次** |

> 国网用手机号 + 密码自动登录，**无需抓包、无需 MITM**；凭证 15 天自动续期。
>
> **2026-11-03（R10）**：国网签到会话会被**官方 App 的登录挤掉**（你为了领 8/15/21/28 天奖励开一次 App，就可能挤掉一次）。被挤掉后签到接口回的是 `RK001` 而不是 `-200/-201`，旧版一律当风控、永不重登，于是本地还显示「剩 12 天」但每天固定失败。现在改为：仅当本次复用旧会话时自动重登一次并重试，**每天最多一次**；重登后仍失败就停手并提示「问题不在会话」，不会循环重登。实测已确认根因（会话被拒 `-201`，重建后签到与余额立即恢复正常）。


## 二、覆盖的脚本

**上游插件收录的 31 个**：微博超话、腾讯视频、米游社、一点万象、小米商城、小米抽奖、小米有品、龙湖天街 App、QQ音乐、万达电影、听听FM、WPS、扫描全能王、追觅、灵狐灵购、NodeSeek、123社区、AgentRouter、网上国网、百度网盘、徕芬、泡泡玛特、途虎养车、海底捞、惠省红包墙、名创优品、龙德广场、龙湖天街、味多美、北京华联、林里

**本外壳补充的 4 个**（上游插件没收录）：

| 脚本 | 来源 | 说明 |
|---|---|---|
| 特来电 | `gist.githubusercontent.com/onshine/9cb869dc…/raw/teld.js` | 上游仓库**没有**这个文件，直接引用你的 gist 原文，**内容一个字没改** |
| 松山棉店 | 上游 `miniprogram/songshan/` | 唯一会写 `_status` 的补充脚本，**进汇总通知** |
| 笔笔省 | 上游 `miniprogram/bibisheng/` | 领每日礼券 |
| CASETiFY | 上游 `miniprogram/casetify/` | 会员每日签到 |

> 驴充充、滔搏已从本外壳移除（原仓库不维护）。

### 顺带附带的 PingMe / WeTalk（车来了上面）

不在 Paperclip 的上游也不进它的签到汇总：

| | 脚本 | 钩子 | 插件参数 |
|---|---|---|---|
| **PingMe** | `fmz200/wool_scripts` 的 `get_cookie.js` + `PingMeSignin.js`（奶思改版，**旧版，2026-12-26 按用户要求还原**） | request `queryBalanceAndBonus` 抓凭证 + cron 签到 | `PingMe` / `PingMe_cron` |
| **WeTalk** | `wetalk/wetalk.js?v=R1.1.0`（本仓库移植上游 `ZenmoFeiShi/Qx` v1.0.1 的 Loon 版；旧镜像 `CaoXiaoMann` 地址已 404） | request 4 接口抓凭证 + response `getInviteCode` 抓邀请码 + cron 签到 | `WeTalk` / `WeTalk_cron` / `WeTalk_policy` |

- **PingMe 为什么回退**：新版适配 `pingme/pingme.js` 上线后 2026-12-23 起连续没有奖励记录，按要求改回旧版引用（`pingme/PingMe.plugin` 与 `pingme/pingme.js` 同步回退/移除）
- 回退后 PingMe 读回旧凭证键 `pingme_capture_v3`；若提示「请先获取 PingMe 签到参数」，打开 App 余额页重新抓一次即可
- `WeTalk_policy` 留空＝跟随 Loon 当前路由；可填策略组/节点名（如 `节点选择`）或 `DIRECT`
- WeTalk 首次运行自动迁移旧凭证 `wetalk_accounts_v1`；能力：多账号、邀请码自动回填、不可领视频直接跳过、100008 自动改直连重试
- ⚠️ 本合集里的条目与独立的 PingMe/WeTalk 插件二选一，别同时开；已装独立插件的可关掉或删除

## 三、相比作者原插件的改动

| 问题 | 上游 | 本外壳 |
|---|---|---|
| 签到时间 | 写死 | 每个脚本一个时间框，留空＝上游默认 |
| 汇总时间 | 写死 11:30 | `summary_cron` 可填 |
| 小米抽奖永不触发 | `cron "0 30 7 * * *"` 是**六段** cron（秒分时日月周），秒=0 分=30 时=7 永远到不了 | 改标准五段，默认 `30 8 * * *` |
| 缺脚本 | 只收录 31 个 | 补上表 4 个 |
| MITM 覆盖 | 无 `%APPEND%`，整段覆盖其它插件 | `hostname = %APPEND% …` 只追加 |

## 四、使用步骤

1. Loon → 配置 → 插件 → `+`，填上面的地址
2. 需要抓哪个脚本的 Cookie，就打开它下面的「└ 取 Cookie」
3. 进对应 App / 小程序页面，收到 `✅ <名称> Cookie 获取成功` 后**关掉那个开关**
4. 签到开关默认全开；没抓 Cookie / 没配账号的脚本自动跳过
5. 账号、任务开关等设置仍在 **BoxJS**（`Paperclip` 命名空间）

⚠️ **与作者原插件二选一**：先删掉他的「签到合集」和「Cookie 抓取合集」再装这个，否则每天签两次。
单独装过「网上国网」插件、或本站 [agentrouter](../agentrouter/) 插件的，也要关掉。

## 五、已知限制

- 汇总只统计会写 `_status` 的脚本：特来电、笔笔省、CASETiFY 不登记状态，任务照常跑但不进汇总
- 龙德广场与北京华联同一会员体系，两个都开会各签一次
- 「清除 Cookie」仍在 BoxJS 操作
- Loon 会缓存插件，**更新后请删除旧插件重新添加**

## 六、历史文件

`Paperclip-Checkin.lpx` / `Paperclip-Cookie.lpx` 是早期的双插件版本，已合并为 `Paperclip.lpx`，文件保留仅为兼容旧链接，**不要再用**（`_deprecated`）。
