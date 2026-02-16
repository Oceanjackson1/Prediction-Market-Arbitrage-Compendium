# 策略J：跟单交易（Copy Trading）

> [← 返回策略总览](README.md) | [← 返回主目录](../README.md)

---

## 项目15: Trust412/polymarket-copy-trading-bot-version-3

- **GitHub**: https://github.com/Trust412/polymarket-copy-trading-bot-version-3
- **语言**: TypeScript
- **部署**: PM2 + VPS

### 实现细节

```
Monitor (4s间隔) → Analyze (比较仓位差异) → Execute (下单匹配)
→ Auto Redeem (2h间隔清算已结算仓位)
```

### 关键考虑

- 应跟踪discretionary trader（主观判断型）而非arbitrage bot——后者的利润只存在于特定毫秒窗口
- 检查目标钱包的交易频率、仓位大小和历史回撤
- VPS位置很重要（推荐荷兰，延迟<1ms，且IP不被Polymarket封禁）

### 跟单目标选择建议

1. **优先选择主观交易者**: 他们的交易信号有更长的时间有效性
2. **避免跟踪套利bot**: 套利机会在毫秒级别消失，跟单无法捕获
3. **多样化跟踪对象**: 不要只跟一个钱包，分散风险
4. **监控指标**:
   - 历史胜率和盈亏比
   - 交易频率（太高可能是bot）
   - 单笔仓位大小的一致性
   - 最大回撤幅度
