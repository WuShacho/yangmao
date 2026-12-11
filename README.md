<p align="center">
  <img src="assets/social-preview-1280x640.png" width="100%" alt="羊毛信息手帐：每日羊毛清单，只收录可核验的官方优惠">
</p>

<h1 align="center">羊毛信息手帐 · Wool Club</h1>

<p align="center"><strong>每日羊毛清单：只整理可核验的官方优惠，10 秒看懂能领什么、谁能领、怎么领。</strong></p>

<p align="center">
  <img alt="微信小程序" src="assets/badge-wechat.svg">
  <img alt="官方公开来源" src="assets/badge-sources.svg">
  <img alt="不收录返利短链" src="assets/badge-no-referral.svg">
  <img alt="开发版状态" src="assets/badge-status.svg">
</p>

> **当前状态（2026-12-11）**：开发版测试中；微信扫码下方小程序码进入。正式版功能与入口以小程序内为准。
>
> 本仓库用于产品介绍、更新记录与问题反馈，不包含小程序源代码。

- **小程序名称**：`羊毛信息手帐`
- **入口**：微信扫码下方小程序码；正式版入口以小程序内为准。

<p align="center">
  <img src="assets/miniprogram-qr.png" width="200" alt="羊毛信息手帐小程序码">
</p>

<p align="center"><sub>微信扫码打开「羊毛信息手帐」</sub></p>

---

## 为什么做这个

我们不想再在几十个页面之间翻过期信息，也不想点来历不明的短链。

羊毛信息手帐是一个**独立整理官方公开优惠**的微信小程序：把官方活动整理成一份每日清单，先告诉你**能领什么、谁能领、怎么领、还有效吗**，再让你决定要不要去领。

它不追求「全」，只保留能核验的条目。

## 功能一览

从「刷到一条羊毛」到「确认能不能领、去哪里领」，首版把整条路径做进了一个小程序。

| 模块 | 你能做什么 |
| --- | --- |
| 每日精选 | 每天一份可核验的官方优惠清单：大号权益 + 一句话门槛 + 当前状态，先看重点再决定。 |
| 分类浏览 | 全部 / 外卖红包 / 电商立减 / 银行支付 / 话费流量 / 数字限免，按品类快速缩小范围。 |
| 快捷筛选 | 马上领 / 即将开抢 / 零门槛，并显示当前命中数量。 |
| 搜索 | 按平台、商品、券面额或口令关键词搜索；提供「外卖」「话费」「立减金」「PLUS」等热门标签。 |
| 专题发现 | 按专题浏览活动，支持按领取方式和排序筛选，适合集中蹲某一类羊毛。 |
| 活动详情 | 权益摘要、参与门槛、1-2-3 步领取步骤、官方口令复制、官方入口和最近核验时间。 |
| 收藏 | 收藏想蹲的活动；按有效 / 即将开抢 / 已失效分组，可取消收藏、一键清理失效。 |
| 开抢提醒 | 对即将开始的活动订阅微信提醒，开抢前 5 分钟下发订阅通知；以小程序内实际能力为准。 |
| 微信登录（可选） | 未登录也能浏览、筛选、搜索和本地收藏；登录只用于跨设备同步收藏与提醒。 |
| 反馈与客服 | 微信原生客服入口，可提交 Bug、意见和活动纠错。 |
| 状态可信 | 可领 / 即将开始 / 已过期 / 已结束 / 待确认分开标注；没有确切截止时间不编造。 |
| 过期即下线 | 失效活动从主列表移除；收藏夹里的历史记录置灰收起，不保留「看起来还能领」的入口。 |
| 去重展示 | 同一官方活动只展示 1 张卡片，不重复堆叠。 |
| 官方入口 | 只给官方活动页、官方 App 路径或官方口令，不提供返利短链和第三方跳转链接。 |

> 以上为首版功能；具体以小程序内当前版本为准。

## 界面预览

<p align="center">
  <img src="assets/screenshot-home-dev.jpg" width="320" alt="羊毛信息手帐微信小程序首页（开发版界面预览）">
</p>

<p align="center"><sub>开发版界面预览（演示数据）；截图中的「羊毛社」为开发阶段界面文案，小程序名称为「羊毛信息手帐」；实际活动以小程序内展示为准。正式上线后替换为真机截图。</sub></p>

## 官方来源与合规

- 只有能补齐**官方活动入口、参与条件与有效期**的条目，才会进入用户端；证据不足的条目不对外。
- 不展示内部来源标识、原作者信息、第三方图床、返利短链或未清洗的引流链接。
- 不提供交易、支付、返利、分销或代下单；不诱导分享。
- 作者微信仅用于反馈、纠错与合作，不参与交易、返利或代下单。
- 活动规则、库存、参与资格与最终解释权归各官方平台所有。
- 发现信息过期、步骤有误或入口失效，可在小程序内「我的 → 反馈与客服」告诉我们。

## 当前覆盖

首批已接入 **Steam / Epic 官方商店**的限时免费领取信息，以小程序内实际展示为准。

外卖红包、电商立减、银行支付、话费流量等品类，会按官方公开活动逐步补充。我们更在意「这条能不能核验」，而不是「看起来有多少条」。

## 怎么用

1. 微信扫码上方小程序码，打开「羊毛信息手帐」。
2. 在「精选」看每日清单，用分类和筛选快速缩小范围。
3. 打开详情，核对参与条件与步骤，按官方入口领取。
4. 想蹲开抢就收藏并开启提醒；不需要登录也能先逛。

## 更新节奏

- 按官方活动发布节奏整理；每条展示最近核验时间。
- 过期或提前结束的活动即时下线，不保留失效入口。
- 上线后会在 Releases 记录版本更新与重要变更。

## 近期计划

- [ ] 发布正式版
- [ ] 扩充更多官方来源与品类
- [ ] 补充真机截图与使用演示
- [ ] 完善活动核验与反馈流程

## FAQ

**Q：免费吗？**
A：当前免费使用，没有付费会员；浏览和领取都在小程序内，不需要添加作者微信。

**Q：怎么进入小程序？**
A：微信扫码上方小程序码即可；正式版入口以小程序内为准。

**Q：会不会有返利链接，或者跳到奇怪的地方？**
A：不会。只提供官方活动页、官方 App 路径或官方口令，不提供返利短链和第三方跳转链接。

**Q：需要登录吗？**
A：不需要。浏览、筛选、搜索和本地收藏在未登录状态可用；登录只用于同步收藏与提醒。

**Q：信息过期或有误怎么办？**
A：在小程序内「我的 → 反馈与客服」提交，或在本仓库提 Issue。

**Q：支持哪些平台？**
A：首批是 Steam / Epic 官方商店的数字限免；其他品类按官方活动逐步补充，以小程序内实际展示为准。

**Q：为什么有的活动没有截止时间？**
A：官方没有给出确切时间时，我们不会编造倒计时，会显示「以官方活动页为准」。

**Q：作者微信是官方客服吗？**
A：不是。作者微信是个人联系渠道，用于反馈、纠错与合作；活动规则、领取结果与最终解释权仍以官方平台和小程序内客服为准。

## 联系作者

<p align="center">
  <img src="assets/author-wechat-qr.png" width="240" alt="作者微信二维码">
</p>

<p align="center"><sub>扫码添加作者微信，请备注「羊毛信息手帐」；仅用于反馈、纠错与合作，不提供交易、返利或代下单。如二维码失效，请提 Issue 提醒更新。</sub></p>

## 反馈与 Star

- 发现过期信息、错误步骤或打不开的入口：欢迎提 [Issue](https://github.com/WuShacho/yangmao/issues)，请附官方链接与截图，方便核验。
- 想直接联系作者：扫描上方「联系作者」二维码，备注「羊毛信息手帐」，并尽量附上活动链接和截图。
- 想等上线通知：点右上角 **Watch → Custom → Releases**；上线后会在这里发通知。
- 如果这份清单帮你省到了时间或钱，欢迎点一个 **Star**，让更多需要的人看到。

## 免责声明

- 本产品是独立的信息整理工具，与所提及的平台无隶属、代理或合作关系。
- 活动内容、参与资格、库存、价格与截止时间以各官方平台页面为准；本产品不参与交易，不对领取结果作担保。
- 文中出现的平台名称与商标归各自权利人所有。
- 作者微信为个人联系渠道，不是官方客服；请勿通过作者微信进行交易、返利或代下单。
- 若内容涉及侵权或需要更正，请通过本仓库 Issue 或小程序内客服联系我们。

## English

**Wool Club (羊毛信息手帐)** is a WeChat Mini Program that turns scattered official deals into a daily, scannable list: what you can get, who is eligible, how to claim it, and whether it is still valid.

- Official sources only: official campaign pages, official app paths, or official codes.
- No referral short links, no third-party redirect links, no funnel links.
- Status-first: active / upcoming / expired, with the last verification time.
- Free to browse without login; login is only for syncing favorites and reminders.

Current status: dev build; scan the QR code above to open. This repository is the product page and feedback hub; it does not contain the mini program source code.

Author contact: scan the WeChat QR code above for feedback, corrections or collaboration only; no transactions, referral deals or order placement.

Keywords: WeChat Mini Program, official deals, coupons, freebies, daily deals, savings, deal aggregator, China.

## 版权与许可

本仓库的文字、图片与品牌标识用于「羊毛信息手帐」产品介绍，版权归作者所有，保留所有权利；未经书面许可，请勿转载、修改、分发或用于商业用途。活动中提及的平台名称与商标归各自权利人所有。详见 [LICENSE](LICENSE)。
