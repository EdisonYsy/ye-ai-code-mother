# LangChain4j 智能问数助手 · 系统架构图（分模块 / 非线性）

本文档描述 **智能问数助手** 的架构：以 **Agent 中枢调度** 连接 **Advisor**、**Tool**、**RAG** 三大能力柱；问数**业务处理逻辑**显式落在 **Tool 与编排** 中，而不是一条线性的「聊天→回答」。

**汇报用配图（与最新 Mermaid 一致、连线更「清爽」）**：

- `docs/智能问数助手-architecture-pretty.png`（导出图，左右夹 Agent，下方 RAG/数据，**输出单链** `Agent → LLM → 回答`）
- 可编辑源：`docs/智能问数助手-architecture-pretty.mmd`；浏览器里打开 `docs/智能问数助手-architecture-pretty.html` 可预览并可打印为 PDF。

> 更早期的通用 Agent 图：`docs/ai-agent-langchain4j-architecture.png`（可选保留）。

> Mermaid 可在 VS Code、GitHub、[Mermaid Live](https://mermaid.live) 中渲染。

---

## 0. 智能问数助手：你的核心处理逻辑（业务口径）

1. **任务入口**：用「参与的任务名/活动」定位 **线上正在跑的策略/活动配置**（策略 id、是否生效等）。
2. **任务元数据**：在业务库/元数据表中，解析该任务绑定的 **考核指标列表**、与任务强相关的表结构说明。
3. **指标落点**：在列表中 **锁定用户要查的考核指标**（或 Metric ID / 内部名称）。
4. **口径与条件**：从元数据/文档取 **指标口径、可筛选维度、默认筛选条件、异常判定规则**（供生成 SQL 与解释结论用）。
5. **数仓取数（如 Hive2CK）**：在 **ClickHouse（或经 Hive→CK 链路）** 上，用 **可审计的提示模板/工具**，按「无筛 / 一维筛 / 多维筛」递增能力查 **某主播/公会 ID 在该指标上** 的统计值、明细与对比。

> 第 1～4 步以 **元数据 + 策略 Tool + RAG(口径/SOP)** 为主；第 5 步以 **数仓查询 Tool** 为主，**LLM** 负责解析意图、选工具参数、用自然语言解释结果。

---

## 1. 总览图：中枢 + 三柱 + 问数逻辑（Mermaid 主图）

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px'}}}%%
flowchart TB
  subgraph L0[" "]
    direction LR
    U1[/"运营/业务：自然语言或结构化提问<br/>如：某主播在某某任务下某指标异常，请核实"/]
  end
  API["接口层：鉴权 · 限流 · 会话/审计 ID · 问题 JSON 化"]
  L0 --> API

  ORCH(("<b>Agent 调度引擎</b><br/>LangGraph4j / LangChain4j<br/>多轮状态 · 工具调用 · 可重试"))
  API --> ORCH
  LLM[/"LLM<br/>意图解析 · 选工具与参数 · 结论文本"/]
  ORCH <--> LLM

  subgraph P_ADV["<b>模块 · Advisor</b>"]
    direction TB
    AD_PRE["<b>前置</b>：指代消解（任务名/主播ID）· 缺槽追问 · Prompt 自适配"]
    AD_POST["<b>后置</b>：结论结构化 · 异常说明/口径引用 · 敏感输出约束"]
  end

  subgraph P_TOOL["<b>模块 · Tool（承载问数 ①～⑤ 主链路）"]
    direction TB
    S1["<b>① 策略/活动 Tool</b><br/>任务名 → 线上策略与配置"]
    S2["<b>② 任务元数据 Tool</b><br/>任务 → 考核指标集、与任务相关的表级说明"]
    S3["<b>③ 指标解析 Tool</b><br/>锁定 Metric / 业务含义"]
    S4["<b>④ 口径与筛选 Tool</b><br/>指标口径、维度、可筛条件、默认规则"]
    S5["<b>⑤ 数仓查询 Tool</b><br/>CK/Hive2CK：SQL/DSL 生成与执行，无筛→多维筛"]
    S1 --> S2 --> S3 --> S4 --> S5
  end

  subgraph P_RAG["<b>模块 · RAG</b>"]
    direction TB
    R_VEC["政策/SOP/指标白皮书/FAQ 向量检索"]
    R_FUSE["与当前问题、已解析槽位 融合，少幻觉"]
  end

  ORCH <--> P_ADV
  ORCH <--> P_TOOL
  ORCH <--> P_RAG
  R_FUSE -->|上下文注入| LLM

  subgraph DS["数据依赖"]
    direction LR
    STRAT[(策略/活动配置库)]
    META[(任务-指标-口径元数据 MySQL 等)]
    CH[(ClickHouse / Hive2CK 明细与汇总)]
    VDB[(向量库 + 离线图文档)]
  end

  S1 --> STRAT
  S2 & S3 & S4 --> META
  S5 --> CH
  R_VEC --> VDB

  classDef acc fill:#FEF3C7,stroke:#D97706,color:#0f172a
  classDef core fill:#FDE68A,stroke:#B45309,stroke-width:2px,color:#0f172a
  classDef adv fill:#DBEAFE,stroke:#2563EB,color:#0f172a
  classDef tool fill:#D1FAE5,stroke:#059669,color:#0f172a
  classDef rag fill:#EDE9FE,stroke:#7C3AED,color:#0f172a
  classDef ds fill:#F1F5F9,stroke:#64748B,color:#0f172a

  class U1,API acc
  class ORCH,LLM core
  class P_ADV,AD_PRE,AD_POST adv
  class P_TOOL,S1,S2,S3,S4,S5 tool
  class P_RAG,R_VEC,R_FUSE rag
  class DS,STRAT,META,CH,VDB ds
```

说明：上图中 ①～⑤ 在 Mermaid 里画为**一列顺序**，是方便阅读「问数全链路」；在真实运行中，这些步骤由 **Agent 与 LLM 按需调用**（可回溯、可跳过、可追问），**不是**僵死的线性瀑布。

---

## 2. 一屏简图（PPT 封面 / 无步骤细节）

```mermaid
flowchart TB
  IN([业务提问：某主播/任务/指标是否异常？]) --> GW[接口 + 鉴权/审计]
  GW --> C((<b>Agent 调度 + LLM</b>))
  C --- ADV[Advisor：槽位/追问/结论文风与合规]
  C --- TOL[Tool：策略→元数据→口径→<b>CK 问数</b>]
  C --- RAG[RAG：口径与 SOP 知识增强]
  TOL --- DB[(策略库 / 元数据 / CH)]
  RAG --- VK[(向量 + 文档)]
```

---

## 3. 与之前「零代码站」主图的差异

| 项 | 零代码/通用图 | 智能问数助手本版 |
|----|----------------|------------------|
| Tool 内具体步骤 | 泛化为 MySQL/元数据/CK | **写清 ①～⑤ 任务→策略→指标→口径→数仓** |
| RAG 语料 | 接口文档/开发文档 | 指标定义、SOP、政策 FAQ 等 **问数专用** |
| 汇报主图 | `ai-agent-langchain4j-architecture.png` | `smart-query-assistant-architecture.png` |

---

## 4. 导出 PNG

- 用 [Mermaid Live](https://mermaid.live) 粘贴第 1 或第 2 节代码块导出；或
- 使用 `@mermaid-js/mermaid-cli` 将 `.mmd` 渲染为图片。

```bash
npx -y @mermaid-js/mermaid-cli -i your.mmd -o out.png
```
