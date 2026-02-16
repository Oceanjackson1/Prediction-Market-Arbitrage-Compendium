# 🎯 Prediction Market Arbitrage Compendium

> 预测市场套利策略深度调研报告 — 聚焦 Polymarket & Kalshi

[![Research](https://img.shields.io/badge/Research-V2_Iteration-blue)]()
[![Platforms](https://img.shields.io/badge/Platforms-Polymarket_%7C_Kalshi-green)]()
[![Strategies](https://img.shields.io/badge/Strategies-11_Types-orange)]()
[![Projects](https://img.shields.io/badge/Open_Source_Projects-15+-purple)]()

## 📖 概述

本仓库是一份**预测市场套利策略的综合研究报告**，系统性地分析了 Polymarket 和 Kalshi 平台上的 **11 类套利策略** 和 **15+ 个开源项目**。

调研基于 IMDEA Networks Institute 的学术论文（8600万笔交易数据）以及多个实战开源项目的深度代码分析，涵盖从基础价格偏差套利到前沿的 LLM 驱动逻辑套利的完整策略光谱。

### 核心数据

- **$39.59M** — 论文统计的预测市场总套利利润
- **7,051 个条件**（41%）曾出现可利用偏差
- **Top 1 套利者**: $2.01M / 4,049 笔交易 ≈ $496/笔
- **仅 0.51%** 的钱包利润超过 $1,000

---

## 📂 仓库结构

```
├── README.md                          # 本文件 — 总览与导航
├── research/
│   └── academic-foundation.md         # 学术研究基础 (IMDEA论文)
├── strategies/
│   ├── README.md                      # 策略总览
│   ├── strategy-a-intra-platform-rebalancing.md    # 单平台价格偏差套利
│   ├── strategy-b-cross-platform-arbitrage.md      # 跨平台套利
│   ├── strategy-c-latency-arbitrage.md             # 延迟套利/时间套利
│   ├── strategy-d-market-making.md                 # 做市策略
│   ├── strategy-e-llm-hedge-discovery.md           # LLM驱动逻辑套利
│   ├── strategy-f-ai-probability-estimation.md     # AI概率模型交易
│   ├── strategy-g-bond-strategy.md                 # 高概率"债券"策略
│   ├── strategy-h-information-order-arbitrage.md   # 信息时序套利
│   ├── strategy-i-unified-api-infrastructure.md    # 统一API基础设施
│   ├── strategy-j-copy-trading.md                  # 跟单交易
│   └── strategy-k-volatility-grid-trading.md       # 波动率捕获/Grid Trading
├── tools/
│   └── auxiliary-tools.md             # 辅助工具和数据资源
└── analysis/
    ├── risk-assessment.md             # 综合风险评估与可行性矩阵
    └── implementation-roadmap.md      # 推荐实施路线图
```

---

## 🗂️ 策略速览

| 策略 | 类型 | 理论利润 | 竞争程度 | 当前可行性 |
|------|------|----------|----------|------------|
| [策略A](strategies/strategy-a-intra-platform-rebalancing.md) | 单平台再平衡 | 低(1-5%) | 极高 | 机会稀少 |
| [策略B](strategies/strategy-b-cross-platform-arbitrage.md) | 跨平台套利 | 中(2-10%) | 高 | 仍有机会但窗口缩短 |
| [策略C](strategies/strategy-c-latency-arbitrage.md) | 延迟套利(15min) | 高 | 极高 | 因动态费用大幅削弱 |
| [策略D](strategies/strategy-d-market-making.md) | 做市 | 中(~0.2%交易量) | 高 | 竞争激烈但仍可行 |
| [策略E](strategies/strategy-e-llm-hedge-discovery.md) | LLM逻辑套利 | 中-高 | 低 | 前沿领域，竞争较少 |
| [策略F](strategies/strategy-f-ai-probability-estimation.md) | AI概率模型 | 高 | 中 | 最有长期价值 |
| [策略G](strategies/strategy-g-bond-strategy.md) | 高概率债券 | 低(~5%/笔) | 低 | 适合新手，但上限低 |
| [策略H](strategies/strategy-h-information-order-arbitrage.md) | 信息时序 | 极高 | 中 | 电竞/体育仍有窗口 |
| [策略I](strategies/strategy-i-unified-api-infrastructure.md) | 统一API层 | — | — | 基础设施工具 |
| [策略J](strategies/strategy-j-copy-trading.md) | 跟单交易 | 取决于目标 | 中 | 需谨慎选择对象 |
| [策略K](strategies/strategy-k-volatility-grid-trading.md) | 波动率/网格 | 中 | 中 | 仅适用震荡市场 |

---

## 🔬 涵盖的开源项目

| # | 项目 | 语言 | 策略 |
|---|------|------|------|
| 1 | [runesatsdev/polymarket-arbitrage-bot](https://github.com/runesatsdev/polymarket-arbitrage-bot) | Python | 单平台扫描 |
| 2 | [0xalberto/polymarket-arbitrage-bot](https://github.com/0xalberto/polymarket-arbitrage-bot) | Python | BTC 15min |
| 3 | [taetaehoho/poly-kalshi-arb](https://github.com/taetaehoho/poly-kalshi-arb) | Rust | 跨平台套利 ⭐ |
| 4 | [CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot](https://github.com/CarlosIbCu/polymarket-kalshi-btc-arbitrage-bot) | Python+TS | BTC跨平台 |
| 5 | [ImMike/polymarket-arbitrage](https://github.com/ImMike/polymarket-arbitrage) | Python | 多策略框架 |
| 6 | [lingreerjr-eng/latency-bot](https://github.com/lingreerjr-eng/latency-bot) | Python | 延迟套利 |
| 7 | [Trust412/Polymarket-spike-bot-v1](https://github.com/Trust412/Polymarket-spike-bot-v1) | Python | Spike检测 |
| 8 | [Polymarket/poly-market-maker](https://github.com/Polymarket/poly-market-maker) | Python | 官方做市 |
| 9 | [warproxxx/poly-maker](https://github.com/warproxxx/poly-maker) | Python | 社区做市 |
| 10 | [chainstacklabs/polyclaw](https://github.com/chainstacklabs/polyclaw) | Python | LLM对冲 |
| 11 | [Polymarket/agents](https://github.com/Polymarket/agents) | Python | AI Agent |
| 12 | [Novus-Tech-LLC/Polymarket-Sniper-Bot](https://github.com/Novus-Tech-LLC/Polymarket-Sniper-Bot) | TypeScript | Mempool |
| 13 | [guzus/dr-manhattan](https://github.com/guzus/dr-manhattan) | Python | 统一API |
| 14 | [pmxt-dev/pmxt](https://github.com/pmxt-dev/pmxt) | Python+TS | 统一API |
| 15 | [Trust412/polymarket-copy-trading-bot-version-3](https://github.com/Trust412/polymarket-copy-trading-bot-version-3) | TypeScript | 跟单 |

---

## 🚀 快速开始

建议按照 [实施路线图](analysis/implementation-roadmap.md) 分阶段推进：

1. **Phase 1 — 基础建设（1-2周）**: 阅读学术论文，部署数据管线，安装统一API
2. **Phase 2 — 策略验证（2-4周）**: Dry-run 测试多种策略，小资金实盘验证
3. **Phase 3 — 专业化（4-8周）**: 深入优化1-2个优势策略，构建完整风控系统

详见 [完整路线图](analysis/implementation-roadmap.md)

---

## ⚠️ 免责声明

本仓库仅供学术研究和教育目的。预测市场交易涉及重大风险，包括但不限于：
- 本金损失风险
- 智能合约和 Oracle 风险
- 监管合规风险
- 策略失效风险（竞争加剧、平台规则变更）

**请在充分了解风险后自行决策，不构成任何投资建议。**

---

## 📄 参考文献

- [Unravelling the Probabilistic Forest: Arbitrage in Prediction Markets](https://arxiv.org/abs/2508.03474) — IMDEA Networks Institute, 2025
- [Awesome Prediction Market Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools) — 170+ 工具索引

---

> 调研日期: 2026年2月16日 | 聚焦平台: Polymarket, Kalshi
