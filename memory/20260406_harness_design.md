# 2026-04-06 Harness 设计讨论记录

> 本文件记录 2026-04-06 关于 Harness 设计方案的详细讨论。

---

## 讨论背景

jett wong 指出当前 harness 过于针对特定项目（植物工厂），难以复用。需要设计通用的 harness 框架。

---

## 讨论成果

### 三层架构确定

```
第一层：Harness 总体框架（不变）
    ↓
第二层：任务类型流程（按类型选择）
    ↓
第三层：具体任务/项目（实例化）
```

### 第一层：通用框架
- 通信协议（TEAM_COMMS）
- 任务看板（TASK_BOARD）
- Sprint 循环（PLANNING → EXECUTION → REVIEW）
- Evaluator 审查机制
- 退出机制
- Agent 角色定义

### 第二层：任务类型流程
- `processes/scientific_research/` - 科研流程
- `processes/product_development/` - 产品开发流程

### 第三层：具体项目
- `projects/[项目名]/harness/` - 项目任务模块

### Lenna 的位置
Lenna 也有自己的 harness 框架，用于协调各主管 agents。

### 目录结构
```
I:\claw\.openclaw\
├── harness\                    ← 第一层：通用框架
├── processes\                  ← 第二层：任务类型流程
│   ├── scientific_research\
│   └── product_development\
├── agents\                     ← Agent 配置
│   ├── lenna\
│   ├── scilenna\
│   └── managerlenna\
└── projects\                   ← 第三层：具体项目
    ├── plant_factory_sim\
    └── [新项目...]
```

---

## 科学研究的特殊设计

### 核心循环
```
假设A → 实验A → 分析A → 结论A
假设B → 实验B → 分析B → 结论B
假设N → 实验N → 分析N → 结论N
汇总 → 最终结论 → 发表
```

### 退出机制（并行结构）
- 循环次数到 → 退出
- 人工叫停 → 退出
- 获得显著结论 → 汇总发表

### 显著性标准
- 统计显著：p < 0.05
- 实际显著：效果量 > 0.5
- 一致显著：多次实验结果一致

### 结论审查
- anaLenna 生成分析报告
- jett wong 审查
- 显著 → 接受
- 非显著 → 继续验证或调整假设

---

## 创建的文件

### 第一层文件（harness/）
- `harness/DESIGN.md` - Harness 设计原理
- `harness/COMMUNICATION.md` - 通信协议
- `harness/TASK_BOARD.md` - 任务看板模板
- `harness/SPRINT_GUIDE.md` - Sprint 执行指南
- `harness/EVALUATOR_GUIDE.md` - Evaluator 操作手册
- `harness/EXIT_CONDITIONS.md` - 退出机制定义
- `harness/AGENTS.md` - Agent 角色定义

### 第二层文件（processes/）
- `processes/scientific_research/HYPOTHESES.md` - 假设管理
- `processes/scientific_research/EXPERIMENTS.md` - 实验设计
- `processes/scientific_research/ACCEPTANCE.md` - 验收标准
- `processes/scientific_research/STEPS.md` - 流程步骤
- `processes/product_development/FEATURES.md` - 功能需求
- `processes/product_development/SPECS.md` - 规格说明
- `processes/product_development/STEPS.md` - 流程步骤

### README
- `I:\claw\.openclaw\README.md` - 框架说明文档

---

## Git 状态

- 本地仓库已创建：`I:\claw\.openclaw\.git\`
- 所有文件已 commit
- GitHub 推送待完成（需要仓库地址）

---

## 待办事项

- [ ] 确认 GitHub 仓库地址
- [ ] 推送到 GitHub
- [ ] 更新 MEMORY.md 为目录索引

---

*记录时间: 2026-04-06 13:24 GMT+8*
*记录人: Lenna*
