# 累积知识库（左膀右臂记忆）

> 知识图谱视图 + 本周趋势由模型每日滚动聚合（近 7 天）；每日摘要按日期幂等累积于文末。
> 完整每日报告见 `reports/learnings/YYYY-MM-DD.md`。

## 主题图谱（知识图谱视图）

**节点 ① Agent 记忆与自适应成长**
- 出现天数：2 天（12-10、12-11）
- 趋势：↑ 上升（12-10 定位为"记忆层独立化"，12-11 扩展为"自适应成长 / 自我进化"，语义持续外延）
- 涉及日期：2026-12-10、2026-12-11
- 核心项目：hindsight、hermes-agent
- 关联边：
  - ① —同领域（正交切面）→ ②（hindsight 管"记什么"，context-mode 管"窗口怎么分"）
  - ① —互补→ ⑤（ruflo 编排层 + hindsight 记忆层 = 完整 Agent 运行时）
  - ① —可组合→ ⑦（elasticsearch 作为记忆持久化与召回后端）
  - ① —延续→ hermes-agent 承接 anthropics/skills 的"预装技能→自学习"代际演进

**节点 ② Agent 上下文窗口工程化**
- 出现天数：2 天（12-10、12-11）
- 趋势：→ 稳定（两天均在榜；12-10 强调"token 溢出痛点"，12-11 升级为"上下文预算精细化管控"）
- 涉及日期：2026-12-10、2026-12-11
- 核心项目：context-mode
- 关联边：
  - ② —互补→ ③（worldmonitor 提供 MCP 数据输入，context-mode 管控输出预算）
  - ② —互补→ ⑤（swarm 场景下上下文压力成倍放大，context-mode 为 ruflo 提供隔离插件）
  - ② —可组合→ ⑥（本地 LLM 长上下文同样受益）

**节点 ③ MCP 协议与 Agent 工具层标准化**
- 出现天数：1 天（12-11）
- 趋势：↑ 上升（首次以独立主题出现；定位从"Anthropic 内部协议"跃升为"跨 Agent 生态通用工具接口"）
- 涉及日期：2026-12-11
- 核心项目：worldmonitor（以 MCP server 形式暴露 API）
- 关联边：
  - ③ —同领域→ ④（MCP 是实时数据被 Agent 消费的标准通道）
  - ③ —可组合→ ⑦（elasticsearch 底层检索 + worldmonitor MCP 封装 = 存储→服务→Agent 链路）
  - ③ —互补→ ②（MCP 数据流入后需 context-mode 做窗口预算）

**节点 ④ 实时数据源 × Agent 消费融合**
- 出现天数：1 天（12-11）
- 趋势：↑ 上升（新出现信号；数据层与推理层开始融合）
- 涉及日期：2026-12-11
- 核心项目：worldmonitor、elasticsearch
- 关联边：
  - ④ —同领域→ ③（MCP 是融合的技术载体）
  - ④ —可组合→ ⑦（elasticsearch 提供全文检索与聚合引擎）
  - ④ —互补→ ②（大量实时数据涌入需上下文隔离）

**节点 ⑤ 多智能体编排与群体协作**
- 出现天数：1 天（12-10）
- 趋势：→ 稳定（方向明确但窗口内仅 1 天，热度未进一步扩散）
- 涉及日期：2026-12-10
- 核心项目：ruflo
- 关联边：
  - ⑤ —互补→ ①（编排层 + 记忆层）
  - ⑤ —互补→ ②（swarm 上下文治理）
  -

---

## 每日摘要

### 2026-07-25
- 1. **AI/LLM/Agent 领域持续升温**：多个项目聚焦于 AI 能力的扩展与应用，如技能自动化、实时情报分析等。
- 🔗 详情：reports/learnings/2026-07-25.md

### 2026-07-26
- 1. **AI/LLM/Agent 领域持续升温**：多个项目聚焦于 AI 能力的扩展与应用，如技能自动化、实时情报分析等。
- 🔗 详情：reports/learnings/2026-07-26.md

### 2026-07-27
- 1. **AI/LLM/Agent 领域持续升温**：项目聚焦于 AI 设计语言优化与金融市场的语言模型开发。
- 🔗 详情：reports/learnings/2026-07-27.md

### 2026-07-28
- 1. **图形界面库的持续优化**：Dear ImGui 提供轻量级、依赖性极低的 GUI 解决方案，适合 C++ 开发者快速构建用户界面。
- 🔗 详情：reports/learnings/2026-07-28.md

### 2026-07-29
- - **AI/LLM/Agent 领域持续升温**：ECC 和 airi 等项目展示了 AI 代理在性能优化和自托管场景中的应用潜力。
- 🔗 详情：reports/learnings/2026-07-29.md

### 2026-07-30
- - **AI/LLM/Agent 领域**：聚焦于技能框架、性能优化及自托管场景的 AI 代理开发。
- 🔗 详情：reports/learnings/2026-07-30.md

### 2026-07-31
- - **AI/LLM/Agent 领域**：聚焦于性能优化、安全机制及跨平台能力的 AI 代理系统开发。
- 🔗 详情：reports/learnings/2026-07-31.md

### 2026-08-05
- 
- 🔗 详情：reports/learnings/2026-08-05.md

### 2026-08-06
- AI/LLM/Agent 领域：多个项目聚焦于构建具备自主技能的 AI 系统与软件开发方法论。
- 🔗 详情：reports/learnings/2026-08-06.md

### 2026-08-07
- 
- 🔗 详情：reports/learnings/2026-08-07.md

### 2026-08-08
- 
- 🔗 详情：reports/learnings/2026-08-08.md

### 2026-08-09
- 
- 🔗 详情：reports/learnings/2026-08-09.md

### 2026-08-10
- 
- 🔗 详情：reports/learnings/2026-08-10.md

### 2026-08-11
- 
- 🔗 详情：reports/learnings/2026-08-11.md

### 2026-08-12
- 
- 🔗 详情：reports/learnings/2026-08-12.md

### 2026-08-13
- 
- 🔗 详情：reports/learnings/2026-08-13.md

### 2026-08-14
- 
- 🔗 详情：reports/learnings/2026-08-14.md

### 2026-08-15
- 
- 🔗 详情：reports/learnings/2026-08-15.md

### 2026-08-16
- 
- 🔗 详情：reports/learnings/2026-08-16.md

### 2026-08-17
- 
- 🔗 详情：reports/learnings/2026-08-17.md

### 2026-08-18
- 
- 🔗 详情：reports/learnings/2026-08-18.md

### 2026-08-19
- 
- 🔗 详情：reports/learnings/2026-08-19.md

### 2026-08-20
- 
- 🔗 详情：reports/learnings/2026-08-20.md

### 2026-08-21
- 
- 🔗 详情：reports/learnings/2026-08-21.md

### 2026-08-22
- 
- 🔗 详情：reports/learnings/2026-08-22.md

### 2026-08-23
- 
- 🔗 详情：reports/learnings/2026-08-23.md

### 2026-08-24
- 
- 🔗 详情：reports/learnings/2026-08-24.md

### 2026-08-25
- 
- 🔗 详情：reports/learnings/2026-08-25.md

### 2026-08-26
- 
- 🔗 详情：reports/learnings/2026-08-26.md

### 2026-08-27
- 
- 🔗 详情：reports/learnings/2026-08-27.md

### 2026-08-28
- 
- 🔗 详情：reports/learnings/2026-08-28.md

### 2026-08-29
- 
- 🔗 详情：reports/learnings/2026-08-29.md

### 2026-08-30
- 
- 🔗 详情：reports/learnings/2026-08-30.md

### 2026-08-31
- 
- 🔗 详情：reports/learnings/2026-08-31.md

### 2026-09-01
- 
- 🔗 详情：reports/learnings/2026-09-01.md

### 2026-09-02
- 
- 🔗 详情：reports/learnings/2026-09-02.md

### 2026-09-03
- 
- 🔗 详情：reports/learnings/2026-09-03.md

### 2026-09-04
- 
- 🔗 详情：reports/learnings/2026-09-04.md

### 2026-09-05
- 
- 🔗 详情：reports/learnings/2026-09-05.md

### 2026-09-06
- 
- 🔗 详情：reports/learnings/2026-09-06.md

### 2026-09-08
- 
- 🔗 详情：reports/learnings/2026-09-08.md

### 2026-09-09
- 
- 🔗 详情：reports/learnings/2026-09-09.md

### 2026-09-10
- 
- 🔗 详情：reports/learnings/2026-09-10.md

### 2026-09-11
- 
- 🔗 详情：reports/learnings/2026-09-11.md

### 2026-09-12
- 
- 🔗 详情：reports/learnings/2026-09-12.md

### 2026-09-13
- 
- 🔗 详情：reports/learnings/2026-09-13.md

### 2026-09-14
- 
- 🔗 详情：reports/learnings/2026-09-14.md

### 2026-09-15
- 
- 🔗 详情：reports/learnings/2026-09-15.md

### 2026-09-16
- 
- 🔗 详情：reports/learnings/2026-09-16.md

### 2026-09-17
- 
- 🔗 详情：reports/learnings/2026-09-17.md

### 2026-09-18
- 
- 🔗 详情：reports/learnings/2026-09-18.md

### 2026-09-19
- 
- 🔗 详情：reports/learnings/2026-09-19.md

### 2026-09-20
- 
- 🔗 详情：reports/learnings/2026-09-20.md

### 2026-09-21
- 
- 🔗 详情：reports/learnings/2026-09-21.md

### 2026-09-22
- 
- 🔗 详情：reports/learnings/2026-09-22.md

### 2026-09-23
- 
- 🔗 详情：reports/learnings/2026-09-23.md

### 2026-09-24
- 
- 🔗 详情：reports/learnings/2026-09-24.md

### 2026-09-25
- 
- 🔗 详情：reports/learnings/2026-09-25.md

### 2026-09-26
- 
- 🔗 详情：reports/learnings/2026-09-26.md

### 2026-09-27
- 
- 🔗 详情：reports/learnings/2026-09-27.md

### 2026-09-28
- 
- 🔗 详情：reports/learnings/2026-09-28.md

### 2026-09-29
- 
- 🔗 详情：reports/learnings/2026-09-29.md

### 2026-09-30
- 
- 🔗 详情：reports/learnings/2026-09-30.md

### 2026-10-01
- 
- 🔗 详情：reports/learnings/2026-10-01.md

### 2026-10-02
- 
- 🔗 详情：reports/learnings/2026-10-02.md

### 2026-10-04
- 
- 🔗 详情：reports/learnings/2026-10-04.md

### 2026-10-06
- 
- 🔗 详情：reports/learnings/2026-10-06.md

### 2026-10-08
- 
- 🔗 详情：reports/learnings/2026-10-08.md

### 2026-10-09
- 
- 🔗 详情：reports/learnings/2026-10-09.md

### 2026-10-10
- 
- 🔗 详情：reports/learnings/2026-10-10.md

### 2026-10-11
- 
- 🔗 详情：reports/learnings/2026-10-11.md

### 2026-10-12
- 
- 🔗 详情：reports/learnings/2026-10-12.md

### 2026-10-13
- 
- 🔗 详情：reports/learnings/2026-10-13.md

### 2026-10-14
- 
- 🔗 详情：reports/learnings/2026-10-14.md

### 2026-10-15
- 
- 🔗 详情：reports/learnings/2026-10-15.md

### 2026-10-16
- 
- 🔗 详情：reports/learnings/2026-10-16.md

### 2026-10-17
- 
- 🔗 详情：reports/learnings/2026-10-17.md

### 2026-10-18
- 
- 🔗 详情：reports/learnings/2026-10-18.md

### 2026-10-19
- 
- 🔗 详情：reports/learnings/2026-10-19.md

### 2026-10-20
- 
- 🔗 详情：reports/learnings/2026-10-20.md

### 2026-10-21
- 
- 🔗 详情：reports/learnings/2026-10-21.md

### 2026-10-23
- 
- 🔗 详情：reports/learnings/2026-10-23.md

### 2026-10-24
- 
- 🔗 详情：reports/learnings/2026-10-24.md

### 2026-10-25
- 
- 🔗 详情：reports/learnings/2026-10-25.md

### 2026-10-26
- 
- 🔗 详情：reports/learnings/2026-10-26.md

### 2026-10-27
- 
- 🔗 详情：reports/learnings/2026-10-27.md

### 2026-10-28
- 
- 🔗 详情：reports/learnings/2026-10-28.md

### 2026-10-29
- 
- 🔗 详情：reports/learnings/2026-10-29.md

### 2026-10-30
- 
- 🔗 详情：reports/learnings/2026-10-30.md

### 2026-10-31
- 
- 🔗 详情：reports/learnings/2026-10-31.md

### 2026-11-01
- 
- 🔗 详情：reports/learnings/2026-11-01.md

### 2026-11-02
- 
- 🔗 详情：reports/learnings/2026-11-02.md

### 2026-11-03
- 
- 🔗 详情：reports/learnings/2026-11-03.md

### 2026-11-04
- 
- 🔗 详情：reports/learnings/2026-11-04.md

### 2026-11-05
- 
- 🔗 详情：reports/learnings/2026-11-05.md

### 2026-11-06
- 
- 🔗 详情：reports/learnings/2026-11-06.md

### 2026-12-10
- 
- 🔗 详情：reports/learnings/2026-12-10.md

### 2026-12-11
- 
- 🔗 详情：reports/learnings/2026-12-11.md

