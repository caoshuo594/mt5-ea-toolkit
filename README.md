# MT5-EA Toolkit

**MT5/MQL5 Expert Advisor 全自动生成工具链** — 为 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 打造的量化交易自动化 Skill。

一条命令，AI 自动完成：生成策略代码 → 编译 → 修复错误 → 多市场多周期回测 → 解析报告 → 排行榜。

> 官网：[https://mt5ea.caocaoshuoshuo.com/](https://mt5ea.caocaoshuoshuo.com/)

---

## 功能特性

- **AI 自动生成 EA**：基于 14 种专业技术分析理论（MACD、RSI、布林带、海龟法则、一目均衡表等）自动生成 MQL5 策略代码
- **自动编译 & 修复**：调用 MetaEditor 编译，编译失败时 AI 自动分析错误并修复，支持多次迭代
- **多市场多周期回测**：支持 EURUSD/EURJPY/USDJPY × M15/H1/H4 共 9 种组合回测
- **智能模式**：先快速验证策略有效性（PF > 1.0），有效后自动扩展到多市场多周期
- **回测报告解析**：自动提取盈利因子、最大回撤、胜率、恢复因子等关键指标
- **排行榜**：HTML 可视化排行榜，一键查看所有 EA 表现排名
- **断点续跑**：会话中断后从上次的进度自动继续

---

## 前置要求

1. **Windows 10/11**（MT5 仅支持 Windows）
2. **[MetaTrader 5](https://www.metaquotes.net/en/metatrader5)** 已安装并登录至少一个账户
3. **[Claude Code](https://docs.anthropic.com/en/docs/claude-code)** CLI 已安装并配置好
4. **激活码**：在 [caocaoshuoshuo.com](https://caocaoshuoshuo.com/) 注册账号并购买激活码

---

## 安装

### 1. 购买激活码

前往 [caocaoshuoshuo.com](https://caocaoshuoshuo.com/) 注册账号并购买 MT5-EA Toolkit 激活码。

### 2. 安装 Skill

将本项目克隆到 Claude Code 的 skills 目录：

```powershell
# 确保 skills 目录存在
mkdir -p "$env:USERPROFILE\.claude\skills"

# 克隆到 skills 目录
git clone https://github.com/caoshuo594/mt5-ea-toolkit.git "$env:USERPROFILE\.claude\skills\mt5-ea-toolkit"
```

### 3. 启动 Claude Code

```powershell
claude --dangerously-skip-permissions
```

---

## 使用方法

### 登录认证

首次使用需要登录你的 caocaoshuoshuo.com 账号：

```
> 请帮我登录 mt5ea，邮箱 xxx@xxx.com，密码 xxxx
```

或者直接说：

```
> 帮我生成 1000 个 EA
```

AI 会自动引导你完成登录。

### 生成 EA

只需用自然语言描述你的需求：

```
> 帮我生成 1000 个 EA
> 用 MACD 策略生成一个 EA
> 基于海龟法则写一个 EA，回测 EURUSD H4
> 帮我回测一下这个策略
```

AI 会自动完成整个流程：生成代码 → 编译 → 修复 → 回测 → 分析结果。

### 回测模式

| 模式 | 说明 | 耗时/EA |
|------|------|---------|
| 单市场单周期 | 只测 EURUSD H1 | ~30-60 秒 |
| 多市场×多周期 | EURUSD/EURJPY/USDJPY × M15/H1/H4 共 9 种组合 | ~5-10 分钟 |
| 智能模式（推荐） | 先快速验证，有效后自动扩展 | 自适应 |

### 查看排行榜

```
> 打开排行榜
```

自动生成 HTML 排行榜并在浏览器中打开，展示所有 EA 的盈利、回撤、盈利因子等指标。

---

## 项目结构

```
mt5-ea-toolkit/
├── SKILL.md                    # Skill 定义文件（Claude Code 读取）
├── scripts/
│   └── mt5ea.exe               # 核心引擎（Rust 编译）
├── references/
│   └── mql5_patterns.md        # MQL5 代码模式参考
└── templates/
    ├── CLAUDE.md               # 项目工作规则模板
    └── PROGRESS.md             # 进度跟踪模板
```

---

## 支持的策略理论

| 理论 | 说明 |
|------|------|
| MACD | Gerald Appel 原始理论，快慢线交叉 |
| RSI | J.Welles Wilder 原始理论，超买超卖 |
| 布林带 | John Bollinger 原始设计，波动率回归 |
| 海龟法则 | Richard Dennis/Donchian 通道突破 |
| 一目均衡表 | 细田悟一完整体系 |
| Elder 三重屏 | Alexander Elder 多时间框架 |
| 价格行为 | Pin Bar、Engulfing、供需区间 |
| Wyckoff | 量价分析、积累/派发 |
| KAMA/VIDYA | 自适应均线滤波 |
| ADX | 趋势强度过滤 |
| 谐波形态 | Gartley、Butterfly、Bat、Crab |
| 酒田五法 | 日本蜡烛图形态 |
| CCI | Donald Lambert 零轴交叉 |
| 动量理论 | 价格动量突破 |

---

## 常见问题

**Q: 需要手动安装什么吗？**
A: 只需要 Windows + MetaTrader 5 + Claude Code。本工具会自动检测 MT5 安装路径。

**Q: 支持哪些交易品种？**
A: 默认支持 EURUSD、EURJPY、USDJPY，可通过参数自定义任何 MT5 支持的品种。

**Q: 回测数据从哪里来？**
A: 使用 MT5 自带的历史数据，确保在 MT5 中下载好对应品种的历史数据。

**Q: 需要联网吗？**
A: 需要联网。AI 代码生成使用 Claude API，编译修复功能使用 LLM API，认证需要连接服务端。

---

## 许可证

本项目为商业软件，使用需购买激活码。详见 [caocaoshuoshuo.com](https://caocaoshuoshuo.com/)。

---

## 链接

- 官网：[https://mt5ea.caocaoshuoshuo.com/](https://mt5ea.caocaoshuoshuo.com/)
- 注册/购买：[https://caocaoshuoshuo.com/](https://caocaoshuoshuo.com/)
- GitHub：[https://github.com/caoshuo594/mt5-ea-toolkit](https://github.com/caoshuo594/mt5-ea-toolkit)
- 问题反馈：[GitHub Issues](https://github.com/caoshuo594/mt5-ea-toolkit/issues)
