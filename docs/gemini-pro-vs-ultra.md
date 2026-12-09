# Gemini Pro 与 Ultra（5x / 20x）选购与开通指南（2026）

2026 年 Google 已将原有消费级 AI 会员统一归入 **Google AI 订阅体系**（原来的 **Gemini Advanced** 不再是单独档位，而是整合进 **Google AI Pro** 起步）。本文把 **Pro / Ultra 5x / Ultra 20x** 三个主流档位的区别、适用场景以及国内用户的四种开通方式一次讲清楚。

---

## 一、Pro vs Ultra 5x vs Ultra 20x 怎么选？

| 维度 | Gemini Pro（Google AI Pro） | Gemini Ultra 5x | Gemini Ultra 20x |
| --- | --- | --- | --- |
| **Google 官方月价** | $20 / 月 | $100 / 月 | $200 / 月 |
| **核心定位** | 个人主力性价比档 | 高频开发与重度多模态创作档 | 顶配极限额度档 |
| **适合人群** | 日常对话、长文写作、NotebookLM、轻中度 Antigravity 编程 | 每天高强度使用 Antigravity / AI 编码、Flow 视频生成与 Colab GPU | 多 Agent 并行跑长任务、全天候高并发工程开发 |
| **生态联动** | Gemini 网页/App + Antigravity 基础 Pro 额度 + Flow / Colab / NotebookLM 配套权益 | 更高调用上限（5x 档）与高阶模型额度 | 顶配调用上限（20x 档）与优先特性体验 |
| **第三方官方 iOS 月卡参考** | [¥150 / 月（自助下单）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) | [¥690 / 月（客服协助）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) | [¥1500 / 月（客服协助）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) |

> 注：各档位的具体模型版本、每日/每月积分与云空间容量会随 Google 官方更新动态调整，请以 Google AI 官方套餐页为准。

### 选型一句话建议

* **90% 个人用户先从 `Gemini Pro` 起步**：写作、查资料、日常用 Antigravity 改项目、偶尔跑一下 Google Flow 和 Colab，Pro 档性价比最高；
* **每天重度用 Antigravity 写代码且频繁撞限额**：升级到 **`Ultra 5x`**，体验会顺畅很多；
* **同时开多窗口 Agent / 跑长流程自动化**：直接看 **`Ultra 20x`**，减少中途等冷却的时间成本。

---

## 二、为什么不建议买「超低价家庭组 / 拼车号」？

市面上常见几十块一个月的“Gemini 会员”，大多数采用以下两种模式：

1. **拉家庭组（Google Family Group）**：
   * 别人把你拉进不认识的家庭组共享权益，**Google 明确限制每 12 个月只能换一次家庭组**；一旦车主翻车、踢人或被封，你不仅掉订阅，自己账号未来一年内还可能无法正常加入其他家庭组。
2. **多人共享成品号 / 低价黑卡代付**：
   * 对话记录和云端空间不独立，隐私风险大；且黑卡/盗刷渠道一旦触发 Google 拒付追回，极易连带导致整个 Google 账号被停用。

因此，如果用于**主力 Google 账号、工作开发（Antigravity）或绑定个人数据**，优先选择**个人独享、非家庭组、非黑卡直付、无需交出账号密码**的订阅方式。

---

## 三、官方 iOS 卡密 + Token 直充流程（以 12GPT 为例）

对于没有海外信用卡、又想把会员稳稳开在**自己主力 Google 账号**上的用户，目前最省心的方式之一是**官方 iOS 订阅卡密直充**（参考入口：[12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)）：

* **个人独享**：直接开通到你自己的 Google 账号，不拉家庭组、不共享号、后续可正常续费；
* **无需提供账号密码**：激活过程使用临时账号 Token，不交出登录密码；
* **档位覆盖**：
  * **Gemini Pro 月卡**：¥150 / 月（支持自助下单）
  * **Gemini Ultra 5x 月卡**：¥690 / 月（微信客服协助核对办理）
  * **Gemini Ultra 20x 月卡**：¥1500 / 月（微信客服协助核对办理）

### 4 步激活流程

```mermaid
flowchart LR
    S1[01 确认账号为免费状态且非国区] --> S2[02 获取官方 iOS 卡密与充值中心入口]
    S2 --> S3[03 安装浏览器插件获取账号 Token]
    S3 --> S4[04 在充值中心填入 Token 与卡密秒到账]
```

1. **办理前核对账号条件**：
   * 账号必须处于**免费状态**（已有有效 Google One 会员需先在 `myaccount.google.com/deleteservices` 删除 Google One，操作见 [清理教程](./google-region-and-google-one.md)）；
   * 先确认自己的账号能正常打开 Gemini 与 Antigravity（国区账号不可用）。
2. **获取卡密与充值中心**：
   * Pro 档位可在 [12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) 直接选择 Pro 点击自助下单，Ultra 档位可先联系客服核对账号后再办理。
3. **安装插件获取 Token**：
   * 打开充值中心，按页面指引安装用于提取账号 Token 的浏览器插件，在已登录自己目标 Google 账号的浏览器中获取 Token。
4. **提交兑换并核对到账**：
   * 回到充值中心填入 Token 与卡密提交，官方 iOS 渠道通常秒到账；完成后刷新 Gemini 或 Antigravity 即可看到订阅生效。

### 办理前务必看清的边界说明

* **已有会员禁止直接充值**：务必先清理旧的 Google One 订阅再兑换；
* **质保范围**：通常保障 **30 天订阅有效**，但因账号自身违规（如异常批量调用、违反 Google 政策）导致的封号一般不在质保范围内；
* **地区要求**：请提前确认账号与网络节点均处于 Google AI 支持地区。

---

[← 上一篇：账号改区与 Google One 清理](./google-region-and-google-one.md) | [下一篇：Google Antigravity 配置与实战技巧 →](./antigravity-setup-and-tips.md)
