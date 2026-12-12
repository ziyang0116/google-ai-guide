# 常见问题汇总（FAQ）

整理使用 **Gmail、Google One、Google AI（Plus / Pro / Ultra）、Google Antigravity** 过程中最高频的核对问题与排错要点。

---

## Q1：Gemini Advanced 和 Google AI Plus / Pro / Ultra 是什么关系？

**Gemini Advanced** 是 Google 早期的订阅命名，现已统一并入 **Google AI 订阅体系**：
* **Google AI Plus**（美区官方参考价 $4.99/月，各区略有差异）定位轻量入门付费档，提供高于免费档的基础配额与云存储扩容；
* **Google AI Pro**（官方参考价 $20/月）承接原 Gemini Advanced 的个人主力定位；
* **Google AI Ultra（5x / 20x）**（官方参考价 $100 / $200/月）面向高频代码生成、多 Agent 并行与重度多模态负载。

---

## Q2：国内用户开通订阅，怎样最大限度保障 Google 账号安全？

按安全性从高到低建议遵循以下原则：

1. **优先走自己完全掌控的官方支付链路**，例如使用合规注册的美区 Apple ID + 正规渠道购买的 App Store 礼品卡自充，或本人海外银行卡直付；
2. **绝不交出 Google 账号密码与 2FA 恢复码**，也不要购买来路不明的「低价家庭组拼车」或「多人共享成品号」；
3. 如果出于无外币卡/无 iOS 设备等原因使用了第三方代充服务，请提前确认其授权方式（例如是否涉及临时会话 Token），并在订阅生效后及时访问 `https://myaccount.google.com/security` 检查近期登录设备与安全活动，必要时撤销多余会话。

---

## Q3：账号里已有 Google One 100GB 或试用会员，切换订阅渠道为什么会冲突？

Google One 同一账号在同一时间只允许绑定一套有效的计费来源（网页端、Google Play、App Store 或家庭组共享）。如果账号当前存在跨区订阅、历史试用或家庭组共享，通过其他平台升级新套餐时通常会报错失败。

* 若不急于当天切换，可先取消自动续费，等当前周期到期后重新订阅；
* 若需立即恢复免费状态，请先核对云空间是否超过 15 GB，再按 [Google One 清理指南](./google-region-and-google-one.md#二取消或删除已有-google-one-订阅) 处理。

---

## Q4：已经挂了美国/日本代理，为什么 Antigravity / Gemini 仍显示地区不可用？

通常只有两个排查方向：

1. **账号归属地受限**：访问 `https://policies.google.com/terms` 检查账号关联国家/地区。若仍显示中国大陆或其他非支持地区，需提交 `https://policies.google.com/country-association-form` 申请变更。
2. **客户端流量未走代理**：浏览器扩展代理只接管浏览器流量，桌面端 Antigravity App / IDE 和终端进程默认直连。请开启代理工具的 **TUN 模式 / 全局模式**（或为 CLI 显式设置 `HTTPS_PROXY`），并彻底重启客户端后重试。

---

## Q5：注册新 Gmail 卡在手机验证，用免费接码网站行不行？

**不建议用于任何需要保留的账号。**

免费公开接码站和 10 分钟一次性号码池被大量自动化脚本反复使用，不仅注册时很容易被 Google 直接拒绝，而且一旦几天后换设备登录或修改安全设置触发二次验证，原号码早已失效，账号基本无法找回。

建议优先按 [Gmail 注册排错指南](./gmail-register-and-sms.md) 排查网络环境并尝试手机官方 App 注册；确实需要海外号码时，主力号优先使用本人长期可控的海外实体 SIM / eSIM，并第一时间补齐辅助邮箱、TOTP 验证器与备用验证码，降低对短信的依赖。

---

## Q6：Google Workspace 企业或教育邮箱可以直接买个人版 Google AI Plus / Pro / Ultra 用于 Antigravity 吗？

**一般不能直接混用。**

个人版 Google AI Plus / Pro / Ultra 面向普通 `@gmail.com` 个人账号；Google Workspace（企业/教育域）账号的 AI 权益与开关由域管理员在后台统一管控，通常需走 Workspace 附加组件、Google Cloud 或 Gemini Enterprise 渠道授权。如果个人开发使用 Antigravity，建议单独准备一个合规地区的个人 Google 账号。

---

## Q7：订阅到期不续费，对话记录和超过 15 GB 的 Google Drive 文件会怎样？

只要是开通在你本人独立账号下的正规订阅：

* **历史对话与本地配置保留**：Gemini 历史对话记录和本机 Antigravity 配置不会因为退订而被删除，仅调用额度回落为 Free 档位；
* **存储空间超过 15 GB 的影响**：退订后免费云存储回到 15 GB。若 Gmail + Google Drive + Google Photos 总用量超过 15 GB，Google 不会立刻删文件，但会**限制 Gmail 收发新邮件和云盘/相册上传**，直到你清理至 15 GB 以内或重新开通存储套餐。

---

## Q8：Google One 显示 Pro 已开通、账号归属地也没问题，为什么 Antigravity 还是提示 `ineligible` 或看不到 `Neon` 等高级模型？

如果归属地没问题、Antigravity 也能正常启动，但模型列表里没有高级模型，且提示 `This account is ineligible for higher rate limits through a Google AI plan at this time`，**先查欧盟等地区最常见的卡点：18+ 年龄验证（`age-verification`）**。

在欧盟等地区，Google 合规要求非常严格——**个人资料里填了成年出生日期（例如 1998 年）并不算完成验证**，经常必须通过信用卡或证件核验后才放开开发者高配额：

* 用当前账号直接打开：`https://myaccount.google.com/age-verification`
* 查看页面是否提示「需要验证您的年龄」；如果显示未验证，Antigravity 就会一直卡在 `ineligible`，完成核验后即可恢复对应权益。

---

[← 返回总目录](../README.md)
