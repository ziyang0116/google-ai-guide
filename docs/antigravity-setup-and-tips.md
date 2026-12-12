# Google Antigravity 配置与实战技巧（2026）

**Google Antigravity（简称 AGY）** 是 Google 推出的 AI-first Agent 开发平台，提供 **Antigravity App（桌面端 2.0）**、**Antigravity IDE（独立编辑器）**、**主流 IDE 扩展**（VS Code / JetBrains / Zed / Xcode 等）以及 **Antigravity CLI（`agy`）** 四种入口。

本文整理国内开发者在使用 Antigravity 时最常见的选型、认证机制、项目定制、多账号隔离与网络排错实践。

---

## 一、四个客户端怎么选？

| 客户端形态 | 核心特点 | 适合场景 |
| --- | --- | --- |
| **Antigravity App（2.0）** | 独立的 Agent 任务指挥中心：左侧项目/会话列表、支持子代理（Subagents）、后台定时任务、Artifact 预览与浏览器联动 | 并行推进多个任务、将调研/实现/验证交给 Agent 后台执行 |
| **Antigravity IDE** | 基于 VS Code 构建的独立 AI 编辑器：Tab 预测补全、`Cmd/Ctrl+I` 行内修改、侧边栏 Agent、可视化 Diff | 习惯在编辑器内边读代码边与 AI 结对编程 |
| **IDE Extensions** | 安装在现有的 VS Code / JetBrains / Xcode / Zed 中 | 希望保留原有编辑器配置、插件与快捷键习惯 |
| **Antigravity CLI (`agy`)** | 轻量终端交互入口，支持 Headless 无头模式、斜杠命令与脚本化调用 | 终端工作流、SSH 远程开发或 CI/自动化流水线 |

官方入口：
* 下载页：`https://antigravity.google/download`
* 官方文档总索引：`https://antigravity.google/llms.txt`

---

## 二、认证机制与订阅额度说明

1. **本地统一认证层**：
   * 在同一台机器的同一个操作系统用户下，Antigravity App、Antigravity CLI（`agy`）与 IDE 扩展**共享同一套本地登录态**。在任一客户端登录个人 Google 账号后，其他本地入口会自动复用。
2. **个人账号 vs Workspace 账号**：
   * 个人 Google 账号的 **Free / Google AI Plus / Google AI Pro / Google AI Ultra** 订阅均可用于 Antigravity，不同档位对应不同的模型访问范围与配额窗口；
   * **Google Workspace 企业/教育邮箱账号通常不包含个人版 Antigravity 额度**，需通过 Google Cloud / Gemini Enterprise 授权或相应企业计费方案启用。
3. **配额评估建议**：
   * 建议先用 Free、Plus 或 Pro 跑通实际工作流；只有频繁遇到限额冷却且明显影响开发效率时，再评估升级更高档位（详见 [Google AI 档位选购指南](./gemini-pro-vs-ultra.md)）。

---

## 三、项目级定制：用好 `.agents/` 目录

Antigravity 支持在项目仓库和全局配置中定义规则（Rules）、技能（Skills）与 MCP 工具，减少每轮对话重复交代上下文：

```text
your-project/
└── .agents/
    ├── rules/       # 项目铁律（编码规范、禁令、提交前必跑检查）
    ├── skills/      # 按需加载的领域技能包（SKILL.md）
    └── ...
```

### 实用建议

* **把团队/仓库约束写进 Rules**：例如「修改代码后必须执行 `npm run build && npm test`」「未经明确指令不要执行 `git push` 或生产部署」「严禁将 `.env` 与密钥写入仓库」。
* **高频使用内置斜杠命令**：
  * `/plan`：复杂重构前先输出分步方案，确认后再改动代码；
  * `/compact`：长会话上下文接近上限时主动压缩总结；
  * `/schedule`：配置定时巡检或延后执行的任务；
  * `/usage`（CLI）：查看当前周期内的额度消耗情况。

---

## 四、macOS 上同时使用多个 Google 账号怎么避免串号？

由于 Antigravity 在同一系统用户下共用本地认证层和 macOS Keychain，**直接多开窗口或混用 `Antigravity.app` 与 `Antigravity IDE.app` 容易出现登录态覆盖或互相顶号**。

较为稳妥的隔离方案：

1. **轻量尝试（`Antigravity IDE` 独立数据目录）**：
   ```bash
   open -n -a "Antigravity IDE" --args --user-data-dir "$HOME/.antigravity-pro2"
   ```
   *注：如果当前版本底层认证仍读取共享 `$HOME` 配置或同一 Keychain 槽位导致串号，请改用方案 2。*
2. **最彻底的物理隔离（推荐）：新建第 2 个 macOS 本地用户**
   * 在「系统设置 → 用户与群组 → 添加用户」中创建一个独立的本地用户，配合菜单栏「快速用户切换」使用；
   * 两个系统用户拥有完全独立的 `$HOME`、`~/.gemini/antigravity` 与系统 Keychain，互不干扰。
3. **并行修改同一仓库时必须使用 `git worktree`**：
   * 不要让两个 Agent 同时读写同一个工作目录，否则极易覆盖彼此改动或触发 `.git/index.lock` 锁冲突。使用 `git worktree` 拆出独立目录：
   ```bash
   git worktree add ../my-project-2 -b feat-branch-2
   ```
   完成后可通过 `git worktree list` 查看状态并用 `git worktree remove ../my-project-2` 清理。

---

## 五、国内使用常见报错排查

| 常见问题 | 常见原因 | 排查与解决方法 |
| --- | --- | --- |
| 登录后提示「所在地区暂不支持」 | ① 代理仅接管浏览器，桌面 App / 终端直连；② Google 账号归属地仍为非支持区 | ① 开启代理的 **TUN / 全局增强模式**，使用美国/日本/新加坡等支持地区稳定节点并重启客户端；② 按 [改区指南](./google-region-and-google-one.md) 检查 `policies.google.com/terms` 并申请改区 |
| 能启动但提示 `ineligible` 或没有 `Neon` 等高级模型 | 归属地与订阅正常，但未通过 **18+ 年龄验证**（欧盟等地区仅在个人资料填生日不算验证） | 访问 `https://myaccount.google.com/age-verification` 检查是否提示「需要验证您的年龄」，按页面要求通过信用卡或证件完成核验后再试 |
| 终端里 `agy` 或子进程连不上网 | 终端未走 TUN，也未设置代理环境变量 | 开启 TUN 模式，或在 shell 中临时设置 `export HTTPS_PROXY=http://127.0.0.1:<port>` 与 `HTTP_PROXY` |
| 浏览器自动化连不上本机 Chrome | Chrome 未开启远程调试端口 | 在 Chrome 地址栏打开 `chrome://inspect/#remote-debugging` 并启用远程调试 |
| 对话中途中断或频繁限流 | 共享节点 IP 质量差，或触及当前档位的短期配额窗口 | 优先切换独享/低复用率节点；确认是否触达配额上限（CLI 可用 `/usage` 查看，档位差异见 [选购指南](./gemini-pro-vs-ultra.md)） |

---

[← 上一篇：Google AI Pro / Ultra 全部权益清单与激活手册](./google-ai-benefits.md) | [下一篇：常见问题汇总（FAQ） →](./faq.md)
