# 策略H：信息时序套利（Information Order Arbitrage）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 新发现的重要策略类型

---

## 电竞解析（Esports Parsing）

这是2025年底报告的**最高ROI策略**，利润超$208K+。

### 原理

电竞赛事（League of Legends, Dota 2等）的官方Game API提供实时游戏事件（击杀、推塔），比Twitch/YouTube直播**快30-40秒**。Bot直接连接官方API，在公众通过视频看到结果之前交易Polymarket上的赛事预测市场。

### 类似逻辑延伸

- **文字实况更新 vs 视频直播**: 文字先行30-40秒
- **官方数据源 vs 社交媒体**: 一手数据总是更快
- **Elon Musk推文市场**: 基于其历史发推频率（约40+/天）进行统计建模

---

## Mempool Frontrunning

## 项目12: Novus-Tech-LLC/Polymarket-Sniper-Bot

- **GitHub**: https://github.com/Novus-Tech-LLC/Polymarket-Sniper-Bot
- **语言**: TypeScript/Node.js
- **策略**: mempool监控 + frontrunning

### 实现细节

- 监控Polygon mempool中发往Polymarket合约的pending transactions
- 检测到目标地址的大额交易（>MIN_TRADE_SIZE_USD）时，以更高gas price提交自己的交易
- 混合检测: mempool监控 + API轮询
- `FRONTRUN_SIZE_MULTIPLIER=0.5`: 以目标交易50%的大小跟进

### 道德与合规注意

虽然Polymarket的orderbook是off-chain匹配的（大部分frontrunning发生在CLOB层而非链上），但mempool monitoring在链上结算层仍有应用场景。
