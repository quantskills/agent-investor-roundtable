<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%B8%89%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=%E6%98%93%E6%96%8B&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院三期（2026年8月）** · 编号 `TS-LSY03-011` · 作者：**易斋**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 量化大富翁 · A2A 投顾委员会

一个以 PandaData 数据接口驱动的 A 股量化分析系统，采用 Agent-to-Agent（A2A）架构：

- 总览管家 Agent：拆解任务、并行派发、汇总分歧、传达最终投顾决议
- 巴菲特 Agent：能力圈、高 ROE、护城河、低负债、安全边际
- 彼得·林奇 Agent：成长股分类与 PEG，寻找合理价格的好成长
- 菲利普·费雪 Agent：研发、成长、毛利、管理层，只买真正出色的公司
- 杰西·利弗莫尔 Agent：趋势、量价、突破与止损的右侧交易
- 本杰明·格雷厄姆 Agent：低 PE/PB、高股息、低负债的防御价值

## 快速开始

```bash
pip install -r requirements.txt
copy .env.example .env   # Windows；编辑 PANDA_USERNAME / PANDA_PASSWORD
python run.py
```

浏览器打开 http://127.0.0.1:8000 。输入股票代码/名称后点击“召开会议”，
总览管家会并行派发任务给五位大师 Agent，右侧展示每位大师的独立建议与总管决议。
图表库（ECharts / marked）需放置到 `app/static/vendor/`，见下方“前端依赖”说明。
页面右上角的“设置 Key”可以直接填写大模型 API Key（DeepSeek / Qwen / OpenAI 兼容接口），
保存后立即生效并写回 `.env`，无需重启服务；清空 Key 即切回本地规则模式。

## 命令行

```bash
# 单股巴菲特价值投资报告
python buffett_agent.py analyze 600519
python buffett_agent.py analyze 贵州茅台

# A2A 投顾委员会（总管 + 五位大师）
python buffett_agent.py committee 600519
python buffett_agent.py committee 600519 --json

# 全市场筛选（默认沪深300，前 20 名）
python buffett_agent.py screen --index 000300 --top 20
python buffett_agent.py screen --index 000300 --json
```

## 数据源

全部核心数据来自 `panda_data` SDK（行情、财务三表、分红、回购、股东、审计、指数估值、因子）。
账号配置在 `.env`：

```dotenv
PANDA_USERNAME=86你的手机号
PANDA_PASSWORD=你的官网密码
```

如果需要大模型综合研判，再配置：

```dotenv
DEEPSEEK_API_KEY=sk-your-key-here
DEEPSEEK_BASE_URL=https://api.deepseek.com
MODEL=deepseek-chat
```

## 架构

```text
浏览器（对话 + ECharts）
      │ SSE
      ▼
FastAPI (app/main.py)
      ├─ Agent 编排 (app/agent/core.py)   DeepSeek function-calling / 本地规则模式
      ├─ 工具注册 (app/agent/tool_registry.py)
      │    ├─ a2a_investment_committee   A2A 投顾委员会（总管 + 五位大师）
      │    ├─ buffett_full_analysis   单股巴菲特完整分析
      │    ├─ buffett_screen          全市场筛选
      │    ├─ buffett_market_timing   指数估值与市场情绪
      │    ├─ technical_analysis      技术面（前复权行情）
      │    └─ macro_snapshot          宏观快照
      ├─ A2A 协调层 (app/a2a/orchestrator.py)  总管派发/汇总
      ├─ 大师 Agent (app/a2a/masters.py)       巴菲特/林奇/费雪/利弗莫尔/格雷厄姆
      └─ 数据层 (app/data/pandadata_client.py)  panda_data + TTL 缓存
```

巴菲特分析引擎在 `app/tools/buffett.py`，规则透明可复现：

- 企业质量 35%：盈利、稳定性、现金流、杠杆、成长
- 估值安全边际 25%：owner earnings DCF 折价、PE/PB、股息率
- 管理层 20%：分红、回购、治理、审计
- 市场时机 20%：指数估值分位与趋势

## 免责声明

本项目输出仅用于研究学习与策略验证，不构成任何投资建议。数据来自 PandaData 公开接口，
可能存在延迟、缺失或统计口径差异，请以官方公告为准。

## 稳定性：点击启动

- 应用不会开机自启，也没有后台常驻守护进程。
- 桌面“量化大富翁”快捷方式：双击时自动启动 8000 服务（不健康会先清理僵尸进程再重启），
  就绪后自动打开浏览器；再点一次不会重复启动。
- 日志文件：`logs/server.log`（服务日志）。
- 停止服务：双击桌面“停止量化大富翁”快捷方式。

## 风险边界、社区声明与开源协议

- **数据来源**：A-share financial statements and market metadata retrieved via user-configured PandaData API credentials and LLM endpoints.
- **核心假设**：Reported financial data is accurate as of retrieval date and classic value/growth heuristics provide informative comparative viewpoints.
- **关键参数**：API credentials, model selection, deliberation rounds, and framework scoring weights configured via environment variables and `app/config.py`.
- **适用限制**：Outputs depend on external PandaData availability and LLM reasoning quality; agent debates are analytical synthesis rather than audited financial ratings.
- **风险边界**：Intended strictly for research exploration and educational comparison of investing frameworks; never treat simulated committee resolutions as trade instructions.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **易斋** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。
