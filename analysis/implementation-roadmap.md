# 推荐实施路线图

> [← 返回主目录](../README.md)

---

## Phase 1 — 基础建设（1-2周）

1. **阅读学术论文**: [Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets](https://arxiv.org/abs/2508.03474)
2. **部署数据管线**: `warproxxx/poly_data` — 建立历史和实时数据基础
3. **安装统一API层**: `guzus/dr-manhattan` — 标准化的跨平台接口
4. **运行信号扫描**: `runesatsdev/polymarket-arbitrage-bot` — 观察套利信号频率和市场节奏

---

## Phase 2 — 策略验证（2-4周）

5. **Dry-run测试**: 用 `ImMike/polymarket-arbitrage` 的dry_run模式测试跨平台和bundle套利
6. **研究高性能实现**: `taetaehoho/poly-kalshi-arb` 的Rust实现，理解高性能执行架构
7. **探索LLM对冲**: 尝试 `chainstacklabs/polyclaw` 的LLM对冲发现
8. **小资金做市测试**: $100-500 在1-2个低波动市场测试做市策略

---

## Phase 3 — 专业化（4-8周）

9. **策略聚焦**: 选择1-2个优势策略深入优化
10. **AI模型构建**: 建立自己的AI概率模型（基于 `Polymarket/agents` 框架）
11. **信息优势挖掘**: 寻找特定领域的信息时序优势（如电竞、特定政治领域）
12. **风控系统**: 构建完整的风险管理和监控系统

---

## 关键原则

> 在这个市场中，**0.51%的钱包利润超过$1,000**。竞争极其激烈，策略半衰期很短。**持续创新和快速迭代**是唯一的持久优势。

### 成功要素

- **速度**: 大多数套利机会在秒级别消失
- **独特性**: 公开策略很快被竞争侵蚀
- **风控**: 一次大亏损可以抹去数月利润
- **基础设施**: 低延迟VPS、可靠的RPC端点、稳定的API连接
- **持续学习**: 市场结构在不断变化，策略需要持续适应
