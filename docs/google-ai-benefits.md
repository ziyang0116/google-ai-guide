# Google AI Pro / Ultra 全部权益清单与激活手册（2026）

很多用户开通 **Google AI Pro** 或 **Google AI Ultra（5x / 20x）** 后，只用到了 Gemini 网页对话和 Antigravity，忽略了套餐里附带的云 GPU 算力、月度 API 赠金、独立视频/音乐积分、大容量共享云盘以及 YouTube 会员等配套权益。

理解这套订阅最关键的一点是：**Google AI 会员不是一个统一扣费的总钱包，而是多张互相独立的权益池**。各入口的配额独立结算、无法互相划转，且大部分月度额度会随周期刷新，不用即浪费。

> **客观说明**：Google AI 各档位的存储容量、积分额度、API 赠金以及 YouTube 附带权益会因**账号归属国家/地区**及官方策略调整而存在差异（下表以美区常见配置为例）。实际可领权益请以登录自己账号后在 [`one.google.com/benefits`](https://one.google.com/benefits) 与 [`me.developers.google.com/benefits`](https://me.developers.google.com/benefits) 看到的页面为准。

---

## 一、Pro / Ultra 5x / Ultra 20x 全量权益总览

| 权益池 | Google AI Pro（$19.99/月） | Google AI Ultra 5x（$99.99/月） | Google AI Ultra 20x（$199.99/月） | 家庭组共享规则 |
| --- | --- | --- | --- | --- |
| **Gemini 网页 / App 配额** | 约免费版 4 倍基础调用额度（含 Neon 等高阶模型） | 约 Pro 的 5 倍，解锁 **Gemini 4 Carbon**、Deep Think 等旗舰能力 | 约 Pro 的 20 倍，最高优先级与旗舰配额 | 部分 AI 权益按官方规则 |
| **Antigravity / Jules 独立池** | 独立开发额度池 | 约 Pro 的 5 倍，更高 Agent 与并发配额 | 约 Pro 的 20 倍，适合重度多 Agent / `/swarm` 并行 | 部分 AI 权益按官方规则 |
| **Chrome Auto browse** | 独立浏览器代理额度池 | 更高代理配额（含前沿代理特性优先体验） | 最高代理配额 | 个人账号为主 |
| **Flow（AI 视频 / 生图）** | 每月 1,000 积分（最高 1080p 超分） | 每月 10,000 积分，解锁 **4K 超分**与更高 Veo 额度 | 每月 25,000 积分，解锁 **4K 超分**与最高 Veo 额度 | 部分 AI 权益按官方规则 |
| **Flow Music Plus** | 独立音乐池：每月 10,000 积分（Lyria，含商用授权） | 同享独立音乐积分池 | 同享独立音乐积分池 | 需登录对应入口激活 |
| **Google Colab 云算力** | 每月 200 计算单元（CCU，约 90 天滚存；无 H100） | 每月约 1,000 CCU（Colab Pro+，解锁 H100 / A100 与后台不断线执行） | 每月最高 2,000 CCU（同享高阶 GPU 与后台执行） | **主号独享**，家人无法领取 |
| **Cloud / Gemini API 赠金** | 每月 **$10** 赠金（12 个月有效） | 每月 **$40** 赠金（12 个月有效） | 每月 **$100** 赠金（12 个月有效） | **主号独享**，家人无法领取 |
| **Gemini Notebook（原 NotebookLM）** | 单本最高 300 来源、更高配额、无水印导出 | 更高配额与无水印导出 | 最高配额与无水印导出 | 个人账号为主 |
| **Google One 云端存储** | 5 TB 全家共享总池 | 20 TB 全家共享总池 | 30 TB 全家共享总池 | 需**手动开启**共享（最多拉 5 人） |
| **YouTube 会员权益** | YouTube Premium Lite（主号独享，不含 Music 与 Shorts） | **YouTube Premium Family**（最多 6 人完整无广告 + Music + 后台播放） | **YouTube Premium Family**（最多 6 人完整家庭版） | Pro 主号独享；Ultra 全家共享 |

---

## 二、六大核心付费权益的激活入口与实用玩法

### 1. Google Colab 云端 GPU 算力（配合大容量 Google Drive）

* **官方入口**：`https://colab.research.google.com` → 右上角连接菜单 → `Change runtime type` / `View resources`。
* **档位差异**：
  * **Pro**：每月 200 计算单元（CCU，约 90 天滚动有效），可使用 L4 / T4 / A100 等常规 GPU，H100 通常处于锁定状态；
  * **Ultra 5x / 20x**：升级至 Colab Pro+ 级别（约 1,000 / 2,000 CCU/月），解锁 **H100** 与**后台执行（关掉浏览器任务继续跑）**。
* **高频实用场景**：
  * 挂载账号自带的 5 TB–30 TB Google Drive，直接处理大体积素材与数据集；
  * 批量音视频转写（如 `faster-whisper` 提取课程/播客带时间戳字幕）、OCR 与视频超分/补帧；
  * 跑开源生图/语音/微调模型（如 ComfyUI）、Blender 渲染；
  * 通过 `google-colab-cli` 或 Colab MCP，把云端 GPU 作为本地 Agent（如 Antigravity）的远程算力池。
* **避坑提醒**：任务跑完下载结果后，务必立即点击 **`Disconnect and delete runtime`**——挂机闲置的 GPU 会持续消耗 CCU。

---

### 2. 每月 $10 / $40 / $100 API 赠金 + Google AI Studio

这项权益和网页端对话额度完全独立，**仅主订阅账号本人可领**，家庭组成员无法领取。

* **领取与绑定步骤**：
  1. 用主账号访问 `https://me.developers.google.com/benefits`，加入 **Google Developer Program**；
  2. 在「福利（Benefits）」→「高级（Premium）」中找到月度 Cloud / API 赠金卡片；
  3. 关联或创建一个 Google Cloud 结算账号（Billing Account），勾选自动应用并点击确认；
  4. **立即设置预算告警 / 消费上限（Budget Alerts / Spend Cap）**，防止脚本死循环在赠金用完后继续从绑定的卡里扣款；
  5. 访问 `https://aistudio.google.com/api-keys`，为项目关联该结算账号，升级为 Paid Tier 后复制 API Key 即可优先消耗每月赠金。
* **值得注意的隐藏价值**：
  * **隐私等级提升**：AI Studio 免费层的输入数据可能被用于模型改进；绑定结算账号（即便只消耗赠金）后即进入 **Paid Tier**，输入数据**不再用于训练 Google 模型**；
  * **适用场景**：接入翻译/阅读插件（如沉浸式翻译、Obsidian 插件、桌面聚合客户端）、n8n / Dify / 飞书机器人自动化工作流，或作为个人小项目的后端接口；
  * 备注：AI Studio 网页端（`aistudio.google.com`）还支持直接调 System Instructions、Temperature、结构化输出、模型对比（Compare）与 `Build` 原型构建模式。

---

### 3. Flow（视频 / 生图）与 Flow Music Plus（独立音乐池）

* **官方入口**：
  * 视频与图像创作：`https://flow.google.com`
  * 音乐生成：`https://flowmusic.app`
* **权益要点**：
  * **Flow 视频积分**：Pro 每月 1,000 积分（最高 1080p 超分）；Ultra 5x 为 10,000 积分、Ultra 20x 为 25,000 积分，且解锁 **4K 超分**与更高的 Veo 额度；
  * **Flow Music Plus**：用 Pro / Ultra 账号登录 `flowmusic.app` 即可激活**每月 10,000 音乐积分**（与 Flow 视频积分互相独立），基于 Lyria 模型生成并自带商用授权，支持导出 MP3 / WAV。
* **省积分建议**：先在 Gemini 里把分镜脚本打磨定稿，先用低分辨率或静态关键帧确认构图与人物一致性，确认无误后再消耗高额积分生成完整片段与 4K 超分。

---

### 4. Gemini Notebook（原 NotebookLM）+ Deep Research / Tasks 闭环

* **官方入口**：`https://notebook.google.com`
* **付费增强**：单个笔记本最高支持 **300 个来源**、4–5 倍以上调用配额，并支持**无水印导出**（双人播客音频概览、信息图、学习卡片等）。
* **推荐研究闭环**：
  1. 在 Gemini 中用 **Deep Research** 或 **Tasks** 并发检索公开资料并自动生成带引用的长报告；
  2. 将报告一键导出到 **Google Docs**；
  3. 把 Docs、PDF、网页和 YouTube 链接导入 **Gemini Notebook**，基于明确出处提炼结构化论点（显著降低幻觉），或一键生成播客音频供通勤复盘。
* **注意事项**：YouTube 链接解析主要依赖视频字幕；当源文档更新后，之前已生成的播客或演示材料通常不会自动刷新，需手动重新生成。

---

### 5. Antigravity 进阶额度 + Chrome Auto browse

* **Antigravity 与 CLI（`agy`）**：
  * 订阅档位直接决定 Antigravity 的模型访问范围与 5 小时/周配额上限；Ultra 档解锁 **Gemini 4 Carbon**、Deep Think 以及更高的并发/后台任务额度；
  * 在 Antigravity 设置中可将 **Planning（规划模型）** 与 **Execution（执行模型）** 拆开配置（例如规划用 `Neon` / `Carbon`，常规执行用 `Hydrogen`），能显著延长共享额度池的可用时长；
  * 配合 CLI 的 `/usage`、`/plan`、`/compact` 与 `/swarm`（多 Agent 协同，建议在 Ultra 档位下高频使用）管理复杂仓库开发。详细配置见 [Antigravity 配置与实战技巧](./antigravity-setup-and-tips.md)。
* **Chrome Auto browse（浏览器自主代理）**：
  * 独立于对话的付费代理池，Ultra 档享有更高配额；
  * 需使用最新版正式版 Chrome、登录付费 Google 账号、处于支持地区且为非无痕窗口（可在 Chrome `设置 → AI 创新功能 → Chrome 中的 Gemini` 检查权限）；
  * 适合比价、筛选房源/机票、多网页信息汇总等重复流程；涉及账号登录与付款时会自动暂停交由人工接管，安全边界清晰。

---

### 6. 大容量 Google One 家庭共享 + YouTube 会员

* **Google One 存储（Pro 5 TB / Ultra 5x 20 TB / Ultra 20x 30 TB）**：
  * 该空间**仅用于 Gmail、Google Drive 与 Google Photos 文件存储**，与模型上下文窗口无关；
  * 开通后**不会自动共享给家庭组**，需手动前往 `https://one.google.com/settings` →「管理家庭设置」→ 开启「与家人共享 Google One」（最多添加 5 名成员，共 6 人共用总容量，彼此文件完全隐私隔离）。
* **YouTube 会员（视地区政策提供）**：
  * **Pro**：主号独享 **YouTube Premium Lite**（减少大部分视频广告，不含 YouTube Music 与 Shorts 无广告，不可共享）；
  * **Ultra（5x / 20x）**：附带 **YouTube Premium Family**，最多 6 名家庭成员共享完整无广告 YouTube、YouTube Music、后台播放与离线下载。

---

## 三、四个容易忽略的原生生态协同玩法

除上述独立权益池外，把 Google 套件打通后能进一步提升日常效率：

1. **Chrome 侧边栏 + 已关联应用（Connected Apps）**：
   * 在 `https://gemini.google.com/customize/connectors` 启用 **Google Workspace、Search、YouTube、Google Photos** 关联；
   * 在 Chrome 中用快捷键（macOS `Ctrl+G` / Windows `Alt+G`）唤出侧边栏，或地址栏输入 `@gemini` + `Tab` 发起提问；支持用 `@` 同时引用多个已打开标签页做横向对比。
2. **Workspace 原地协作（Gmail / Docs / Sheets / Slides）**：
   * 在 Gmail 侧边栏直接总结长邮件并起草回复；在 Docs 中直接引用 Google Drive 里多份 PDF/文档的数据辅助写作；在 Sheets 中用自然语言生成表结构与公式；把高频重复的写作/审核规范存成 **Gems** 复用。
3. **YouTube 视频原生拆解**：
   * 启用 YouTube 关联后，把长视频链接丢给 Gemini 或在播放页直接打开 Chrome 侧边栏，即可按时间戳提炼核心观点与行动项，再一键转存 Docs 或导入 Notebook。
4. **Colab 内置 Gemini 编程助手**：
   * 无需填 API Key，直接在 Colab 界面调用内置 Gemini 助手即可让它帮你挂载 Google Drive、安装依赖、生成分析代码并一键修复报错，非专业程序员也能把每月的 GPU 算力用起来。

---

## 四、按角色快速对照：开完会员先激活哪几项？

| 使用角色 | 建议优先激活的 2–3 项权益 |
| --- | --- |
| **开发者 / 独立构建者** | ① 到 `me.developers.google.com/benefits` 领月度 API 赠金并在 Cloud 设好预算上限 → ② 配置 Antigravity 规划/执行双模型拆分 → ③ 需要跑 GPU 脚本时用 Colab CCU |
| **视频 / 自媒体创作者** | ① 登录 `flowmusic.app` 激活每月 10,000 商用音乐积分 → ② 用 Flow 生成与超分素材 → ③ 大体积素材直接存 5–30 TB Google Drive 并配合 Colab 批量处理 |
| **研究者 / 写作与学习者** | ① 开启 Workspace 关联 → ② 跑通 `Deep Research / Tasks → Docs → Notebook Pro` 引用与无水印播客闭环 → ③ 善用 Chrome 侧边栏多标签对比 |
| **家庭与日常办公用户** | ① 在 `one.google.com/settings` 手动开启大容量家庭存储共享 → ② Ultra 用户核对并启用 6 人 YouTube Premium Family → ③ 开启 Gmail / Docs 侧边栏辅助 |

---

[← 上一篇：Google AI（Plus / Pro / Ultra）选购与开通指南](./gemini-pro-vs-ultra.md) | [下一篇：Google Antigravity 配置与实战技巧 →](./antigravity-setup-and-tips.md)
