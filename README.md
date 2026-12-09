# Google AI 全家桶中文实战指南：Gemini / Antigravity / Gmail（2026年12月）

面向国内开发者与日常重度用户的 **Google AI 生态实用手册**。涵盖从 **Gmail 账号注册与手机验证**、**Google 账号改区与 Google One 订阅管理**，到 **Gemini Pro / Ultra（5x / 20x）档位选购与订阅开通**，以及 **Google Antigravity（App / IDE / CLI）实战配置**的完整闭环。

```mermaid
flowchart LR
    A[准备 Google 账号] --> B{注册/验证是否顺畅?}
    B -->|卡在手机验证| C[Gmail 注册排错与美区接码]
    B -->|已有账号| D[核对账号地区与 Google One 状态]
    C --> D
    D --> E{选择 Google AI 订阅档位}
    E -->|日常开发 / 写作| F[Google AI Pro · 官方 $20/月]
    E -->|高频编码 / Antigravity| G[Google AI Ultra 5x · 官方 $100/月]
    E -->|重度 Agent / 全天候跑任务| H[Google AI Ultra 20x · 官方 $200/月]
    F --> I[在 Gemini / Antigravity / Flow / Colab 中使用]
    G --> I
    H --> I
```

---

## 目录导航

| 文档 | 解决的核心问题 | 适合谁看 |
| --- | --- | --- |
| [1. Gmail 注册与手机验证排错指南](./docs/gmail-register-and-sms.md) | 解决「此电话号码无法用于进行验证」、国内号收不到码、美区 +1 长效接码实操 | 新注册 Google / Gmail / YouTube 账号卡验证的用户 |
| [2. Google 账号改区与 Google One 清理指南](./docs/google-region-and-google-one.md) | 解决国区账号无法登录 Gemini / Antigravity、付款资料地区修改、删除已有 Google One 订阅 | 账号地区受限、订阅前需要把账号恢复为免费状态的用户 |
| [3. Gemini Pro 与 Ultra（5x / 20x）选购与开通指南](./docs/gemini-pro-vs-ultra.md) | 对比 Pro / Ultra 5x / Ultra 20x 档位、官方价与 4 种开通方式、iOS 卡密 + Token 激活流程 | 纠结买哪一档、没有海外信用卡需要开通个人独享订阅的用户 |
| [4. Google Antigravity 配置与实战技巧](./docs/antigravity-setup-and-tips.md) | Antigravity App / IDE / CLI (`agy`) 安装认证、Skills / MCP 定制、macOS 多账号隔离与避坑 | 用 Antigravity 写代码、跑 Agent 和多项目并行的开发者 |
| [5. 常见问题汇总（FAQ）](./docs/faq.md) | 汇总 Gemini Advanced 命名变化、地区受限、续费、质保边界与账号防风控高频问题 | 开通前后快速查漏补缺的用户 |

---

## 为什么国内用 Google AI 容易踩坑？

相比普通海外 SaaS，Google AI 生态（Gemini、Antigravity、Google Flow、NotebookLM、Colab）有四道常见门槛：

1. **账号注册与验证门槛**：国内手机号经常在注册 Gmail 时提示「此电话号码无法用于进行验证」，而一次性接码号往往无法应对后续二次验证。
2. **账号归属地（Country Association）严格**：即使挂了代理，如果 Google 账号本身的归属地仍是国区或不受支持地区，打开 Gemini 或 Antigravity 仍会提示所在地区不可用。
3. **Google One 历史订阅冲突**：如果账号当前已有有效会员、试用期或家庭组绑定，直接充值新套餐容易失败，需先确认免费状态或删除旧 Google One 服务。
4. **海外支付拒卡频繁**：Google Pay 对国内双币卡、部分虚拟卡段风控极严，常见 `OR-CCSEH-21` / `OR-IEH-01` 报错。

---

## 2026 Google AI 三大订阅档位速查

> 注：原 **Gemini Advanced** 现已整合进 Google AI 订阅体系（对应 **Google AI Pro** 档位起）。以下官方价格以 Google 官网为准，人民币参考价以第三方服务页实时展示为准。

| 档位 | Google 官方月价 | 适用场景 | 典型配套权益（随官方更新） | 第三方官方 iOS 个人直充参考 |
| --- | --- | --- | --- | --- |
| **Gemini Pro**（Google AI Pro） | $20 / 月 | 日常问答、长文分析、常规开发与轻度 Antigravity 使用 | 高阶 Gemini 模型、NotebookLM 增强、Google Flow 基础积分、Colab 计算额度、云端存储 | [¥150 / 月（自助下单）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) |
| **Gemini Ultra 5x** | $100 / 月 | 高频代码生成、日常持续使用 Antigravity / AI 视频创作 | 更高模型与 Agent 调用额度（5x 档）、更高 Flow / Colab 额度 | [¥690 / 月（客服协助）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) |
| **Gemini Ultra 20x** | $200 / 月 | 全天候多 Agent 并行、重度工程研发与大流量创作 | 顶配调用额度（20x 档）、优先体验新模型与高阶功能 | [¥1500 / 月（客服协助）](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) |

---

## 四种常见开通方式对比

| 方式 | 难度 | 费用参考 | 优点 | 常见坑点 |
| --- | --- | --- | --- | --- |
| **官方 iOS 卡密直充到自己账号**（如 [12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)） | 低 | Pro ¥150/月起 | 无需提供密码、非家庭组、个人独享、支持中文售后、30 天订阅质保 | 要求账号为免费状态且地区支持 Antigravity / Gemini |
| **美区 App Store 礼品卡自充** | 中 | 官价 $20 / $100 / $200 + 礼品卡溢价 | 自己完全掌控支付链路 | 需自备稳定美区 Apple ID，劣质黑卡礼品卡易导致 Apple ID 被封 |
| **Google Play 绑卡订阅** | 中 | 官价 + 税费/汇损 | 安卓端直接管理续费 | 容易触发锁区与 `OR-CCSEH-21` 拒卡，需保持节点与付款资料一致 |
| **官网直绑海外信用卡 / 虚拟卡** | 高 | 官价 + 开卡/充值费 | 无需中转 | 国内双币卡通过率低，部分虚拟卡段已被 Google Pay 批量拒付 |

---

## 开通前 3 步快速自检

在准备升级 Gemini Pro / Ultra 或登录 Antigravity 之前，建议花 2 分钟按顺序检查：

1. **确认地区可用**：登录你的 Google 账号，测试能否正常进入 Gemini 网页版及 Antigravity（国区账号不可用，改区方法见 [账号改区指南](./docs/google-region-and-google-one.md)）。
2. **确认账号为免费状态**：如果此前开过 Google One 或试用会员，先检查并清理旧订阅，避免充值冲突（详见 [删除 Google One 步骤](./docs/google-region-and-google-one.md#二删除已有-google-one-订阅恢复免费状态)）。
3. **确认安全验证可控**：确保账号已绑定可接收验证码的邮箱或长效手机号，避免换设备登录时被锁（新号验证问题见 [Gmail 接码指南](./docs/gmail-register-and-sms.md)）。

---

## 延伸与相关指南

* **ChatGPT / Codex 订阅指南**：如果你同时在使用 OpenAI 生态，可参考配套仓库 [gpt-plus-daichong（ChatGPT Plus / Pro 充值指南）](https://github.com/ziyang0116/gpt-plus-daichong)
* **在线工具与服务参考**：
  * Gemini Pro / Ultra 官方 iOS 月卡直充参考：[12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)
  * Gmail / Google / YouTube 美区（+1）长效接码参考：[12gpt.com/gmail-sms](https://12gpt.com/gmail-sms?utm_source=github&utm_medium=referral&utm_campaign=google-ai)
  * ChatGPT / Codex 订阅与接码首页：[12gpt.com](https://12gpt.com/?utm_source=github&utm_medium=referral&utm_campaign=google-ai)

---

## 免责声明

本仓库为独立整理的开源使用指南，与 Google LLC 无任何隶属、合作或授权关系。Google 产品命名、套餐额度、地区政策与价格均以 Google 官方页面实时公告为准；文中提及的第三方服务入口仅供有需要的用户自行评估参考，请仅用于本人合规账号，并遵守 Google 服务条款及所在地法律法规。
