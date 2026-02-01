# Metrollbot 配置说明

## 配置文件结构

```
config/
├── default.yaml              # 默认配置
└── strategies/
    ├── conservative.yaml     # 保守策略
    ├── balanced.yaml         # 平衡策略
    └── aggressive.yaml       # 激进策略
```

## 核心配置项

### 风控系统 (risk_control)

| 参数 | 说明 | 默认值 | 建议范围 |
|------|------|--------|----------|
| max_leverage.btc_eth | BTC/ETH 最大杠杆 | 10 | 3-10 |
| max_leverage.altcoin | 山寨币最大杠杆 | 5 | 2-5 |
| max_margin_usage | 最大保证金使用率 | 0.7 | 0.5-0.8 |
| max_positions | 最大持仓数量 | 3 | 2-5 |
| min_confidence | 最小开仓信心 | 80 | 75-90 |
| single_loss_limit | 单笔最大亏损 | 0.02 | 0.01-0.03 |
| daily_loss_limit | 每日最大亏损 | 0.05 | 0.03-0.08 |

### 冷却期 (cooldown)

| 参数 | 说明 | 默认值 |
|------|------|--------|
| after_open | 开仓后冷却（分钟） | 30 |
| after_stop_loss | 止损后冷却（分钟） | 60 |
| after_take_profit | 止盈后冷却（分钟） | 30 |
| max_daily_trades | 每日最大交易次数 | 10 |

### 分批出场 (scaling_out)

```yaml
scaling_out:
  enabled: true
  stages:
    - profit_pct: 10    # 盈利 10% 时
      close_pct: 30     # 平仓 30%
    - profit_pct: 20    # 盈利 20% 时
      close_pct: 30     # 再平仓 30%
    - profit_pct: 0     # 剩余部分
      close_pct: 40     # 使用移动止盈
```

### 止损配置 (stop_loss)

| 参数 | 说明 | 默认值 |
|------|------|--------|
| type | 止损类型 (atr/fixed/trailing) | atr |
| atr_multiplier | ATR 倍数 | 2 |
| fixed_pct | 固定止损百分比 | 0.03 |
| trailing.activation_profit | 移动止损激活盈利 | 0.05 |
| trailing.distance | 移动止损距离 | 0.02 |

## 策略选择指南

### 🐢 保守策略 (conservative)

**适合人群：**
- 新手交易者
- 小资金用户（< 100 USDT）
- 风险厌恶型

**特点：**
- 低杠杆（BTC/ETH 3x，山寨币 2x）
- 严格止损（2%）
- 长冷却期（60 分钟）
- 只交易 BTC/ETH

### ⚖️ 平衡策略 (balanced)

**适合人群：**
- 有一定经验的交易者
- 中等资金（100-1000 USDT）
- 追求稳健收益

**特点：**
- 中等杠杆（BTC/ETH 5x，山寨币 3x）
- 标准止损（3%）
- 标准冷却期（30 分钟）
- 交易主流币种

### 🚀 激进策略 (aggressive)

**适合人群：**
- 经验丰富的交易者
- 较大资金（> 1000 USDT）
- 高风险偏好

**特点：**
- 较高杠杆（BTC/ETH 10x，山寨币 5x）
- 宽松止损（4%）
- 短冷却期（15 分钟）
- 交易更多币种

## 自定义配置

创建自定义策略文件：

```yaml
# config/strategies/my_strategy.yaml

# 继承默认配置
extends: default

# 覆盖特定参数
risk_control:
  max_leverage:
    btc_eth: 8
    altcoin: 4
  min_confidence: 82

cooldown:
  after_open: 45
  max_daily_trades: 12

coin_filter:
  static_coins:
    - BTCUSDT
    - ETHUSDT
    - SOLUSDT
```

## 环境变量覆盖

可以通过环境变量覆盖配置：

```env
METROLLBOT_MAX_LEVERAGE_BTC_ETH=8
METROLLBOT_MAX_LEVERAGE_ALTCOIN=4
METROLLBOT_MIN_CONFIDENCE=82
```

## 配置验证

启动时会自动验证配置：

```bash
# 手动验证配置
docker-compose exec metrollbot-backend ./metrollbot config validate
```

## 最佳实践

1. **从保守策略开始** - 先用小资金测试
2. **逐步调整参数** - 每次只改一个参数
3. **记录每次修改** - 方便回溯
4. **定期复盘** - 根据实际表现调整
5. **不要频繁修改** - 给策略足够的运行时间
