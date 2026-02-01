# Metrollbot

<div align="center">

![Metrollbot Logo](https://img.shields.io/badge/Metrollbot-AI%20Trading-blue?style=for-the-badge&logo=robot)

**基于 NOFX 的改进版 AI 自动化加密货币交易系统**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker)](https://www.docker.com/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

[English](#english) | [中文](#中文)

</div>

---

## 中文

### 📖 简介

Metrollbot 是基于 [NOFX](https://github.com/NoFxAiOS/nofx) 开源项目的魔改版本，针对实际交易中发现的问题进行了系统性改进。

**核心理念：** *"活下来比赚大钱更重要"*

### ✨ 主要改进

| 功能 | NOFX 原版 | Metrollbot |
|------|----------|------------|
| 🎚️ 杠杆限制 | BTC/ETH 20x, 山寨币 10x | BTC/ETH 10x, 山寨币 5x |
| 💰 仓位管理 | 固定比例 | 动态计算（基于 ATR） |
| 🛡️ 止损系统 | AI 决策 | 硬编码 + 移动止损 |
| ⏱️ 冷却期 | 无 | 30-60 分钟 |
| 📊 分批止盈 | 无 | 三阶止盈法 |
| 🚨 回撤保护 | 无 | 日回撤 5% 降仓，10% 暂停 |
| 🎯 开仓信心 | 70 | 80 |

### 🔧 核心改进详解

#### 1. 风控系统重构

**动态仓位公式：**
```
仓位 = (本金 × 2%) / (止损幅度 × 杠杆倍数)
```

**硬编码止损：**
- 默认止损：2x ATR 或 3%（取较大值）
- 移动止损：盈利 > 5% 后启用
- 紧急止损：单笔亏损 > 2% 强制平仓

#### 2. 冷却期机制

- 开仓后：30 分钟内不开新仓
- 止损后：60 分钟内暂停交易
- 每日最大交易：10 笔

#### 3. 三阶止盈法

```
第一阶段：盈利 10% → 平仓 30%（锁定利润）
第二阶段：盈利 20% → 平仓 30%（扩大收益）
第三阶段：剩余 40% → 移动止盈（博取暴击）
```

#### 4. 账户保护

- 日回撤 > 5%：降低仓位 50%
- 日回撤 > 10%：暂停交易 24 小时
- 总回撤 > 20%：强制停止

### 🚀 快速开始

#### 方式一：Docker 部署（推荐）

```bash
# 克隆项目
git clone https://github.com/a1103364300-oss/metrollbot.git
cd metrollbot

# 配置环境变量
cp .env.example .env
# 编辑 .env 填入你的 API 密钥

# 启动服务
docker-compose up -d

# 访问界面
# http://localhost:3000
```

#### 方式二：基于 NOFX 应用补丁

```bash
# 克隆 NOFX
git clone https://github.com/NoFxAiOS/nofx.git
cd nofx

# 应用 Metrollbot 补丁
git apply ../metrollbot/patches/risk_control.patch
git apply ../metrollbot/patches/scaling_out.patch
git apply ../metrollbot/patches/cooldown.patch

# 使用 Metrollbot 配置
cp ../metrollbot/config/default.yaml ./config/
```

### 📁 项目结构

```
metrollbot/
├── README.md                 # 项目说明
├── LICENSE                   # MIT 许可证
├── docker-compose.yml        # Docker 部署配置
├── .env.example              # 环境变量示例
├── docs/
│   ├── INSTALL.md            # 安装指南
│   ├── CONFIG.md             # 配置说明
│   ├── STRATEGY.md           # 策略说明
│   └── CHANGELOG.md          # 更新日志
├── config/
│   ├── default.yaml          # 默认配置
│   └── strategies/           # 策略配置
│       ├── conservative.yaml # 保守策略
│       ├── balanced.yaml     # 平衡策略
│       └── aggressive.yaml   # 激进策略
└── patches/
    ├── risk_control.patch    # 风控系统补丁
    ├── scaling_out.patch     # 分批出场补丁
    └── cooldown.patch        # 冷却期补丁
```

### ⚙️ 配置说明

#### 默认配置 (config/default.yaml)

```yaml
risk_control:
  max_leverage:
    btc_eth: 10
    altcoin: 5
  max_margin_usage: 0.7
  max_positions: 3
  min_confidence: 80
  single_loss_limit: 0.02      # 单笔最大亏损 2%
  daily_loss_limit: 0.05       # 每日最大亏损 5%

cooldown:
  after_open: 30               # 开仓后冷却 30 分钟
  after_stop_loss: 60          # 止损后冷却 60 分钟
  after_take_profit: 30        # 止盈后冷却 30 分钟
  max_daily_trades: 10         # 每日最大交易次数

scaling_out:
  enabled: true
  stages:
    - profit_pct: 10
      close_pct: 30
    - profit_pct: 20
      close_pct: 30
    - profit_pct: 0            # 剩余使用移动止盈
      close_pct: 40

stop_loss:
  type: "atr"                  # atr / fixed / trailing
  atr_multiplier: 2
  fixed_pct: 0.03
  trailing_activation: 0.05   # 盈利 5% 后启用移动止损
  trailing_distance: 0.02     # 移动止损距离 2%
```

### 📊 策略对比

| 策略 | 杠杆 | 仓位 | 止损 | 适合人群 |
|------|------|------|------|----------|
| 🐢 保守 | 3x | 小 | 紧 | 新手/小资金 |
| ⚖️ 平衡 | 5x | 中 | 中 | 有经验者 |
| 🚀 激进 | 10x | 大 | 宽 | 高风险偏好 |

### ⚠️ 风险提示

> ⚠️ **重要警告**
> 
> 1. 加密货币交易具有**极高风险**，可能导致本金全部损失
> 2. 本项目仅供**学习研究**，不构成任何投资建议
> 3. 使用前请充分了解风险，**只用可承受损失的资金**
> 4. 过往表现**不代表**未来收益
> 5. 作者不对任何交易损失负责

### 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 📝 更新日志

#### v1.0.0 (2026-02-01)
- 🎉 初始版本发布
- 🛡️ 风控系统重构
- ⏱️ 添加冷却期机制
- 📊 实现分批出场策略
- 🎯 优化 AI 决策流程
- 🎚️ 收紧杠杆和仓位限制

### 📄 许可证

[MIT License](LICENSE)

### 🙏 致谢

- [NOFX](https://github.com/NoFxAiOS/nofx) - 原始项目
- NOFX 社区 - 提供宝贵的交易经验和改进建议

---

## English

### 📖 Introduction

Metrollbot is a modified version of the [NOFX](https://github.com/NoFxAiOS/nofx) open-source project, with systematic improvements based on real trading experience.

**Core Philosophy:** *"Survival is more important than big profits"*

### ✨ Key Improvements

- **Tighter Leverage Limits:** BTC/ETH max 10x, Altcoins max 5x
- **Dynamic Position Sizing:** Based on ATR volatility
- **Hardcoded Stop Loss:** No longer relies on AI decisions
- **Cooldown Mechanism:** 30-60 minutes between trades
- **Scaling Out:** Three-stage profit taking
- **Drawdown Protection:** Auto-reduce positions on 5% daily loss

### 🚀 Quick Start

```bash
git clone https://github.com/a1103364300-oss/metrollbot.git
cd metrollbot
cp .env.example .env
docker-compose up -d
```

### ⚠️ Risk Warning

Cryptocurrency trading involves significant risk. This project is for educational purposes only. Never trade with money you cannot afford to lose.

### 📄 License

[MIT License](LICENSE)

---

<div align="center">

**Metrollbot - Making AI Trading More Robust**

Made with ❤️ by [Aron Lei](https://github.com/a1103364300-oss)

</div>
