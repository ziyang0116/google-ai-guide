# 常见问题汇总（FAQ）

整理了国内用户在使用 **Gmail、Google One、Gemini Pro / Ultra、Google Antigravity** 过程中最常搜、最容易踩坑的问题。

---

## Q1：Gemini Advanced 和 Google AI Pro / Ultra 是什么关系？

**Gemini Advanced** 是 Google 早期的订阅称呼，现已统一整合到 **Google AI 订阅体系** 中：
* **Google AI Pro**（$20/月）承接原 Gemini Advanced 的个人主力定位；
* **Google AI Ultra（5x / 20x）**（$100 / $200/月）面向重度开发、多 Agent 与高阶多模态创作用户。

---

## Q2：国内用户开通 Gemini 一定要把 Google 账号密码给别人吗？

**不需要。**
如果你选择官方 iOS 卡密 + 浏览器插件提取临时 Token 的充值方式（例如 [12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)），全程只在自己的浏览器里登录 Google 账号获取 Token 填入兑换中心，不需要交出账号密码，也不会被拉进陌生家庭组。

---

## Q3：账号里已经有 Google One 100GB 或试用会员，能直接充值 Gemini 月卡吗？

**不能直接充，必须先恢复为免费状态。**
如果账号当前存在任何有效 Google One 订阅（含基础云空间、试用期或家庭组共享会员），直接兑换新月卡会冲突失败。请先按 [Google One 清理教程](./google-region-and-google-one.md#二删除已有-google-one-订阅恢复免费状态) 通过 `https://myaccount.google.com/deleteservices` 删除 Google One 服务（如已用空间超过 15 GB，请先确认影响或清理文件），确认恢复免费后再办理。

---

## Q4：挂了美国代理，为什么 Antigravity / Gemini 还是显示地区不可用？

通常有两个原因：
1. **账号归属地没改**：打开 `https://policies.google.com/terms` 检查账号归属国家/地区；如果仍显示中国大陆或不受支持地区，需提交 `https://policies.google.com/country-association-form` 申请变更。
2. **客户端流量没走代理**：浏览器走了代理插件，但桌面端 Antigravity App / IDE / 终端默认走直连。请开启代理工具的 **TUN 模式 / 全局模式** 后重启客户端重试。

---

## Q5：注册新 Gmail 卡在手机验证，用免费接码平台行不行？

**强烈不建议用于主力账号。**
免费公开接码站和 10 分钟一次性号码池被大量机器人复用，不仅收码成功率极低，而且一旦过几天触发安全复登，号码已失效无法二次收码。建议优先按 [Gmail 注册排错指南](./gmail-register-and-sms.md) 换干净节点与手机 App 注册；如仍需接码，建议使用支持 **16–22 天有效期内不限次收码** 的美区（`+1`）长效号码（参考：[12gpt.com/gmail-sms](https://12gpt.com/gmail-sms?utm_source=github&utm_medium=referral&utm_campaign=google-ai)），并且 1 个号码只绑 1 个账号，注册后第一时间补齐辅助邮箱和 TOTP 两步验证。

---

## Q6：订阅到期后能续费吗？聊天记录和项目配置会丢吗？

只要采用的是**充值到你自己 Google 账号的个人独享订阅**（非共享成品号、非家庭组），到期后你的账号数据、Gemini 对话历史、Google Drive 文件以及本地 Antigravity 配置都会保留在自己名下，后续按需正常续费即可。

---

## Q7：除了 Google AI，还同时用 ChatGPT / Codex 怎么办？

很多开发者会同时搭配 **ChatGPT Plus / Pro（Codex）** 和 **Gemini Pro / Ultra（Antigravity）** 互补使用。OpenAI 侧的订阅方式对比与避坑记录可参考配套开源指南：[gpt-plus-daichong](https://github.com/ziyang0116/gpt-plus-daichong) 或官网 [12gpt.com](https://12gpt.com/?utm_source=github&utm_medium=referral&utm_campaign=google-ai)。

---

[← 返回总目录](../README.md)
