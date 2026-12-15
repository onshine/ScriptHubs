# 锅圈食汇（GQSH）Loon 版

- 版本：L1.0.1（2026-12-15）
- 上游（Quantumult X）：<https://raw.githubusercontent.com/ZenmoFeiShi/Qx/refs/heads/main/GQSH.js>
- 作者：TG@ZenMoFiShi（原脚本）

## 安装

在 Loon → 插件 → 添加，填入：

```
https://raw.githubusercontent.com/onshine/ScriptHubs/main/gqsh/GQSH.plugin
```

装好后打开锅圈食汇小程序**任意页面**一次（首页/购物车即可），脚本会自动抓取 `token` 等请求头；之后每天 08:20 自动签到 + 完成任务并推送通知（时间可在插件设置里改）。

> L1.0.1：抓凭证规则从只监听 `customer.signInList|taskGroup` 放宽为监听所有 `*.zzgqsh.com/mapp/req/` 接口（实际流量主要是 `mallapi.zzgqsh.com`），MITM 同步加入 `mallapi.zzgqsh.com`、`indexapi.zzgqsh.com`。旧版只在打开签到/任务页时才抓得到，平时打开小程序不会触发。

**更新后请删除旧插件重新添加**，否则 Loon 会继续跑缓存里的旧脚本。

## 文件

| 文件 | 说明 |
|---|---|
| `GQSH.loon.js` | 转换后的脚本（QX API → Loon API，CryptoJS 与业务逻辑保持不变） |
| `GQSH.plugin` | Loon 插件（凭证抓取 rewrite + 每日 cron + MITM） |

## QX → Loon 转换对照

| Quantumult X | Loon |
|---|---|
| `[rewrite_local] … url script-request-header` | `[Script] request if … then script(…)`（默认只读请求头） |
| `[task_local] 20 8 * * *` | `cron "20 8 * * *" then script(…)` |
| `[MITM] hostname = …` | `[Mitm] hostname = %APPEND% …` |
| `$prefs.valueForKey / setValueForKey` | `$persistentStore.read / write` |
| `$notify(title, subtitle, body)` | `$notification.post(title, subtitle, body)` |
| `$task.fetch({url, method, headers, body, opts})` | `$httpClient.post({url, headers, body}, cb)` + Promise 包装（去掉 QX 专用的 `opts`） |
| `$done(...)` | `$done(...)`（两者通用） |

## 注意事项

- 脚本使用 `BigInt` 做 2048 位 RSA 加密，需要 iOS 14 及以上（Loon 的 JavaScriptCore 支持）。
- 只读取 `*.zzgqsh.com/mapp/req/` 请求的请求头用于抓取凭证，不修改任何请求/响应（`$done({})` 原样放行）。
- 签到类脚本存在平台风控可能，请自行评估账号风险。
