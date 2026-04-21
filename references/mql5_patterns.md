# MQL5 EA 代码模式参考

生成可编译、无 bug 的 MQL5 Expert Advisor 代码的快速参考。

## 目录

1. [最小 EA 骨架](#最小-ea-骨架)
2. [指标调用](#指标调用)
3. [开平仓操作](#开平仓操作)
4. [持仓检查](#持仓检查)
5. [价格与点差工具](#价格与点差工具)
6. [时间过滤](#时间过滤)
7. [资金管理](#资金管理)
8. [常见编译错误与解决](#常见编译错误与解决)
9. [编码规范](#编码规范)
10. [追踪止损](#追踪止损-trailing-stop)
11. [多时间框架确认](#多时间框架确认-multi-timeframe-confirmation)
12. [交易时段过滤](#交易时段过滤-session-filter)
13. [回测性能准则](#回测性能准则-backtest-performance)
14. [自定义指标增量计算](#自定义指标增量计算-incremental-indicator)

---

## 最小 EA 骨架

每个 EA 都应该基于这个骨架来写，确保结构完整：

```mql5
//+------------------------------------------------------------------+
//|                                              StrategyName.mq5    |
//|                      Based on [理论名称] Theory                    |
//+------------------------------------------------------------------+
#property copyright "MT5 EA Toolkit"
#property link      ""
#property version   "1.00"
#property description "策略描述：基于xxx理论的交易系统"

#include <Trade\Trade.mqh>

// === 输入参数 ===
input double   LotSize       = 0.1;     // 交易手数
input int      StopLossPts   = 500;     // 止损点数 (0=禁用)
input int      TakeProfitPts = 1000;    // 止盈点数 (0=禁用)
input int      MagicNumber   = 12345;   // Magic Number

// === 全局变量 ===
CTrade trade;
datetime lastBarTime;

//+------------------------------------------------------------------+
//| Expert initialization function                                     |
//+------------------------------------------------------------------+
int OnInit()
{
   trade.SetExpertMagicNumber(MagicNumber);
   trade.SetDeviationInPoints(10);
   
   // 初始化指标句柄等
   
   return(INIT_SUCCEEDED);
}

//+------------------------------------------------------------------+
//| Expert deinitialization function                                    |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   // 释放指标句柄等
}

//+------------------------------------------------------------------+
//| Expert tick function                                                |
//+------------------------------------------------------------------+
void OnTick()
{
   // 只在新 K 线开盘时处理（避免重复信号）
   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // === 策略逻辑 ===
   // 1. 获取指标值
   // 2. 检查入场条件
   // 3. 检查出场条件
   // 4. 执行交易
}
//+------------------------------------------------------------------+
```

**注意事项**：
- Magic Number 用来区分不同 EA 的订单，每个 EA 必须唯一
- `PERIOD_CURRENT` 表示当前图表周期，回测时会自动使用 INI 配置中的周期
- 始终在新 K 线开盘处理信号，除非策略特别需要 tick 级处理

---

## 指标调用

MQL5 中使用指标的标准模式：**先建句柄，再用 CopyBuffer 获取值**。

```mql5
// === 移动平均线 ===
int ma_handle = iMA(_Symbol, PERIOD_CURRENT, 14, 0, MODE_EMA, PRICE_CLOSE);
double ma_val[];
ArraySetAsSeries(ma_val, true);
CopyBuffer(ma_handle, 0, 0, 3, ma_val);
// ma_val[0] = 当前 bar, ma_val[1] = 前一 bar

// === RSI ===
int rsi_handle = iRSI(_Symbol, PERIOD_CURRENT, 14, PRICE_CLOSE);
double rsi_val[];
ArraySetAsSeries(rsi_val, true);
CopyBuffer(rsi_handle, 0, 0, 3, rsi_val);

// === MACD ===
int macd_handle = iMACD(_Symbol, PERIOD_CURRENT, 12, 26, 9, PRICE_CLOSE);
double macd_main[], macd_signal[];
ArraySetAsSeries(macd_main, true);
ArraySetAsSeries(macd_signal, true);
CopyBuffer(macd_handle, 0, 0, 3, macd_main);    // 主线
CopyBuffer(macd_handle, 1, 0, 3, macd_signal);  // 信号线

// === 布林带 ===
int bb_handle = iBands(_Symbol, PERIOD_CURRENT, 20, 0, 2.0, PRICE_CLOSE);
double bb_middle[], bb_upper[], bb_lower[];
ArraySetAsSeries(bb_middle, true);
ArraySetAsSeries(bb_upper, true);
ArraySetAsSeries(bb_lower, true);
CopyBuffer(bb_handle, 0, 0, 3, bb_middle);  // 中轨
CopyBuffer(bb_handle, 1, 0, 3, bb_upper);   // 上轨
CopyBuffer(bb_handle, 2, 0, 3, bb_lower);   // 下轨

// === 随机指标 ===
int stoch_handle = iStochastic(_Symbol, PERIOD_CURRENT, 14, 3, 3, MODE_SMA, STO_LOWHIGH);
double stoch_main[], stoch_signal[];
ArraySetAsSeries(stoch_main, true);
ArraySetAsSeries(stoch_signal, true);
CopyBuffer(stoch_handle, 0, 0, 3, stoch_main);
CopyBuffer(stoch_handle, 1, 0, 3, stoch_signal);

// === ATR（用于动态止损止盈）===
int atr_handle = iATR(_Symbol, PERIOD_CURRENT, 14);
double atr_val[];
ArraySetAsSeries(atr_val, true);
CopyBuffer(atr_handle, 0, 0, 3, atr_val);

// === 一目均衡表 ===
int ichi_handle = iIchimoku(_Symbol, PERIOD_CURRENT, 9, 26, 52);
double tenkan[], kijun[], senkou_a[], senkou_b[], chikou[];
ArraySetAsSeries(tenkan, true);
ArraySetAsSeries(kijun, true);
ArraySetAsSeries(senkou_a, true);
ArraySetAsSeries(senkou_b, true);
ArraySetAsSeries(chikou, true);
CopyBuffer(ichi_handle, 0, 0, 3, tenkan);    // 转换线
CopyBuffer(ichi_handle, 1, 0, 3, kijun);     // 基准线
CopyBuffer(ichi_handle, 2, 0, 3, senkou_a);  // 先行跨度A
CopyBuffer(ichi_handle, 3, 0, 3, senkou_b);  // 先行跨度B
CopyBuffer(ichi_handle, 4, 0, 3, chikou);    // 延迟跨度

// === ADX ===
int adx_handle = iADX(_Symbol, PERIOD_CURRENT, 14);
double adx_val[], plus_di[], minus_di[];
ArraySetAsSeries(adx_val, true);
ArraySetAsSeries(plus_di, true);
ArraySetAsSeries(minus_di, true);
CopyBuffer(adx_handle, 0, 0, 3, adx_val);   // ADX
CopyBuffer(adx_handle, 1, 0, 3, plus_di);   // +DI
CopyBuffer(adx_handle, 2, 0, 3, minus_di);  // -DI

// === CCI ===
int cci_handle = iCCI(_Symbol, PERIOD_CURRENT, 14, PRICE_TYPICAL);
double cci_val[];
ArraySetAsSeries(cci_val, true);
CopyBuffer(cci_handle, 0, 0, 3, cci_val);

// === Williams %R ===
int wpr_handle = iWPR(_Symbol, PERIOD_CURRENT, 14);
double wpr_val[];
ArraySetAsSeries(wpr_val, true);
CopyBuffer(wpr_handle, 0, 0, 3, wpr_val);
```

**最佳实践**：
- 句柄应**在 OnInit() 中创建**，不要在 OnTick() 中反复创建
- 在 OnDeinit() 中用 `IndicatorRelease(handle)` 释放句柄
- 始终调用 `ArraySetAsSeries(arr, true)` 使 index 0 = 最新 bar
- 检查 `CopyBuffer` 返回值，< 0 表示失败

---

## 开平仓操作

```mql5
// === 获取当前价格 ===
double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
int digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

// === 买入 ===
double sl = NormalizeDouble(ask - StopLossPts * point, digits);
double tp = NormalizeDouble(ask + TakeProfitPts * point, digits);
trade.Buy(LotSize, _Symbol, ask, sl, tp, "Buy signal");

// === 卖出 ===
double sl_sell = NormalizeDouble(bid + StopLossPts * point, digits);
double tp_sell = NormalizeDouble(bid - TakeProfitPts * point, digits);
trade.Sell(LotSize, _Symbol, bid, sl_sell, tp_sell, "Sell signal");

// === 平仓（按 ticket）===
trade.PositionClose(ticket);

// === 平掉当前品种所有仓位 ===
for(int i = PositionsTotal() - 1; i >= 0; i--)
{
   ulong ticket = PositionGetTicket(i);
   if(ticket > 0 && PositionGetString(POSITION_SYMBOL) == _Symbol
      && PositionGetInteger(POSITION_MAGIC) == MagicNumber)
   {
      trade.PositionClose(ticket);
   }
}
```

**注意**：平仓循环必须**倒序遍历**（从 Total-1 到 0），因为平仓后索引会变化。

---

## 持仓检查

```mql5
// 检查是否有本 EA 的持仓
bool HasOpenPosition()
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket > 0
         && PositionGetString(POSITION_SYMBOL) == _Symbol
         && PositionGetInteger(POSITION_MAGIC) == MagicNumber)
         return true;
   }
   return false;
}

// 统计指定方向的持仓数
int CountPositions(ENUM_POSITION_TYPE type)
{
   int count = 0;
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket > 0
         && PositionGetString(POSITION_SYMBOL) == _Symbol
         && PositionGetInteger(POSITION_MAGIC) == MagicNumber
         && PositionGetInteger(POSITION_TYPE) == type)
         count++;
   }
   return count;
}
```

---

## 价格与点差工具

```mql5
double ask    = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
double bid    = SymbolInfoDouble(_Symbol, SYMBOL_BID);
double point  = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
int    digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);
double spread = (ask - bid) / point;

// 点数转价格距离
double PtsToPrice(int pts) { return pts * SymbolInfoDouble(_Symbol, SYMBOL_POINT); }

// ATR 动态止损（推荐）
double atr_sl = NormalizeDouble(atr_val[1] * 1.5, digits);  // 1.5倍ATR
double atr_tp = NormalizeDouble(atr_val[1] * 2.0, digits);  // 2.0倍ATR

// 买入的 SL/TP
double buy_sl = NormalizeDouble(ask - atr_sl, digits);
double buy_tp = NormalizeDouble(ask + atr_tp, digits);
```

---

## 时间过滤

```mql5
input int StartHour = 8;   // 开始交易时间（服务器时间）
input int EndHour   = 20;  // 结束交易时间

bool IsTradingTime()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   return (dt.hour >= StartHour && dt.hour < EndHour);
}

// 避开高影响新闻时段（周五收盘前等）
bool IsHighRiskTime()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   // 周五 18:00 后不开新仓
   if(dt.day_of_week == 5 && dt.hour >= 18) return true;
   // 周一 02:00 前不开新仓
   if(dt.day_of_week == 1 && dt.hour < 2) return true;
   return false;
}
```

---

## 资金管理

```mql5
// 固定比例资金管理（推荐用于回测）
input double RiskPercent = 1.0;  // 每笔风险比例 %

double CalculateLotSize(double slPoints)
{
   double balance = AccountInfoDouble(ACCOUNT_BALANCE);
   double riskAmount = balance * RiskPercent / 100.0;
   
   double tickValue = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
   double tickSize  = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
   double point     = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
   
   if(tickValue <= 0 || slPoints <= 0) return 0.01;
   
   double lotSize = riskAmount / (slPoints * point / tickSize * tickValue);
   
   // 限制在合理范围内
   double minLot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
   double maxLot = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
   double lotStep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);
   
   lotSize = MathMax(minLot, MathMin(maxLot, lotSize));
   lotSize = MathFloor(lotSize / lotStep) * lotStep;
   
   return NormalizeDouble(lotSize, 2);
}
```

---

## 常见编译错误与解决

| 错误信息 | 原因 | 解决方法 |
|---------|------|---------|
| `'xxx' - undeclared identifier` | 变量/函数未声明 | 检查拼写，确认 #include 正确 |
| `'(' - unexpected token` | 语法错误，通常是上一行缺分号 | 检查上一行末尾 |
| `implicit conversion from 'number' to 'string'` | 类型不匹配 | 使用 `IntegerToString()` 或 `DoubleToString()` |
| `'OrderSend' - wrong parameters count` | 参数数量错误 | 使用 CTrade 类代替直接调 OrderSend |
| `array out of range` | 数组越界（运行时） | 检查 CopyBuffer 返回值，确保数组有足够元素 |
| `'Trade.mqh' - file not found` | include 路径错误 | 使用 `#include <Trade\Trade.mqh>`（反斜杠） |
| `cannot convert 0 to enum` | 枚举类型不匹配 | 使用正确的枚举值如 `POSITION_TYPE_BUY` |

---

## 编码规范

1. **始终用 `#include <Trade\Trade.mqh>`**，不要手动调用 OrderSend
2. **用 `_Symbol` 代替硬编码品种名**，确保回测时自动适配
3. **用 `PERIOD_CURRENT` 代替硬编码周期**
4. **所有价格计算都用 `NormalizeDouble()`**
5. **指标句柄在 OnInit 创建，OnDeinit 释放**
6. **检查 CopyBuffer 返回值**，返回 < 0 时跳过信号判断
7. **用 MagicNumber 区分仓位**，避免干扰其他 EA 的订单
8. **倒序遍历持仓列表**进行平仓操作
9. **避免未来函数** — 通过 `[1]`（前一 bar 已收盘数据）判断信号，不用 `[0]`（当前未收盘 bar）

---

## 追踪止损 (Trailing Stop)

追踪止损根据价格有利变动自动调整止损位，锁定浮动盈利。

```mql5
input int    TrailingStopPts  = 300;    // 追踪止损点数
input int    TrailingStepPts  = 50;     // 追踪步进点数（至少移动这么多才调整）

void ManageTrailingStop()
{
   double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
   int digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket == 0) continue;
      if(PositionGetString(POSITION_SYMBOL) != _Symbol) continue;
      if(PositionGetInteger(POSITION_MAGIC) != MagicNumber) continue;

      double openPrice = PositionGetDouble(POSITION_PRICE_OPEN);
      double sl = PositionGetDouble(POSITION_SL);
      double tp = PositionGetDouble(POSITION_TP);

      if(PositionGetInteger(POSITION_TYPE) == POSITION_TYPE_BUY)
      {
         double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
         double newSl = NormalizeDouble(bid - TrailingStopPts * point, digits);

         // 盈利超过追踪距离才开始追踪
         if(bid - openPrice > TrailingStopPts * point)
         {
            if(sl == 0 || newSl - sl > TrailingStepPts * point)
            {
               trade.PositionModify(ticket, newSl, tp);
            }
         }
      }
      else if(PositionGetInteger(POSITION_TYPE) == POSITION_TYPE_SELL)
      {
         double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
         double newSl = NormalizeDouble(ask + TrailingStopPts * point, digits);

         // 盈利超过追踪距离才开始追踪
         if(openPrice - ask > TrailingStopPts * point)
         {
            if(sl == 0 || sl - newSl > TrailingStepPts * point)
            {
               trade.PositionModify(ticket, newSl, tp);
            }
         }
      }
   }
}
```

**使用方式**：在 `OnTick()` 中每个 tick 调用（不需要等新 bar）：

```mql5
void OnTick()
{
   ManageTrailingStop();  // 每个 tick 检查追踪止损

   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // ... 策略逻辑 ...
}
```

---

## 多时间框架确认 (Multi-Timeframe Confirmation)

高时间框架判断趋势方向，低时间框架寻找入场信号。

```mql5
input ENUM_TIMEFRAMES HTFPeriod = PERIOD_H4;   // 高时间框架（趋势判断）
input ENUM_TIMEFRAMES LTFPeriod = PERIOD_H1;   // 低时间框架（入场信号）

int htf_ma_handle;
int ltf_ma_handle;
int htf_atr_handle;

int OnInit()
{
   // 高时间框架指标：判断趋势
   htf_ma_handle = iMA(_Symbol, HTFPeriod, 50, 0, MODE_EMA, PRICE_CLOSE);
   // 低时间框架指标：找入场
   ltf_ma_handle = iMA(_Symbol, LTFPeriod, 20, 0, MODE_EMA, PRICE_CLOSE);
   // ATR 用于止损
   htf_atr_handle = iATR(_Symbol, HTFPeriod, 14);

   if(htf_ma_handle == INVALID_HANDLE || ltf_ma_handle == INVALID_HANDLE || htf_atr_handle == INVALID_HANDLE)
      return(INIT_FAILED);

   return(INIT_SUCCEEDED);
}

void OnDeinit(const int reason)
{
   if(htf_ma_handle != INVALID_HANDLE) IndicatorRelease(htf_ma_handle);
   if(ltf_ma_handle != INVALID_HANDLE) IndicatorRelease(ltf_ma_handle);
   if(htf_atr_handle != INVALID_HANDLE) IndicatorRelease(htf_atr_handle);
}

// 获取高时间框架趋势方向: 1=上升, -1=下降, 0=震荡
int GetHTFTrend()
{
   double htf_ma[];
   ArraySetAsSeries(htf_ma, true);
   if(CopyBuffer(htf_ma_handle, 0, 0, 3, htf_ma) < 3) return 0;

   // 均线上升 = 上升趋势
   if(htf_ma[1] > htf_ma[2]) return 1;
   // 均线下降 = 下降趋势
   if(htf_ma[1] < htf_ma[2]) return -1;
   return 0;
}

void OnTick()
{
   datetime currentBarTime = iTime(_Symbol, LTFPeriod, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   if(HasOpenPosition()) return;

   int trend = GetHTFTrend();
   double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);
   int digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

   // 低时间框架入场条件（示例：价格上穿/下穿均线）
   double ltf_ma[];
   ArraySetAsSeries(ltf_ma, true);
   if(CopyBuffer(ltf_ma_handle, 0, 0, 3, ltf_ma) < 3) return;

   double atr_val[];
   ArraySetAsSeries(atr_val, true);
   if(CopyBuffer(htf_atr_handle, 0, 0, 2, atr_val) < 2) return;

   double sl_distance = atr_val[1] * 1.5;

   // 高时间框架上升趋势 + 低时间框架均线上升 → 买入
   if(trend == 1 && ask > ltf_ma[1] && ltf_ma[2] > ltf_ma[1])
   {
      double sl = NormalizeDouble(ask - sl_distance, digits);
      double tp = NormalizeDouble(ask + sl_distance * 2.0, digits);
      trade.Buy(LotSize, _Symbol, ask, sl, tp, "MTF Buy");
   }
   // 高时间框架下降趋势 + 低时间框架均线下降 → 卖出
   else if(trend == -1 && bid < ltf_ma[1] && ltf_ma[2] < ltf_ma[1])
   {
      double sl = NormalizeDouble(bid + sl_distance, digits);
      double tp = NormalizeDouble(bid - sl_distance * 2.0, digits);
      trade.Sell(LotSize, _Symbol, bid, sl, tp, "MTF Sell");
   }
}
```

**要点**：
- 高时间框架只判断方向，不做精确入场
- 低时间框架负责精确的入场/出场时机
- 止损基于高时间框架 ATR，避免被低时间框架噪音扫掉

---

## 交易时段过滤 (Session Filter)

只在全球主要交易时段开仓，避开低流动性时段。

```mql5
// === 交易时段过滤 ===
// 服务器时间通常为 GMT+2 或 GMT+3

// 伦敦时段: 08:00 - 17:00 (GMT)
// 纽约时段: 13:00 - 22:00 (GMT)
// 亚洲时段: 00:00 - 09:00 (GMT)
// 伦敦-纽约重叠: 13:00 - 17:00 (GMT) → 流动性最高

input bool   TradeLondonSession  = true;   // 交易伦敦时段
input bool   TradeNewYorkSession = true;   // 交易纽约时段
input bool   TradeAsianSession   = false;  // 交易亚洲时段
input int    ServerGMToffset = 2;          // 服务器时间与 GMT 的偏移

bool IsInSession()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   int hourGMT = (dt.hour - ServerGMToffset + 24) % 24;

   // 周末不交易
   if(dt.day_of_week == 0 || dt.day_of_week == 6) return false;
   // 周五收盘前一小时停止开仓
   if(dt.day_of_week == 5 && hourGMT >= 21) return false;

   if(TradeLondonSession && hourGMT >= 8 && hourGMT < 17) return true;
   if(TradeNewYorkSession && hourGMT >= 13 && hourGMT < 22) return true;
   if(TradeAsianSession && hourGMT >= 0 && hourGMT < 9) return true;

   return false;
}

// 使用示例
void OnTick()
{
   if(!IsInSession())
   {
      // 非交易时段：可以管理持仓（追踪止损等），但不开新仓
      ManageTrailingStop();
      return;
   }

   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // ... 正常策略入场逻辑 ...
}
```

**时段选择建议**：
- 伦敦-纽约重叠（13:00-17:00 GMT）是外汇市场流动性最高、波动最大的时段
- 适合突破策略和动量策略
- 亚洲时段流动性较低，适合区间交易和反转策略
- 趋势策略建议只用伦敦+纽约时段，避开亚洲时段

---

## 回测性能准则 (Backtest Performance)

MQL5 回测器对每个 tick 执行 EA 代码。H1 周期 2 年数据约 12,000 根 K 线，如果每根都做 O(N²) 计算，回测会超时。

### 禁止事项

- **禁止在 OnTick() 中做 O(N²) 级历史遍历**
- **禁止每根 K 线都从头计算整个指标序列**
- **禁止在信号判断逻辑中嵌套超过 2 层循环**
- 所有内置指标（iMA/iRSI/iMACD 等）已由 MT5 内部优化，直接 CopyBuffer 即可

### 性能基准

| 回测耗时 | 判断 |
|----------|------|
| < 60 秒 | 正常 |
| 60–120 秒 | 可能存在低效代码，检查循环 |
| 120–300 秒 | 严重性能问题，需优化 |
| > 300 秒 | 大概率超时，必须重写计算逻辑 |

### 关键原则

1. **只在新 K 线开盘时计算信号**（`lastBarTime` 过滤）
2. **自定义指标必须增量计算**（见下一节）
3. **需要历史数据的操作在 OnInit 或首次调用时一次性完成预热**
4. **CopyBuffer 只取最近几根 bar 的数据**，不要取整段历史

---

## 自定义指标增量计算 (Incremental Indicator)

当策略使用 MT5 内置指标无法直接计算的指标（如 KAMA、VIDYA、Donchian Channel）时，必须使用增量计算模式。

### 增量计算模板

```mql5
// === 自定义指标增量计算模式 ===

// 全局状态
double g_indicator_prev;    // 前一根 bar 的指标值
double g_indicator_prev2;   // 前两根 bar 的指标值
bool   g_indicator_ready;   // 是否已完成预热

int OnInit()
{
   g_indicator_prev = 0;
   g_indicator_prev2 = 0;
   g_indicator_ready = false;
   return(INIT_SUCCEEDED);
}

// 预热：OnInit 后首次调用时，一次性遍历历史完成初始化
void WarmupIndicator()
{
   double close[];
   ArraySetAsSeries(close, true);
   int bars_needed = ParamPeriod + 100;
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, bars_needed, close) < bars_needed)
      return;

   ArraySetAsSeries(close, false);
   double value = close[0];

   for(int i = 1; i < bars_needed; i++)
   {
      // --- 替换为你的递推公式 ---
      // 示例：EMA 类递推 value = value + alpha * (close[i] - value)
      double alpha = 2.0 / (ParamPeriod + 1);
      value = value + alpha * (close[i] - value);
   }

   g_indicator_prev = value;
   g_indicator_prev2 = value;
   g_indicator_ready = true;
}

// 增量计算：每根新 bar 只算一步
double CalcIncremental()
{
   // 只获取最近几根 K 线的数据
   double close[];
   ArraySetAsSeries(close, true);
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, ParamPeriod + 2, close) < ParamPeriod + 2)
      return 0;

   // --- 替换为你的增量公式 ---
   // 示例：EMA 类增量
   double alpha = 2.0 / (ParamPeriod + 1);
   double value = g_indicator_prev + alpha * (close[1] - g_indicator_prev);

   return value;
}

void OnTick()
{
   // 只在新 bar 处理信号
   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // 首次调用时预热
   if(!g_indicator_ready)
   {
      WarmupIndicator();
      if(!g_indicator_ready) return;
   }

   // 增量计算
   double value = CalcIncremental();
   if(value == 0) return;

   // ... 使用 value 和 g_indicator_prev 判断信号 ...

   // 更新历史
   g_indicator_prev2 = g_indicator_prev;
   g_indicator_prev = value;
}
```

### KAMA 自适应均线增量计算示例

```mql5
input int KamaPeriod = 10;
input int FastPeriod = 2;
input int SlowPeriod = 30;

double g_kama_prev;
bool   g_kama_ready;

void WarmupKama()
{
   double close[];
   ArraySetAsSeries(close, true);
   int bars_needed = KamaPeriod + 100;
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, bars_needed, close) < bars_needed)
      return;

   ArraySetAsSeries(close, false);
   double kama = close[0];
   double fast_sc = 2.0 / (FastPeriod + 1);
   double slow_sc = 2.0 / (SlowPeriod + 1);

   for(int i = 1; i < bars_needed; i++)
   {
      double direction = MathAbs(close[i] - close[MathMax(0, i - KamaPeriod)]);
      double volatility = 0;
      for(int j = 0; j < KamaPeriod && i - j - 1 >= 0; j++)
         volatility += MathAbs(close[i - j] - close[i - j - 1]);
      double er = (volatility > 0) ? direction / volatility : 0;
      double sc = MathPow(er * (fast_sc - slow_sc) + slow_sc, 2);
      kama = kama + sc * (close[i] - kama);
   }

   g_kama_prev = kama;
   g_kama_ready = true;
}

double CalcKamaIncremental()
{
   double close[];
   ArraySetAsSeries(close, true);
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, KamaPeriod + 2, close) < KamaPeriod + 2)
      return 0;

   double direction = MathAbs(close[1] - close[KamaPeriod + 1]);
   double volatility = 0;
   for(int i = 1; i <= KamaPeriod; i++)
      volatility += MathAbs(close[i] - close[i + 1]);

   double er = (volatility > 0) ? direction / volatility : 0;
   double fast_sc = 2.0 / (FastPeriod + 1);
   double slow_sc = 2.0 / (SlowPeriod + 1);
   double sc = MathPow(er * (fast_sc - slow_sc) + slow_sc, 2);
   double kama = g_kama_prev + sc * (close[1] - g_kama_prev);

   return kama;
}
```

**要点**：
- 预热只在首次调用时执行一次（O(N) 遍历）
- 之后每根新 bar 只做 O(1) 或 O(K)（K=参数周期）计算
- 绝不能在 OnTick 中每次都从头遍历历史数据

---

## 零笔交易排查清单 (Zero-Trade Troubleshooting)

回测报告显示 `total_trades: 0` 时，按以下清单逐一排查：

### 1. 入场条件过严或矛盾

```mql5
// 问题：同时要求多个强过滤条件
if(macd_cross && adx > 25 && plus_di > minus_di && rsi < 30)
// 4 个条件同时满足的概率极低

// 修复：减少同时生效的过滤条件
if(macd_cross && (adx > 20 || rsi < 40))
```

### 2. return 提前退出

```mql5
// 问题：在信号判断前 return
void OnTick() {
   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // 错误：在获取指标值之前就 return 了
   if(!IsTradingTime()) return;  // 如果时间段设错，永远不交易
   if(HasOpenPosition()) return;

   // ... 信号逻辑永远不会执行到 ...
}
```

### 3. ATR 为 0 导致止损无效

```mql5
// 问题：ATR 值为 0 时止损距离为 0，MT5 拒绝下单
double atr_val[];
CopyBuffer(atr_handle, 0, 0, 2, atr_val);
double sl_distance = atr_val[1] * 1.5;  // atr_val[1] 可能为 0

// 修复：增加保护
if(atr_val[1] <= 0) return;  // 跳过无效 ATR
double sl_distance = MathMax(atr_val[1] * 1.5, 100 * point);  // 最小止损距离
```

### 4. HasOpenPosition() 阻塞

```mql5
// 问题：持仓后永远不会平仓（无平仓逻辑），导致后续信号全部被跳过
void OnTick() {
   // ...
   if(HasOpenPosition()) return;  // 有持仓就跳过一切
   // 但如果没有平仓逻辑，持仓永远不会释放
}

// 修复：确保有完整的平仓逻辑
void OnTick() {
   // ...
   CheckExitConditions();  // 先检查出场
   if(HasOpenPosition()) return;  // 再检查是否有持仓
   CheckEntryConditions();  // 最后才入场
}
```

### 5. 指标值获取失败

```mql5
// 问题：CopyBuffer 返回 -1 但没检查
double ma[];
CopyBuffer(ma_handle, 0, 0, 3, ma);
if(ma[1] > ma[2]) { ... }  // 数组可能为空，导致 array out of range

// 修复：始终检查返回值
if(CopyBuffer(ma_handle, 0, 0, 3, ma) < 3) return;
```

### 6. 时间过滤范围过窄

```mql5
// 问题：回测时段与过滤时段不匹配
// 回测时间段设为某些时段但过滤逻辑全部排除
if(TradeLondonSession && hourGMT >= 8 && hourGMT < 17) return true;
// 如果所有 Session 开关都关了，永远不会交易

// 修复：调试时先关闭时间过滤
input bool EnableTimeFilter = false;  // 回测时设为 false
```

### 快速诊断步骤

1. 在 `OnTick()` 入口加 `Print("Tick processed, bar=", currentBarTime);` 确认 OnTick 被调用
2. 在入场条件判断后加 `Print("Signal detected: buy/sell");` 确认信号触发
3. 在下单前加 `Print("SL=", sl, " TP=", tp, " Lot=", lot);` 确认参数有效
4. 检查 MT5 日志（Journal 标签）中的 `failed` 或 `invalid stops` 错误
