# Automation Suite 开发文档

本 wiki 是 dsh-automation-suite 的文档门户：**归档类文档整页搬到这里**，仍在演进的产品文档保留在仓库 `docs/` 下，这里提供索引直链。

> 仓库：https://github.com/voltarenyah/dsh-automation-suite ｜ 看板：https://github.com/users/voltarenyah/projects/2

## 产品文档（在仓库里，点开即可在线查看/编辑）

| 文档 | 标题 |
|---|---|
| [architecture](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/architecture.md) | 目标架构：接口插件族与两个工程插件 |
| [decisions](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/decisions.md) | 决策记录（发行版级） |
| [desktop-packaging](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/desktop-packaging.md) | 桌面壳与打包发行方案 |
| [distribution](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/distribution.md) | 公开发行与安装 |
| [notes-convention](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/notes-convention.md) | 工作笔记约定（Notes Convention）v0.1 |
| [open-questions](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/open-questions.md) | 开放问题（待决策） |
| [plugin-independence](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/plugin-independence.md) | 插件独立化与按需安装：技术路线评估 |
| [reference-project](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/reference-project.md) | 参考项目（Reference Project）：设计提案 |
| [releases](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/releases.md) | 发布记录与流程 |
| [roadmap](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/roadmap.md) | 路线图与现状 |
| [simulation-plcsim-advanced](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/simulation-plcsim-advanced.md) | PLCSIM Advanced 接入评估：从「静态编译验证」到「动态运行验证」 |
| [simulation-workspaces](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/simulation-workspaces.md) | 仿真快照的工作区存储与复用（Case A） |
| [tia-version-members](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/tia-version-members.md) | 接口插件族的多成员形态：V17 / V18 如何共存、如何替换 |
| [tool-surface](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/tool-surface.md) | 工具面重设计：从「能力清单」到「工作流」（调研与提案） |
| [ui-changes-feature-checklist](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-changes-feature-checklist.md) | Changes 面板功能清单（对齐 better-sidebar 的 Git 页） |
| [ui-changes-panel-plan](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-changes-panel-plan.md) | Changes 面板：右侧栏「未提交变更」+ 提交工作流（方案设计） |
| [ui-plugins-plc-blocks-plan](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-plugins-plc-blocks-plan.md) | 实施计划：`@automation-suite/ui-plc-source` —— 右侧栏「PLC Blocks」标签页 |
| [ui-plugins](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/ui-plugins.md) | Web GUI UI 插件：可行性、机制与落地方案 |
| [vision](https://github.com/voltarenyah/dsh-automation-suite/blob/main/docs/vision.md) | 愿景：让 LLM 真正能访问、理解与操作 PLC 工程 |

### 发布记录（releases）

| 页面 | 标题 |
|---|---|
| [Release-Desktop](Release-Desktop) | 桌面安装包发布流程 |
| [Release-v0.1.5](Release-v0.1.5) | dsh-automation-suite 0.1.5 |
| [Release-v0.2.0](Release-v0.2.0) | dsh-automation-suite 0.2.0 — desktop installer |
| [Release-v0.2.1](Release-v0.2.1) | dsh-automation-suite 0.2.1 — DPI and icon hotfix |
| [Release-v0.2.2](Release-v0.2.2) | dsh-automation-suite 0.2.2 — DSH desktop title bar |
| [Release-v0.2.3](Release-v0.2.3) | dsh-automation-suite 0.2.3 — home branding, Chinese UI, in-app picker |
| [Release-v0.2.4](Release-v0.2.4) | dsh-automation-suite 0.2.4 — issue reporting and taskbar fix |
| [Release-v0.2.5](Release-v0.2.5) | dsh-automation-suite 0.2.5 — plugin installation, simulation snapshots, safer sync |
| [Release-v0.2.6](Release-v0.2.6) | dsh-automation-suite 0.2.6 — release gates, handoff provenance, local-only source index |

### 调研（research）

| 页面 | 标题 |
|---|---|
| [Research-Drawing-Plugin-Plan](Research-Drawing-Plugin-Plan) | 电气图纸插件（Drawing）最终方案 |
| [Research-Electrical-Drawings-See-Swt2-Pei](Research-Electrical-Drawings-See-Swt2-Pei) | SWT2_PEI_1026_Night 电气图纸（SEE Electrical 打印件）结构与信息提取研究 |
| [Research-Project-Dashboard-Feasibility](Research-Project-Dashboard-Feasibility) | Project Dashboard（跨 Workspace 总览页）可行性研究 |

### 评审记录（reviews）

| 页面 | 标题 |
|---|---|
| [Review-2026-10-26-Commit-Workflow](Review-2026-10-26-Commit-Workflow) | 提交工作流复盘：`sync → diff → 读逻辑 → commit message` |
| [Review-2026-10-27-Change-Bundle-Design](Review-2026-10-27-Change-Bundle-Design) | 设计 v2：变更包 + 可追溯提交（按 2026-10-27 的三条原则） |
| [Review-2026-11-01-Version-Store-Design](Review-2026-11-01-Version-Store-Design) | 版本库详细设计：图 + 事件表 + 投影（单 SQLite 文件） |
| [Review-2026-11-01-Version-Store-Plan](Review-2026-11-01-Version-Store-Plan) | 版本库实施计划：分阶段、验收标准、回滚 |
| [Review-2026-11-01-Version-Store](Review-2026-11-01-Version-Store) | 版本脚手架：git 做文件版本，事件图 + 时间线投影做工程版本 |
| [Review-2026-11-02-Project-Text-Translation](Review-2026-11-02-Project-Text-Translation) | TIA 项目多语言文本批量转换：技术方案评估 |
| [Review-2026-11-03-Project-Text-Spike-Checklist](Review-2026-11-03-Project-Text-Spike-Checklist) | 项目文本翻译：待统一实测清单 |
| [Review-2026-11-03-Project-Text-Translation-Workflow](Review-2026-11-03-Project-Text-Translation-Workflow) | 项目文本翻译：端到端工作流（v1 定义） |
| [Review-2026-11-16-Multi-Commit-At-Same-Checksum](Review-2026-11-16-Multi-Commit-At-Same-Checksum) | 同一 PLC checksum 下的多次提交：现状拆解与优化方案 |

## 关于迁移

- 归档页的内容已整页复制到 wiki，仓库里对应的 `docs/reviews`、`docs/releases`、`docs/research` 仍在，确认无误后可删除。
- 高引用的产品文档（`decisions.md`、`architecture.md` 等）暂留仓库，避免打断代码与 agent 上下文里的路径引用。
- 新增归档页的命名约定：`Review-YYYY-MM-DD-标题`、`Release-vX.Y.Z`、`Research-标题`。
