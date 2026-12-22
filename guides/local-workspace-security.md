# 本地工作区安全清单

Local workspace isolation, secret hygiene, least-privilege approvals, and a `git diff` review checklist for **Claude Code** and **Claude Desktop**.

目标很具体：让 Agent 在你指定的项目里干活，同时把源码、环境变量和构建产物留在本机，并且每一次高风险工具调用都经过可审查的批准。

相关官方文档：

- [Security](https://code.claude.com/docs/en/security)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Settings](https://code.claude.com/docs/en/settings)
- [Bash sandboxing](https://code.claude.com/docs/en/sandboxing)

---

## 1. 先划清数据边界

本地使用 Claude Code 时，至少有三类数据，处理方式不同：

| 数据 | 默认应放在哪 | 会不会离开本机 |
| --- | --- | --- |
| 源代码、`.git`、依赖缓存、构建产物 | 本机项目目录 | 存储上应留在本机 |
| `.env`、云密钥、SSH 私钥、生产 kubeconfig | 本机，且对 Agent 默认不可读 | 一旦被读进上下文，就可能随请求发出 |
| 提示词、模型为完成任务读取的代码片段、对话上下文 | 会话链路 | 会经过 Claude 服务 |

因此，“工作区留在本机”解决的是**仓库和产物的存放位置**，解决不了“把密钥贴进提示词”或“让 Agent 读取 `.env` 再总结”这类问题。后一类必须靠权限规则和人工审查。

### 启动位置

- 在仓库根目录，或明确的子项目目录启动。
- 不要在 `$HOME`、`/Users/<you>`、`C:\Users\<you>` 或磁盘根目录启动。家目录启动时，工作区边界过大，而且官方说明：在家目录接受的 workspace trust 只对当前会话有效。
- 一个会话只服务一个任务边界。修前端就不要把整个 monorepo 的运维脚本目录一并交给 Agent，除非这次任务确实需要。

### 建议的目录约定

```text
~/work/my-app/                 # 只在这里启动 Claude Code
  .git/
  src/
  tests/
  dist/                        # 构建产物，加入 .gitignore
  .env                         # 本地密钥，加入 .gitignore
  .env.example                 # 只保留键名，不含真实值
  .claude/
    settings.json              # 可提交的团队权限
    settings.local.json        # 个人覆盖，不要提交
  CLAUDE.md                    # 项目约定，不能替代权限规则
```

`CLAUDE.md` 只能影响模型“想做什么”。真正拦住工具调用的是 permission rules、permission mode、sandbox 和 hooks。

---

## 2. 工作区隔离

### 2.1 用 Git 隔离产物和密钥

`.gitignore` 至少覆盖：

```gitignore
# secrets
.env
.env.*
!.env.example
*.pem
*.p12
id_rsa
id_ed25519
credentials.json
.kube/config

# local agent state
.claude/settings.local.json

# build artifacts
dist/
build/
out/
.next/
coverage/
node_modules/
target/
*.log
```

构建产物留在本机磁盘即可，不要为了让 Agent “看见编译结果”就把 `dist/` 提交进仓库。需要核对产物时，让 Agent 在本机运行构建命令，再读日志或抽查文件。

### 2.2 用权限规则隔离 Agent 可读范围

Claude Code **不会读取** `.claudeignore`。官方要求把敏感路径写成 `Read` deny 规则。deny 规则会作用于内置文件工具，以及它能识别的 `cat`、`head`、`sed` 等命令；但 `grep -r` 或一段自己打开文件的脚本仍可能读到内容。所以 deny 规则是第一层，不是唯一一层。

可提交的团队配置示例（`.claude/settings.json`）：

```json
{
  "permissions": {
    "defaultMode": "default",
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(./**/*.pem)",
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.config/gcloud/**)",
      "Read(~/.kube/**)",
      "Read(~/.docker/config.json)",
      "Read(~/.npmrc)",
      "Bash(git push *)",
      "Bash(git push)"
    ],
    "ask": [
      "Bash(git commit *)",
      "Bash(npm publish *)",
      "Bash(docker push *)",
      "Bash(kubectl *)",
      "Bash(terraform *)",
      "WebFetch"
    ],
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)",
      "Bash(npm test)"
    ]
  }
}
```

规则按 **deny → ask → allow** 判定，先匹配先生效。宽 deny 不能被更窄的 allow 挖洞。例如已经 deny 了 `Bash(git push *)`，再写一条 `Bash(git push origin feature)` 的 allow 也不会放行。

个人临时放行写到 `.claude/settings.local.json`，并确认它不会被提交。团队共享的底线写到 `.claude/settings.json`。

### 2.3 收紧工作区外读写

对敏感仓库，建议同时打开：

```json
{
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true,
    "disableBypassPermissionsMode": "disable"
  }
}
```

说明：

- `blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories` 限制的是内置文件工具和部分可识别的读文件命令。Shell 命令仍可能写到工作区外，所以还要配合 Bash sandbox。
- `disableBypassPermissionsMode` 防止会话被切到跳过审批的模式。这个模式只适合隔离容器或虚拟机。
- 需要读取工作区外的文档时，用 `additionalDirectories` 显式加入，不要把整个家目录加进去。

### 2.4 Bash sandbox

用 `/sandbox` 打开 Bash 沙箱后，Claude 跑的 shell 命令默认只能写当前工作目录和临时目录，访问未允许的网络主机会被询问或拦截。沙箱能减少误删家目录文件、误连陌生站点这类事故。

沙箱的边界也要记住：

- 它不是绝对安全边界。能决定 Claude 执行什么命令的人，仍可能让命令在沙箱外重跑。
- 内置的 Read / Edit / Write 工具不走沙箱，只走权限规则。
- Hooks 和本地 MCP 服务器按你的用户权限运行。
- 沙箱默认仍可能读到大量本机文件。凭证目录要靠 deny 规则和沙箱的凭证隐藏一起收。

敏感仓库更稳妥的做法是：Manual 模式 + deny 规则 + sandbox；更高隔离需求则把整个 Claude Code 放进 dev container 或虚拟机。

---

## 3. 环境变量保护

环境变量是最容易被忽略的泄漏面。Claude Code 的进程环境会被它启动的命令继承；你在 shell 里 `export` 过的 `GITHUB_TOKEN`、`AWS_SECRET_ACCESS_KEY`、`NPM_TOKEN`，都可能被后续构建脚本读到。

### 3.1 启动前检查

```bash
# 当前 shell 里有哪些代理和密钥类变量
env | grep -Ei 'token|secret|password|key|proxy' | sed 's/=.*/=*** /'

# 项目是否把密钥写进了可被提交的文件
git grep -nI -E 'AKIA[0-9A-Z]{16}|BEGIN (RSA |OPENSSH )?PRIVATE KEY|ghp_[A-Za-z0-9]{20,}'
```

发现真实密钥后，先轮换，再清理 Git 历史。只删工作区文件不够。

### 3.2 放置原则

1. **真实值只放本地**：`.env`、系统钥匙串、密码管理器，或 CI 的密钥存储。
2. **仓库只放模板**：`.env.example` 保留键名和假值。
3. **按任务注入**：这次只跑前端测试，就不要把生产数据库 URL 留在当前 shell。
4. **开发密钥与生产密钥分离**：Agent 会话默认只拿开发环境凭证。
5. **不要把密钥写进 `CLAUDE.md`、issue、提示词或截图。**

### 3.3 Claude Code 自己的配置文件

| 文件 | 用途 | 是否提交 |
| --- | --- | --- |
| `~/.claude/settings.json` | 你这台机器上的个人默认 | 否 |
| `.claude/settings.json` | 团队共享权限、hooks | 可以 |
| `.claude/settings.local.json` | 个人覆盖、会话里点过的“以后都允许” | 否 |
| `~/.claude.json` | 客户端自己维护的账号与本地状态 | 否 |

不要把 API key 写进可提交的 `.claude/settings.json`。需要给项目设置非敏感环境变量时，用 settings 里的 `env` 字段，并确认值可以公开。

### 3.4 构建与包管理器

- NPM / pip / Docker 登录态常常落在 `~/.npmrc`、`~/.pypirc`、`~/.docker/config.json`。这些文件应进入 deny 列表。
- CI 里给 Claude Code 用 `dontAsk` 或非交互模式时，只预授权测试命令，不要把发布凭证注入同一个 job。
- 本地 `docker compose` 若通过 `env_file` 注入密钥，确认 Agent 的任务是否真的需要启动这套栈。不需要就不要让它 `compose up`。

---

## 4. 最小权限审批

### 4.1 先选模式，再谈效率

| 模式 | 适合 | 不适合 |
| --- | --- | --- |
| `default` / Manual | 陌生仓库、含密钥的项目、需要逐条确认的改动 | 已经充分信任、且命令面很小的重复任务 |
| `plan` | 先摸清代码再动手，离开电脑前先出方案 | 已经批准计划、只差执行的收尾 |
| `acceptEdits` | 你正在旁边看 diff，只想减少“改文件”的点击 | 无人值守，或仓库里有生成文件 / 迁移脚本 |
| `auto` | 长任务，且 deny / ask 规则已经收紧 | 生产配置、发布、权限变更 |
| `dontAsk` | CI 里只跑预授权命令 | 交互式开发 |
| `bypassPermissions` | 一次性容器或虚拟机 | 日常开发机 |

较新的 Claude Code 版本可能默认进入 `auto`。敏感仓库请显式改回 Manual：

```bash
claude --permission-mode default
# 或
claude --permission-mode plan
```

也可以在个人设置里写 `"permissions": { "defaultMode": "default" }`。

### 4.2 审批时看什么

每次弹出工具权限，至少核对四件事：

1. **命令原文**：是 `npm test`，还是 `npm test && curl ... | sh`。
2. **工作目录**：会不会写到仓库外，或改到另一个项目。
3. **网络目标**：下载依赖可以，把仓库内容 POST 到陌生域名不行。
4. **后续影响**：这条命令会不会 `git push`、改远程、发消息、动云资源。

“Yes, and don’t ask again” 会把规则写进本地 settings。只对真正稳定、可重复、无副作用的命令使用，例如 `npm run lint`。对 `git push`、包发布、数据库迁移，保持每次询问。

### 4.3 建议始终询问或直接拒绝的操作

- `git push`、`git push --force`、改 remote、删远程分支
- `npm publish`、`docker push`、上传制品
- `kubectl`、`terraform apply`、云厂商 CLI 的写操作
- 读取或打印 `.env`、token、私钥
- `curl | sh`、执行来路不明的安装脚本
- 修改 CI 配置、branch protection、CODEOWNERS
- 大范围 `rm -rf`、清空数据库、跑迁移

### 4.4 MCP 与 hooks

- 项目里的 `.mcp.json` 要当代码审查，不要因为“仓库里已经有了”就自动信任。
- 只启用当前任务需要的 MCP。用不到的数据库、工单、云盘连接先关掉。
- Hook 脚本与普通代码一样审查。Hook 运行在沙箱外，权限等于你的用户。

---

## 5. `git diff` 审查清单

Agent 改完代码后，提交前按下面顺序看一遍。手机上审批时用同一份清单，只是屏幕更小，更要先看文件列表再看细节。

### 5.1 先看范围

```bash
git status
git diff --stat
git diff --name-only
```

- [ ] 改动文件是否都属于这次任务？
- [ ] 有没有意外出现 `.env`、密钥、证书、本地 settings？
- [ ] 有没有把 `dist/`、`coverage/`、`node_modules/` 或日志加进暂存区？
- [ ] 有没有改到 `.github/workflows/`、`Dockerfile`、部署脚本、权限配置，而任务本身并不需要？

### 5.2 再看内容

```bash
git diff
git diff --cached
```

- [ ] 有没有新增对外网络请求、遥测或把数据发到第三方？
- [ ] 有没有把密钥、token、内部域名写进源码或测试快照？
- [ ] 有没有关闭鉴权、跳过校验、把 CORS 改成 `*`？
- [ ] 有没有大段删除测试、降低断言、或把失败测试改成 skip？
- [ ] 依赖变更是否必要？锁文件是否与 `package.json` / `go.mod` 一致？
- [ ] 生成代码和手写代码是否被一起改乱？

### 5.3 最后验证

```bash
# 按项目替换
npm test
npm run lint
git diff --check
```

- [ ] 测试和 lint 在本机通过。
- [ ] 构建产物仍只存在于本地输出目录。
- [ ] 提交说明能对应 diff，没有夹带无关重构。
- [ ] 需要推远程时，由你自己执行 `git push`，或至少单独批准这一步。

### 5.4 发现越界改动时

1. 先停掉当前会话，避免 Agent 继续写文件。
2. 用 `git diff` 和 `git stash` / `git checkout -- <path>` 收回不该出现的改动。
3. 把这次暴露出来的路径补进 deny / ask 规则。
4. 如果密钥已经进入 diff 或会话上下文，按泄漏处理：轮换凭证，再清理历史。

---

## 6. 开工前 10 分钟检查

- [ ] 在项目目录启动，工作区不是家目录。
- [ ] `.env` 与构建产物已被 Git 忽略。
- [ ] `.claude/settings.json` 含密钥路径的 `Read` deny。
- [ ] 当前 shell 没有多余的生产凭证。
- [ ] 权限模式与仓库敏感度匹配。
- [ ] `git push`、发布、云资源写操作仍需确认。
- [ ] 需要时已打开 Bash sandbox。
- [ ] 只启用了本次任务需要的 MCP。
- [ ] 知道构建产物输出目录，并且它不会被提交。
- [ ] 清楚哪些内容会随提示词离开本机：你主动提供的上下文，以及 Agent 为完成任务读到的代码。

做完这些，本地工作区的默认状态就是：代码和产物在本机，密钥默认不可读，高风险命令默认要问你。远程主机怎么选、离开电脑后怎么审批，分别见 [remote-host-checklist.md](./remote-host-checklist.md) 和 [mobile-approval-workflow.md](./mobile-approval-workflow.md)。
