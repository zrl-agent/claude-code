# 从第一性原理看懂 Claude Code 仓库整体架构与核心模块（0 基础零代码版）

> 本文不贴一行项目源码，带你从最底层的工程矛盾出发，一步步推导出 [`zrl-agent/claude-code`](https://github.com/zrl-agent/claude-code) 仓库的整体架构与六大核心模块。读完后，你不仅能看清这个仓库到底装了什么，还能理解 Anthropic 在设计企业级 AI 编程助手生态时的底层取舍。

---

## 一、回到最底层的起点：它到底在解决什么矛盾？

想象一下，你是一家科技公司的负责人，今天请来了一位**能力极强、手速快到惊人的“全能外包工程师”**（也就是大模型驱动的 AI 编程代理）。他能读懂整个代码库、直接改文件、敲终端命令、还能帮你处理 GitHub 上的工单。

但你立刻会面临一个最底层、无法回避的根本矛盾：

> **你越想让他自主干活（高自由度、强执行力），他一旦出错、被诱导或越权，带来的破坏力就越大（高安全与合规风险）。**

把这位工程师直接放进真实办公环境“裸奔”，就像把一个手速极快的新人直接关进没有门禁、没有监控、也没有操作规程的机房——干得快的时候固然爽，一旦误删数据、把公司邮箱或机密发到公网、或者装了一个恶意第三方插件，后果不堪设想。

因此，如果由你来为这位 AI 工程师打造一整套**既能放手干活、又能兜底控险、还能按需扩充装备**的现代化研发中心，你会自然而然建出以下几层设施：

```mermaid
flowchart TB
    subgraph Entry["入口与载体层（谁在触发 Claude Code？）"]
        E1["本地终端 / IDE"]
        E2["DevContainer 安全沙箱\n(.devcontainer/ + Script/)"]
        E3["GitHub 仓库事件\n(@claude / Issue / PR)"]
        E4["学习分支导航\n(README.md + study-docs/)"]
    end

    subgraph Runtime["① 核心内置插件与运行时契约层（mods/ + claude-code.d.ts）"]
        R1["外层安全与合规护盾\nhipaa-default · sec-default · privacy"]
        R2["中层体验增强与观测\ndiff · easel · agents-md · telemetry"]
        R3["Claude Code 闭源核心引擎 ($)\n对外公开类型契约与测试框架"]
        R1 --> R2 --> R3
    end

    subgraph Eco["② 插件市场与外部生态层"]
        P1[".claude-plugin/marketplace.json\n12 个官方插件远程索引"]
        P2["plugins/ 标准插件结构说明\n(实际源码解耦至 claude-plugins-official)"]
        P1 --- P2
    end

    subgraph Ops["③ 仓库自举 AI 自动化运维层"]
        O1[".claude/commands/ 斜杠命令\n(commit-push-pr / dedupe / triage-issue)"]
        O2[".github/workflows/ 15 条流水线 + scripts/\n(CI 三重加固: 防火墙Runner + 白名单 + auto审查)"]
        O1 --> O2
    end

    subgraph Enterprise["④ 企业级治理、合规与私有网关蓝图层（examples/）"]
        G1["examples/settings/\n四档策略: lax / strict / sandbox / HIPAA"]
        G2["examples/mdm/\nmacOS plist & Windows GPO/Intune 下发"]
        G3["examples/gateway/\nAWS Bedrock & GCP Agent Platform 私有网关"]
        G4["examples/hooks/\n外部脚本钩子校验示例"]
    end

    E1 --> R1
    E2 --> R1
    E3 --> O1
    R2 <--> P1
    O2 --> R3
    Enterprise -- "最高优先级组织策略注入" --> R1
```

![Claude Code 仓库整体架构与六大核心模块全景图](./assets/00-architecture-overview.svg)

**一句话点透本仓库的本质定位**：Claude Code 的终端主程序二进制本身是闭源分发的，而这个开源仓库沉淀的是围绕它运转的整套**“免疫系统（内置安全与功能 Mods）+ 扩展总线（插件市场与引擎契约）+ 企业治理蓝图（策略/MDM/云端网关）+ 沙箱外壳 + AI 自举运维体系”**。

---

## 二、用 5 条常识，一步步推导出它的全部架构与六大模块

### 常识 1：AI 越强大，越不能“裸奔”——安全控制必须像“洋葱圈”一样套在最外层

* **为什么？**
  AI 代理在干活时会频繁发起高危动作：读写文件、执行终端命令、联网抓取网页、调用外部工具（MCP，即 Model Context Protocol，可理解为给 AI 接上外部工具的统一插座）。如果让第三方插件或 AI 自己决定“能不能执行”，就像让乘客自己给自己做安检——只要有一个插件有漏洞或怀有恶意，就能绕过审批抢跑执行。
* **推导出的设计**：
  1. **洋葱圈事件拦截模型（Middleware Chain）**：Claude Code 把所有引擎动作都抽象成“事件”，每个内置插件（仓库中称为 **Mod**，即用钩子模块编写的官方内置插件）像洋葱皮一样一层套一层。任何动作必须依次穿过每一层安检门；每一层安检都有**“一票否决权”**——只要它不放行（不把事件传给下一层），动作就会被当场短路拒绝，永远不会触达真实的硬盘、终端或网络。
  2. **三道固定在最外层的安全护盾**：
     * **第一关 `hipaa-default`（医疗合规总闸）**：面向受 HIPAA 医疗法规约束的组织，永远坐在最外层。只要管理员禁止了某个工具、文件或 MCP 连接器，任何个人插件或配置钩子都无法偷偷调用，直接静默拦截。
     * **第二关 `sec-default`（企业安全底座）**：只要机器上存在企业托管配置（Managed Settings）或处于团队/企业版环境，它就自动坐在最外层（若开启 HIPAA 则紧贴其后）。它的职责是把“公司定死的规矩、环境变量、权限规则和经典钩子”锁进保险箱，不让用户私自安装的第三方插件偷看、篡改，也不让插件在模型动作未获批准前抢先执行。
     * **第三关 `privacy`（身份隐私防线）**：专门盯着所有外发的终端命令、文件操作、网页请求和 MCP 调用。一旦发现 AI 企图把用户登录账号或 Git 里的个人邮箱当成“调用方身份”发给外部服务，无需弹窗，直接拦下；同时禁止普通用户级插件私自读取会话身份信息。

```mermaid
flowchart LR
    Caller["模型 / 插件\n发起工具调用"] --> L1["第 1 关 · 最外层\nhipaa-default\n(医疗合规总闸)"]
    L1 -- "放行 next" --> L2["第 2 关 · 企业底座\nsec-default\n(隔离个人插件/保护托管策略)"]
    L2 -- "放行 next" --> L3["第 3 关 · 隐私防线\nprivacy\n(拦截邮箱作为身份外泄)"]
    L3 -- "放行 next" --> L4["第 4 关 · 功能与观测\nagents-md / diff / easel / telemetry"]
    L4 -- "放行" --> Core["Claude Code 核心引擎\n真实执行并沿原路回流结果"]

    L1 -. "违规短路" .-> Block["直接拒绝\n不弹窗、不触达真实系统"]
    L2 -. "越权短路" .-> Block
    L3 -. "泄密短路" .-> Block
```

![Mods 洋葱圈事件拦截机制](./assets/00-mods-onion-flow.svg)

* **真实效果 / 真实证据**：
  在 `mods/README.md` 中明确记录了这 7 个内置 Mod 的“落座顺序（Seated）”，并强调 `hipaa-default` 与 `sec-default` 在组织环境中强制占据最外层席位，从架构层面杜绝了“后装的个人插件反过来架空公司安全规则”的可能。

---

### 常识 2：扩展功能不能靠硬改内核，必须靠“标准插槽 + 统一契约 + 隔离沙箱”

* **为什么？**
  终端产品要不断叠加新能力（比如实时看代码改动、自动画指标图表、兼容其他工具的指令文件、做产品遥测），如果全塞进闭源主程序里，内核会迅速膨胀成一团乱麻，而且外部开发者也无法按统一标准扩展它。同时，如果允许插件直接访问操作系统的文件、网络或 Node.js 底层接口，插件本身就会变成最大的安全后门。
* **推导出的设计**：
  1. **用 4 个功能与观测型 Mod 示范“万物皆插件”**：
     * `diff`：实现 `/diff` 命令，在对话旁边实时拉开一个代码变更分屏，每当 AI 改完文件或跑完命令就自动刷新改动块。
     * `easel`：给 AI 增加画图能力，并且当外部 MCP 工具返回随时间变化的指标数据时，自动在对话里生成可视化图表。
     * `agents-md`：解决行业里不同工具约定不同指令文件名（`CLAUDE.md` vs `AGENTS.md`）的摩擦，支持按选项灵活切换加载策略（回退加载、并行加载、仅保留组织托管指令等）。
     * `telemetry`：负责第一方遥测打点与批量上报；同时严格把关——只放行官方/内置插件的统计，拒绝第三方插件乱塞数据，且用户关闭统计后绝不发送任何数据。
  2. **一份超过 1MB 的“总契约书”（`mods/types/claude-code.d.ts`）与名词契约（Noun Contracts）**：
     * 引擎把所有允许插件挂载的事件、界面组件、生命周期能力都写进一份由引擎自动生成的类型声明文件里，确保插件和内核“说同一种语言”。
     * 如果某个 Mod 想向引擎新增一项新能力（例如 `telemetry` 新增了“遥测”这个名词能力），它必须把自己的能力说明书放在专属契约目录里，其他 Mod 只能引用这份唯一说明书，绝不允许各自复制粘贴，防止接口漂移。
  3. **无文件系统、无网络的纯净运行与测试沙箱**：
     * 插件钩子运行在独立受限环境中（既没有浏览器 DOM，也没有 Node.js 底层能力），所有对外部世界的访问都必须通过引擎提供的统一句柄（`$`）走一遍安检。
     * 配套的跨端测试框架（`claude-code/testing`）允许在内存中模拟时钟、环境变量、存储和终端/VSCode/桌面/移动端四类界面，不用碰真实硬盘就能把一个插件测透。
  4. **把外部生态市场与核心仓库解耦（`.claude-plugin/marketplace.json` + `plugins/`）**：
     * 仓库里不直接堆砌大量社区插件源码，而是只保留一份**官方插件市场清单**（`marketplace.json`），收录了 `code-review`（多 Agent 代码审查）、`feature-dev`（端到端功能开发）、`hookify`（用 Markdown 写防呆规则）、`ralph-loop`（自指迭代开发循环）、`security-guidance`（安全漏洞扫描）等 12 个官方插件，通过 `git-subdir` 指向独立的 `anthropics/claude-plugins-official` 仓库。这样核心仓保持轻量，生态仓可以高频独立迭代。

* **真实效果 / 真实证据**：
  仓库的 `mods/` 目录与官方二进制内置代码完全一致，开发者甚至可以用一条命令把本地修改的 Mod 挂进 Claude Code 里直接试跑，或在没有真实 Git 仓库的情况下用 `claude plugin test` 秒级跑完测试。

---

### 常识 3：个人玩具和企业生产之间，隔着“分级策略、强制下发、私有网关、本地沙箱”四道门槛

* **为什么？**
  个人开发者在自己电脑上用 AI，顶多担心“别帮我删错文件”；但一家银行、医院或大型科技公司要给几千名工程师推广 AI 编程工具，CTO 和安全官立刻会抛出四个灵魂拷问：
  1. 怎么防止员工手滑开启“跳过所有权限确认”？
  2. 怎么把安全配置强制锁死在几千台 macOS 和 Windows 电脑上，让员工改不掉？
  3. 怎么让所有 AI 流量走公司自己的云账号（AWS / GCP）和统一身份认证（Okta / Google Workspace），而不是员工各自刷信用卡直连公网？
  4. 怎么给 AI 一个“就算把容器玩坏也不影响宿主机”的隔离开发箱？
* **推导出的设计**：
  1. **四档阶梯式权限策略模板（`examples/settings/`）**：从宽松版（`settings-lax.json`，仅禁用危险跳过与第三方市场）、严格版（`settings-strict.json`，禁止个人覆盖规则与钩子、屏蔽联网检索、Bash 必须审批）、Bash 沙箱版（`settings-bash-sandbox.json`，强制终端命令在沙箱运行），一直到医疗合规版（`settings-hipaa.json` + `managed-mcp-hipaa.json`，叠加网络白名单、凭据保护与本地留存控制），让企业按风险等级直接抄作业。
  2. **跨平台设备管理强制下发（`examples/mdm/`）**：MDM（Mobile Device Management，企业设备管理系统）相当于公司 IT 部门的“统一遥控器”。仓库直接提供了 macOS（适用于 Jamf / Kandji 的 `.plist` 与 `.mobileconfig` 描述文件）和 Windows（适用于 Intune 的 PowerShell 脚本与 Group Policy 的 `ClaudeCode.admx` 注册表模板）。通过这种方式下发的配置位于优先级顶端，员工本地配置无法覆盖。
  3. **云端企业私有网关蓝图（`examples/gateway/`）**：为 AWS（对接 Amazon Bedrock，含 ECS/EKS + RDS + Secrets Manager + Terraform 一键编排）和 GCP（对接 Agent Platform / 原 Vertex AI，含 Cloud Run/GKE + Cloud SQL + Secret Manager + Terraform）提供完整参考部署包，把模型调用、身份鉴权和审计日志统一收口在企业私域内。
  4. **外部脚本钩子与本地容器防火墙沙箱（`examples/hooks/` + `.devcontainer/` + `Script/`）**：
     * 轻量拦截场景下，用户无需写 TypeScript Mod，直接挂一段 Python 脚本（如 `bash_command_validator_example.py`）就能在命令执行前做正则校验。
     * 重度隔离场景下，`.devcontainer/` 提供开箱即用的 Docker 开发容器，并在容器每次启动时自动执行 `init-firewall.sh` 锁死出口防火墙（只放行必要白名单域名），同时在 `Script/` 目录下贴心准备了 Windows PowerShell 一键启动脚本。

* **真实效果 / 真实证据**：
  `examples/settings/README.md` 特别提醒了一个关键边界：`sandbox` 配置只约束 `Bash` 工具，不约束文件读写、联网工具或 MCP——所以企业生产环境必须把“分层策略 + MDM 强制下发 + 私有网关 + 容器防火墙”组合拳一起打，而这正是 `examples/` 与 `.devcontainer/` 并存的根本原因。

---

### 常识 4：检验 Agent 工程化的最高标准，是让它在护栏内“自己运维自己”

* **为什么？**
  一个热门开源仓库每天都会涌入海量 Issue（问题单）、重复提问甚至恶意垃圾评论。靠人工逐条分类、查重、打标签成本极高；但如果在 GitHub Actions（自动化流水线）里直接放一只 AI 进去操作仓库，一旦遇到恶意提交的 Issue 诱导（Prompt Injection，即提示词注入攻击），AI 可能会把仓库密钥泄露出去，或者乱改代码。
* **推导出的设计**：
  1. **把运维 SOP 写成“斜杠命令”剧本（`.claude/commands/`）**：
     * `commit-push-pr.md`：自动检查 Git 状态与改动，建分支、提交并创建 PR。
     * `triage-issue.md`：充当 Issue 分诊护士，只允许增删标签、禁止乱发评论，工具权限严格收窄到白名单脚本。
     * `dedupe.md`：经典的多 Agent 协同实战！先派 1 个子 Agent 检查是否需要查重并提炼摘要，再**并行派出 5 个子 Agent** 用不同关键词检索历史 Issue，最后交给专门的审核 Agent 过滤误报，确认无误才调用评论脚本贴出重复链接。
  2. **15 条自动化流水线与配套工具脚本（`.github/workflows/` + `scripts/`）**：覆盖了 `@claude` 提及响应、新 Issue 自动分诊、重复 Issue 自动关闭与回填、恶意评论自动隐藏、已关闭 Issue 自动锁定、以及 Mod 自动化测试（`mod-tests.yml`）全生命周期。
  3. **写进 `CLAUDE.md` 的 CI 三重铁律（安全加固护栏）**：
     * **第一重 · 出口防火墙 Runner**：所有调用 Claude 的任务必须跑在 `ubuntu-24.04-firewall` 专用托管机上，从底层网络层掐断未授权外联。
     * **第二重 · 强制域名白名单（`.github/egress-firewall.yaml`）**：开启 `mode: enforce`，只允许访问 `api.anthropic.com`、`api.github.com`、`claude.ai` 等明确列出的完整域名，严禁使用通配符 `*`。
     * **第三重 · 自动安全审查权限模式（`--permission-mode auto`）**：只授予任务必需的最小工具集合，遇到清单之外的工具调用必须通过 Claude Code 内置安全审查才能放行；同时还有一条“监督流水线的流水线”（`workflow-hardening.yml`）持续巡检，谁要是改坏了这三条红线，CI 直接报错阻断合并。

* **真实效果 / 真实证据**：
  这套“用 Claude Code 运维 Claude Code 自己”的实战代码，是整个仓库里最接地气的 Agent 工程化教科书——它清晰地示范了**最小权限原则、多 Agent 分工查重、以及防御提示词注入的网络层兜底**该怎么落地。

---

### 常识 5：把全仓库拼成一张学习版图——六大核心模块全景速查

把上面四条常识拼在一起，整个 `zrl-agent/claude-code`（`study` 分支）的六大模块版图就一目了然了：

| 模块编号与名称 | 对应仓库目录 | 生活化角色类比 | 核心职责 | 学习优先级 |
| :--- | :--- | :--- | :--- | :---: |
| **① 核心内置插件与契约层** | `mods/`、`mods/types/` | 大楼的安检闸机、标准工具台与总接口规范 | 7 大内置 Mod（安全/合规/隐私/Diff/图表/指令/遥测）与洋葱圈运行时契约 | ⭐⭐⭐⭐⭐（必读核心） |
| **② 插件市场与生态索引层** | `.claude-plugin/`、`plugins/` | 官方认可的外部工具采购目录 | 维护 12 个官方插件远程索引，解耦核心仓与插件生态仓 | ⭐⭐⭐ |
| **③ 企业级治理与网关蓝图层** | `examples/` | 集团总部的规章制度、统一门禁卡与专属内网通道 | 四档安全配置、macOS/Windows MDM 下发、AWS/GCP 私有网关与钩子示例 | ⭐⭐⭐⭐ |
| **④ 安全开发沙箱层** | `.devcontainer/`、`Script/` | 独立隔离、断绝外网偷跑的“无菌实验舱” | Docker 开发容器、启动期出口防火墙脚本与 Windows 启动脚本 | ⭐⭐⭐ |
| **⑤ 仓库自举 AI 运维层** | `.github/`、`.claude/`、`scripts/`、`CLAUDE.md` | 受三重安保管束的“全自动物业管理团队” | 3 个斜杠命令、15 条自动化工作流、多 Agent 查重与 CI 安全加固红线 | ⭐⭐⭐⭐ |
| **⑥ 学习资料与规范层** | `study-docs/` | 研发中心的“内部培训学院与教材库” | 本 `study` 分支专属的零代码第一性原理学习文档、SVG 架构图与写作 Skill | ⭐⭐⭐⭐⭐（学习入口） |

---

## 三、如果以后你想翻源码，去哪里找对应部分？

| 你想了解的常识 / 机制 | 对应的真实源码 / 配置文件路径 | 一句话说明 |
| :--- | :--- | :--- |
| **内置 Mods 总览与洋葱圈模型** | `mods/README.md` | 讲清 7 个内置 Mod 的职责、落座优先级、测试框架与名词契约规则 |
| **三道安全与隐私护盾** | `mods/hipaa-default/`、`mods/sec-default/`、`mods/privacy/` | 医疗合规拦截、企业托管策略保护、防止邮箱作为身份外泄的真实实现 |
| **四大体验增强与遥测 Mod** | `mods/diff/`、`mods/easel/`、`mods/agents-md/`、`mods/telemetry/` | 实时 Diff 分屏、自动图表绘制、`AGENTS.md` 兼容与第一方遥测收集 |
| **插件引擎总契约与测试工具类型** | `mods/types/claude-code.d.ts` | 超过 1MB 的引擎公开类型声明，揭示整个插件系统的事件、UI 与沙箱边界 |
| **官方插件市场与标准插件结构** | `.claude-plugin/marketplace.json`、`plugins/README.md` | 12 个官方插件的远程索引配置与标准插件目录规范 |
| **企业分级权限与 HIPAA 策略模板** | `examples/settings/README.md`、`examples/settings/settings-*.json` | 宽松、严格、Bash 沙箱与 HIPAA 医疗合规四套配置模板对比 |
| **企业设备管理（MDM）下发模板** | `examples/mdm/README.md`、`examples/mdm/macos/`、`examples/mdm/windows/` | Jamf/Kandji `.plist` 与 Intune/GPO `.admx` 强制下发策略模板 |
| **云端企业私有网关部署参考** | `examples/gateway/aws/`、`examples/gateway/gcp/` | 基于 AWS Bedrock 与 GCP Agent Platform 的 Docker + Terraform 私有网关蓝图 |
| **轻量外部脚本钩子示例** | `examples/hooks/bash_command_validator_example.py` | 演示如何在 `PreToolUse` 阶段用 Python 脚本校验 Bash 命令 |
| **本地安全开发容器与防火墙** | `.devcontainer/devcontainer.json`、`.devcontainer/init-firewall.sh`、`Script/run_devcontainer_claude_code.ps1` | 容器化隔离环境、启动时自动锁死出口防火墙脚本与 Windows 启动辅助 |
| **AI 自举运维斜杠命令剧本** | `.claude/commands/dedupe.md`、`.claude/commands/triage-issue.md`、`.claude/commands/commit-push-pr.md` | 多 Agent 并行查重、Issue 自动分诊与一键提交 PR 的编排提示词 |
| **CI 三重安全加固与自动化流水线** | `CLAUDE.md`、`.github/egress-firewall.yaml`、`.github/workflows/`、`scripts/` | 出口防火墙 Runner、强制域名白名单、auto 权限审查与 15 条运维工作流 |
| **本分支学习文档写作规范** | `study-docs/skills/study-doc-writer/SKILL.md` | 规定第一性原理、零代码类比、Mermaid/SVG 双轨图示与费曼总结标准 |

---

## 四、费曼学习法总结

### 1. 用一句话讲给完全不懂技术的人听

这个仓库并不是 AI 助手的大脑本身，而是围绕这位“超级全能工程师”打造的一整套**安检门禁、标准工具插座、企业规章手册、安全隔离舱和全自动物业系统**，用来确保它既能放手高效干活，又绝对守规矩、不出乱子。

### 2. 讲给 12 岁孩子听的 1 分钟故事

想象学校请来了一位做手工超级快的机器人同学（Claude Code 核心引擎）。大家都很喜欢它，但校长有点担心：万一它不小心把实验室弄乱、或者把同学们的隐私信息寄到校外怎么办？

于是老师们围绕机器人建了一座特别聪明的“创客教室”（也就是这个仓库）：
* **门口装了三道安检门（安全 Mods）**：机器人每次想拿工具、发快递前，都必须先过医疗安全门、学校规章门和隐私检查门；只要有一道门觉得不对劲，直接亮红灯拦下，根本不用问机器人同不同意。
* **墙上装了标准插座（功能 Mods 与插件市场）**：想让机器人会画折线图、或者把修改前后的对比图摊在桌边看，不用拆开机器人改线路，插上对应的标准模块就行；更多好玩的扩展工具则统一列在“采购目录”里按需领取。
* **给大企业准备了统一校规和专属班车（`examples/` 与 `.devcontainer/`）**：如果别的学校也要引入这个机器人，可以直接照搬这套规章、用遥控器锁死设置、甚至给它配一间断网防走丢的独立实验舱。
* **最后，机器人还学会了帮教室做值日（`.github/` 与 `.claude/commands/`）**：每天新来的问题单，它会自动派 5 个分身去查重、分类贴标签，但依然老老实实戴着防火墙和权限手环，绝不越雷池一步。

### 3. 费曼自测：合上文档，试着用自己的话回答这 3 个问题

1. **为什么说这个仓库不是 Claude Code 的核心主程序，但它的 `mods/` 目录依然含金量极高？**
   * *提示方向*：区分“闭源分发的 CLI 二进制”与“随二进制内置的 7 大开源 Mod + 1MB 引擎契约 `claude-code.d.ts`”，想想它暴露了哪些核心架构设计（洋葱圈、沙箱、名词契约）。
2. **如果一个用户私自安装了第三方插件，Claude Code 是怎么防止它绕过公司安全规则、甚至抢在审批之前偷跑命令的？**
   * *提示方向*：回想“洋葱圈拦截模型”中的落座顺序（`hipaa-default` → `sec-default` → `privacy`）与“短路拒绝”机制，以及 MDM 强制下发的最高优先级。
3. **当 Claude Code 在 GitHub Actions 里自动处理外部陌生人提交的 Issue 时，仓库用哪“三重护栏”来防止它被恶意诱导并泄密？**
   * *提示方向*：回想 `CLAUDE.md` 中写死的三条铁律（防火墙 Runner、域名白名单 `mode: enforce`、`--permission-mode auto` 最小权限审查）。
