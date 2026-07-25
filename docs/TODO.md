# TODO

> 待补充事项 & 项目待办 | 持续更新

---

## 一、文档缺失项（需补充）

### 1.1 Go 侧详细设计文档

**现状：** 架构设计文档中 Go 侧内容偏浅，GDB MI 解析器、工具引擎、规则引擎的详细设计未展开。

**待补：**
- [ ] Go 项目目录结构 + 模块职责
- [ ] GDB MI 模式通信协议细节（MI command → MI output record → Go struct 的解析链路）
- [ ] 工具执行引擎：ToolRegistry 实现、会话池管理、并发控制
- [ ] L0 指纹缓存：hash 策略、LRU 淘汰、持久化/恢复方案
- [ ] L1 规则引擎：15-20 条规则的完整定义（match 函数伪代码）
- [ ] Go 侧错误处理 & 优雅关闭

**时间：** Phase 3 开始前补齐，不阻塞 Phase 0-2

---

### 1.2 测试策略

**现状：** 文档中没有提及任何测试相关内容。Agent 行为如何保证不退化？

**待补：**
- [ ] Agent 单元测试策略：如何 mock LLM 和工具调用
- [ ] RAG 检索质量回归测试：固定查询集 + 预期召回文档集
- [ ] 三 Agent 集成测试：mock core summary → 完整链路 → 验证输出 schema
- [ ] Prompt 回归测试：改 prompt 后跑测试集对比准确率
- [ ] 评估脚本（Phase 4 详细设计）

**时间：** Phase 1 结束前补充测试策略文档，Phase 2 开始写测试

---

### 1.3 行为面试题

**现状：** 面试题文档只覆盖了技术题，缺少行为面试题。

**待补：**
- [ ] "这个项目中你踩过最大的坑是什么？怎么解决的？"
- [ ] "如果重来一次，你会怎么设计？"（考察反思能力）
- [ ] "你和队友（Go 侧）是怎么协作的？接口谁定？遇到分歧怎么处理？"
- [ ] "时间不够的话你会砍掉哪些功能？为什么？"（考察优先级判断）
- [ ] "说一下你做这个项目过程中的一次技术妥协"（考察工程判断力）

**时间：** 项目做完后、面试前整理

---

### 1.4 耗时校准

**现状：** 分阶段推进方案中的耗时估计偏乐观，尤其是 Phase 2。

**需调整：**
- [ ] Phase 2.2 诊断 Agent ReAct 从 5 天调整为 7-10 天（prompt 调试极其耗时）
- [ ] 在 Phase 2 和 Phase 3 之间加 2-3 天缓冲
- [ ] 如果总时间不够，Phase 4（质量优化）只做核心项：混合检索 + prompt 优化 + 小测试集，重排序和全量测试集往后放

**时间：** 每个 Phase 结束时更新实际耗时，校准后续估计

---

## 二、项目 TODO（按 Phase 排列）

### Phase 0：项目骨架 + NATS 联通

- [ ] 0.1 `uv init` + `pyproject.toml` 依赖配置
- [ ] 0.2 目录结构创建（按架构设计 3.1 节落位）
- [ ] 0.3 FastAPI 入口 + `/health` + lifespan
- [ ] 0.4 pydantic-settings 配置管理
- [ ] 0.5 structlog 日志系统
- [ ] 0.6 `docker-compose.yml`（NATS + Qdrant）
- [ ] 0.7 NATS 客户端封装（连接、Pub/Sub/Request、重连）
- [ ] 0.8 消息模型定义（Pydantic：CoreSummary, ToolRequest, ToolReply, AnalysisResult）
- [ ] 0.9 NATS mock 验证（写 publisher mock，consumer 收到打日志）
- [ ] 0.10 `.env.example` + `.gitignore`

---

### Phase 1：RAG 基础能力

- [ ] 1.1 DPDK 官方文档爬取（doc.dpdk.org → Markdown）
- [ ] 1.2 DPDK 源码拉取（git clone，锁定 23.11 LTS）
- [ ] 1.3 tree-sitter + tree-sitter-c 安装 & C AST 解析验证
- [ ] 1.4 切分器实现（Markdown 按标题、C 按函数、Bug 整体、邮件按线程）
- [ ] 1.5 BGE-M3 Embedding 集成（FlagEmbedding 或 sentence-transformers）
- [ ] 1.6 Qdrant 6 个 collection 创建 + index 配置
- [ ] 1.7 文档摄入流水线（读文件→切分→embed→写 Qdrant，支持去重增量）
- [ ] 1.8 基础稠密检索器（embedding + metadata filter → top-K）
- [ ] 1.9 `POST /api/v1/knowledge/search` 检索 API
- [ ] 1.10 `GET /api/v1/knowledge/stats` 统计 API
- [ ] 1.11 RAG 检索质量评估脚本（20 个查询 + 预期召回标注）

---

### Phase 2：三 Agent 开发 + LangGraph 编排 ← 最核心

#### 2.1 分诊 Agent
- [ ] 2.1.1 Triage system prompt（含 2-3 个 few-shot DPDK 崩溃场景）
- [ ] 2.1.2 Triage 工具：pattern_match_result / similar_case_search / module_identify
- [ ] 2.1.3 Triage Agent 节点（LLM + structured output → TriageResult）
- [ ] 2.1.4 Triage 单元测试（3-5 个 mock core summary）

#### 2.2 诊断 Agent ReAct ← 最难
- [ ] 2.2.1 Go GDB 工具 LangChain BaseTool 封装（8 个，各含 schema + 错误处理）
- [ ] 2.2.2 RAG 检索工具 LangChain BaseTool 封装（4 个）
- [ ] 2.2.3 Diagnostic system prompt（假设驱动 + ReAct 方法 + DPDK 知识注入 + 反幻觉约束）
- [ ] 2.2.4 `create_react_agent` 构建诊断子图
- [ ] 2.2.5 假设管理逻辑（hypotheses + evidence 结构体的更新函数）
- [ ] 2.2.6 终止条件 Router（置信度 > 0.85 / 最大 10 轮 / 全部排除）
- [ ] 2.2.7 工具调用历史去重逻辑（防止 Agent 在循环里空转）
- [ ] 2.2.8 Diagnostic Agent 单元测试（mock 工具返回，验证假设更新逻辑）

#### 2.3 验证 Agent
- [ ] 2.3.1 Verifier system prompt（5 维度验证清单 + 裁决规则）
- [ ] 2.3.2 验证节点实现（调 LLM → VerifierVerdict → 判断打回/通过）
- [ ] 2.3.3 报告生成节点（Markdown 结构化报告：根因/证据链/修复建议/关联 bug）
- [ ] 2.3.4 Verifier 单元测试（正确结论应通过，有漏洞结论应指出问题）

#### 2.4 LangGraph 编排
- [ ] 2.4.1 StateGraph 主图：triage → diagnostic ⇄ verifier → report → publish
- [ ] 2.4.2 条件边：验证通过 → report / 打回 → diagnostic / 超过 2 次 → report
- [ ] 2.4.3 错误处理：LLM 重试、JSON parse fallback、工具超时兜底
- [ ] 2.4.4 FastAPI 集成：`POST /analysis` 触发 + `GET /analysis/{id}` 查询
- [ ] 2.4.5 端到端集成测试：mock core → 三 Agent 完整链路 → 报告

---

### Phase 3：Go 侧工具引擎 + 端到端联通

> Go 侧详细规划另开文档，这里只列对接项。

- [ ] 3.1 Go 项目初始化（go mod + 目录结构 + viper）
- [ ] 3.2 GDB MI 客户端封装（启动、命令发送、结果解析、超时+重试）
- [ ] 3.3 8 个工具逐个实现 + 测试
- [ ] 3.4 ToolRegistry + 白名单 + 安全沙箱
- [ ] 3.5 NATS 工具服务（订阅 tool.call，回复 tool.reply）
- [ ] 3.6 Python↔Go 消息格式联调（逐字段对齐）
- [ ] 3.7 端到端测试：Go 发事件 → Python 分析 → NATS 调工具 → Go 回包 → 结果回写
- [ ] 3.8 异常场景测试：Go 宕机、NATS 断开、GDB 超时、core 文件损坏

---

### Phase 4：质量优化

- [ ] 4.1 混合检索（稠密 + BM25 + RRF 融合，替换纯稠密）
- [ ] 4.2 BGE-Reranker-v2 重排序集成
- [ ] 4.3 三 Agent prompt 迭代优化（基于 Phase 3 端到端结果）
- [ ] 4.4 Few-shot 示例补充（每种常见 DPDK crash 类型 1-2 个示例）
- [ ] 4.5 L0 栈帧指纹缓存（hit/miss 统计 + TTL）
- [ ] 4.6 RAG 检索并行化（4 路并行 → 合并）
- [ ] 4.7 诊断 Agent 工具调用合并（同时请求多个独立工具）
- [ ] 4.8 L1 故障模式规则补充至 15-20 条
- [ ] 4.9 黄金测试集构建（20+ 已知根因案例，标注正确根因和关键证据）
- [ ] 4.10 评估脚本（Top-1/3 准确率、平均步数、平均耗时、检索 Recall）
- [ ] 4.11 准确率回归检测（改 prompt→跑测试集→对比报告）

---

### Phase 5：收尾打磨

- [ ] 5.1 OpenAPI 文档（补充 description + example）
- [ ] 5.2 Docker Compose 生产配置（含所有服务）
- [ ] 5.3 部署文档（README 完善，环境变量说明）
- [ ] 5.4 Demo 脚本（一键启动→发 mock core→展示完整推理→输出报告）
- [ ] 5.5 演示素材（2-3 个 DPDK 典型崩溃的完整 case）
- [ ] 5.6 LangGraph 图导出（Mermaid PNG）
- [ ] 5.7 架构图美化（draw.io 或 Excalidraw）
- [ ] 5.8 面试复习材料整理

---

## 三、Go 侧规划

> 后续单独开 `docs/Go侧设计.md` 详细展开，内容包括：
> - 目录结构 + 模块设计
> - GDB MI 通信协议细节
> - 工具执行引擎实现
> - L0/L1 规则引擎实现
> - 会话池 & 并发控制
> - NATS 集成
> - Level 3 ELF/DWARF 解析方案

---

## 四、持续更新

每个 Phase 结束时更新：
- 实际耗时 vs 预估耗时
- 新发现的难点 & 解决方案
- 新增的文档缺失项
