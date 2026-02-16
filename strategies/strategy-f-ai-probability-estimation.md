# 策略F：AI概率模型交易（AI Probability Estimation）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 核心原理

使用AI模型独立估算事件概率，当模型估计的概率与市场价格存在显著偏差时交易。这不是传统套利（无风险），而是**统计套利**——依赖模型的准确性。

据报道，一个AI bot在2个月内赚取$2.2M，使用集成概率模型（trained on news和social data）。

---

## 项目11: Polymarket/agents （官方AI Agent框架）

- **GitHub**: https://github.com/Polymarket/agents
- **语言**: Python
- **依赖**: LLM API、Chroma DB、各种新闻API

### 实现细节

#### 模块架构

- `Gamma.py`: 从Polymarket Gamma API获取市场和事件元数据
- `Polymarket.py`: API交互、订单构建和签名、交易执行
- `Chroma.py`: 向量数据库，将新闻和API数据向量化存储
- `Objects.py`: Pydantic数据模型
- `cli.py`: 命令行界面

#### 工作流

```
1. 获取trending/tradable markets
2. 检索相关新闻（NewsAPI等）
3. 向量化存入ChromaDB（本地RAG）
4. 将市场信息+新闻上下文送入LLM
5. LLM输出概率估计
6. 比较估计概率与市场价格
7. 如有显著偏差（+EV），执行交易
8. 使用Kelly Criterion确定仓位大小
```

#### CLI命令示例

```bash
get-all-markets --limit 10 --sort-by volume
get-relevant-news "Bitcoin,crypto"
ask-polymarket-llm "Best crypto markets to trade?"
create-local-markets-rag ./my_rag_db
ask-superforecaster "2024 Election" "Who will win?"
```

### 如何复用

- 作为开发框架而非即用策略
- 可替换LLM（OpenAI/Claude/Gemini）和新闻源
- ChromaDB的RAG模式可大幅提升LLM对特定领域的分析质量
- 核心挑战是LLM概率校准——需要大量回测验证模型准确度

---

## Olas Polystrat Agent（外部项目）

- **来源**: Olas/Valory团队
- **获取**: 通过Olas Pearl marketplace

这是另一类AI agent，之前在Omen预测市场上积累了1300万笔交易。策略不是寻找套利，而是使用多种新闻源和公共数据预测4天内到期的市场结果。报告的胜率在55%-65%之间（取决于类别），体育类约51%（基本等于抛硬币）。
