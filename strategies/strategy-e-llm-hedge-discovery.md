# 策略E：LLM驱动的逻辑套利 / 对冲发现（LLM-Powered Hedge Discovery）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 这是一个新发现的重要策略类型

---

## 项目10: chainstacklabs/polyclaw

- **GitHub**: https://github.com/chainstacklabs/polyclaw
- **语言**: Python
- **框架**: OpenClaw
- **LLM**: OpenRouter (默认Nemotron-nano-9b)

### 核心创新

使用LLM的**反证法逻辑（Contrapositive Logic）**发现市场间的对冲关系。这不是简单的价格相关性分析，而是寻找逻辑必然关系。

### 原理详解

例如，假设市场X ="A国将在6月前签署贸易协议" 和市场Y ="A国经济Q2增长>3%"。

- 如果X=YES在逻辑上必然意味着Y=YES（贸易协议会推动经济增长），那么**反证法也成立**: Y=NO 必然意味着 X=NO
- 因此，买入X的YES + 买入Y的NO 形成对冲组合
- 反向也成立：买入X的NO + 买入Y的YES 也是对冲

### LLM的角色

- 分析市场描述文本，判断两个市场之间是否存在**逻辑必然蕴涵关系**
- 关键区分：只接受逻辑必然关系，**拒绝**相关性和"可能"关系
- 覆盖率分层: T1(≥95%), T2(90-95%), T3(85-90%)

### 实现细节

#### 交易执行方式（Split + CLOB）

```
1. 将USDC.e通过CTF合约SPLIT为等量的YES和NO token
2. 在CLOB orderbook上卖出不需要的那一侧
3. 保留需要的仓位
```

这种方式避免了直接market buy的滑点，但需要处理Cloudflare保护（建议使用住宅代理轮换IP）

#### 项目结构

```
polyclaw/
├── scripts/
│   ├── polyclaw.py     # CLI dispatcher
│   ├── markets.py      # Market browsing (Gamma API)
│   ├── wallet.py       # Wallet management
│   ├── trade.py        # Split + CLOB execution
│   ├── positions.py    # Position tracking + P&L
│   └── hedge.py        # LLM hedge discovery (核心)
└── lib/
    ├── clob_client.py  # py-clob-client wrapper
    ├── contracts.py    # CTF ABI + addresses
    ├── coverage.py     # Coverage calculation + tiers
    ├── gamma_client.py # Polymarket Gamma API
    ├── llm_client.py   # OpenRouter LLM client
    └── wallet_manager.py
```

### 如何复用

- 作为OpenClaw skill安装: `clawhub install polyclaw`
- 或独立使用CLI: `uv run python scripts/polyclaw.py hedge scan --limit 10`
- 核心价值在`hedge.py` — 可提取其LLM prompt设计用于自己的系统
- 模型选择很关键：有些模型会发现虚假相关性，建议测试多个模型
- 可与IMDEA论文中的组合套利策略结合——LLM负责发现市场依赖关系，数学负责计算是否有套利
