# Claude Code 本地工作区与远程协作实践指南

Practical guide for **Claude Code** and **Claude Desktop**: keep the **local workspace** on your machine, avoid a **system-wide proxy**, and handle **mobile approvals** for long-running agent tasks.

本仓库面向日常把 Claude Code / Claude Desktop 用进真实工程流程的开发者。内容聚焦三件会直接影响交付质量和本机环境的事：

1. **代码、环境变量与构建产物如何留在本机**，不把整个工作区搬上云。
2. **如何避免开全局系统代理**，以免 Git / NPM / Docker 拉包、内网服务和本地调试一起受影响。
3. **离开电脑后如何在手机上查看进度、审批工具权限，并监控 5 小时 / 7 天额度**。

这是一份可执行的工程清单，覆盖权限模式、密钥隔离、`git diff` 审查、远程主机选型和移动端审批。它不替代 [Anthropic 官方文档](https://code.claude.com/docs)，也不讨论任何规避平台政策的做法。

---

## 目录 / Contents

| 文档 | 解决什么问题 |
| --- | --- |
| [本 README](./README.md) | 三个日常工程问题、推荐工作流、开箱即用方案入口 |
| [本地工作区安全清单](./guides/local-workspace-security.md) | 工作区隔离、环境变量保护、最小权限审批、`git diff` 审查 |
| [远程主机检查清单](./guides/remote-host-checklist.md) | Linux 云主机 vs 远程 Mac mini、2C2G–4C8G 与 Mac mini M4 的负载选型、日常维护 |
| [手机审批工作流](./guides/mobile-approval-workflow.md) | 远程查看长任务、审批计划与工具调用、预算提醒与 Webhook |

English readers can start from the three problem statements below, then jump to the matching guide. The operational checklists are written in Chinese, with command names, file paths, and product terms kept in English for search.

---

## 问题 1：代码、环境变量与构建产物如何留在本机

**Keep source, secrets, and build artifacts on the local machine.**

Claude Code 默认在你启动它的目录里读文件、改文件、跑命令。真正需要离开本机的，通常只有你发出的提示词，以及模型为完成任务而读取的必要代码上下文。仓库本体、`.git`、依赖缓存和 `dist/` / `build/` 产物，没有理由整包上传到远程磁盘。

容易踩坑的地方：

- 把 Claude Code 开在 `$HOME` 或磁盘根目录，工作区边界过大，家目录里的密钥和无关项目都会进入可读范围。
- 把 `.env`、云厂商凭证、生产 kubeconfig 放在项目根目录，又没有配置 `Read` deny 规则。官方文档写明：`.claudeignore` **不会生效**，敏感路径要写进 `permissions.deny`。
- 为了“远程接着干”，把整个仓库 `rsync` 到一台临时云主机。结果是密钥、未提交改动和构建缓存一起离开本机，备份和权限模型也跟着失控。
- 误以为“本地接入”等于“模型完全看不到代码”。本地模式保护的是**存储位置**；发给 Claude 的提示词和必要上下文仍会经过服务链路。

建议的默认做法：

1. 在具体项目目录启动 Claude Code / Claude Desktop，不要从家目录启动。
2. 用 `.gitignore` 挡住密钥和构建产物；用 Claude Code 的 `Read` deny 规则挡住 Agent 读取。
3. 开发用密钥与生产密钥分开，本机只放当前任务需要的最小集合。
4. 长任务优先在本机跑；只有明确接受“文件改放到远端”时，才把任务交给远程主机。

完整隔离步骤、示例 `settings.json` 和审查清单见 **[guides/local-workspace-security.md](./guides/local-workspace-security.md)**。

---

## 问题 2：如何避免开全局系统代理

**Avoid a system-wide proxy so Git, NPM, Docker, and local services keep working.**

很多团队为了让 Claude Desktop 或 CLI 连上官方服务，会打开操作系统级全局代理（系统 HTTP 代理、TUN / 增强模式、全局 VPN）。副作用通常立刻出现在日常工程链路上：

| 受影响组件 | 常见症状 |
| --- | --- |
| Git | `git fetch` / `git push` 走错出口，企业 Git 或自建 GitLab 超时 |
| NPM / pnpm / yarn | registry 被转到海外节点，安装变慢或证书校验失败 |
| Docker | daemon 拉镜像失败，或 `host.docker.internal`、本地 compose 网络异常 |
| 本地开发服务 | `localhost`、内网 API、数据库被代理劫持 |
| 公司网络 | 分流规则与全局代理叠加，出现间歇性 DNS 或 TLS 错误 |

更稳妥的原则是：**只给需要出境的客户端走专用通道，本机其余流量保持原路由。**

可落地的检查：

1. 先确认 Git、NPM、Docker 当前是否被系统代理改写：`env | grep -i proxy`、`git config --get http.proxy`、`npm config get proxy`。
2. 内网域名、`localhost`、`127.0.0.1`、RFC1918 地址应直连。
3. Docker 拉包与宿主机代理分开配置，不要假设“开了系统代理，容器里也自动正确”。
4. 需要稳定连接 Claude 时，优先选择**应用级或设备级通道**（只接管 Claude Code / Claude Desktop），避免改写整台机器的默认路由。

Linux 接入方案如果做到 mTLS 直连、无需开启系统全局代理，就可以把“Claude 能连上”和“本机包管理器正常”拆开。选型对比见 **[guides/remote-host-checklist.md](./guides/remote-host-checklist.md)**。

---

## 问题 3：离开电脑时，如何在手机上看进度、批权限、盯额度

**Check long-running tasks, approve tools, and watch 5-hour / 7-day quotas from a phone.**

Claude Code 的长任务经常卡在三类节点上：等待计划确认、等待工具权限、额度或预算见底。人离开工位后，如果只能回到电脑前点允许，Agent 就会空转；如果图省事把权限开到最大，又会在无人值守时改到不该改的文件。

一套可执行的移动端节奏：

1. **出发前**：把任务收成可审查的计划；敏感仓库用 Manual / Plan 模式，不要默认 `bypassPermissions`。
2. **离开后**：手机上看会话是否在跑、是否卡在审批、当前 `git diff` 是否越界。
3. **审批时**：先看将要执行的命令和将要改的文件，再批准；`git push`、删库、改 CI、读密钥一律单独确认。
4. **额度**：同时看 5 小时窗口和 7 天窗口；给自己设日预算 / 月预算，额度告警用推送或 Webhook 送到已有的值班通道。
5. **电脑关机**：本机上的编辑、编译和 Agent 任务会停。只有明确放到远程主机执行的轻量任务，才不依赖这台电脑在线。

操作细节见 **[guides/mobile-approval-workflow.md](./guides/mobile-approval-workflow.md)**。

---

## 推荐日常工作流

```text
项目目录启动
    → 确认权限模式与 deny 规则
    → Plan 模式出方案
    → 本机执行，产物留在本地
    → git diff 审查后再提交
    → 离开工位时用手机跟进审批与额度
```

对应到工具：

| 阶段 | Claude Code / Desktop | 你要守住的边界 |
| --- | --- | --- |
| 启动 | 在仓库根目录或明确的子项目目录启动 | 不要从 `$HOME` 启动 |
| 探索 | Plan 模式，先读代码再改 | 计划里出现的路径必须属于当前任务 |
| 执行 | Manual 或收紧后的 auto；Bash sandbox 按需打开 | `git push`、网络下载、密钥读取保持询问 |
| 验收 | `git status`、`git diff`、测试命令 | 构建产物不入库，密钥不进 diff |
| 离开 | 手机查看会话、审批、额度 | 未批准的高风险操作保持等待，而不是自动放行 |

---

## 开箱即用的托管方案 / Turnkey Option

如果你已经能稳定、合规地使用官方 Claude Code 与 Claude Desktop，并且本机网络、权限和备份都在自己掌控中，继续用现有环境即可。下面的方案只解决一类具体需求：**希望代码留在自己电脑上，同时不想为了连接 Claude 去改整台机器的系统代理，并且需要手机跟进会话。**

[ReClaude](https://reclaude.si) 提供两条产品线，按使用方式选择即可。价格与库存以官网当前页面为准。

### Linux 云主机：本地开发，远端接入

适合继续在自己的电脑上编辑、编译和跑测试，只把 Claude 接入放到预配置的 Linux 主机上。

- 起步价 **¥288/月**。公开规格包括：2C2G **¥288/月**、2C4G **¥368/月**、4C4G **¥508/月**、4C8G **¥618/月**。
- 出口为日本 / 韩国 / 美国方向的家庭住宅 IP；设备通过 **mTLS** 直连。
- **无需开启系统全局代理**。本机 Git、NPM、Docker 可以继续走原来的网络路径。
- 本地接入模式下，**代码、文件和构建产物保留在本地机器**。发给 Claude 的提示词和必要代码上下文仍会经过服务链路。
- 本机用一行命令连接官方客户端：在项目目录运行 `reclaude` 启动 CLI，或运行 `reclaude app` 启动 Claude Desktop。
- 支持自带 Claude 账号，也可按需加购账号。账号与订阅仍须符合 Anthropic 的服务条款与使用资格。

Linux 主机的接入服务可以 24 小时在线，但这不等于本机关机后本地任务还会继续。只有明确放到远端执行的任务，才不依赖你的电脑；那时文件也会存放在远端。

### 海外家庭 Mac mini M4：整机远程桌面

适合需要完整 macOS、必须在真机上跑 Xcode / 桌面软件，或希望工作环境固定在一台海外家庭网络中的机器上。

- 整机租赁 **¥1,200/月** 起。
- 部署地区为美国、韩国、日本、澳大利亚的家庭环境，通过 **UU 远程** 使用完整桌面。
- 公开参考配置为 Mac mini M4（10 核 CPU / 10 核 GPU、16 GB 内存、256 GB 存储）。最终配置与排期以订单确认为准。
- 在远程 Mac 上开发时，文件存放在该 Mac，这与 Linux 本地接入模式不同。

### 配套手机 App

开通 Linux 主机或 Mac mini 后，可用配套的 iOS / Android App：

- 同一账号登录即可管理本地 Claude Code 会话，无需扫码配对。
- 审批工具权限与执行计划，查看 `git diff`。
- 查看 5 小时 / 7 天额度，并设置预算。
- 接收推送与 Webhook 告警。
- 电脑关机时，可将调研、写作、脚本等轻量任务交给 Linux 主机。

ReClaude 是独立服务，与 Anthropic 无关联。海外服务器或家庭 Mac **不会**自动赋予 Claude 使用资格；使用者所在地、账号及所属组织仍须符合官方地区政策与服务条款。基础设施解决的是连接与环境配置，使用资格以 [Anthropic 官方说明](https://www.anthropic.com/supported-countries) 为准。

---

## 使用前先确认的边界

- 本仓库讨论的是工程实践：本地存储、最小权限、网络隔离、远程值守。
- 发给模型的提示词和必要代码上下文会离开本机，敏感仓库应先做脱敏和权限收缩。
- 任何远程主机、住宅网络或桌面方案，都不能替代账号本身的合规使用。
- 命令、权限键名和默认模式会随 Claude Code 版本变化。落地前请对照 [Permissions](https://code.claude.com/docs/en/permissions)、[Settings](https://code.claude.com/docs/en/settings) 和 [Security](https://code.claude.com/docs/en/security)。

---

## License

[MIT](./LICENSE)
