# 策略I：统一API基础设施层

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 项目13: guzus/dr-manhattan （Python版 "预测市场的CCXT"）

- **GitHub**: https://github.com/guzus/dr-manhattan
- **Stars**: 活跃维护
- **支持平台**: Polymarket, Kalshi, Limitless, Opinion, PredictFun

### 深度实现

#### 统一接口设计

```python
import dr_manhattan

# 所有平台使用相同接口
polymarket = dr_manhattan.Polymarket({'private_key': '...'})
kalshi = dr_manhattan.Kalshi({'api_key': '...'})

# 统一方法
markets = polymarket.fetch_markets()
orderbook = polymarket.fetch_orderbook(market_id)
order = polymarket.create_order(...)
```

#### 模块结构

```
dr_manhattan/
├── base/
│   ├── exchange.py       # 抽象基类
│   ├── strategy.py       # 策略基类
│   ├── order_tracker.py  # 订单事件追踪
│   └── websocket.py      # WebSocket基类
├── exchanges/
│   ├── polymarket/       # 完整实现
│   │   ├── polymarket_clob.py   # CLOB API
│   │   ├── polymarket_gamma.py  # Gamma API
│   │   ├── polymarket_ctf.py    # CTF (split/merge/redeem)
│   │   ├── polymarket_ws.py     # WebSocket
│   │   └── polymarket_builder.py# Builder模式
│   ├── kalshi/
│   ├── limitless/
│   └── opinion/
```

#### MCP Server集成

可与Claude Code/Claude Desktop直接集成

#### 内置示例

`spread_strategy.py` — 在指定市场执行spread策略

### Rust版本

- **GitHub**: https://github.com/gtg7784/dr-manhattan-rust
- 类型安全、async-first、编译时检查
- 支持WebSocket orderbook streaming
- 内置rate limiter

### 如何复用（构建跨平台套利的推荐路径）

1. 安装dr-manhattan作为依赖
2. 创建两个exchange实例（如Polymarket + Kalshi）
3. 用fetch_markets()获取两边的市场列表
4. 用文本匹配找到对应市场对
5. 订阅两个exchange的WebSocket获取实时orderbook
6. 在策略类中实现套利检测逻辑
7. 通过统一的create_order()接口在两个平台同时下单

---

## 项目14: pmxt-dev/pmxt

- **GitHub**: https://github.com/pmxt-dev/pmxt
- **特点**: Python + TypeScript双语言支持

### 使用示例

```python
import pmxt
api = pmxt.Exchange()
events = api.fetch_events(query='Fed Chair?')
market = events[0].markets[0]
orderbook = api.fetch_orderbook(market.id)
```

### 概念模型

层次结构: Event → Market → Outcome，清晰映射预测市场的概念模型。
