# Google AI 使用与排错指南：Gemini / Antigravity / Gmail（2026）

面向中文开发者与日常用户的 **Google AI 生态实用手册**。聚焦实际使用中最高频的工程与账号问题：从 **Gmail 注册与手机验证排错**、**Google 账号归属地与 Google One 订阅清理**，到 **Google AI Plus / Pro / Ultra 档位评估与常见支付方式对比**，以及 **Google Antigravity（App / IDE / CLI）本地配置与多账号隔离实践**。

---

## 目录导航

| 文档 | 核心内容 | 适合谁看 |
| --- | --- | --- |
| [1. Gmail 注册流程与手机验证排错指南](./docs/gmail-register-and-sms.md) | 手机端 Gmail App 完整注册步骤、网页扫码与「此电话号码无法用于验证」排错、海外号码取舍与前 7 天安全加固 | 新注册 Google / Gmail 账号或卡在验证环节的用户 |
| [2. Google 账号改区与 Google One 清理指南](./docs/google-region-and-google-one.md) | 排查「地区不可用」、提交官方改区表单、清理多地区付款资料、取消或删除冲突的 Google One 订阅 | 账号地区受限、切换支付渠道或清理旧订阅的用户 |
| [3. Gemini / Google AI（Plus / Pro / Ultra）选购与开通指南](./docs/gemini-pro-vs-ultra.md) | 对比 Free / Plus / Pro / Ultra 档位定位、评估是否需要升级、对比 4 种主流支付方式的门槛与安全边界 | 纠结买哪一档、评估不同支付渠道利弊的用户 |
| [4. Google AI Pro / Ultra 全部权益清单与激活手册](./docs/google-ai-benefits.md) | 拆解 Colab 云 GPU、月度 API 赠金、Flow / Flow Music、Notebook Pro、大容量共享云盘与 YouTube 会员的领取与用法 | 已开通或计划评估 Pro / Ultra 完整生态权益的用户 |
| [5. Google Antigravity 配置与实战技巧](./docs/antigravity-setup-and-tips.md) | Antigravity App / IDE / 扩展 / CLI (`agy`) 选型、`.agents/` 定制、macOS 多账号隔离与代理排错 | 使用 Antigravity 写代码与运行 Agent 的开发者 |
| [6. 常见问题汇总（FAQ）](./docs/faq.md) | 汇总命名演变、账号安全边界、Workspace 账号差异、退订后云空间变化与常见风控问题 | 使用前后快速排查与核对细节的用户 |

---

## 国内使用 Google AI 的四个常见卡点

相比普通海外 SaaS，Google AI 生态（Gemini、Antigravity、NotebookLM、Google Flow、Colab）通常会在四个环节出现阻碍：

1. **注册与风控拦截**：共享代理 IP 污染或高频重试容易触发「此电话号码无法用于进行验证」，而一次性公开接码号无法应对后续二次验证。
2. **账号归属地（Country Association）判定**：Google 不仅检查当前网络出口 IP，还会依据账号关联国家/地区与历史付款资料判定权限；归属地受限时，即使使用合规地区网络也可能提示不可用。
3. **Google One 历史订阅或家庭组冲突**：账号若已有跨区订阅、未到期试用或处于他人家庭组中，切换计费渠道或升级新套餐时容易报错。
4. **支付渠道风控严格**：Google Pay 对账单地址、IP 地区与发卡行一致性校验很严，国内双币卡及部分虚拟卡容易触发 `OR-CCSEH-21` / `OR-IEH-01` 拒付。

---

## Google AI 订阅档位速查

> 注：原 **Gemini Advanced** 已并入 **Google AI 订阅体系**（现包含 **Plus / Pro / Ultra** 多个档位，原 Gemini Advanced 对应 **Google AI Pro**）。具体模型版本、配额上限、各区定价及附带权益会随 Google 政策动态调整，请以 [Google One / AI 官方方案页](https://one.google.com/about/plans) 为准。

| 档位 | 官方参考价 | 核心定位 | 典型适用场景 |
| --- | --- | --- | --- |
| **Free（免费版）** | $0 | 免费体验 | 日常轻度问答、先测试账号地区与 Antigravity 基础流程 |
| **Google AI Plus** | $4.99 / 月（各区略有差异） | 轻量入门付费档 | 轻中度日常问答与写作、Gmail / Docs 基础 AI 辅助、云端存储扩容（如美区 400 GB）与高于免费档的基础配额 |
| **Google AI Pro**（Gemini Pro） | $20 / 月 | 个人主力性价比档 | 日常写作与长文分析、NotebookLM 增强、常规开发与轻中度 Antigravity 使用 |
| **Google AI Ultra 5x** | $100 / 月 | 高频开发与创作档 | 每天高强度使用 Antigravity 写代码、高频触发 Pro 配额窗口、重度多模态/Flow/Colab 负载 |
| **Google AI Ultra 20x** | $200 / 月 | 重度工程与并行档 | 长时间多 Agent 并行开发、自动化流水线与高并发任务 |

---

## 四种常见开通方式客观对比

没有一种方案适合所有人，建议优先选择**自己完全掌控支付链路**的官方渠道，按自身条件权衡门槛与风险：

| 方式 | 操作门槛 | 成本构成 | 优势 | 主要限制与风险 |
| --- | --- | --- | --- | --- |
| **美区 App Store 礼品卡自充** | 中 | 官方价 + 汇损/正规礼品卡面值 | 支付链路完全自主、不依赖外币信用卡、账单与续费透明 | 需自备稳定美区 Apple ID；切勿购买来源不明的低价黑卡礼品卡，否则易封 Apple ID |
| **Google Play 绑卡订阅** | 中 | 官方价 + 税费/汇损 | 安卓端原生管理续费与发票 | 易触发 Google Play 锁区与 `OR-CCSEH-21` 拒卡，要求网络、付款资料与卡段一致 |
| **官网直绑海外信用卡 / 借记卡** | 中高 | 官方价 | 无需经过应用商店中转，直接由 Google 结算 | 国内双币卡通过率较低；部分常见虚拟卡段已被 Google Pay 批量风控 |
| **第三方个人直充 / 代充服务**（如 [12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)，亲测好用） | 低 | 官方价 + 服务溢价 | 无需自备外币卡或美区 Apple ID，上手门槛低 | 需自行评估商家信誉；部分基于临时 Token 的方案存在一定授权信任成本，售后与持续续费依赖服务商 |

> **提示**：无论选择哪种方式，都不建议购买「陌生人家庭组拼车」或「多人共享成品号」。Google 限制每 12 个月只能切换一次家庭组，且共享账号存在隐私泄露与连坐停用风险。详细对比见 [Gemini 选购与开通指南](./docs/gemini-pro-vs-ultra.md)。

---

## 订阅或登录前的 3 步自检

在升级付费方案或排查 Antigravity 登录异常前，建议先完成以下检查：

1. **核对账号归属地**：访问 `https://policies.google.com/terms` 确认账号当前归属国家/地区，并测试能否正常进入 Gemini 网页版与 Antigravity（排查与改区步骤见 [账号改区指南](./docs/google-region-and-google-one.md)）。
2. **检查现有 Google One 与家庭组状态**：访问 `https://one.google.com/` 与 `https://families.google.com/`，确认是否存在跨区订阅、历史试用或家庭组绑定冲突。
3. **加固账号基础安全**：确认已绑定可长期收信的辅助邮箱，并开启 TOTP 身份验证器（如 Google Authenticator / 1Password）或 Passkey，避免换设备时因收不到短信而被锁号。

---

## 官方入口与延伸参考

* **Google 官方入口**：
  * Google AI 订阅方案：[one.google.com/about/plans](https://one.google.com/about/plans)
  * Google Antigravity 下载与文档：[antigravity.google/download](https://antigravity.google/download) · [llms.txt](https://antigravity.google/llms.txt)
  * 账号归属地查看与变更申请：[policies.google.com/terms](https://policies.google.com/terms) · [country-association-form](https://policies.google.com/country-association-form)
* **延伸阅读与补充参考**：
  * 在线阅读版（GitHub Pages）：[ziyang0116.github.io/google-ai-guide](https://ziyang0116.github.io/google-ai-guide/)
  * 第三方代充服务：[12gpt.com/gemini](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai)

---

## 免责声明

本仓库为独立整理的开源技术笔记与使用参考，与 Google LLC 无任何隶属、合作或授权关系。Google 产品命名、配额政策、地区限制与定价均以官方最新公告为准；文中提及的任何第三方渠道与工具均需读者自行评估安全性与合规性，请仅用于本人合规账号，并遵守服务条款及所在地法律法规。
