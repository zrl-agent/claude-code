# Claude Code 仓库整体架构与模块解析

> 本文档面向开发者与架构学习者，基于对 `zrl-agent/claude-code`（`study` 分支，Fork 自 `anthropics/claude-code`）全仓库文件的扫描，系统梳理项目的边界定位、分层架构、核心运行机制以及六大功能模块的职责与源码入口。

---

## 1. 仓库定位与边界说明

首先需要明确本仓库的真实代码边界：

* **闭源部分（不在本仓库）**：Claude Code 的终端主程序二进制（负责 LLM 对话主循环、基础工具执行器、终端/IDE/桌面/移动端渲染宿主）通过官方安装脚本（`claude.ai/install.sh`）、Homebrew 或 WinGet 闭源分发。
* **开源部分（本仓库核心）**：本仓库完整沉淀了围绕 Claude Code 核心引擎运转的**内置插件源码（`mods/`）、引擎插件 API 类型契约（`mods/types/claude-code.d.ts`）、官方插件市场索引（`.claude-plugin/`）、企业级治理与云端网关部署蓝图（`examples/`）、安全开发沙箱（`.devcontainer/`）以及仓库自举 AI 运维工作流（`.github/` + `.claude/` + `scripts/`）**。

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

仓库中技术密度最高的模块是 `mods/`。所谓 **Mod**，是随 Claude Code 二进制一并内置发布的官方插件，其核心架构采用经典的**洋葱圈中间件模式（Middleware Chain）**：

1. **统一注册入口**：每个 Mod 包含 `.claude-plugin/plugin.json`、`hooks/hooks.json` 以及 TypeScript 源码，通过 `register(on, options)` 订阅引擎事件。
2. **链式拦截签名**：事件处理器采用 `($, e, next)` 签名。外层 Mod 可在调用 `next(e)` 前执行前置校验，也可在 `next(e)` 返回后修改或消费结果；若直接返回拒绝结果而不调用 `next(e)`，则触发**短路拦截（Short-Circuit）**，阻止请求到达内核或真实系统。
3. **固定落座优先级（Seated Order）**：安全与合规类 Mod 强制固定在最外层（`hipaa-default` → `sec-default` → `privacy`），确保用户后装的第三方插件无法绕过或窥探组织级策略。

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

## 4. 六大核心模块详解

### 模块 ①：核心内置插件与类型契约层（`mods/`）

`mods/` 存放 7 个随二进制发布的官方内置 Mod、引擎类型契约以及统一 TypeScript 编译配置（`mods/tsconfig.json`）。

| Mod 名称 | 分类 | 核心职责与行为边界 | 落座位置 |
| :--- | :--- | :--- | :--- |
| **`hipaa-default`** | 合规安全 | 面向 HIPAA 组织：无弹窗直接拒绝插件或配置钩子调用管理员禁用的 MCP/连接器、受托管拒绝规则覆盖的工具、文件或进程（组织自身配置除外）。 | 最外层（HIPAA 启用时居首） |
| **`sec-default`** | 企业安全 | 保护组织的经典钩子、提示词内容、托管配置、工具策略、权限规则与固定环境变量不被个人安装插件访问，并防止个人插件在模型调用获批前抢跑执行。 | 最外层（或紧随 `hipaa-default` 之后） |
| **`privacy`** | 隐私保护 | 检测 Shell、文件、WebFetch 或 MCP 调用中是否将登录账号或 Git 邮箱作为调用方身份外发，命中即无弹窗拒绝；禁止 `user` 级插件调用 `$.session.identity()`。 | 内置 |
| **`diff`** | 交互体验 | 提供 `/diff` 命令：在对话旁拉起分屏面板展示未提交的 Git 变更（按文件与 Hunk 分组），随 Claude 编辑文件与执行命令自动刷新。 | 内置 |
| **`easel`** | 可视化 | 在对话记录中绘制图表：为 Claude 提供主动绘图工具，并在 MCP 返回时序指标数据时自动生成图表。 | 内置 |
| **`agents-md`** | 指令兼容 | 支持将 `AGENTS.md` 作为项目指令加载，支持 4 种模式：`claude-md-or-agents-md`（默认回退）、`claude-md-and-agents-md`（并行）、`managed-only`（仅保留组织指令）、`claude-md`（仅原生）。 | 内置 |
| **`telemetry`** | 观测遥测 | 在 `engine.create` 阶段向 `$` 注入 `$.telemetry`（`log` / `mark`），批量上报官方/内置插件的第一方分析事件；拒绝第三方插件写入；在关闭分析时完全静默。 | 内置 |

**关键工程机制**：
* **受限沙箱运行时**：Hooks 模块运行在无 DOM、无 Node.js、无 `require`、禁止动态 `import()` 的独立 ES Module 环境中，所有系统能力均通过引擎句柄 `$` 与 UI 组件解析器 `$.ui.resolve(e)` 访问。
* **名词契约（Noun Contracts）**：在 `engine.create` 阶段扩展 `$` 的 Mod 必须通过自身 `types/index.d.ts` 声明并扩展 `EngineInterface`（如 `mods/telemetry/types/index.d.ts`）。其他 Mod 直接引用该声明文件，避免类型漂移。
* **引擎总声明与测试套件**：`mods/types/claude-code.d.ts`（约 1.07MB）完整定义了 `EngineInterface` 与 `claude-code/testing`。测试通过 `claude plugin test <dir>` 运行，内置 `mock.clock`、`mock.env`、`mock.store` 与 `$.ui.mount`，支持对 `terminal` / `desktop` / `vscode` / `mobile` 多端界面进行无副作用单测。

---

### 模块 ②：插件市场与外部生态层（`.claude-plugin/` + `plugins/`）

为保持核心仓库轻量，Anthropic 将社区与官方扩展插件的源码迁移至独立仓库 [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)，本仓库仅承担**市场索引**与**结构规范说明**职责：

* **`.claude-plugin/marketplace.json`**：遵循 `claude-code-marketplace.json` Schema，以 `git-subdir` 方式索引了 **12 个官方插件**，按类别分为：
  * **开发类（development）**：`agent-sdk-dev`、`feature-dev`、`frontend-design`、`plugin-dev`、`ralph-loop`（原 `ralph-wiggum`）。
  * **效率类（productivity）**：`code-review`、`commit-commands`、`hookify`、`pr-review-toolkit`。
  * **学习类（learning）**：`explanatory-output-style`、`learning-output-style`。
  * **安全类（security）**：`security-guidance`。
* **`plugins/README.md`**：定义标准 Claude Code 插件目录结构（`.claude-plugin/plugin.json`、`commands/`、`agents/`、`skills/`、`hooks/`、`.mcp.json`、`README.md`）与 `/plugin` 安装方式。

---

### 模块 ③：企业治理、合规与云端网关层（`examples/`）

`examples/` 提供面向企业生产落地的四大参考蓝图：

1. **分级安全与合规配置（`examples/settings/`）**：
   * `settings-lax.json`：禁用 `--dangerously-skip-permissions` 与插件市场。
   * `settings-strict.json`：在宽松版基础上禁止用户/项目覆盖 `allow/ask/deny` 规则与自定义钩子，禁用联网检索，Bash 工具强制审批。
   * `settings-bash-sandbox.json`：强制 Bash 工具在沙箱内运行（注：官方文档明确 `sandbox` 仅约束 Bash，不覆盖 Read/Write/WebFetch/MCP）。
   * `settings-hipaa.json` + `managed-mcp-hipaa.json` + `README-hipaa.md`：医疗合规完整托管配置，结合沙箱、网络白名单、凭据保护与本地数据留存策略。
2. **跨平台 MDM 强制下发（`examples/mdm/`）**：
   * **macOS**：`com.anthropic.claudecode.plist`（Jamf / Kandji 自定义配置）与完整描述文件 `com.anthropic.claudecode.mobileconfig`。
   * **Windows**：`Set-ClaudeCodePolicy.ps1`（Intune 平台脚本，写入 `C:\Program Files\ClaudeCode\managed-settings.json`）与 `ClaudeCode.admx` + `en-US/ClaudeCode.adml`（Group Policy / Intune ADMX，写入 `HKLM\SOFTWARE\Policies\ClaudeCode\Settings`）。
   * 通过 MDM 下发的托管策略处于配置优先级顶端，本地用户配置无法覆盖。
3. **云端企业私有网关（`examples/gateway/`）**：
   * **AWS（`examples/gateway/aws/`）**：对接 Amazon Bedrock，包含 `Dockerfile`、`gateway.yaml.example`（Okta IdP）、`setup.sh` 及 `terraform/`（编排 ECS Fargate / EKS、RDS PostgreSQL、Secrets Manager 与 IAM 角色认证）。
   * **GCP（`examples/gateway/gcp/`）**：对接 Agent Platform（原 Vertex AI），包含 `Dockerfile`、`gateway.yaml.example`（Google Workspace IdP）、`setup.sh` 及 `terraform/`（编排 Cloud Run / GKE、Cloud SQL、Secret Manager 与服务账号认证）。
4. **外部脚本钩子示例（`examples/hooks/`）**：
   * `bash_command_validator_example.py`：演示通过 `PreToolUse`（匹配器 `Bash`）挂载 Python 脚本，在命令执行前基于正则规则拦截并校验命令（如提示将 `grep` 替换为 `rg`）。

---

### 模块 ④：安全开发沙箱层（`.devcontainer/` + `Script/`）

面向需要隔离宿主机文件系统与网络访问的开发场景：

* **`.devcontainer/Dockerfile` & `devcontainer.json`**：构建预装 Claude Code、Node.js、Zsh、Git Delta 与 VSCode 扩展（`anthropic.claude-code` 等）的容器镜像，通过独立 Volume 持久化命令历史与 `.claude` 配置。
* **`.devcontainer/init-firewall.sh`**：容器启动钩子（`postStartCommand`），借助 `NET_ADMIN` / `NET_RAW` 能力在容器启动时配置出口防火墙白名单，阻断非授权外联。
* **`Script/run_devcontainer_claude_code.ps1`**：面向 Windows 环境的 PowerShell 启动辅助脚本。

---

### 模块 ⑤：仓库自举 AI 运维层（`.github/` + `.claude/` + `scripts/` + `CLAUDE.md`）

本仓库自身使用 Claude Code 进行日常开源社区维护，构成完整的 AI-Native DevOps 参考实现：

* **斜杠命令编排（`.claude/commands/`）**：
  * `commit-push-pr.md`：读取当前 Git 状态与 Diff，自动建分支、提交并创建 PR。
  * `triage-issue.md`：Issue 自动分诊，工具权限收窄至 `./scripts/gh.sh` 与 `./scripts/edit-issue-labels.sh`，严格限定仅操作标签不发评论。
  * `dedupe.md`：多 Agent 协同查重工作流——先由单 Agent 判断有效性并提炼摘要，再**并行启动 5 个子 Agent** 以不同关键词检索候选重复 Issue，最后由审核 Agent 过滤误报并调用 `./scripts/comment-on-duplicates.sh` 评论。
* **自动化流水线与脚本（`.github/workflows/` + `scripts/`）**：
  * 包含 15 条 GitHub Actions 工作流（`claude.yml` 响应 `@claude`、`claude-issue-triage.yml`、`claude-dedupe-issues.yml`、`auto-close-duplicates.yml`、`hide-malware-comments.yml`、`lock-closed-issues.yml`、`sweep.yml`、`mod-tests.yml` 等）及配套 TypeScript/Shell 脚本（`auto-close-duplicates.ts`、`issue-lifecycle.ts`、`sweep.ts`、`gh.sh` 等）。
* **CI 三重安全加固规范（`CLAUDE.md` + `.github/egress-firewall.yaml` + `workflow-hardening.yml`）**：
  1. **出口防火墙 Runner**：凡调用 Claude 的 Job 必须运行在 `runs-on: ubuntu-24.04-firewall`。
  2. **强制域名白名单**：`.github/egress-firewall.yaml` 必须保持 `mode: enforce`，仅放行 `api.anthropic.com`、`api.github.com`、`claude.ai` 等显式完整域名，禁止通配符 `*`。
  3. **自动安全审查模式**：调用 `anthropics/claude-code-action` 时强制传入 `--permission-mode auto` 并收紧工具白名单；`workflow-hardening.yml` 通过 `.github/scripts/check_workflow_hardening.py` 自动巡检并阻断违规变更。

---

### 模块 ⑥：学习资料层（`study-docs/`）

本 `study` 分支新增的知识沉淀目录，用于存放架构解析、模块拆解文档、可视化 SVG 矢量图（`study-docs/assets/`）以及写作规范 Skill（`study-docs/skills/study-doc-writer/SKILL.md`）。

---

## 5. 全仓库核心目录与文件索引

| 目录 / 文件路径 | 所属模块 | 说明 |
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
