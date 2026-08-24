# Vibe Coding Guide

一份面向真实软件项目的 Vibe Coding 工程指南：从清晰需求、原子任务和可验证改动，逐步走向多 Agent 协作与受控 Agent Loop。

[阅读完整指南](./Vibe_Coding指南.md)

## 这份指南解决什么问题

Coding Agent 显著降低了代码生成成本，但不会自动解决需求歧义、范围失控、测试盲区、上下文腐烂、并行冲突和生产风险。本指南提供一套可落地的方法，把 AI 生成代码纳入正常的软件工程约束。

内容覆盖从需求到上线的完整链路：

```text
需求与验收标准
  → 原子任务与范围边界
  → Agent 实现与客观验证
  → 独立审查与黑盒验收
  → 多 Agent 隔离协作
  → 受控 Agent Loop
  → 发布、安全与生产治理
```

## 适合谁

- 使用 Codex、Claude Code、Cursor 等 Coding Agent 的开发者；
- 希望把个人 Vibe Coding 工作流升级为团队工程流程的人；
- 负责 AI 生成代码质量的技术负责人、Reviewer、QA 和产品负责人；
- 需要在存量项目中安全引入 Agent 的团队；
- 正在设计多 Agent 协作或无人值守开发闭环的实践者。

## 核心主张

1. 人类负责需求、架构决策、风险和最终验收，Agent 负责研究、实现和机械执行。
2. PRD 先拆成带依赖、边界和验收标准的原子任务，再交给 Agent。
3. 一次只改一件事，每次改动都应可测试、可审查、可回滚。
4. 实现者不能成为唯一测试者和审批者；重要变更使用独立上下文审查。
5. 项目规则、架构、状态和决策写进仓库，不依赖聊天记忆。
6. 多 Agent 并行必须建立在 worktree 隔离、文件所有权和明确交接之上。
7. 没有客观 Gate、状态记录和停止条件，就不运行无人值守 Loop。
8. 页面可打开、测试全绿或覆盖率高，都不能替代业务验收和可复现证据。

## 指南结构

| 主题 | 主要内容 |
|---|---|
| 基础认知 | Prompt、Coding Agent、Workflow 与 Agent Loop 的差别 |
| 项目护栏 | `AGENTS.md`、架构文档、导航、危险区和验证命令 |
| 任务拆解 | 从 PRD 到垂直切片、任务 DAG 和原子任务 |
| 单次开发 | Research → Plan → Implement → Verify → Review → Commit |
| 测试验收 | 验收合同、需求—测试映射、独立 Auditor、黑盒旅程和业务 UAT |
| 上下文管理 | 仓库记忆、Continuity Ledger、代码库地图和 Context Rot 控制 |
| 多 Agent 协作 | worktree、所有权、冲突预防、交接票据和人工合并 |
| Agent Loop | Harness、状态机、质量门禁、止损和成本衡量 |
| 生产治理 | 最小权限、审批、审计、Migration、Staging、回滚和发布验收 |
| 可复用模板 | 项目规则、任务、Review、状态、审批、验收合同和 QA Agent 指令 |

## 推荐阅读路径

- **第一次系统使用 Coding Agent**：第 1、4、5、7、8 章；
- **存量项目改造**：第 9、10、14 章；
- **多 Agent 并行开发**：第 11 章；
- **建立 Agent Loop**：第 12、13 章；
- **直接复用模板**：第 17 章；
- **了解资料边界和社区来源**：第 18 章。

## 可直接复用的模板

指南中包含：

- 精简 `AGENTS.md`；
- Project Context；
- 原子任务文件；
- 独立 Review 指令；
- Continuity Ledger；
- 多 Agent 交接票据；
- Loop State 与手动 Loop Prompt；
- 人类审批与升级策略；
- 功能验收合同；
- 独立 QA Agent 指令。

## 快速开始

```bash
git clone https://github.com/zyj5196/vibe-coding-guide.git
cd vibe-coding-guide
```

随后打开 [`Vibe_Coding指南.md`](./Vibe_Coding指南.md)，先根据项目风险选择适用章节和模板，再把规则、验证命令及权限边界调整为项目的真实配置。

## 使用边界

本项目是一份 AI 辅助软件工程实践指南，不是某一款工具的固定操作手册，也不替代安全审计、法务判断或生产变更审批。

社区案例用于说明常见方法和风险，不代表普遍效果承诺。模型能力、产品界面、命令语法和费用会变化，涉及具体工具时应以当前官方文档和实际环境为准。

## 参与完善

欢迎通过 Issue 或 Pull Request 补充可复现案例、修正文档错误，或提出更清晰的工程实践。新增经验应说明适用场景、风险边界和验证证据，避免把单一个案写成普遍结论。
