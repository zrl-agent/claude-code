# Claude Code 仓库整体架构与模块功能解析

> 本文档基于对 `zrl-agent/claude-code`（`study` 分支，Fork 自 `anthropics/claude-code`）全仓库源码与配置的扫描，系统梳理仓库边界、分层架构、核心运行机制，以及**六大模块各自包含的具体功能清单**与源码入口。

---

## 1. 仓库定位与边界说明

* **闭源部分（不在本仓库）**：Claude Code 终端主程序二进制（LLM 对话主循环、基础工具执行器、多端渲染宿主）通过官方安装脚本（`claude.ai/install.sh`）、Homebrew 或 WinGet 闭源分发。
* **开源部分（本仓库核心）**：本仓库包含围绕核心引擎运转的六大模块——**内置插件运行时（`mods/`）、插件市场索引（`.claude-plugin/` + `plugins/`）、企业治理与云端网关蓝图（`examples/`）、安全开发沙箱（`.devcontainer/` + `Script/`）、仓库自举 AI 运维体系（`.github/` + `.claude/` + `scripts/` + `CLAUDE.md`）以及学习资料目录（`study-docs/`）**。

---

## 2. 整体分层架构

### 2.1 Mermaid 架构代码

```mermaid
flowchart TB
    subgraph Entry["入口与运行载体层"]
        E1["本地终端 / IDE"]
        E2["DevContainer 安全沙箱\n(.devcontainer/ + Script/)"]
        E3["GitHub 仓库事件\n(@claude / Issue / PR)"]
        E4["学习分支文档\n(README.md + study-docs/)"]
    end

    subgraph Runtime["① 核心内置插件与运行时契约层（mods/ + claude-code.d.ts）"]
        R1["外层安全与合规护盾\nhipaa-default · sec-default · privacy"]
        R2["中层功能增强与观测\ndiff · easel · agents-md · telemetry"]
        R3["Claude Code 核心引擎 ($ EngineInterface)\n公开插件契约 + claude-code/testing 测试套件"]
        R1 --> R2 --> R3
    end

    subgraph Eco["② 插件市场与生态索引层"]
        P1[".claude-plugin/marketplace.json\n12 个官方插件远程索引"]
        P2["plugins/README.md\n标准插件目录结构规范"]
        P1 --- P2
    end

    subgraph Ops["③ 仓库自举 AI 运维层"]
        O1[".claude/commands/ 斜杠命令\n(commit-push-pr / dedupe / triage-issue)"]
        O2[".github/workflows/ 15 条流水线 + scripts/\n(CI 三重加固: 防火墙Runner + 白名单 + auto审查)"]
        O1 --> O2
    end

    subgraph Enterprise["④ 企业治理、合规与私有网关层（examples/）"]
        G1["examples/settings/\nlax / strict / bash-sandbox / HIPAA"]
        G2["examples/mdm/\nmacOS plist & Windows GPO/Intune"]
        G3["examples/gateway/\nAWS Bedrock & GCP Agent Platform"]
        G4["examples/hooks/\nPreToolUse 外部脚本钩子示例"]
    end

    E1 --> R1
    E2 --> R1
    E3 --> O1
    R2 <--> P1
    O2 --> R3
    Enterprise -- "最高优先级组织托管策略注入" --> R1
```

### 2.2 SVG 可视化架构图

![Claude Code 仓库整体架构与六大核心模块全景图](./assets/00-architecture-overview.svg)

---

## 3. 核心运行机制：Mods 洋葱圈事件拦截模型

`mods/` 中的官方内置插件统一采用**洋葱圈中间件架构（Middleware Chain）**：

1. **统一入口**：每个 Mod 通过 `register(on, options)` 挂载到引擎事件链。
2. **链式签名**：事件处理函数采用 `($, e, next)`，支持在 `next(e)` 前执行前置校验/拦截，在 `next(e)` 后执行结果改写或副作用触发；不调用 `next(e)` 即可直接**短路拒绝（Short-Circuit）**。
3. **固定优先级（Seated Order）**：安全合规类 Mod（`hipaa-default` → `sec-default` → `privacy`）固定位于最外层，防止个人安装的 `user` 级插件绕过或篡改组织策略。

### 3.1 Mermaid 流转代码

```mermaid
flowchart LR
    Caller["模型 / 插件\n发起工具调用"] --> L1["第 1 关 · 最外层\nhipaa-default\n(医疗合规拦截)"]
    L1 -- "next(e)" --> L2["第 2 关 · 企业底座\nsec-default\n(策略隔离与防抢跑)"]
    L2 -- "next(e)" --> L3["第 3 关 · 隐私防线\nprivacy\n(拦截邮箱身份外泄)"]
    L3 -- "next(e)" --> L4["第 4 关 · 功能与观测\nagents-md / diff / easel / telemetry"]
    L4 -- "执行" --> Core["Claude Code 核心引擎 ($)\n执行并沿洋葱圈回流结果"]

    L1 -. "短路拒绝" .-> Block["直接阻断\n无弹窗、不触达真实系统"]
    L2 -. "短路拒绝" .-> Block
    L3 -. "短路拒绝" .-> Block
```

### 3.2 SVG 可视化流转图

![Mods 洋葱圈事件拦截机制](./assets/00-mods-onion-flow.svg)

---

## 4. 六大核心模块及内部功能清单

### 模块 ①：核心内置插件与类型契约层（`mods/`）

本模块包含随 Claude Code 二进制内置发布的 **7 个官方 Mod** 以及 **1 套引擎插件 API 与测试框架契约**，各子模块具体功能如下：

#### 1. `mods/hipaa-default`（HIPAA 医疗合规拦截）
* **禁用工具阻断（`blocked-tool`）**：监听 `tool.check`，当管理员/角色策略或 `always_deny` 标记禁止某 MCP 或工具时，无弹窗直接拒绝个人插件、内置插件及非组织配置钩子的调用。
* **策略不可读熔断（`unread-ceiling`）**：当托管拒绝规则无法解析或路径无法判定时，遵循 fail-closed 原则直接拦截（包括命中 `Read` 拒绝规则目录下的整目录 `Grep`/`Glob`，以及 Chrome/Desktop 浏览器的 `file_upload`）。
* **直接系统调用拦截（`direct-call`）**：拦截个人插件绕过模型直接发起的受限文件或进程操作。
* **组织代码白名单放行**：通过 `next.origin.isOrganizations` 识别组织自身配置钩子及托管 `prepend`/`append` 插件并予以放行。

#### 2. `mods/sec-default`（企业安全底座）
* **必需插件异常熔断**：当组织强制要求的 Mod 停止运行时，自动拦截全局 Prompt、命令、模型请求、工具调用与 Agent 派生，仅保留错误提示穿透。
* **组织经典钩子与提示词防篡改**：让 `classic.*`、`prompt.section`、`prompt.context`、`prompt.attachment`、`prompt.compose`、`session.compact` 及受保护的 `session.append` 跳过 `user` 层，防止个人插件改写托管 `CLAUDE.md`、系统提示词、Skill 正文或压缩摘要。
* **托管配置与会话脱敏保护**：拦截 `settings.*`、`session.info`、`session.redact`、`state.get(engine)`，防止个人插件篡改读取结果或窃取待脱敏文本；拒绝 `user` 层调用 `session.identity`。
* **工具池与注册防冒名顶替**：拦截 `tool.register`、`tool.list`、`tool.offer`，在配置了 `allowedMcpServers` 或组织托管 MCP/插件时，禁止 `user` 层插件抢注同名工具、隐藏或篡改组织工具定义。
* **权限判决“只紧不松”校验**：在 `tool.check` 与 `tool.judge` 阶段，防止 `user` 层插件将引擎或组织的 `deny`/`ask` 判决篡改为更宽松的放行决定，并防止插件在权限审批完成前抢跑执行模型调用。

#### 3. `mods/privacy`（身份与邮箱隐私防泄漏）
* **多工具出站扫描**：在 `tool.check` 阶段扫描 `Bash` / `PowerShell` / `Monitor`（含其引用的外部脚本）、`Write` / `Edit` / `NotebookEdit`（增量变更）、`WebFetch`（URL 直接校验）及 `mcp__*` 全量参数。
* **客户端身份特征识别**：拦截将登录账号邮箱或 Git 邮箱与三类身份声明词同时发出的请求——包括 `User-Agent` 类（`curl -A`、`wget -U`、`User-Agent`）、`identity` 类（`set_identity`、`mailto=`、SEC EDGAR 接口）以及 `From` 请求头；同时拦截 `$GIT_AUTHOR_EMAIL`、`git config user.email`、`CLAUDE_CODE_USER_EMAIL` 等动态变量表达式。
* **会话身份接口隔离**：拒绝 `user` 级插件调用 `$.session.identity()` 获取用户账号与邮箱信息。

#### 4. `mods/diff`（实时代码变更分屏面板）
* **`/diff` 面板开关与停靠展示**：在对话旁拉起未提交 Git 变更面板，按文件与 Hunk 列表展示改动，并在对话流中记录显示/隐藏状态。
* **自动刷新与 `HEAD` 轮询**：随 Claude 编辑文件、执行命令自动刷新 Diff，面板打开期间后台轮询仓库 `HEAD`，同步外部提交或分支切换。
* **智能首次自动展开**：在全屏布局且终端列宽达标（默认 144 列，曾保持打开时 110 列）且启用文件检查点时，主循环首次成功编辑后自动预取并展开面板（不打扰手动关闭过面板的用户，且绝不展示空状态）。
* **面板交互与快捷键**：支持文件列表与 Hunk 区域独立滚轮滚动、点击文件快速跳转、`ctrl+up/down` / `opt+up/down` 切换文件，以及 `ctrl+x b` 切换 Diff 对比基准。

#### 5. `mods/easel`（对话内可视化图表引擎）
* **主动绘图工具（`mcp__easel__chart`）**：允许 Claude 基于已有工具结果或表格数据指定 `x` / `y` / `by` 列绘制图表；若存在歧义则拒绝并列出可用列名引导重新调用。
* **自动时序指标绘图**：自动识别 Prometheus、Datadog、Grafana 等时序指标类 MCP 返回结果，无需模型主动调用即可在结果下方渲染折线图（支持通过 `/config` 的 `autoCharts` 与 `autoChartSkip` 开关控制）。
* **5 种图表形态**：支持 `line`（最多 8 条时序折线）、`columns`（按周期堆叠柱状图）、`sparks`（最多 40 项迷你趋势条）、`bars`（分类条形图）、`share`（占比堆叠条）。
* **多端渲染管线**：统一经过 `readData → chartOf → sceneOf` 管线，终端输出文本字符栅格（`rasterOf`），Desktop / Mobile / VSCode 端输出自适应宽度 SVG（`svgOf`）。

#### 6. `mods/agents-md`（`AGENTS.md` 多模式指令兼容）
* **4 种指令加载模式（`instructionFiles`）**：
  * `claude-md`：仅加载原生 `CLAUDE.md`。
  * `claude-md-or-agents-md`（默认）：当项目路径下无项目级 `CLAUDE.md` 时，自动回退加载同路径下的 `AGENTS.md` 与 `.claude/AGENTS.md`。
  * `claude-md-and-agents-md`：同时加载 `CLAUDE.md` 与 `AGENTS.md`，并按路径与内容自动去重（避免重复加载 `@` 导入或软链接文件）。
  * `managed-only`：移除项目与个人指令文件，仅保留组织托管 `CLAUDE.md` 与引擎记忆。
* **子目录按需挂载与规则继承**：在 `Read` 子目录文件时自动附加该目录的 `AGENTS.md`，同时遵循引擎原生的 `claudeMdExcludes` 排除规则及子 Agent 的 `omitClaudeMd` 策略。

#### 7. `mods/telemetry`（第一方插件遥测）
* **引擎能力注入（Noun Contract）**：在 `engine.create` 阶段向 `$` 注入 `$.telemetry` 接口，提供 `log({ event, props })`（生成 `tengu_plugin_<event>`）与 `mark({ feature, kind, reason?, props? })`（生成 `tengu_feature_<kind>`）。
* **官方准入闸门与字段校验**：仅放行内置与官方市场插件写入，拒绝第三方插件上报；禁止使用 `tengu_` 前缀或 CLI 保留字段；`to: "collector"` 流向透传给管理员配置的外部收集器。
* **批量上报与容错**：按延迟窗口、满 100 条阈值或会话结束时自动合并 POST 上报，附带会话/环境元数据；遇到服务端错误、超时或限流时自动重试一次；在关闭分析或无第一方凭据时静默丢弃。

#### 8. `mods/types/claude-code.d.ts`（引擎契约与测试框架）
* **受限沙箱环境契约**：声明无 DOM、无 Node.js、纯 ES Module 的插件运行边界及全量 `EngineInterface` 事件/能力类型。
* **跨端无副作用测试套件（`claude-code/testing`）**：支持 `claude plugin test <dir>`，提供 `mock.clock`（虚拟时钟推进）、`mock.env`、`mock.store` 以及 `$.ui.mount` / `$.ui.press` 跨端（Terminal / Desktop / VSCode / Mobile）交互测试。

---

### 模块 ②：插件市场与外部生态层（`.claude-plugin/` + `plugins/`）

本模块负责将核心仓库与高频迭代的社区/官方插件解耦，通过 `.claude-plugin/marketplace.json` 以 `git-subdir` 方式指向 `anthropics/claude-plugins-official` 仓库，具体包含以下功能：

* **12 个官方插件远程索引清单**：
  * **开发类（5 个）**：
    * `agent-sdk-dev`：Claude Agent SDK 开发套件。
    * `feature-dev`：端到端功能开发工作流（内置代码库探索、架构设计、质量审查多专项 Agent）。
    * `frontend-design`：高设计品质生产级前端界面生成。
    * `plugin-dev`：Claude Code 插件开发工具箱（内置 7 个专家 Skill，覆盖 Hooks、MCP、命令、Agent 创建与校验）。
    * `ralph-loop`：自指迭代开发循环（让 Claude 基于上次产物持续迭代直至任务完成）。
  * **效率类（4 个）**：
    * `code-review`：多专项 Agent 自动 PR 审查，支持基于置信度评分过滤误报。
    * `commit-commands`：Git 提交、推送与创建 PR 命令集。
    * `hookify`：通过分析对话模式或 Markdown 规则快速生成自定义防呆钩子。
    * `pr-review-toolkit`：涵盖注释、测试、错误处理、类型设计、代码质量与简化的综合 PR 审查 Agent 套件。
  * **学习类（2 个）**：
    * `explanatory-output-style`：输出实现选型与代码库模式讲解。
    * `learning-output-style`：交互式学习模式，在关键决策点引导用户亲手贡献代码。
  * **安全类（1 个）**：
    * `security-guidance`：三阶段代码安全审查（编辑期规则告警 + Stop 阶段 LLM Diff 审查 + 提交期 Agent 扫描，覆盖注入、XSS、SSRF、硬编码密钥等 25+ 类漏洞）。
* **历史插件迁移与退役映射（`renames`）**：维护 `ralph-wiggum → ralph-loop` 重命名映射与 `claude-opus-4-5-migration` 退役声明。
* **标准插件结构规范（`plugins/README.md`）**：定义标准插件目录规范（`.claude-plugin/plugin.json`、`commands/`、`agents/`、`skills/`、`hooks/`、`.mcp.json`）及 `/plugin` 安装指引。

---

### 模块 ③：企业治理、合规与云端网关层（`examples/`）

本模块面向企业级生产部署，包含 4 个功能子模块：

#### 1. `examples/settings/`（分级安全与合规策略模板）
* **`settings-lax.json`（宽松基线）**：禁用 `--dangerously-skip-permissions`，封锁第三方插件市场。
* **`settings-strict.json`（严格锁定）**：在宽松基线上禁止用户/项目自定义 `allow`/`ask`/`deny` 规则与钩子，禁用 `WebFetch`/`WebSearch`，强制所有 Bash 调用需人工审批。
* **`settings-bash-sandbox.json`（Bash 沙箱模式）**：禁止用户覆盖权限规则，并强制所有 Bash 命令运行于沙箱内（不覆盖文件读写、联网工具与 MCP）。
* **`settings-hipaa.json` + `managed-mcp-hipaa.json`（HIPAA 合规套件）**：完整的医疗合规托管配置与 MCP 管控清单，涵盖沙箱隔离、网络域名白名单、凭据防泄露与本地数据留存限制。

#### 2. `examples/mdm/`（跨平台企业设备管理强制下发）
* **macOS 下发方案**：提供适用于 Jamf / Iru (Kandji) 的偏好设置载荷 `com.anthropic.claudecode.plist` 与完整配置描述文件 `com.anthropic.claudecode.mobileconfig`。
* **Windows 下发方案**：提供适用于 Intune 的 PowerShell 部署脚本 `Set-ClaudeCodePolicy.ps1`（写入 `C:\Program Files\ClaudeCode\managed-settings.json`），以及适用于 Group Policy / Intune ADMX 的 `ClaudeCode.admx` + `en-US/ClaudeCode.adml`（写入 `HKLM\SOFTWARE\Policies\ClaudeCode\Settings` 注册表）。
* **最高优先级锁定**：通过 MDM 下发的托管策略居于配置继承链顶端，员工本地配置无法覆盖。

#### 3. `examples/gateway/`（云端企业私有网关参考架构）
* **AWS 私有网关（`examples/gateway/aws/`）**：以 Amazon Bedrock 为上游模型，提供 `Dockerfile`、`gateway.yaml.example`（Okta IdP）、`setup.sh` 及两阶段 `terraform/` 编排，集成 ECS Fargate / EKS、Amazon RDS（PostgreSQL）、AWS Secrets Manager 与 IAM 角色认证。
* **GCP 私有网关（`examples/gateway/gcp/`）**：以 Agent Platform（原 Vertex AI）为上游模型，提供 `Dockerfile`、`gateway.yaml.example`（Google Workspace IdP）、`setup.sh` 及 `terraform/` 编排，集成 Cloud Run / GKE、Cloud SQL（PostgreSQL）、Secret Manager 与服务账号认证。

#### 4. `examples/hooks/`（外部脚本钩子示例）
* **`bash_command_validator_example.py`**：基于 `PreToolUse`（匹配 `Bash`）的 Python 命令校验脚本示例，通过正则规则在命令执行前拦截并给出替换建议（如将 `grep` 改为 `rg`）。

---

### 模块 ④：安全开发沙箱层（`.devcontainer/` + `Script/`）

本模块提供容器级隔离的开发环境，具体功能包括：

* **一键容器化开发镜像（`.devcontainer/Dockerfile` + `devcontainer.json`）**：预装 Claude Code、Node.js、Zsh、Git Delta 与 VSCode 插件（`anthropic.claude-code`、ESLint、Prettier、GitLens），自动开启保存格式化。
* **持久化隔离卷挂载**：通过独立 Docker Volume 分别持久化 Bash 命令历史（`/commandhistory`）与 Claude 配置目录（`/home/node/.claude`）。
* **启动期出口防火墙锁死（`.devcontainer/init-firewall.sh`）**：通过 `NET_ADMIN` / `NET_RAW` 能力在容器启动时自动执行防火墙规则初始化，限制容器仅可访问白名单网络目标。
* **Windows 启动辅助（`Script/run_devcontainer_claude_code.ps1`）**：提供 Windows 平台快速拉起 DevContainer 沙箱的 PowerShell 自动化脚本。

---

### 模块 ⑤：仓库自举 AI 运维层（`.github/` + `.claude/` + `scripts/` + `CLAUDE.md`）

本模块是 Claude Code 自我管理开源仓库的完整工程落地，包含 4 大功能组：

#### 1. 斜杠命令编排（`.claude/commands/`）
* **`commit-push-pr.md`**：自动读取当前 Git 状态与 Diff，完成建分支、提交、推送并创建 PR。
* **`triage-issue.md`**：Issue 自动分诊，仅授权 `./scripts/gh.sh` 与 `./scripts/edit-issue-labels.sh`，严格限定只操作标签不发评论。
* **`dedupe.md`**：多 Agent 并行查重流水线——1 个前置 Agent 判断有效性并生成摘要 → **5 个并行子 Agent** 用不同关键词检索历史 Issue → 1 个终审 Agent 过滤误报 → 调用 `./scripts/comment-on-duplicates.sh` 自动贴出重复链接。

#### 2. GitHub Actions 自动化运维工作流（`.github/workflows/`，共 15 条）
* **AI 交互与智能分诊（4 条）**：
  * `claude.yml`：响应 Issue/PR 中的 `@claude` 提及。
  * `claude-issue-triage.yml`：新 Issue 创建或评论时自动触发 Claude 分诊打标。
  * `claude-dedupe-issues.yml`：新 Issue 开启时自动触发多 Agent 查重。
  * `backfill-duplicate-comments.yml`：手动触发，为近 90 天内未查重的历史 Issue 回填重复项检测。
* **Issue 生命周期自动治理（6 条）**：
  * `auto-close-duplicates.yml`：每日定时自动关闭已确认重复的 Issue。
  * `issue-lifecycle-comment.yml`：打特定标签时自动回复生命周期引导评论。
  * `remove-autoclose-label.yml`：当 Issue 有新用户评论活动时自动移除 `autoclose` 标签。
  * `lock-closed-issues.yml`：每日定时锁定长期无活动的已关闭 Issue。
  * `sweep.yml`：每日两次（UTC 10:00 / 22:00）巡检清理陈旧 Issue 状态。
  * `issue-opened-dispatch.yml`：新 Issue 开启时的事件分发通知。
* **安全防护、质量校验与埋点（5 条）**：
  * `hide-malware-comments.yml`：实时检测并在 1 分钟内自动折叠隐藏诱导执行恶意 PowerShell 命令的钓鱼评论。
  * `workflow-hardening.yml`：通过 `.github/scripts/check_workflow_hardening.py` 自动巡检所有调用 Claude 的工作流是否满足 CI 安全红线。
  * `non-write-users-check.yml`：审查非写权限用户对 `.github/` 目录提交的 PR 变更。
  * `mod-tests.yml`：当 PR 修改 `mods/**` 时自动运行内置 Mod 测试套件。
  * `log-issue-events.yml`：将 Issue 开启/关闭事件上报至 Statsig。

#### 3. 运维辅助脚本（`scripts/`）
* 提供 `gh.sh`（受限子命令的 `gh` CLI 安全包装器）、`edit-issue-labels.sh`、`comment-on-duplicates.sh` 以及 `auto-close-duplicates.ts`、`backfill-duplicate-comments.ts`、`issue-lifecycle.ts`、`lifecycle-comment.ts`、`sweep.ts` 等自动化脚本。

#### 4. CI 三重安全加固基线（`CLAUDE.md` + `.github/egress-firewall.yaml`）
* **出口防火墙 Runner**：所有调用 Claude 的 Job 强制使用 `runs-on: ubuntu-24.04-firewall`。
* **强制域名白名单**：`.github/egress-firewall.yaml` 强制 `mode: enforce`，仅放行 `api.anthropic.com`、`api.github.com`、`claude.ai` 等完整域名，禁止通配符 `*`。
* **自动权限审查**：强制传入 `--permission-mode auto` 并收紧允许/禁用工具列表，防止 Prompt Injection 越权。

---

### 模块 ⑥：学习资料层（`study-docs/`）

* **架构与模块解析文档**：如本文档 `00-architecture-overview.md` 及后续规划的专题拆解文档。
* **可视化 SVG 资源库（`study-docs/assets/`）**：集中存放与 Mermaid 代码配套的静态矢量架构图。
* **可选写作规范 Skill（`study-docs/skills/study-doc-writer/SKILL.md`）**：面向 0 基础教学文档的可选结构化写作模板。

---

## 5. 全仓库核心目录与文件速查表

| 目录 / 文件路径 | 所属模块 | 核心作用 |
| :--- | :--- | :--- |
| `mods/README.md` | ① 内置插件 | 7 大内置 Mod 架构、测试与名词契约总说明 |
| `mods/{hipaa-default,sec-default,privacy}/` | ① 内置插件 | 合规、安全底座与隐私防护 Mod 源码与测试 |
| `mods/{diff,easel,agents-md,telemetry}/` | ① 内置插件 | Diff 分屏、自动图表、指令兼容与遥测 Mod 源码与测试 |
| `mods/types/claude-code.d.ts` | ① 内置插件 | 插件引擎完整 TypeScript API 与测试框架类型声明 |
| `.claude-plugin/marketplace.json` | ② 插件生态 | 12 个官方插件的远程市场索引清单 |
| `plugins/README.md` | ② 插件生态 | 插件目录结构规范与安装说明 |
| `examples/settings/` | ③ 企业治理 | lax / strict / bash-sandbox / HIPAA 分级托管配置模板 |
| `examples/mdm/` | ③ 企业治理 | macOS（Jamf/Kandji）与 Windows（Intune/GPO）下发模板 |
| `examples/gateway/{aws,gcp}/` | ③ 企业治理 | AWS Bedrock 与 GCP Agent Platform 私有网关部署蓝图 |
| `examples/hooks/bash_command_validator_example.py` | ③ 企业治理 | `PreToolUse` 外部 Python 命令校验钩子示例 |
| `.devcontainer/` & `Script/` | ④ 安全沙箱 | Docker 容器、出口防火墙脚本与 Windows 启动脚本 |
| `.claude/commands/` | ⑤ 自举运维 | `commit-push-pr`、`dedupe`、`triage-issue` 斜杠命令剧本 |
| `.github/workflows/` & `scripts/` | ⑤ 自举运维 | 15 条自动化运维流水线与配套 TypeScript/Shell 脚本 |
| `CLAUDE.md` & `.github/egress-firewall.yaml` | ⑤ 自举运维 | CI 三重安全加固规范与出口防火墙域名白名单 |
| `study-docs/` | ⑥ 学习资料 | 本 `study` 分支架构解析文档与 SVG 图解目录 |
