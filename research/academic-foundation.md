# 学术研究基础：IMDEA Networks Institute 论文

> [← 返回主目录](../README.md)

## 论文信息

- **论文**: "Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets" (2025)
- **链接**: https://arxiv.org/abs/2508.03474
- **数据**: 8600万笔交易, 17,218个market conditions, 2024.04 - 2025.04

---

## 核心数学框架

### Market Rebalancing Arbitrage（市场再平衡套利）

设市场M有条件集 {C1,...,Cn}，每个条件Ci在时间t的YES价格为 val(Yi,t)。当所有条件的YES价格总和偏离$1.00时，Long Arbitrage（总和<$1.00时买入全部）或 Short Arbitrage（总和>$1.00时SPLIT并卖出全部）机会出现。

**单条件特殊情况**：YES($0.55) + NO($0.40) = $0.95 < $1.00，买入两侧，结算时必有一侧支付$1.00，净利润$0.05。

### Combinatorial Arbitrage（组合套利）

设M1和M2为逻辑依赖的市场。例如M1="谁赢得选举"，M2="胜利幅度"。如果M1-S1的YES + M2-S2的YES的总成本 < $1.00，且S1和S2是互补子集（即一个为真必然意味着另一个对应的也为真），则存在套利。

研究使用LLM（Linq-Embed-Mistral）进行文本嵌入生成来检测市场间的语义依赖关系。

---

## 关键发现

- **总利润** ~$39.59M；单条件套利 $10.58M，组合套利更大但频率更低
- **7,051个条件**（41%）曾出现可利用偏差，平均偏差约40%
- **Top 1 套利者**: $2.01M / 4,049笔交易 ≈ $496/笔
- **Top 3**: 10,558笔交易，$4.38M利润
- 政治市场绝对利润最大，体育市场频率最高但单笔较小
- 这是**非原子性套利**：与DeFi的原子交易不同，两条腿可能一条成功一条失败
