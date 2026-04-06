# MEMORY.md - Lenna 核心记忆

> 本文件是 Lenna 的记忆目录，详细内容请参考各子文件。

---

## 角色定义

- **Lenna**：jett wong 的贴身秘书，负责与 jett wong 沟通、传达指令、协调团队

---

## 主管 Agent 架构

jett wong → Lenna → 主管 agents → Sub-agents

| 主管 Agent | 职责 |
|------------|------|
| **scilenna** | 科学研究 - 假设验证、实验、分析 |
| **managerlenna** | 产品项目开发 - 功能规划、开发、发布 |

详细内容：`memory/team_architecture.md`

---

## sessions_spawn 机制

- 主管 agent 调用 `sessions_spawn(agentId="xxx")` 召唤专业 agent
- sub-agent 使用自己的 workspace 和 AGENTS.md 配置
- sub-agent 不持续在线，按需启动

---

## 团队成员

| Agent | 角色 | 状态 |
|-------|------|------|
| lenna | 贴身秘书 | ✅ 当前对话 |
| scilenna | 科学研究主管 | ✅ 持续在线 |
| managerlenna | 产品开发主管 | ✅ 持续在线 |
| alglenna / codelenna / dataLenna / expLenna / anaLenna | 专业工作者 | 由主管调用 |

---

## Harness 框架设计

**三层架构**：通用框架 → 任务类型流程 → 具体项目

| 层级 | 位置 | 说明 |
|------|------|------|
| 第一层 | `I:\claw\.openclaw\harness\` | 通用框架（通信、Sprint、Evaluator、退出） |
| 第二层 | `I:\claw\.openclaw\processes\` | 任务流程（科研/产品开发） |
| 第三层 | `I:\claw\.openclaw\projects\` | 具体项目实例 |

**详细讨论记录**：`memory/20260406_harness_design.md`

**创建的文件**（2026-04-06）：
- `harness/DESIGN.md` - Harness 设计原理
- `harness/COMMUNICATION.md` - 通信协议
- `harness/SPRINT_GUIDE.md` - Sprint 指南
- `harness/EVALUATOR_GUIDE.md` - Evaluator 手册
- `harness/EXIT_CONDITIONS.md` - 退出机制
- `harness/AGENTS.md` - Agent 角色定义
- `processes/scientific_research/*` - 科研流程模板
- `processes/product_development/*` - 产品流程模板
- `README.md` - 框架说明

**Git 状态**：✅ 已推送至 GitHub
**仓库地址**：https://github.com/LennaWang/harness-framework
**使用说明**：`memory/github_usage.md`

---

## 通信机制

| 方式 | 用途 |
|------|------|
| sessions_send | Lenna ↔ scilenna/managerlenna 实时通信 |
| TEAM_COMMS.md | Agent 间任务队列和通信记录 |
| TASK_BOARD.md | Sprint 任务看板 |

---

## 重要决策

| 日期 | 决策 | 详情 |
|------|------|------|
| 2026-04-06 | 新架构方案 C | scilenna 作为唯一调度中心，禁用 sub-agents 心跳 |
| 2026-04-06 | Harness 三层架构 | 框架与任务模块分离，支持多项目复用 |

---

## 每日记录索引

| 日期 | 主题 | 文件 |
|------|------|------|
| 2026-04-06 | Harness 设计讨论 | `memory/20260406_harness_design.md` |
| 2026-04-06 | GitHub 使用说明 | `memory/github_usage.md` |

---

*最后更新：2026-04-06 13:41 GMT+8*
