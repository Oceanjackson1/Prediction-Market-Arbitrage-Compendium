# 策略C：延迟套利 / 时间套利（Latency / Temporal Arbitrage）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 核心原理详解

这是2025-2026年Polymarket上**最赚钱**的策略类型。其核心在于：当Binance/Coinbase等高流动性交易所上BTC价格已经确认了方向性运动（例如>0.3%涨幅），Polymarket的15分钟Up/Down市场价格需要2-15秒才能更新。在这个窗口内，买入在旧价格（约50/50）标注的合约，而真实概率已经约85%+。

据报道，一个bot在1个月内将$313变成$414,000，98%胜率，每次下注$4,000-$5,000，专门交易BTC/ETH/SOL 15分钟市场。

### ⚠️ 重要更新

Polymarket已于近期引入**动态taker费用**，专门针对15分钟crypto市场。当odds在50%附近时，taker费用高达约3.15%，足以使大多数延迟套利策略在规模上不再盈利。费用全部返还给流动性提供者。

---

## 项目6: lingreerjr-eng/latency-bot

- **GitHub**: https://github.com/lingreerjr-eng/latency-bot
- **语言**: Python
- **聚焦**: BTC 15分钟Up/Down市场

### 实现细节

#### 核心架构（6个模块）

- `binance_monitor.py`: 通过WebSocket实时监控BTC价格
- `polymarket_client.py`: Polymarket API集成
- `edge_calculator.py`: Edge和概率计算
- `risk_manager.py`: 风险管理和仓位sizing
- `trade_executor.py`: 交易执行（纸上/实盘）
- `performance_tracker.py`: 统计和日志

#### 策略逻辑

```
1. 通过Binance WebSocket获取BTC实时价格
2. 当BTC在Binance上移动 > 0.3%时触发信号
3. 检查Polymarket的Up/Down赔率是否还在旧价格（~50/50）
4. 计算Edge = (Win_Prob × Profit_if_Win) - (Loss_Prob × Loss_if_Lose)
   示例: Win_Prob=73%, Odds=50¢ → Edge = (0.73×0.50)-(0.27×0.50) = 23%
5. 如果Edge > 阈值，在Polymarket买入对应方向
6. 等待15分钟结算
```

#### 纸上交易日志示例

```
📝 PAPER TRADE #1 Direction: UP
   Entry Odds: 0.520  Position Size: $10.00
   Estimated Win Prob: 73.2%  Edge: 18.5%
✅ WIN #1 | Profit: $4.80
📊 Stats: 1W-0L (100.0%) | P&L: $4.80
```

### 如何复用

- 最清晰的延迟套利参考实现，代码结构简单可读
- 直接修改 `binance_monitor.py` 中的价格变动阈值来调整灵敏度
- 可扩展到ETH/SOL——修改 `config.py` 中的交易对和market ID
- **关键**: 需要极低延迟的VPS（建议<5ms到Polymarket服务器）
- **注意动态taker费用**: 15分钟市场现在有最高3.15%的taker fee，需要重新计算盈利阈值

---

## 项目7: Trust412/Polymarket-spike-bot-v1

- **GitHub**: https://github.com/Trust412/Polymarket-spike-bot-v1
- **语言**: Python + Web3
- **特点**: 多线程、自动仓位管理

### 实现细节（深入参数）

#### 关键配置参数

| 参数 | 默认值 | 含义 |
|------|--------|------|
| spike_threshold | 0.02 | 价格变动2%触发信号 |
| pct_profit | 0.03 | 3%止盈 |
| pct_loss | -0.025 | -2.5%止损 |
| cash_profit | 1.0 | $1绝对止盈 |
| cash_loss | -0.75 | -$0.75绝对止损 |
| holding_time_limit | 3600 | 最大持仓1小时 |
| cooldown_period | 10 | 10秒冷却防止过度交易 |
| max_concurrent_trades | 3 | 最多3笔并发 |
| min_liquidity_requirement | 10.0 | 最小流动性要求 |
| price_history_size | 100 | 价格历史缓冲区 |

#### 执行流程

1. 维护100个数据点的价格历史滚动窗口
2. 检测spike: 最新价格 vs 历史均值偏差 > spike_threshold
3. 多线程并行处理多个市场
4. 通过Web3直接在Polygon上执行
5. 自动止盈/止损/超时平仓

### 如何复用

- 参数配置全部在.env文件中，调整方便
- 多线程设计适合监控多个market
- 可修改spike detection逻辑——当前是简单阈值，可改为统计模型（z-score、Bollinger等）
- 需要配合良好的RPC端点（推荐Alchemy/Quicknode的premium tier）
