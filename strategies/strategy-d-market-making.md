# 策略D：做市策略（Market Making / Liquidity Provision）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 核心原理详解

做市者同时在orderbook的bid和ask两侧挂单，从spread（买卖价差）中获利。在Polymarket上，额外的收入来源是**流动性奖励（Maker Rewards）**——平台向保持tight spread的限价单提供激励。

做市的核心风险是**库存风险（Inventory Risk）**：如果持有大量某一方向的token，该方向的价格剧烈变动会导致亏损。低波动率市场的做市风险更低。

### 收益结构

Spread捕获 + Maker Rewards + 持仓奖励（4%年化，eligible市场）

### 经验法则

交易量的约0.2%转化为利润。$1M月交易量 ≈ $2,000利润/市场。

---

## 项目8: Polymarket/poly-market-maker （官方）

- **GitHub**: https://github.com/Polymarket/poly-market-maker
- **语言**: Python
- **状态**: 官方维护，生产级

### 实现细节

#### 两种策略

**Bands策略**:
- 在中间价附近定义多个价格"带"
- 每个band有特定的订单大小
- 当价格变动超出band范围时，取消旧订单并在新band位置放置新订单
- 配置文件: `config/bands_config.json`

**AMM策略**:
- 类似于自动做市商的定价曲线
- 根据当前inventory和mid price计算最优报价
- 更适合高波动市场

#### 关键环境变量

- `CONDITION_ID`: 目标市场的condition ID（hex格式）
- `STRATEGY`: "Bands" 或 "AMM"
- `CONFIG`: 策略配置文件路径

### 如何复用

- 这是理解Polymarket做市的**必读代码**
- Docker一键部署: `docker compose up`
- 本地运行: `./run-local.sh`
- 修改 `config/` 下的策略参数来适配不同市场特征
- 从提交历史可学到实战优化经验（gas修复、多bot部署、体育配置等）

---

## 项目9: warproxxx/poly-maker （社区最佳实践）

- **GitHub**: https://github.com/warproxxx/poly-maker
- **配套数据**: https://github.com/warproxxx/poly_data
- **语言**: Python
- **特点**: Google Sheets集成、真实经验记录

### 深度实现分析

#### 完整工作流

**Phase 1 - 市场发现 (update_markets.py)**:
- 从Polymarket API获取所有活跃市场
- 计算每个市场的波动率（3h/24h/7d/30d时间框架）
- 计算奖励评分：越靠近mid price的订单获得越高奖励
- 综合评分排名，结果写入Google Sheets的"Volatility Markets"表

**Phase 2 - 市场选择 (Google Sheets)**:
- 人工从排名列表中选择市场到"Selected Markets"表
- 配置超参数: spread width、order size、stop-loss level等
- **非全自动**: 市场选择这一步保留人工判断，是关键设计决策

**Phase 3 - 交易执行 (main.py)**:
- WebSocket订阅选中市场的orderbook数据流和用户事件流
- `perform_trade()` 函数: 读取当前状态 → `get_order_prices()` 计算最优价格 → `get_buy_sell_amount()` 决定订单大小 → `PolymarketClient.create_order()` 下单
- 每个市场独立锁（market_locks）防止竞态
- 后台线程周期性同步仓位和订单状态

**Phase 4 - 仓位管理**:
- `poly_merger` 模块: 当同时持有YES和NO token时，合并为USDC，降低gas和提高资本效率
- 自动止损/止盈
- 仓位信息同步回Google Sheets

### 实战经验总结（来自多个使用者博客）

1. **选择低波动市场**: 3小时波动率<3%的市场最安全
2. **方向性风险是真正的杀手**: 单次30-40%的价格变动可以抹去数周的spread收益
3. **手动先行**: 先手动做市理解mechanics，再自动化
4. **收益预期**: $10K本金初期$200/天，优化后可到$700-800/天
5. **竞争恶化**: 作者明确表示"在当前市场环境下bot不盈利"

### 如何复用

1. 克隆poly-maker和poly_data两个仓库
2. 先用poly_data建立数据管线，获取历史数据进行回测
3. 创建Google Sheets并配置Google API credentials
4. 运行update_markets.py建立市场排名
5. 手动选择2-3个低波动市场开始
6. 小资金（$100-500）测试，观察P&L曲线
7. poly_merger模块可独立使用，对任何做市策略都有价值
