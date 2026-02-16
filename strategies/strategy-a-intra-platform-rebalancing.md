# 策略A：单平台价格偏差套利（Intra-Platform Rebalancing）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 核心原理详解

Polymarket上每个market由互斥且穷尽的条件集组成，理论上所有条件价格之和应等于$1.00。偏差产生的原因包括：零售交易者情绪驱动的买卖导致价格偏离、新市场启动时流动性不足、以及信息不对称下的延迟反应。

套利需要超过平台费用门槛才有利可图。Polymarket对盈利仓位收取2%费用，加上Polygon网络的gas成本，实际有效的spread通常需要超过2.5%-3%。

### 操作步骤（以二元市场为例）

1. 监控YES + NO的bid price总和
2. 若总和 < $0.97（扣除2%费用+gas后仍有利润）：同时买入YES和NO
3. 等待market结算，必有一侧支付$1.00
4. 净利润 = $1.00 - 买入总成本 - 2%结算费 - gas

### 多条件市场操作（NegRisk市场）

1. 监控所有outcome的YES价格总和
2. 若总和 < $0.97：买入所有outcome的YES token
3. 结算时恰好一个为真，支付$1.00

---

## 项目1: runesatsdev/polymarket-arbitrage-bot

- **GitHub**: https://github.com/runesatsdev/polymarket-arbitrage-bot
- **语言**: Python
- **API**: Polymarket公共API（无需认证）

### 实现细节

- 核心文件 `prediction_market_arbitrage.py`，单文件实现
- 扫描逻辑：每60秒（可配置）从Polymarket Gamma API获取top N个市场（默认50，最多100）
- 检测两种机会：single_condition（YES+NO<$1）和 negrisk（多条件总和<$1）
- 最低利润阈值 `MIN_PROFIT_THRESHOLD = 0.02`（2¢，用于覆盖gas）
- 鲸鱼追踪：监测>$5000的交易，计算买卖方向的flow imbalance
- **不自动执行交易**，仅发出信号

### 如何复用

- 直接clone运行即可获得市场扫描能力，无需API key
- 可修改扫描间隔和市场数量来调整灵敏度
- 作为信号源接入自己的执行层——添加一个execution模块调用py-clob-client下单
- 鲸鱼追踪数据可作为第二信号维度辅助判断

### 局限

扫描频率受API限速（约60次/分钟），纯REST轮询方式延迟较高（秒级），大量高频bot已在争夺这些机会。

---

## 项目2: 0xalberto/polymarket-arbitrage-bot

- **GitHub**: https://github.com/0xalberto/polymarket-arbitrage-bot
- **语言**: 未明确（推测Python）
- **聚焦**: BTC 15分钟市场

### 实现细节（来自开发者自述）

- 2025年12月10日开始开发，10天完成beta版
- 用历史价格数据多次模拟，获得平均$25/小时的回测结果
- 首次实盘（仅BTC市场，$200本金）：1天盈利$764
- 扩展到BTC+ETH+SOL+XRP后亏损，回退到仅BTC后恢复盈利

### 关键教训

- 策略的**市场特异性**极强——BTC 15min市场的微观结构（流动性、参与者行为）与其他市场差异大
- 多市场并行运行时参数需要独立优化
- 作者从$200到$764的增长看似惊人，但策略可扩展性未验证
