# Google Antigravity 配置与实战技巧（2026）

**Google Antigravity（简称 AGY / 反重力）** 是 Google 推出的 AI-first Agent 开发平台，提供 **Antigravity App（桌面端 2.0）**、**Antigravity IDE（独立编辑器）**、**主流 IDE 扩展**（VS Code / JetBrains / Zed / Xcode 等）以及 **Antigravity CLI（`agy`）** 四种入口。

本文整理国内开发者上手 Antigravity 时最常遇到的安装、账号认证、自定义扩展和多账号隔离实践。

---

## 一、四个客户端怎么选？

| 客户端形态 | 核心特点 | 适合场景 |
| --- | --- | --- |
| **Antigravity App（2.0）** | 独立的 Agent 任务指挥中心：左侧项目/会话列表、支持子代理（Subagents）、后台定时任务、Artifact 预览与浏览器联动 | 同时推进多个任务、把大块调研/实现/测试交给 Agent 后台跑 |
| **Antigravity IDE** | 基于 VS Code 打造的独立 AI 编辑器：Tab 预测补全、`Cmd/Ctrl+I` 行内修改、侧边栏 Agent、可视化 Diff | 习惯在编辑器内边看代码边和 AI 结对编程 |
| **IDE Extensions** | 装进你现有的 VS Code / JetBrains / Xcode / Zed | 不想换编辑器、保留原有插件和快捷键习惯 |
| **Antigravity CLI (`agy`)** | 轻量终端交互界面，支持 Headless 无头模式、斜杠命令、快速脚本化调用 | 喜欢纯终端工作流、SSH 远程开发或自动化流水线 |

官方下载与最新文档索引：
* 官网下载：`https://antigravity.google/download`
* 官方文档总索引：`https://antigravity.google/llms.txt`

---

## 二、认证机制与订阅额度说明

1. **本地统一认证层**：
   * Antigravity App、Antigravity CLI（`agy`）和 IDE 扩展在同一台电脑的同一个操作系统用户下**共享同一套本地登录态**。在一个客户端登录个人 Google 账号后，其他本地入口会自动同步生效。
2. **个人账号 vs Workspace 账号**：
   * 个人 Google 账号的 **Free / Google AI Pro / Google AI Ultra** 订阅可直接用于 Antigravity，不同档位对应不同的高阶模型调用配额；
   * 注意：**Google Workspace 企业邮箱套餐通常不直接包含个人版 Antigravity 订阅额度**，企业账号需走 Google Cloud / Gemini Enterprise 授权或按量计费。
3. **如果你频繁撞额度限制**：
   * 轻度日常开发建议先用 **Google AI Pro**；重度多文件重构或长时间跑多 Agent 建议看 **Ultra 5x / 20x**（档位区别与开通参考见 [Gemini 选购指南](./gemini-pro-vs-ultra.md)）。

---

## 三、项目级定制：用好 `.agents/` 目录

Antigravity 支持项目级和全局级的规则、技能与 MCP 扩展，让 Agent 越用越懂你的代码库：

```text
your-project/
└── .agents/
    ├── rules/       # 项目开发规范（编码风格、禁止操作、部署前必须跑哪些测试）
    ├── skills/      # 可复用的领域技能包（SKILL.md），按需自动加载
    └── ...
```

### 实用建议

* **把团队/个人铁律写进 Rules**：例如「每次修改后必须运行 `npm run build && npm test`」「未经明确要求不要执行 `git push` 或线上部署」「敏感环境变量绝不提交」。
* **高频命令直接用 Slash Commands**：
  * `/plan`：复杂改动前先出分步方案，确认后再动手；
  * `/compact`：长对话上下文快满时主动压缩总结；
  * `/schedule`：配置定时巡检或延后提醒任务；
  * `/usage`（CLI）：快速查看当前模型额度消耗情况。

---

## 四、macOS 上同时使用 2 个 Google Pro 账号怎么不串号？

由于 Antigravity 在同一系统用户下共用统一本地认证层和 macOS Keychain，**直接多开窗口或同时打开 `Antigravity.app` + `Antigravity IDE.app` 往往会共享登录态甚至互相顶号**。

比较稳妥的隔离实践有 3 种：

1. **轻量尝试（`Antigravity IDE` 独立数据目录）**：
   ```bash
   open -n -a "Antigravity IDE" --args --user-data-dir "$HOME/.antigravity-pro2"
   ```
   *注：若新版本底层认证仍读取共享 `$HOME` 或同一 Keychain 槽位导致串号，请改用下面第 2 种方案。*
2. **最稳 100% 物理隔离（推荐）：新建第 2 个 macOS 本地用户**
   * 在「系统设置 → 用户与群组 → 添加用户」新建一个本地账号，配合菜单栏「快速用户切换」使用；
   * 两个系统用户拥有完全独立的 `$HOME`、`~/.gemini/antigravity` 和系统 Keychain，互不干扰。
3. **并行改同一个仓库务必用 `git worktree`**：
   * 千万不要让两个 Agent 同时改同一个本地工作目录，极易互相覆盖文件或触发 `.git/index.lock` 锁冲突。用 `git worktree` 拆成独立目录并行开发：
   ```bash
   git worktree add ../my-project-2 -b feat-branch-2
   ```

---

## 五、国内使用 Antigravity 常见报错排查

| 常见问题 | 原因 | 解决方法 |
| --- | --- | --- |
| 登录后提示「所在地区暂不支持」 | ① 代理仅开了浏览器规则模式，桌面 App / 终端未走代理；② Google 账号归属地仍为国区 | ① 开启代理的 **TUN / 全局增强模式**，并固定使用美国/日本/新加坡等支持地区节点；② 按 [改区指南](./google-region-and-google-one.md) 检查 `policies.google.com/terms` 并申请改区 |
| 终端里 `agy` 或子进程连不上网 | 终端未继承系统代理变量 | 启用 TUN 模式，或在 shell 中显式配置 `HTTP_PROXY` / `HTTPS_PROXY` |
| 浏览器自动化工具连不上本机 Chrome | Chrome 未开启远程调试 | 打开 Google Chrome 访问 `chrome://inspect/#remote-debugging` 并启用远程调试 |
| 偶尔回复中断或限流 | 当前节点 IP 共享度过高，或触发当前档位短期配额窗口 | 切换干净节点，或等待配额窗口重置；重度开发可考虑升级 [Google AI Pro / Ultra](https://12gpt.com/gemini?utm_source=github&utm_medium=referral&utm_campaign=google-ai) |

---

[← 上一篇：Gemini Pro 与 Ultra 选购开通指南](./gemini-pro-vs-ultra.md) | [下一篇：常见问题汇总（FAQ） →](./faq.md)
