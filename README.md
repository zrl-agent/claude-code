# Claude Code 学习导航目录（`study` 分支）

> 本分支基于 [`anthropics/claude-code`](https://github.com/anthropics/claude-code) Fork 而来，专门用于**系统拆解 Claude Code 的整体架构、内置插件运行时、企业级治理与 AI 自举运维体系**。
>
> 所有沉淀在 [`study-docs/`](./study-docs/) 下的学习文档，均严格遵循**第一性原理推导 + 零代码生活类比 + Mermaid/SVG 双轨图示 + 费曼学习法总结**规范（见 [`study-doc-writer/SKILL.md`](./study-docs/skills/study-doc-writer/SKILL.md)），确保 0 基础学习者也能先看懂本质、再按图索骥翻源码。

---

## 一、推荐学习路线（从全局到局部）

```text
第 1 步：建立全局心智模型 ──► 00 仓库整体架构与六大核心模块全景（含 Mermaid + SVG 图解）
第 2 步：吃透核心运行时   ──► mods/ 洋葱圈事件拦截、7 大内置 Mod 与插件契约 claude-code.d.ts
第 3 步：理解生态解耦设计 ──► .claude-plugin/marketplace.json 与 plugins/ 市场索引规范
第 4 步：掌握企业级落地   ──► examples/ 分级策略、MDM 下发、AWS/GCP 私有网关与 .devcontainer/ 沙箱
第 5 步：观摩 AI 自举运维 ──► .claude/commands/ + .github/workflows/ + CLAUDE.md 三重安全加固
```

---

## 二、学习资料导航（`study-docs/`）

| 序号 | 学习文档 | 核心主题 | 状态 | 可视化图解 |
| :---: | :--- | :--- | :---: | :--- |
| **00** | [从第一性原理看懂 Claude Code 仓库整体架构与核心模块](./study-docs/00-architecture-overview.md) | 厘清仓库真实边界，用 5 条常识推导出六大核心模块与 Mods 洋葱圈模型 | ✅ 已完成 | [全景架构 SVG](./study-docs/assets/00-architecture-overview.svg) · [洋葱圈流转 SVG](./study-docs/assets/00-mods-onion-flow.svg) |
| **01** | `study-docs/01-mods-security-onion.md` | 深入拆解 `hipaa-default`、`sec-default`、`privacy` 三重安全护盾 | 🔜 待拆解 | — |
| **02** | `study-docs/02-mods-features-and-contracts.md` | 拆解 `diff`、`easel`、`agents-md`、`telemetry` 与名词契约（Noun Contracts） | 🔜 待拆解 | — |
| **03** | `study-docs/03-enterprise-governance-and-gateway.md` | 拆解企业分级配置、MDM 设备管理与 AWS/GCP 私有网关部署架构 | 🔜 待拆解 | — |
| **04** | `study-docs/04-devcontainer-sandbox.md` | 拆解 DevContainer 容器隔离与 `init-firewall.sh` 出口防火墙原理 | 🔜 待拆解 | — |
| **05** | `study-docs/05-self-hosted-ai-ops.md` | 拆解 Claude Code 自我管理仓库：多 Agent 查重、自动分诊与 CI 三重加固 | 🔜 待拆解 | — |

### 写作规范与工具

* 📘 **[教学资料编写规范（`study-doc-writer` Skill）](./study-docs/skills/study-doc-writer/SKILL.md)**：在本分支下新增或改写任何学习文档前，人类协作者与 AI Agent 均须先阅读并严格执行该规范。
* 🖼️ **[可视化矢量图资源目录（`study-docs/assets/`）](./study-docs/assets/)**：统一存放与文档内 Mermaid 代码配套的非代码 SVG 架构图。

---

## 三、仓库真实模块速查地图

> **重要前提**：Claude Code 的核心终端二进制程序为闭源分发（通过官方安装脚本 / Homebrew / WinGet 获取），本公开仓库保存的是围绕引擎运转的**开源内置插件源码、插件市场索引、企业治理蓝图、开发沙箱与自动化运维体系**。

| 架构层次 | 目录 / 文件路径 | 定位与核心职责 | 推荐深入入口 |
| :--- | :--- | :--- | :--- |
| **① 内置插件与运行时契约** | [`mods/`](./mods/) | 随二进制发布的 **7 大官方内置 Mod**（安全、合规、隐私、Diff 分屏、自动图表、指令兼容、遥测）及 1MB+ 插件引擎类型契约 | [`mods/README.md`](./mods/README.md) · [`mods/types/claude-code.d.ts`](./mods/types/claude-code.d.ts) |
| **② 插件市场与生态索引** | [`.claude-plugin/`](./.claude-plugin/) · [`plugins/`](./plugins/) | 收录 12 个官方插件（`code-review`、`hookify`、`ralph-loop` 等），通过 `git-subdir` 指向外部官方插件仓 | [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) · [`plugins/README.md`](./plugins/README.md) |
| **③ 企业治理与云端网关** | [`examples/`](./examples/) | 涵盖四档安全策略（`settings/`）、macOS/Windows MDM 下发（`mdm/`）、AWS/GCP 私有网关（`gateway/`）与外部脚本钩子（`hooks/`） | [`examples/settings/README.md`](./examples/settings/README.md) · [`examples/mdm/README.md`](./examples/mdm/README.md) |
| **④ 安全开发沙箱** | [`.devcontainer/`](./.devcontainer/) · [`Script/`](./Script/) | 基于 Docker + 防火墙白名单脚本隔离 AI 代理运行环境，附带 Windows 一键启动脚本 | [`.devcontainer/devcontainer.json`](./.devcontainer/devcontainer.json) · [`.devcontainer/init-firewall.sh`](./.devcontainer/init-firewall.sh) |
| **⑤ 仓库自举 AI 运维** | [`.github/`](./.github/) · [`.claude/commands/`](./.claude/commands/) · [`scripts/`](./scripts/) · [`CLAUDE.md`](./CLAUDE.md) | Claude Code 用自己运维自己：15 条 GitHub Actions、3 个斜杠命令、多 Agent Issue 查重与 CI 三重安全加固 | [`CLAUDE.md`](./CLAUDE.md) · [`.github/egress-firewall.yaml`](./.github/egress-firewall.yaml) |
| **⑥ 学习资料沉淀** | [`study-docs/`](./study-docs/) | 本 `study` 分支专属学习文档、SVG 架构图与写作 Skill | [`study-docs/00-architecture-overview.md`](./study-docs/00-architecture-overview.md) |

---

## 四、如何为本学习分支补充新笔记？

1. 先阅读 [`study-docs/skills/study-doc-writer/SKILL.md`](./study-docs/skills/study-doc-writer/SKILL.md)，确保文档采用**“本质矛盾 → 常识推导 → 源码寻路表 → 费曼总结”**四段式结构。
2. 文档正文尽量**不贴项目源码**，用生活化类比讲透设计逻辑；凡是画出 Mermaid 架构图的位置，务必在正下方附带一张存放于 `study-docs/assets/` 的 **SVG 可视化图**。
3. 完成后，顺手把本 `README.md` 第二节表格中的对应条目状态从 `🔜 待拆解` 更新为 `✅ 已完成` 并补上相对链接。

---

## 五、官方参考链接

* [Claude Code 官方文档](https://code.claude.com/docs/en/overview) · [插件系统文档](https://docs.claude.com/en/docs/claude-code/plugins) · [企业托管配置指南](https://code.claude.com/docs/en/settings)
* [上游原仓库 `anthropics/claude-code`](https://github.com/anthropics/claude-code) · [官方插件仓库 `anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)
