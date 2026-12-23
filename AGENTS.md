---
name: agent-investor-roundtable
description: Orchestrate an A2A multi-agent equity research roundtable combining Buffett, Lynch, and Fisher analytical perspectives on A-share fundamentals via PandaData. Use when comparing multi-framework fundamental views and synthesizing structured research debates.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: agent-investor-roundtable
  repository_url: https://github.com/quantskills/agent-investor-roundtable
  project_type: agent
  license: GPL-3.0-only
  maintainer: LiangShuYuan / 易斋
  catalog:
    category: "09"
    subcategory: 09.research-agent
  workflow:
    primary_stage: orchestration
    workflow_stages:
    - orchestration
    - evaluation
    - reporting
  tags:
  - a2a
  - multi-agent
  - fundamental-analysis
  - a-share
  - roundtable
  requires: []
  summary_zh: 基于 A2A 架构协调多风格投研智能体对 A 股基本面进行并行剖析、分歧汇总与研究报告输出。
  summary_en: Orchestrates an A2A multi-agent research roundtable combining Buffett, Lynch, and Fisher fundamental lenses for A-share analysis.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: not-applicable
    reason: orchestration-only
---

# A2A多agent智囊团 (`agent-investor-roundtable`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LSY-03` · 任务编号：`TS-LSY03-011` · 成员作者：**易斋**

## 定位与适用场景

- **中文简介**：基于 A2A 架构协调多风格投研智能体对 A 股基本面进行并行剖析、分歧汇总与研究报告输出。
- **English Summary**: Orchestrates an A2A multi-agent research roundtable combining Buffett, Lynch, and Fisher fundamental lenses for A-share analysis.
- **触发与适用场景**：Orchestrate an A2A multi-agent equity research roundtable combining Buffett, Lynch, and Fisher analytical perspectives on A-share fundamentals via PandaData. Use when comparing multi-framework fundamental views and synthesizing structured research debates.

## 仓库入口与结构

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`app/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `AGENTS.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `AGENTS.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `AGENTS.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `AGENTS.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `AGENTS.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：A-share financial statements and market metadata retrieved via user-configured PandaData API credentials and LLM endpoints.
- **核心假设（Assumptions）**：Reported financial data is accurate as of retrieval date and classic value/growth heuristics provide informative comparative viewpoints.
- **关键参数（Parameters）**：API credentials, model selection, deliberation rounds, and framework scoring weights configured via environment variables and `app/config.py`.
- **适用限制（Limitations）**：Outputs depend on external PandaData availability and LLM reasoning quality; agent debates are analytical synthesis rather than audited financial ratings.
- **风险边界（Risk Boundary）**：Intended strictly for research exploration and educational comparison of investing frameworks; never treat simulated committee resolutions as trade instructions.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **易斋** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)
