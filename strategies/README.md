# 📋 策略总览

本目录包含 11 类预测市场套利策略的深度分析文档。每个策略文档独立成篇，包含核心原理、开源项目分析和复用指南。

## 策略分类

### 传统套利类
- **[策略A — 单平台价格偏差套利](strategy-a-intra-platform-rebalancing.md)**: 利用同一平台内条件价格总和偏离 $1.00 的机会
- **[策略B — 跨平台套利](strategy-b-cross-platform-arbitrage.md)**: 利用 Polymarket 与 Kalshi 之间的价格差异
- **[策略C — 延迟套利/时间套利](strategy-c-latency-arbitrage.md)**: 利用外部价格源与预测市场之间的信息延迟

### 做市与流动性类
- **[策略D — 做市策略](strategy-d-market-making.md)**: 通过提供流动性从 Spread 中获利

### AI/LLM 驱动类
- **[策略E — LLM驱动的逻辑套利](strategy-e-llm-hedge-discovery.md)**: 使用 LLM 发现市场间的逻辑必然关系
- **[策略F — AI概率模型交易](strategy-f-ai-probability-estimation.md)**: AI 独立估算概率并与市场价格比较

### 特殊策略类
- **[策略G — 高概率"债券"策略](strategy-g-bond-strategy.md)**: 买入 >95% 概率的合约等待结算
- **[策略H — 信息时序套利](strategy-h-information-order-arbitrage.md)**: 利用不同信息源的传播速度差异
- **[策略K — 波动率捕获/Grid Trading](strategy-k-volatility-grid-trading.md)**: 利用双向波动性转化为价差利润

### 基础设施与工具类
- **[策略I — 统一API基础设施](strategy-i-unified-api-infrastructure.md)**: 跨平台统一 API 接口
- **[策略J — 跟单交易](strategy-j-copy-trading.md)**: 追踪优秀交易者的仓位变化

## 可行性矩阵

| 策略 | 理论利润 | 竞争程度 | 技术门槛 | 资金门槛 | 当前可行性 |
|------|----------|----------|----------|----------|------------|
| 单平台再平衡 | 低(1-5%) | 极高 | 低 | 中 | 机会稀少 |
| 跨平台套利 | 中(2-10%) | 高 | 高 | 高 | 仍有机会但窗口缩短 |
| 延迟套利 | 高 | 极高 | 高 | 中 | 因动态费用大幅削弱 |
| 做市 | 中(~0.2%) | 高 | 中 | 高($5K+) | 竞争激烈但仍可行 |
| LLM逻辑套利 | 中-高 | 低 | 高 | 中 | 前沿领域，竞争较少 |
| AI概率模型 | 高 | 中 | 极高 | 中 | 最有长期价值 |
| 高概率债券 | 低(~5%) | 低 | 低 | 高 | 适合新手 |
| 信息时序 | 极高 | 中 | 高 | 中 | 电竞/体育有窗口 |
| 跟单交易 | 不定 | 中 | 低 | 低 | 需谨慎选择对象 |
| 波动率/网格 | 中 | 中 | 中 | 中 | 仅适用震荡市场 |
