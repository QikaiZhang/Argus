# CoredumpAgent

> DPDK Coredump 自动检测分析平台 — 三 Agent 协作 × ReAct 诊断 × DPDK 领域深度

## 一句话概括

Go 侧监控 DPDK 进程崩溃、采集 core dump、封装 GDB 工具，通过 NATS 消息队列与 Python 侧通信；Python 侧基于 LangGraph 编排**分诊→诊断(ReAct)→验证(打回)**三 Agent 协作链路，结合 DPDK 领域知识库（RAG），实现对 coredump 的自动化根因诊断和修复建议生成。

## 项目定位

这是一个**真正的 AI Agent 诊断系统**，不是一个套壳 RAG 问答助手。核心区分点：

- ❌ 普通项目：用户提问 → 检索文档 → LLM 回答
- ✅ 本项目：Core 事件 → 分诊 Agent 分类 → 诊断 Agent 假设驱动的 ReAct 循环（调 GDB 工具拿证据、更新假设、排除错误方向）→ 验证 Agent 挑刺打回 → 结构化诊断报告

## 技术栈

| 层 | 技术 |
|---|------|
| **Python 侧** | Python 3.12+, FastAPI, LangChain, LangGraph, LiteLLM, Qdrant, BGE-M3, NATS |
| **Go 侧** | Go, fsnotify, GDB MI 模式, NATS |
| **基础设施** | Docker Compose (NATS + Qdrant), Prometheus + Grafana |
| **LLM** | GPT-4o-mini (分诊), Claude Sonnet / GPT-4o (诊断+验证) |

## 架构速览

```
Go 侧（执行层）
  Core 采集 → L0/L1 快速规则引擎 → GDB 工具引擎（8 个工具）
                    ↕ NATS（事件 / 工具RPC / 结果回写）
Python 侧（智能层）
  LangGraph 编排：分诊 Agent → 诊断 Agent(ReAct) ⇄ 验证 Agent(打回)
                    ↕
              RAG 知识库（Qdrant × 6 collections）
```

## 快速开始

```bash
# 1. 安装依赖
uv sync

# 2. 启动基础设施
docker compose up -d  # NATS + Qdrant

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 填入 API Key

# 4. 启动服务
uv run python -m coredump_agent.main
```

## 文档导航

| 文档 | 内容 |
|------|------|
| [架构设计](./docs/架构设计.md) | 完整架构、Go/Python 两侧详细设计、三 Agent 设计、NATS 协议、Level 3 升级方向 |
| [分阶段推进方案](./docs/分阶段推进方案.md) | Phase 0~5 详细计划、每阶段难点和应对策略、风险预案 |
| [阶段产出与面试题](./docs/阶段产出面试.md) | 每阶段产出物清单、面试亮点、高频面试题及回答要点 |

## 开发阶段

| Phase | 内容 | 周期 |
|-------|------|------|
| 0 | 项目骨架 + NATS 联通 | Week 1 前半 |
| 1 | RAG 知识库基础能力 | Week 1 后半 ~ 2 |
| 2 | 三 Agent 开发（最核心） | Week 2 ~ 4 |
| 3 | Go 侧工具引擎 + 端到端 | Week 4 ~ 5 |
| 4 | 质量优化（准确率 85-90%） | Week 5 ~ 6 |
| 5 | 收尾打磨（文档/Demo/部署） | Week 6 最后 |

## License

MIT
