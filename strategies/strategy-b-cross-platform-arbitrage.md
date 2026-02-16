# 策略B：跨平台套利（Cross-Platform Arbitrage）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 核心原理详解

同一事件在不同平台（Polymarket vs Kalshi）上的定价可能不同。原因包括：不同用户群体（crypto原生 vs 美国受监管市场）、不同费率结构（Polymarket 0%交易费+2%结算费 vs Kalshi最高3%taker fee）、信息传播速度差异。

### 核心公式

如果 Polymarket_YES_price + Kalshi_NO_price < $1.00（扣除双平台费用后），则买入Polymarket的YES和Kalshi的NO，无论哪个平台结算为真，组合仓位都保证盈利。

### 关键风险

- **结算规则差异**: 两个平台对同一事件的结算条款可能微妙不同
- **Oracle风险**: Polymarket使用UMA Optimistic Oracle（2025年3月发生过$7M市场操控事件），Kalshi使用CFTC监管的结算机制
- **资金锁定**: 需在两个平台分别存入资金，资本效率低
- **腿风险（Leg Risk）**: 一条腿可能成功而另一条失败

---

## 项目3: taetaehoho/poly-kalshi-arb ⭐推荐重点研究

- **GitHub**: https://github.com/taetaehoho/poly-kalshi-arb
- **语言**: Rust 99.2%
- **Stars**: 15
- **架构**: 高性能WebSocket驱动

### 深度实现分析

#### 市场发现层 (discovery.rs)

- 自动匹配Kalshi和Polymarket上对应的市场
- 使用预置的队名缓存（kalshi_team_cache.json）处理体育市场（EPL、NBA等）
- 支持FORCE_DISCOVERY=1强制重新获取市场映射

#### 数据层 (kalshi.rs, polymarket.rs)

- Kalshi: REST API获取市场列表 + WebSocket订阅实时orderbook
- Polymarket: WebSocket订阅CLOB orderbook
- Lock-free orderbook cache：无锁设计保证读取性能
- SIMD arb detection：使用SIMD指令加速套利检测计算

#### 执行层 (execution.rs)

- **并发双腿执行**: 两条腿同时提交，不是顺序执行
- **In-flight deduplication**: 防止同一机会被重复执行
- Polymarket通过 `polymarket_clob.rs` 执行，Kalshi通过REST API执行

#### 风险控制 (circuit_breaker.rs)

- `CB_MAX_POSITION_PER_MARKET=100`: 单市场最大合约数
- `CB_MAX_TOTAL_POSITION=500`: 总合约上限
- `CB_MAX_DAILY_LOSS=5000`: 日亏损上限（美分）
- `CB_MAX_CONSECUTIVE_ERRORS=5`: 连续错误后自动暂停
- `CB_COOLDOWN_SECS=60`: 熔断冷却期

#### 四种套利类型

| 类型 | 买入 | 卖出 |
|------|------|------|
| poly_yes_kalshi_no | Polymarket YES | Kalshi NO |
| kalshi_yes_poly_no | Kalshi YES | Polymarket NO |
| poly_same_market | Polymarket YES + NO | （稀有） |
| kalshi_same_market | Kalshi YES + NO | （稀有） |

#### 费用处理

- Kalshi费用: `ceil(0.07 × contracts × price × (1-price))` — 内置于套利检测逻辑
- Polymarket: 0交易费（结算费2%另计）

### 如何复用

1. `cargo build --release` 编译
2. 配置Kalshi API key + PEM私钥 和 Polymarket钱包私钥
3. 先用 `DRY_RUN=1` 纸上交易观察信号质量
4. 用 `TEST_ARB=1` 注入模拟套利机会测试执行路径
5. 可修改 `config.rs` 中的league配置和阈值参数
6. 添加新的市场匹配规则只需扩展 `discovery.rs` 和 `cache.rs`

### 复用价值

这是目前技术质量最高的跨平台套利开源实现。Rust保证了性能，模块化设计支持扩展。核心价值在于其执行层（并发双腿+去重+熔断器）的工程实现。

---

## 项目4: CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot

- **GitHub**: https://github.com/CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot
- **语言**: Python (FastAPI) + TypeScript (Next.js)
- **聚焦**: BTC 1小时价格市场

### 实现细节

#### 市场匹配逻辑

- 自动匹配Polymarket的BTC 1小时Up/Down市场与Kalshi对应的hourly expiration
- 比较Strike Price：Poly的"Price to Beat"与Kalshi的strike prices
- 匹配规则基于时间窗口（同一小时到期）

#### 套利检测算法

```
如果 Poly_Strike > Kalshi_Strike:
    检查 Poly_Down_price + Kalshi_Yes_price < $1.00
如果 Poly_Strike < Kalshi_Strike:
    检查 Poly_Up_price + Kalshi_No_price < $1.00
```

#### 可视化仪表板

- 实时价格更新（WebSocket驱动）
- 最佳机会高亮显示
- 每条策略的成本分解条形图
- 利润/ROI实时计算

### 如何复用

- 后端（FastAPI）可独立运行作为API服务
- 前端仪表板方便人工监控和决策
- 专注于BTC小时市场，参数已调优，可直接在该市场使用
- 要扩展到其他资产（ETH、SOL），需修改market matching逻辑
- 附带详细的Arbitrage Thesis文档，适合学习二元期权套利数学

---

## 项目5: ImMike/polymarket-arbitrage

- **GitHub**: https://github.com/ImMike/polymarket-arbitrage
- **语言**: Python
- **市场覆盖**: 10,000+

### 实现细节

#### 三种策略并行运行

**策略1 - Cross-Platform Arb**:
- `cross_platform_arb.py` 负责跨平台检测
- 使用文本相似度匹配（Market Matching AI）自动发现Polymarket和Kalshi上的对应市场
- 计算包含双平台费用的真实edge

**策略2 - Bundle Arb**:
- `arb_engine.py` 检测单平台内YES+NO价格偏差
- 扫描所有活跃市场，当 |1.0 - (YES+NO)| > min_edge 时触发

**策略3 - Market Making**:
- 在两侧放置竞争性bid/ask订单
- 从spread中获利
- 需要持续的库存管理（inventory skew monitoring）

#### 风险管理系统

- `risk_manager.py`: 仓位限制、亏损限制、kill switch紧急停止
- config.yaml中配置: `max_position_per_market: 15`, `max_global_exposure: 50`, `max_daily_loss: 10`
- 支持 `dry_run` 和 `simulation` 模式

#### 数据双模式

- real: 真实市场数据
- simulation: 模拟数据用于测试

### 如何复用

- 最完整的"一站式"套利框架，三种策略可独立开启/关闭
- `config.yaml` 一个文件控制所有参数
- `run_with_dashboard.py` 启动bot+Web仪表板（localhost:8000）
- 适合作为自定义策略的骨架——保留其数据层和风险层，替换策略逻辑
- 测试覆盖: `pytest tests/ -v`
