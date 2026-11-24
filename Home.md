# Automation Suite 开发文档

本 wiki 是仓库 `docs/` 的**只读镜像**，由脚本定期从本地仓库同步。**不要直接在这里改内容**——每页顶部都有源文件链接，改仓库里的文件、push，下次同步会覆盖本页。

> 仓库：https://github.com/voltarenyah/dsh-automation-suite ｜ 看板：https://github.com/users/voltarenyah/projects/2 ｜ 同步于 2026-11-24 09:45

## 产品文档

### 架构与决策

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Architecture](Architecture) | 目标架构：接口插件族与两个工程插件 | [docs/architecture.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/architecture.md) |
| [Decisions](Decisions) | 决策记录（发行版级） | [docs/decisions.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/decisions.md) |
| [Plugin-Independence](Plugin-Independence) | 插件独立化与按需安装：技术路线评估 | [docs/plugin-independence.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/plugin-independence.md) |
| [Tia-Version-Members](Tia-Version-Members) | 接口插件族的多成员形态：V17 / V18 如何共存、如何替换 | [docs/tia-version-members.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/tia-version-members.md) |
| [Tool-Surface](Tool-Surface) | 工具面重设计：从「能力清单」到「工作流」（调研与提案） | [docs/tool-surface.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/tool-surface.md) |

### 产品与规划

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Open-Questions](Open-Questions) | 开放问题（待决策） | [docs/open-questions.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/open-questions.md) |
| [Reference-Project](Reference-Project) | 参考项目（Reference Project）：设计提案 | [docs/reference-project.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/reference-project.md) |
| [Releases](Releases) | 发布记录与流程 | [docs/releases.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/releases.md) |
| [Roadmap](Roadmap) | 路线图与现状 | [docs/roadmap.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/roadmap.md) |
| [Vision](Vision) | 愿景：让 LLM 真正能访问、理解与操作 PLC 工程 | [docs/vision.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/vision.md) |

### 分发与桌面

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Desktop-Packaging](Desktop-Packaging) | 桌面壳与打包发行方案 | [docs/desktop-packaging.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/desktop-packaging.md) |
| [Distribution](Distribution) | 公开发行与安装 | [docs/distribution.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/distribution.md) |

### 仿真

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Simulation-Plcsim-Advanced](Simulation-Plcsim-Advanced) | PLCSIM Advanced 接入评估：从「静态编译验证」到「动态运行验证」 | [docs/simulation-plcsim-advanced.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/simulation-plcsim-advanced.md) |
| [Simulation-Workspaces](Simulation-Workspaces) | 仿真快照的工作区存储与复用（Case A） | [docs/simulation-workspaces.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/simulation-workspaces.md) |

### UI 插件

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Ui-Changes-Feature-Checklist](Ui-Changes-Feature-Checklist) | Changes 面板功能清单（对齐 better-sidebar 的 Git 页） | [docs/ui-changes-feature-checklist.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-changes-feature-checklist.md) |
| [Ui-Changes-Panel-Plan](Ui-Changes-Panel-Plan) | Changes 面板：右侧栏「未提交变更」+ 提交工作流（方案设计） | [docs/ui-changes-panel-plan.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-changes-panel-plan.md) |
| [Ui-Plugins-Plc-Blocks-Plan](Ui-Plugins-Plc-Blocks-Plan) | 实施计划：`@automation-suite/ui-plc-source` —— 右侧栏「PLC Blocks」标签页 | [docs/ui-plugins-plc-blocks-plan.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-plugins-plc-blocks-plan.md) |
| [Ui-Plugins](Ui-Plugins) | Web GUI UI 插件：可行性、机制与落地方案 | [docs/ui-plugins.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-plugins.md) |

### 工作约定

| 页面 | 标题 | 源文件 |
|---|---|---|
| [Notes-Convention](Notes-Convention) | 工作笔记约定（Notes Convention）v0.1 | [docs/notes-convention.md](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/notes-convention.md) |

## 归档

<details><summary>发布记录（9 篇）</summary>

- [桌面安装包发布流程](Release-Desktop)
- [dsh-automation-suite 0.1.5](Release-v0.1.5)
- [dsh-automation-suite 0.2.0 — desktop installer](Release-v0.2.0)
- [dsh-automation-suite 0.2.1 — DPI and icon hotfix](Release-v0.2.1)
- [dsh-automation-suite 0.2.2 — DSH desktop title bar](Release-v0.2.2)
- [dsh-automation-suite 0.2.3 — home branding, Chinese UI, in-app picker](Release-v0.2.3)
- [dsh-automation-suite 0.2.4 — issue reporting and taskbar fix](Release-v0.2.4)
- [dsh-automation-suite 0.2.5 — plugin installation, simulation snapshots, safer sync](Release-v0.2.5)
- [dsh-automation-suite 0.2.6 — release gates, handoff provenance, local-only source index](Release-v0.2.6)

</details>

<details><summary>评审记录（9 篇）</summary>

- [提交工作流复盘：`sync → diff → 读逻辑 → commit message`](Review-2026-10-26-Commit-Workflow)
- [设计 v2：变更包 + 可追溯提交（按 2026-10-27 的三条原则）](Review-2026-10-27-Change-Bundle-Design)
- [版本库详细设计：图 + 事件表 + 投影（单 SQLite 文件）](Review-2026-11-01-Version-Store-Design)
- [版本库实施计划：分阶段、验收标准、回滚](Review-2026-11-01-Version-Store-Plan)
- [版本脚手架：git 做文件版本，事件图 + 时间线投影做工程版本](Review-2026-11-01-Version-Store)
- [TIA 项目多语言文本批量转换：技术方案评估](Review-2026-11-02-Project-Text-Translation)
- [项目文本翻译：待统一实测清单](Review-2026-11-03-Project-Text-Spike-Checklist)
- [项目文本翻译：端到端工作流（v1 定义）](Review-2026-11-03-Project-Text-Translation-Workflow)
- [同一 PLC checksum 下的多次提交：现状拆解与优化方案](Review-2026-11-16-Multi-Commit-At-Same-Checksum)

</details>

<details><summary>调研（3 篇）</summary>

- [电气图纸插件（Drawing）最终方案](Research-Drawing-Plugin-Plan)
- [SWT2_PEI_1026_Night 电气图纸（SEE Electrical 打印件）结构与信息提取研究](Research-Electrical-Drawings-See-Swt2-Pei)
- [Project Dashboard（跨 Workspace 总览页）可行性研究](Research-Project-Dashboard-Feasibility)

</details>

