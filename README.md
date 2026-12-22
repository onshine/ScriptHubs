# ScriptHubs

Loon / Quantumult X / Surge 签到与定时脚本合集。

## 脚本

- [linlee](linlee/) — 林里柠檬茶每日签到 + 10点鸭币兑换。R11 免维护版，token 临期自动续期。
- [bingcn](bingcn/) — 必应中国多源唯一搜索 V6，Loon/Quantumult X 定时脚本 + 插件。
- [lottery-query](lottery-query/) — 多彩票开奖查询。
- [gemini-web2api](gemini-web2api/) — Gemini 网页端反代 OpenAI API 的小鸡部署套件。R1.8.1，gw.sh 菜单式一键管理（主控/出口/代理池/体检），含健康巡检插件。
- [qq-group-guard](qq-group-guard/) — QQ 群名片守卫。R1.0.4，OneBot v11 定时巡检群名片，宽容模式（观察期 + @提醒 + 多轮确认 + 比例熔断）分级踢人，含 Loon 插件与一键安装脚本。
- [9nb-checkin](9nb-checkin/) — 9NB.DE 多账号自动登录签到。默认每天 08:00，账号去重、账号间随机等待 0～5 分钟，显示签到奖励和积分余额。
- [agentrouter](agentrouter/) — AgentRouter 多账号每日签到，保留原登录、余额和签到确认逻辑，新增账号间随机等待 0～5 分钟。**两版按命名区分、二选一**：`AgentRouter_Checkin_ScriptHubs.plugin`＝本仓库本地脚本（账号填插件设置）；`AgentRouter_Checkin_Upstream.plugin`＝引用上游 `MaYIHEI/paperclip` 脚本（账号走 BoxJS）。
- [workbuddy2api-manager](workbuddy2api-manager/) — workbuddy2api 网关 + 管理面板部署套件。**R1.0.5**：修复面板容器内 `WB_UPSTREAM_DIR` 与 Docker daemon 宿主 bind mount 路径错位，避免管理端更新后重建网关时报 OCI `not a directory`；此前已修设置保存原子写权限（R1.0.4）、bridge 共享网络及上游镜像迁移。
- [9router](9router/) — 9Router（40+ 家上游收敛成 OpenAI 兼容端点）部署套件。R1.0.0，`9router.sh` 一键部署/更新/自检，端口只绑回环 + 默认开启 `REQUIRE_API_KEY`，并在首次启动就写死随机 `INITIAL_PASSWORD`（规避反代场景下 `isLocalRequest` 恒假导致的登录 403），含端口链/登录链路/容器出网/暴露面四项自检与密码重置。
- [chelaile](chelaile/) — 车来了去广告（Loon 插件）。R1.0.2，去开屏广告与应用内广告；核心是清洗启动配置 `appToggle/getStatus` 让 App 不拉开屏素材，响应体外壳 `**YGKJ...YGKJ##` 动态保留不写死，首页金刚位按推广特征动态剔除；含 `block_httpdns` 防绕过开关。
- [wetalk](wetalk/) — WeTalk 签到 + 视频奖励（Loon 插件）。R1.1.0，内置移植自上游 `ZenmoFeiShi/Qx` wetalk.js v1.0.1 的 Loon 适配版：自抓凭证、多账号、邀请码自动回填、跳过无效视频请求、100008 自动直连重试；替代已 404 的旧镜像地址，旧版 `wetalk_accounts_v1` 自动迁移。
- [pingme](pingme/) — PingMe 签到 + 视频奖励（Loon 插件）。R1.1.0，内置移植自上游 `ZenmoFeiShi/Qx` pingme.js v1.0.1 的 Loon 适配版：多账号、邀请码自动回填、跳过无效视频请求、100008 自动直连重试；插件含 4 接口抓凭证 + `getInviteCode` 响应钩子 + `policy` 出口参数。
- [sgcc](sgcc/) — 网上国网（国家电网95598）签到。**当前 `2026-11-19.r11`**：签到会话被 App 登录挤掉后，仅在复用旧会话时自动重登一次再签到（间隔≥30 分钟、每天≤3 次）（旧版 R9 把 RK001 一律当风控、永不恢复，导致开过 App 就长期失败）。实测已证实根因是会话被拒（`-201`），重建后签到与余额立即正常。三个独立手动诊断入口：**SGCC_Diagnostic.plugin（R1.0.1）** 零联网本地体检；**SGCC_SessionCheck.plugin（R1.0.0）** 复用现有缓存查一次余额；**SGCC_SessionRecover.plugin（R1.0.0）** 保留原设备身份重建登录会话（不签到、短信一天最多一条）。均不输出凭据。**持续 RK001 尚未确认根因**；真实查询已证实当前会话被服务端拒绝（`-201`），重建会话后是否能签到仍未知。
- [chelaile-checkin](chelaile-checkin/) — 车来了每日签到（Loon 插件）。R1.0.7，`signin` 与 `config` 鉴权不同：签到**必须**带 `secret` + `s`（只带 `udid`+`accountId` 一律 `0002 非法请求`）；`signature`/`nonce`/`h5TimeStamp` 服务端并不校验。`http-request` 钩子自动抓凭证 + cron 签到，按 `signDate` 判断当日是否已签；日志与通知里的凭证一律脱敏。
- [sub-store-deploy](sub-store-deploy/) — 自建 Sub-Store 部署套件。R1.0.0，`sub-store.sh` 一键部署/更新，默认写好前后端同源路径与 CORS 白名单（治「网页端 403 CORS origin not allowed / 列表空白」），含端口链、前端路径、CORS 实测自检。
- [paperclip](paperclip/) — Paperclip 全套签到脚本的 **Loon 外壳（签到 + 取 Cookie 合一，单插件）**。R1.1.0，脚本本体引用上游 `MaYIHEI/paperclip`（不内置）；**每条签到规则下面紧跟它自己的 Cookie 抓取规则**，上开关管签到（默认开）、下开关管抓取（默认关）。每个脚本签到时间可改、汇总时间可改，修掉上游小米抽奖六段 cron 永不触发，MITM 改 `%APPEND%` 不覆盖其它插件，补特来电（gist 原文未改）、松山棉店、笔笔省、CASETiFY。⚠️ 与作者原插件二选一。
- [moyu](moyu/) — 摸鱼来啦（每日摸鱼通知）的 **Loon 外壳**。R1.0.0，脚本基于上游 `Yuheng0101/X` 的 `Tasks/moyu.js` v1.3.2，**修好了农历生日**：原来会把出生年的农历直接套到今年（实际按公历提醒），跨春节的腊月/正月生日还会整年错位或漏掉；本版每年按农历月日重新换算，并处理 29 天月份、闰月缺失、公历 2/29、节日撞法定假期，内置农历库 `lunar-javascript` 1.7.7（MIT）。配置可在插件里直接填（BoxJS 同名 key 仍兼容）。
- [feifei](feifei/) — 讯飞 AI 学习机「飞飞币」每日签到。R1.0.0，Loon 插件 + Python（零依赖）双版本；通知带今日状态 / 飞飞币余额 / 连续签到天数 / 近 7 天打卡图 / 最近收入明细，可选领取「可领取」态任务奖励；`http-request` 钩子自动抓凭证（483 登录态失效有明确提示），签到时间 `cronexp` / `crontab` 均可自定义。
- [gqsh](gqsh/) — 锅圈食汇（GQSH）每日签到 + 积分任务（Quantumult X 脚本的 **Loon 转换版**）。R1.0.0，`request` 钩子自动抓取 token，cron 默认每天 08:20 可改，支持签到、领取任务、浏览任务并推送积分变化。

## 使用

每个脚本目录内含独立 README，安装配置请看对应说明。

仅供学习交流。
