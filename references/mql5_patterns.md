# MQL5 EA 代码模式参考 v2.0

生成可编译、无 bug 的 MQL5 Expert Advisor 代码的完整参考。

## 核心原则

1. **使用 `#include <Trade\Trade.mqh>`**，不要手动调用 OrderSend
2. **用 `_Symbol` 代替硬编码品种名**
3. **用 `PERIOD_CURRENT` 代替硬编码周期**
4. **所有价格计算都用 `NormalizeDouble()`**
5. **指标句柄在 OnInit 创建，OnDeinit 释放**
6. **检查 CopyBuffer 返回值**，返回 < 0 时跳过信号判断
7. **用 MagicNumber 区分仓位**
8. **倒序遍历持仓列表**进行平仓操作
9. **避免未来函数** — 用 `[1]`（前一 bar 已收盘数据）判断信号，不用 `[0]`（当前未收盘 bar）
10. **统一信号枚举** — 用 `SIGNAL_BUY / SIGNAL_SELL / SIGNAL_NONE` 表达信号方向

---

## 目录

1. [信号枚举与日志工具](#1-信号枚举与日志工具)
2. [完整可编译 EA 模板](#2-完整可编译-ea-模板)
3. [指标调用模式（三段式）](#3-指标调用模式三段式)
4. [开平仓操作](#4-开平仓操作)
5. [挂单操作](#5-挂单操作)
6. [持仓检查](#6-持仓检查)
7. [价格与止损工具](#7-价格与止损工具)
8. [资金管理](#8-资金管理)
9. [时间与时段过滤](#9-时间与时段过滤)
10. [追踪止损](#10-追踪止损)
11. [多时间框架确认](#11-多时间框架确认)
12. [自定义指标增量计算](#12-自定义指标增量计算)
13. [回测性能准则](#13-回测性能准则)
14. [零笔交易排查清单](#14-零笔交易排查清单)
15. [常见编译错误与解决](#15-常见编译错误与解决)

---

## 1. 信号枚举与日志工具

每个 EA 都必须使用统一的信号枚举和日志函数。

```mql5
// === 信号方向枚举（全局定义）===
enum ENUM_SIGNAL
{
   SIGNAL_NONE = 0,
   SIGNAL_BUY  = 1,
   SIGNAL_SELL = -1
};

// === 标准日志函数 ===
void LogTrade(string action, double price, double sl, double tp, double lot)
{
   PrintFormat("[%s] %s Price=%.5f SL=%.5f TP=%.5f Lot=%.2f",
              _Symbol, action, price, sl, tp, lot);
}

void LogSignal(string msg)
{
   PrintFormat("[%s][Signal] %s", _Symbol, msg);
}

void LogError(string context, int retcode, string desc)
{
   PrintFormat("[%s][ERROR] %s: code=%d %s", _Symbol, context, retcode, desc);
}
```

---

## 2. 完整可编译 EA 模板

**这是核心模板。AI 只需要替换 5 个标记区域，其余代码保持不变。**

```mql5
//+------------------------------------------------------------------+
//|                                              StrategyName.mq5    |
//|                      Based on [理论名称] Theory                    |
//+------------------------------------------------------------------+
#property copyright "MT5 EA Toolkit"
#property link      ""
#property version   "1.00"
#property description "策略描述"

#include <Trade\Trade.mqh>

// === 信号枚举 ===
enum ENUM_SIGNAL { SIGNAL_NONE=0, SIGNAL_BUY=1, SIGNAL_SELL=-1 };

// === 输入参数 ===
input double   LotSize        = 0.1;
input int      StopLossPts    = 500;     // 止损点数 (0=禁用)
input int      TakeProfitPts  = 1000;    // 止盈点数 (0=禁用)
input int      MagicNumber    = 12345;
input bool     UseATRStops    = false;   // 使用ATR动态止损
input double   ATR_SL_Multi   = 1.5;     // ATR止损倍数
input double   ATR_TP_Multi   = 2.0;     // ATR止盈倍数

// === 全局变量 ===
CTrade trade;
datetime lastBarTime;

// ========================================================
// 🔧 替换区1：指标句柄声明（全局）
// ========================================================
int ma_fast_handle;
int ma_slow_handle;
int atr_handle;

//+------------------------------------------------------------------+
//| Expert initialization                                              |
//+------------------------------------------------------------------+
int OnInit()
{
   trade.SetExpertMagicNumber(MagicNumber);
   trade.SetDeviationInPoints(10);

   // ========================================================
   // 🔧 替换区2：创建指标句柄
   // ========================================================
   ma_fast_handle = iMA(_Symbol, PERIOD_CURRENT, 10, 0, MODE_EMA, PRICE_CLOSE);
   ma_slow_handle = iMA(_Symbol, PERIOD_CURRENT, 30, 0, MODE_EMA, PRICE_CLOSE);
   atr_handle     = iATR(_Symbol, PERIOD_CURRENT, 14);

   if(ma_fast_handle == INVALID_HANDLE ||
      ma_slow_handle == INVALID_HANDLE ||
      atr_handle == INVALID_HANDLE)
   {
      Print("Failed to create indicator handles");
      return(INIT_FAILED);
   }

   return(INIT_SUCCEEDED);
}

//+------------------------------------------------------------------+
//| Expert deinitialization                                             |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   // 🔧 替换区2对应：释放句柄
   if(ma_fast_handle != INVALID_HANDLE) IndicatorRelease(ma_fast_handle);
   if(ma_slow_handle != INVALID_HANDLE) IndicatorRelease(ma_slow_handle);
   if(atr_handle != INVALID_HANDLE)     IndicatorRelease(atr_handle);
}

//+------------------------------------------------------------------+
//| 检查入场信号                                                        |
//+------------------------------------------------------------------+
ENUM_SIGNAL CheckEntrySignal()
{
   // ========================================================
   // 🔧 替换区3：入场信号逻辑
   // ========================================================
   double ma_fast[], ma_slow[];
   ArraySetAsSeries(ma_fast, true);
   ArraySetAsSeries(ma_slow, true);
   if(CopyBuffer(ma_fast_handle, 0, 0, 3, ma_fast) < 3) return SIGNAL_NONE;
   if(CopyBuffer(ma_slow_handle, 0, 0, 3, ma_slow) < 3) return SIGNAL_NONE;

   // 快线上穿慢线 → 买入
   if(ma_fast[2] <= ma_slow[2] && ma_fast[1] > ma_slow[1])
   {
      LogSignal("BUY: Fast MA crossed above Slow MA");
      return SIGNAL_BUY;
   }
   // 快线下穿慢线 → 卖出
   if(ma_fast[2] >= ma_slow[2] && ma_fast[1] < ma_slow[1])
   {
      LogSignal("SELL: Fast MA crossed below Slow MA");
      return SIGNAL_SELL;
   }

   return SIGNAL_NONE;
}

//+------------------------------------------------------------------+
//| 检查出场信号                                                        |
//+------------------------------------------------------------------+
ENUM_SIGNAL CheckExitSignal()
{
   // ========================================================
   // 🔧 替换区4：出场信号逻辑（返回应平仓的方向）
   // ========================================================
   // 示例：反向交叉平仓（与入场相反）
   double ma_fast[], ma_slow[];
   ArraySetAsSeries(ma_fast, true);
   ArraySetAsSeries(ma_slow, true);
   if(CopyBuffer(ma_fast_handle, 0, 0, 3, ma_fast) < 3) return SIGNAL_NONE;
   if(CopyBuffer(ma_slow_handle, 0, 0, 3, ma_slow) < 3) return SIGNAL_NONE;

   // 快线下穿慢线 → 平多仓
   if(ma_fast[2] >= ma_slow[2] && ma_fast[1] < ma_slow[1])
      return SIGNAL_BUY;   // 返回要平掉的方向
   // 快线上穿慢线 → 平空仓
   if(ma_fast[2] <= ma_slow[2] && ma_fast[1] > ma_slow[1])
      return SIGNAL_SELL;  // 返回要平掉的方向

   return SIGNAL_NONE;
}

//+------------------------------------------------------------------+
//| 计算止损止盈                                                        |
//+------------------------------------------------------------------+
void CalcSLTP(ENUM_SIGNAL signal, double &sl, double &tp)
{
   // ========================================================
   // 🔧 替换区5：止损止盈计算
   // ========================================================
   double ask   = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   double bid   = SymbolInfoDouble(_Symbol, SYMBOL_BID);
   double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
   int digits   = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

   double sl_dist = 0, tp_dist = 0;

   if(UseATRStops)
   {
      double atr_val[];
      ArraySetAsSeries(atr_val, true);
      if(CopyBuffer(atr_handle, 0, 0, 2, atr_val) < 2)
      {
         sl = 0; tp = 0; return;
      }
      if(atr_val[1] <= 0) { sl = 0; tp = 0; return; }
      sl_dist = atr_val[1] * ATR_SL_Multi;
      tp_dist = atr_val[1] * ATR_TP_Multi;
   }
   else
   {
      sl_dist = StopLossPts * point;
      tp_dist = TakeProfitPts * point;
   }

   // 确保满足最小止损距离
   int stops_level = (int)SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL);
   double min_dist = stops_level * point;
   if(sl_dist > 0 && sl_dist < min_dist) sl_dist = min_dist;
   if(tp_dist > 0 && tp_dist < min_dist) tp_dist = min_dist;

   if(signal == SIGNAL_BUY)
   {
      sl = (sl_dist > 0) ? NormalizeDouble(ask - sl_dist, digits) : 0;
      tp = (tp_dist > 0) ? NormalizeDouble(ask + tp_dist, digits) : 0;
   }
   else
   {
      sl = (sl_dist > 0) ? NormalizeDouble(bid + sl_dist, digits) : 0;
      tp = (tp_dist > 0) ? NormalizeDouble(bid - tp_dist, digits) : 0;
   }
}

//+------------------------------------------------------------------+
//| 持仓检查                                                           |
//+------------------------------------------------------------------+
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

//+------------------------------------------------------------------+
//| 平仓指定方向的持仓                                                   |
//+------------------------------------------------------------------+
void ClosePositions(ENUM_POSITION_TYPE type)
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket > 0
         && PositionGetString(POSITION_SYMBOL) == _Symbol
         && PositionGetInteger(POSITION_MAGIC) == MagicNumber
         && PositionGetInteger(POSITION_TYPE) == type)
      {
         if(!trade.PositionClose(ticket))
            LogError("PositionClose", (int)trade.ResultRetcode(),
                     trade.ResultRetcodeDescription());
      }
   }
}

//+------------------------------------------------------------------+
//| Expert tick function                                                |
//+------------------------------------------------------------------+
void OnTick()
{
   // 只在新 K 线开盘时处理
   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   // 1. 先检查出场
   ENUM_SIGNAL exitSig = CheckExitSignal();
   if(exitSig == SIGNAL_BUY)
      ClosePositions(POSITION_TYPE_BUY);
   else if(exitSig == SIGNAL_SELL)
      ClosePositions(POSITION_TYPE_SELL);

   // 2. 检查是否已有持仓
   if(HasOpenPosition()) return;

   // 3. 检查入场信号
   ENUM_SIGNAL entrySig = CheckEntrySignal();
   if(entrySig == SIGNAL_NONE) return;

   // 4. 计算止损止盈
   double sl = 0, tp = 0;
   CalcSLTP(entrySig, sl, tp);

   // 5. 下单
   double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
   double bid = SymbolInfoDouble(_Symbol, SYMBOL_BID);

   bool result = false;
   if(entrySig == SIGNAL_BUY)
   {
      LogTrade("BUY", ask, sl, tp, LotSize);
      result = trade.Buy(LotSize, _Symbol, ask, sl, tp, "Buy signal");
   }
   else if(entrySig == SIGNAL_SELL)
   {
      LogTrade("SELL", bid, sl, tp, LotSize);
      result = trade.Sell(LotSize, _Symbol, bid, sl, tp, "Sell signal");
   }

   if(!result)
      LogError("OrderSend", (int)trade.ResultRetcode(),
               trade.ResultRetcodeDescription());
}
//+------------------------------------------------------------------+
```

**使用说明**：AI 只需修改 5 个 🔧 标记区域：
1. **替换区1**：声明策略所需的指标句柄（全局变量）
2. **替换区2**：在 OnInit 中创建句柄，在 OnDeinit 中释放
3. **替换区3**：入场信号逻辑，返回 `SIGNAL_BUY / SIGNAL_SELL / SIGNAL_NONE`
4. **替换区4**：出场信号逻辑，返回要平掉的持仓方向
5. **替换区5**：止损止盈计算方式

其余代码（持仓管理、下单、日志、错误处理）**不需要修改**。

---

## 3. 指标调用模式（三段式）

**关键规则**：每个指标调用必须分三步，分散在三个位置。

### MA（移动平均线）

```mql5
// ── 第1步：全局声明（文件顶部）──
int ma_handle;

// ── 第2步：OnInit() 中创建 ──
ma_handle = iMA(_Symbol, PERIOD_CURRENT, 14, 0, MODE_EMA, PRICE_CLOSE);
if(ma_handle == INVALID_HANDLE) return(INIT_FAILED);

// ── 第3步：OnTick() / 信号函数中使用 ──
double ma_val[];
ArraySetAsSeries(ma_val, true);
if(CopyBuffer(ma_handle, 0, 0, 3, ma_val) < 3) return SIGNAL_NONE;
// ma_val[1] = 前一根已收盘 bar（用于信号判断）

// ── OnDeinit() 中释放 ──
if(ma_handle != INVALID_HANDLE) IndicatorRelease(ma_handle);
```

### RSI

```mql5
// 全局
int rsi_handle;
// OnInit
rsi_handle = iRSI(_Symbol, PERIOD_CURRENT, 14, PRICE_CLOSE);
// 使用
double rsi_val[];
ArraySetAsSeries(rsi_val, true);
if(CopyBuffer(rsi_handle, 0, 0, 3, rsi_val) < 3) return SIGNAL_NONE;
```

### MACD

```mql5
// 全局
int macd_handle;
// OnInit
macd_handle = iMACD(_Symbol, PERIOD_CURRENT, 12, 26, 9, PRICE_CLOSE);
// 使用
double macd_main[], macd_signal[];
ArraySetAsSeries(macd_main, true);
ArraySetAsSeries(macd_signal, true);
if(CopyBuffer(macd_handle, 0, 0, 3, macd_main) < 3) return SIGNAL_NONE;
if(CopyBuffer(macd_handle, 1, 0, 3, macd_signal) < 3) return SIGNAL_NONE;
```

### 布林带

```mql5
// 全局
int bb_handle;
// OnInit
bb_handle = iBands(_Symbol, PERIOD_CURRENT, 20, 0, 2.0, PRICE_CLOSE);
// 使用
double bb_mid[], bb_upper[], bb_lower[];
ArraySetAsSeries(bb_mid, true);
ArraySetAsSeries(bb_upper, true);
ArraySetAsSeries(bb_lower, true);
if(CopyBuffer(bb_handle, 0, 0, 3, bb_mid) < 3) return SIGNAL_NONE;
if(CopyBuffer(bb_handle, 1, 0, 3, bb_upper) < 3) return SIGNAL_NONE;
if(CopyBuffer(bb_handle, 2, 0, 3, bb_lower) < 3) return SIGNAL_NONE;
```

### 随机指标

```mql5
// 全局
int stoch_handle;
// OnInit
stoch_handle = iStochastic(_Symbol, PERIOD_CURRENT, 14, 3, 3, MODE_SMA, STO_LOWHIGH);
// 使用
double stoch_k[], stoch_d[];
ArraySetAsSeries(stoch_k, true);
ArraySetAsSeries(stoch_d, true);
if(CopyBuffer(stoch_handle, 0, 0, 3, stoch_k) < 3) return SIGNAL_NONE;
if(CopyBuffer(stoch_handle, 1, 0, 3, stoch_d) < 3) return SIGNAL_NONE;
```

### ATR

```mql5
// 全局
int atr_handle;
// OnInit
atr_handle = iATR(_Symbol, PERIOD_CURRENT, 14);
// 使用
double atr_val[];
ArraySetAsSeries(atr_val, true);
if(CopyBuffer(atr_handle, 0, 0, 3, atr_val) < 3) return SIGNAL_NONE;
```

### 一目均衡表

```mql5
// 全局
int ichi_handle;
// OnInit
ichi_handle = iIchimoku(_Symbol, PERIOD_CURRENT, 9, 26, 52);
// 使用
double tenkan[], kijun[], senkou_a[], senkou_b[], chikou[];
ArraySetAsSeries(tenkan, true);
ArraySetAsSeries(kijun, true);
ArraySetAsSeries(senkou_a, true);
ArraySetAsSeries(senkou_b, true);
ArraySetAsSeries(chikou, true);
if(CopyBuffer(ichi_handle, 0, 0, 3, tenkan) < 3) return SIGNAL_NONE;
if(CopyBuffer(ichi_handle, 1, 0, 3, kijun) < 3) return SIGNAL_NONE;
if(CopyBuffer(ichi_handle, 2, 0, 3, senkou_a) < 3) return SIGNAL_NONE;
if(CopyBuffer(ichi_handle, 3, 0, 3, senkou_b) < 3) return SIGNAL_NONE;
if(CopyBuffer(ichi_handle, 4, 0, 3, chikou) < 3) return SIGNAL_NONE;
```

### ADX

```mql5
// 全局
int adx_handle;
// OnInit
adx_handle = iADX(_Symbol, PERIOD_CURRENT, 14);
// 使用
double adx_val[], plus_di[], minus_di[];
ArraySetAsSeries(adx_val, true);
ArraySetAsSeries(plus_di, true);
ArraySetAsSeries(minus_di, true);
if(CopyBuffer(adx_handle, 0, 0, 3, adx_val) < 3) return SIGNAL_NONE;
if(CopyBuffer(adx_handle, 1, 0, 3, plus_di) < 3) return SIGNAL_NONE;
if(CopyBuffer(adx_handle, 2, 0, 3, minus_di) < 3) return SIGNAL_NONE;
```

### CCI / Williams %R

```mql5
// CCI - 全局
int cci_handle;
// OnInit
cci_handle = iCCI(_Symbol, PERIOD_CURRENT, 14, PRICE_TYPICAL);
// 使用
double cci_val[];
ArraySetAsSeries(cci_val, true);
if(CopyBuffer(cci_handle, 0, 0, 3, cci_val) < 3) return SIGNAL_NONE;

// Williams %R - 全局
int wpr_handle;
// OnInit
wpr_handle = iWPR(_Symbol, PERIOD_CURRENT, 14);
// 使用
double wpr_val[];
ArraySetAsSeries(wpr_val, true);
if(CopyBuffer(wpr_handle, 0, 0, 3, wpr_val) < 3) return SIGNAL_NONE;
```

---

## 4. 开平仓操作

```mql5
double ask   = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
double bid   = SymbolInfoDouble(_Symbol, SYMBOL_BID);
double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
int digits   = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

// === 买入（含错误处理）===
double sl = (StopLossPts > 0) ? NormalizeDouble(ask - StopLossPts * point, digits) : 0;
double tp = (TakeProfitPts > 0) ? NormalizeDouble(ask + TakeProfitPts * point, digits) : 0;
if(!trade.Buy(LotSize, _Symbol, ask, sl, tp, "Buy signal"))
   LogError("Buy", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === 卖出（含错误处理）===
double sl_s = (StopLossPts > 0) ? NormalizeDouble(bid + StopLossPts * point, digits) : 0;
double tp_s = (TakeProfitPts > 0) ? NormalizeDouble(bid - TakeProfitPts * point, digits) : 0;
if(!trade.Sell(LotSize, _Symbol, bid, sl_s, tp_s, "Sell signal"))
   LogError("Sell", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === 平仓指定方向（倒序遍历）===
for(int i = PositionsTotal() - 1; i >= 0; i--)
{
   ulong ticket = PositionGetTicket(i);
   if(ticket > 0 && PositionGetString(POSITION_SYMBOL) == _Symbol
      && PositionGetInteger(POSITION_MAGIC) == MagicNumber)
   {
      if(!trade.PositionClose(ticket))
         LogError("Close", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());
   }
}
```

**注意**：平仓循环必须**倒序遍历**（从 Total-1 到 0），因为平仓后索引会变化。

---

## 5. 挂单操作

```mql5
double ask   = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
double bid   = SymbolInfoDouble(_Symbol, SYMBOL_BID);
double point = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
int digits   = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);

// === Buy Stop（突破买入）===
double entry_bs = NormalizeDouble(ask + 200 * point, digits);
double sl_bs    = NormalizeDouble(entry_bs - StopLossPts * point, digits);
double tp_bs    = NormalizeDouble(entry_bs + TakeProfitPts * point, digits);
datetime expiry = TimeCurrent() + 24 * 3600; // 24小时后过期
if(!trade.BuyStop(LotSize, entry_bs, _Symbol, sl_bs, tp_bs, ORDER_TIME_SPECIFIED, expiry, "BuyStop"))
   LogError("BuyStop", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === Sell Stop（突破卖出）===
double entry_ss = NormalizeDouble(bid - 200 * point, digits);
double sl_ss    = NormalizeDouble(entry_ss + StopLossPts * point, digits);
double tp_ss    = NormalizeDouble(entry_ss - TakeProfitPts * point, digits);
if(!trade.SellStop(LotSize, entry_ss, _Symbol, sl_ss, tp_ss, ORDER_TIME_SPECIFIED, expiry, "SellStop"))
   LogError("SellStop", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === Buy Limit（回调买入）===
double entry_bl = NormalizeDouble(ask - 200 * point, digits);
double sl_bl    = NormalizeDouble(entry_bl - StopLossPts * point, digits);
double tp_bl    = NormalizeDouble(entry_bl + TakeProfitPts * point, digits);
if(!trade.BuyLimit(LotSize, entry_bl, _Symbol, sl_bl, tp_bl, ORDER_TIME_SPECIFIED, expiry, "BuyLimit"))
   LogError("BuyLimit", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === Sell Limit（回调卖出）===
double entry_sl = NormalizeDouble(bid + 200 * point, digits);
double sl_sl2   = NormalizeDouble(entry_sl + StopLossPts * point, digits);
double tp_sl2   = NormalizeDouble(entry_sl - TakeProfitPts * point, digits);
if(!trade.SellLimit(LotSize, entry_sl, _Symbol, sl_sl2, tp_sl2, ORDER_TIME_SPECIFIED, expiry, "SellLimit"))
   LogError("SellLimit", (int)trade.ResultRetcode(), trade.ResultRetcodeDescription());

// === 删除所有挂单 ===
for(int i = OrdersTotal() - 1; i >= 0; i--)
{
   ulong ticket = OrderGetTicket(i);
   if(ticket > 0
      && OrderGetString(ORDER_SYMBOL) == _Symbol
      && OrderGetInteger(ORDER_MAGIC) == MagicNumber)
   {
      trade.OrderDelete(ticket);
   }
}
```

**要点**：
- 挂单使用 `OrdersTotal()` / `OrderGetTicket()` 遍历，不是 `PositionsTotal()`
- `ORDER_TIME_GTC` = 永不过期；`ORDER_TIME_SPECIFIED` = 指定过期时间
- 挂单价格必须满足最小距离要求（SYMBOL_TRADE_STOPS_LEVEL）

---

## 6. 持仓检查

已包含在完整模板中。核心函数：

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

// 平仓指定方向（带日志）
void ClosePositions(ENUM_POSITION_TYPE type)
{
   for(int i = PositionsTotal() - 1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      if(ticket > 0
         && PositionGetString(POSITION_SYMBOL) == _Symbol
         && PositionGetInteger(POSITION_MAGIC) == MagicNumber
         && PositionGetInteger(POSITION_TYPE) == type)
      {
         if(!trade.PositionClose(ticket))
            LogError("PositionClose", (int)trade.ResultRetcode(),
                     trade.ResultRetcodeDescription());
      }
   }
}
```

---

## 7. 价格与止损工具

```mql5
double ask    = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
double bid    = SymbolInfoDouble(_Symbol, SYMBOL_BID);
double point  = SymbolInfoDouble(_Symbol, SYMBOL_POINT);
int    digits = (int)SymbolInfoInteger(_Symbol, SYMBOL_DIGITS);
double spread = (ask - bid) / point;

// 点数转价格距离
double PtsToPrice(int pts) { return pts * SymbolInfoDouble(_Symbol, SYMBOL_POINT); }

// === 校验止损距离是否满足经纪商最小要求 ===
double EnforceMinStopDist(double dist)
{
   int stops_level = (int)SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL);
   double min_dist = stops_level * SymbolInfoDouble(_Symbol, SYMBOL_POINT);
   if(dist > 0 && dist < min_dist) return min_dist;
   return dist;
}

// === ATR 动态止损（推荐）===
// atr_val[1] = 前一根已收盘 bar 的 ATR
double sl_dist = EnforceMinStopDist(atr_val[1] * 1.5);
double tp_dist = EnforceMinStopDist(atr_val[1] * 2.0);

// 买入的 SL/TP
double buy_sl = (sl_dist > 0) ? NormalizeDouble(ask - sl_dist, digits) : 0;
double buy_tp = (tp_dist > 0) ? NormalizeDouble(ask + tp_dist, digits) : 0;

// 卖出的 SL/TP
double sell_sl = (sl_dist > 0) ? NormalizeDouble(bid + sl_dist, digits) : 0;
double sell_tp = (tp_dist > 0) ? NormalizeDouble(bid - tp_dist, digits) : 0;
```

---

## 8. 资金管理

```mql5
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
   double minLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
   double maxLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
   double lotStep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);

   lotSize = MathMax(minLot, MathMin(maxLot, lotSize));
   lotSize = MathFloor(lotSize / lotStep) * lotStep;

   return NormalizeDouble(lotSize, 2);
}
```

---

## 9. 时间与时段过滤

```mql5
input int StartHour = 8;
input int EndHour   = 20;

bool IsTradingTime()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   return (dt.hour >= StartHour && dt.hour < EndHour);
}

// === 交易时段过滤 ===
input bool TradeLondonSession  = true;
input bool TradeNewYorkSession = true;
input bool TradeAsianSession   = false;
input int  ServerGMToffset     = 2;

bool IsInSession()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   int hourGMT = (dt.hour - ServerGMToffset + 24) % 24;

   if(dt.day_of_week == 0 || dt.day_of_week == 6) return false;
   if(dt.day_of_week == 5 && hourGMT >= 21) return false;

   if(TradeLondonSession && hourGMT >= 8 && hourGMT < 17) return true;
   if(TradeNewYorkSession && hourGMT >= 13 && hourGMT < 22) return true;
   if(TradeAsianSession && hourGMT >= 0 && hourGMT < 9) return true;

   return false;
}

bool IsHighRiskTime()
{
   MqlDateTime dt;
   TimeCurrent(dt);
   if(dt.day_of_week == 5 && dt.hour >= 18) return true;
   if(dt.day_of_week == 1 && dt.hour < 2) return true;
   return false;
}
```

---

## 10. 追踪止损

```mql5
input int TrailingStopPts = 300;
input int TrailingStepPts = 50;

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
         if(bid - openPrice > TrailingStopPts * point)
         {
            if(sl == 0 || newSl - sl > TrailingStepPts * point)
               trade.PositionModify(ticket, newSl, tp);
         }
      }
      else if(PositionGetInteger(POSITION_TYPE) == POSITION_TYPE_SELL)
      {
         double ask = SymbolInfoDouble(_Symbol, SYMBOL_ASK);
         double newSl = NormalizeDouble(ask + TrailingStopPts * point, digits);
         if(openPrice - ask > TrailingStopPts * point)
         {
            if(sl == 0 || sl - newSl > TrailingStepPts * point)
               trade.PositionModify(ticket, newSl, tp);
         }
      }
   }
}
```

**使用**：在 `OnTick()` 中新 bar 过滤**之前**调用（每个 tick 都检查）：

```mql5
void OnTick()
{
   ManageTrailingStop();  // 每个 tick

   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;
   // ... 策略逻辑 ...
}
```

---

## 11. 多时间框架确认

```mql5
input ENUM_TIMEFRAMES HTFPeriod = PERIOD_H4;
input ENUM_TIMEFRAMES LTFPeriod = PERIOD_H1;

int htf_ma_handle, ltf_ma_handle, htf_atr_handle;

// OnInit
htf_ma_handle  = iMA(_Symbol, HTFPeriod, 50, 0, MODE_EMA, PRICE_CLOSE);
ltf_ma_handle  = iMA(_Symbol, LTFPeriod, 20, 0, MODE_EMA, PRICE_CLOSE);
htf_atr_handle = iATR(_Symbol, HTFPeriod, 14);

// 获取高时间框架趋势: 1=上升, -1=下降, 0=震荡
int GetHTFTrend()
{
   double htf_ma[];
   ArraySetAsSeries(htf_ma, true);
   if(CopyBuffer(htf_ma_handle, 0, 0, 3, htf_ma) < 3) return 0;
   if(htf_ma[1] > htf_ma[2]) return 1;
   if(htf_ma[1] < htf_ma[2]) return -1;
   return 0;
}
```

**要点**：
- 高时间框架只判断方向，低时间框架精确入场
- 止损基于高时间框架 ATR，避免被噪音扫掉
- 注意 `iTime` 应使用 LTFPeriod 判断新 bar

---

## 12. 自定义指标增量计算

当策略需要 MT5 内置函数无法直接计算的指标时（如 KAMA、Donchian），使用增量模式。

```mql5
// === 全局状态 ===
double g_indicator_prev;
double g_indicator_prev2;
bool   g_indicator_ready;

int OnInit()
{
   g_indicator_prev = 0;
   g_indicator_prev2 = 0;
   g_indicator_ready = false;
   return(INIT_SUCCEEDED);
}

// 预热：首次调用时一次性遍历历史
void WarmupIndicator()
{
   double close[];
   int bars_needed = ParamPeriod + 100;
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, bars_needed, close) < bars_needed)
      return;

   // CopyClose 默认返回按时间正序排列（[0]=最旧）
   // 不需要 ArraySetAsSeries，直接正序遍历
   double value = close[0];
   for(int i = 1; i < bars_needed; i++)
   {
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
   double close[];
   ArraySetAsSeries(close, true);
   if(CopyClose(_Symbol, PERIOD_CURRENT, 0, 3, close) < 3) return 0;

   // close[1] = 前一根已收盘 bar
   double alpha = 2.0 / (ParamPeriod + 1);
   double value = g_indicator_prev + alpha * (close[1] - g_indicator_prev);
   return value;
}

void OnTick()
{
   datetime currentBarTime = iTime(_Symbol, PERIOD_CURRENT, 0);
   if(currentBarTime == lastBarTime) return;
   lastBarTime = currentBarTime;

   if(!g_indicator_ready)
   {
      WarmupIndicator();
      if(!g_indicator_ready) return;
   }

   double value = CalcIncremental();
   if(value == 0) return;

   // ... 使用 value 和 g_indicator_prev 判断信号 ...

   g_indicator_prev2 = g_indicator_prev;
   g_indicator_prev = value;
}
```

**要点**：
- 预热只在首次调用时执行一次（O(N) 遍历）
- 之后每根新 bar 只做 O(1) 计算
- WarmupIndicator 中不使用 ArraySetAsSeries，直接正序遍历 CopyClose 的默认输出

---

## 13. 回测性能准则

### 禁止事项

- **禁止在 OnTick() 中做 O(N²) 级历史遍历**
- **禁止每根 K 线都从头计算整个指标序列**
- **禁止在信号判断逻辑中嵌套超过 2 层循环**
- 所有内置指标已由 MT5 内部优化，直接 CopyBuffer 即可

### 性能基准

| 回测耗时 | 判断 |
|----------|------|
| < 60 秒 | 正常 |
| 60–120 秒 | 可能存在低效代码 |
| 120–300 秒 | 严重性能问题 |
| > 300 秒 | 大概率超时 |

### 关键原则

1. **只在新 K 线开盘时计算信号**（`lastBarTime` 过滤）
2. **自定义指标必须增量计算**（见上一节）
3. **CopyBuffer 只取最近几根 bar 的数据**，不要取整段历史
4. **追踪止损是唯一需要每 tick 执行的操作**

---

## 14. 零笔交易排查清单

回测报告显示 `total_trades: 0` 时，按以下清单逐一排查：

### 1. 入场条件过严

```mql5
// 问题：4 个条件同时满足概率极低
if(macd_cross && adx > 25 && plus_di > minus_di && rsi < 30)

// 修复：减少并发条件
if(macd_cross && (adx > 20 || rsi < 40))
```

### 2. return 提前退出

```mql5
// 问题：时间过滤设错导致永不交易
if(!IsTradingTime()) return;  // 检查过滤范围

// 修复：调试时先关闭过滤
input bool EnableTimeFilter = false;
```

### 3. ATR 为 0 导致止损无效

```mql5
// 问题：ATR=0 时止损距离为 0，MT5 拒单
// 修复：增加保护
if(atr_val[1] <= 0) return;
double sl_dist = MathMax(atr_val[1] * 1.5, 100 * point);
```

### 4. HasOpenPosition() 阻塞

```mql5
// 问题：有持仓但无平仓逻辑
// 修复：确保先检查出场再检查入场
CheckExitConditions();      // 先出场
if(HasOpenPosition()) return;
CheckEntryConditions();     // 再入场
```

### 5. 指标值获取失败

```mql5
// 修复：始终检查 CopyBuffer 返回值
if(CopyBuffer(ma_handle, 0, 0, 3, ma) < 3) return SIGNAL_NONE;
```

### 6. SL/TP 不满足最小距离

```mql5
// 问题：止损距离小于 SYMBOL_TRADE_STOPS_LEVEL
// 修复：使用 EnforceMinStopDist() 函数校验
```

### 快速诊断步骤

1. 在 `OnTick()` 入口加 `Print("Tick, bar=", currentBarTime);`
2. 在信号判断后加 `Print("Signal: ", entrySig);`
3. 在下单前加 `LogTrade("ATTEMPT", price, sl, tp, lot);`
4. 检查 MT5 日志中的 `failed` 或 `invalid stops`

---

## 15. 常见编译错误与解决

| 错误信息 | 原因 | 解决方法 |
|---------|------|---------||
| `'xxx' - undeclared identifier` | 变量/函数未声明 | 检查拼写，确认 #include 正确 |
| `'(' - unexpected token` | 上一行缺分号 | 检查上一行末尾 |
| `implicit conversion from 'number' to 'string'` | 类型不匹配 | 用 `IntegerToString()` / `DoubleToString()` |
| `'OrderSend' - wrong parameters count` | 参数数量错误 | 使用 CTrade 类 |
| `array out of range` | 数组越界（运行时） | 检查 CopyBuffer 返回值 |
| `'Trade.mqh' - file not found` | include 路径错误 | 用 `#include <Trade\Trade.mqh>`（反斜杠） |
| `cannot convert 0 to enum` | 枚举类型不匹配 | 用正确枚举值如 `POSITION_TYPE_BUY` |
| `'xxx' - constant expression required` | switch/case 中用了变量 | 改用 if/else |

---

## 版本升级说明 (v1 → v2)

| 改进项 | v1 | v2 |
|--------|----|----|
| 完整可编译模板 | ❌ 只有片段 | ✅ 完整 EA，5个替换区 |
| 指标调用 | 孤立代码 | 三段式（全局→OnInit→OnTick） |
| SL/TP=0 处理 | ❌ | ✅ 条件判断 |
| 最小止损距离 | ❌ | ✅ SYMBOL_TRADE_STOPS_LEVEL |
| 挂单操作 | ❌ | ✅ Stop/Limit 全覆盖 |
| 错误处理 | ❌ | ✅ 返回值检查+日志 |
| 信号枚举 | 混用多种 | ✅ 统一 ENUM_SIGNAL |
| 日志系统 | Print 片段 | ✅ LogTrade/LogSignal/LogError |
| WarmupIndicator | ArraySetAsSeries 反转混乱 | ✅ 统一正序 |

