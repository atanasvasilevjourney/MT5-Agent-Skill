---
name: mt5-ea-development
description: Use when developing, reviewing, or debugging MQL5 Expert Advisors — EA architecture, entry conditions, SL/TP, risk management, prop firm guards, visualization, or no-repainting patterns
---

# MT5 EA Development — Best Practices

## Overview

MQL5 EAs must be deterministic, non-repainting, and prop-firm safe. Every EA follows a **state machine + daily reset** pattern with circuit breakers that protect account equity before any trade logic runs.

---

## 1. Core Architecture — State Machine

Always use an enum-based FSM for daily lifecycle management. This prevents state carryover and repainting.

```cpp
enum DAY_STATE { DS_IDLE, DS_SIGNAL_WATCH, DS_CONFIRMED, DS_IN_TRADE, DS_CLOSED, DS_SKIP_DAY };
DAY_STATE g_dayState = DS_IDLE;

void OnTick()
{
    // Circuit breakers FIRST — before any logic
    if(IsDailyLossHit())  { CloseAllTrades("Daily loss limit");  return; }
    if(IsWeeklyLossHit()) { CloseAllTrades("Weekly loss limit"); return; }

    switch(g_dayState)
    {
        case DS_IDLE:        HandleIdle();       break;
        case DS_SIGNAL_WATCH: HandleSignal();    break;
        case DS_CONFIRMED:   HandleEntry();      break;
        case DS_IN_TRADE:    ManageOpenTrade();  break;
        case DS_CLOSED:      /* done for day */  break;
        case DS_SKIP_DAY:    /* no trade */      break;
    }
}
```

### Daily Reset — Always Explicit

```cpp
void DailyReset()
{
    DeleteChartObjects();
    g_dayStartEquity = AccountInfoDouble(ACCOUNT_EQUITY);
    g_signal         = 0;
    g_entryDone      = false;
    g_partialDone    = false;
    g_tradeTicket    = 0;
    g_dayState       = DS_IDLE;
    g_consecLoss     = 0;
    g_dayLocked      = false;
    Print("=== Daily Reset | Equity: ", DoubleToString(AccountInfoDouble(ACCOUNT_EQUITY), 2), " ===");
}
```

### CTrade Setup in OnInit

```cpp
#include <Trade\Trade.mqh>
CTrade g_trade;

int OnInit()
{
    g_trade.SetExpertMagicNumber(InpMagicNumber);
    g_trade.SetDeviationInPoints(50);
    g_trade.SetTypeFilling(ORDER_FILLING_FOK);
    return INIT_SUCCEEDED;
}
```

---

## 2. Entry Conditions — Multi-Filter Confirmation

All filters must pass before entry. Use early returns.

```cpp
void CheckEntry(double atr)
{
    if(CountPositions() >= InpMaxConcurrent) return;
    if(g_dailyTradeCount >= InpMaxDailyTrades) return;
    if(!SessionOK())    return;
    if(!IsSpreadOK())   return;
    if(!IsVolumeOK())   return;   // Breakout EAs only

    // Use CLOSED bar [1] — never bar [0] (repaints)
    double close1 = iClose(_Symbol, PERIOD_M15, 1);
    double ema8[1], ema21[1];
    CopyBuffer(g_ema8Handle,  0, 1, 1, ema8);
    CopyBuffer(g_ema21Handle, 0, 1, 1, ema21);

    bool longOK  = (close1 >= g_breakoutLevel) && (ema8[0] > ema21[0]) && !g_tradedLong;
    bool shortOK = (close1 <= g_breakoutLevel) && (ema8[0] < ema21[0]) && !g_tradedShort;

    if(longOK)  OpenTrade(ORDER_TYPE_BUY,  atr);
    if(shortOK) OpenTrade(ORDER_TYPE_SELL, atr);
}
```

### No-Repainting Rule

```cpp
// ✓ CORRECT — always use closed bar
double close = iClose(_Symbol, PERIOD_M15, 1);

// ✗ WRONG — bar 0 is still forming, will repaint
double close = iClose(_Symbol, PERIOD_M15, 0);
```

### Safe Indicator Buffer Read

```cpp
double GetBuffer(int handle, int buffer, int shift)
{
    double buf[];
    if(CopyBuffer(handle, buffer, shift, 1, buf) != 1) return EMPTY_VALUE;
    return buf[0];
}
```

---

## 3. TP / SL Definition

### ATR-Based (Standard)

```cpp
void OpenTrade(ENUM_ORDER_TYPE dir, double atr)
{
    double price = (dir == ORDER_TYPE_BUY)
        ? SymbolInfoDouble(_Symbol, SYMBOL_ASK)
        : SymbolInfoDouble(_Symbol, SYMBOL_BID);

    double slDist = atr * InpATR_StopMult;
    double sl  = (dir == ORDER_TYPE_BUY) ? price - slDist : price + slDist;
    double tp1 = (dir == ORDER_TYPE_BUY) ? price + slDist * InpTP1_RR : price - slDist * InpTP1_RR;
    double tp2 = (dir == ORDER_TYPE_BUY) ? price + slDist * InpTP2_RR : price - slDist * InpTP2_RR;

    // Enforce broker minimum stop distance
    double minStop = SymbolInfoInteger(_Symbol, SYMBOL_TRADE_STOPS_LEVEL) * _Point;
    if(MathAbs(price - sl) < minStop)
        sl = (dir == ORDER_TYPE_BUY) ? price - minStop * 1.5 : price + minStop * 1.5;

    sl  = NormalizeDouble(sl,  _Digits);
    tp1 = NormalizeDouble(tp1, _Digits);
    tp2 = NormalizeDouble(tp2, _Digits);

    double lots = CalcLotSize(MathAbs(price - sl) / _Point);
    if(lots <= 0) return;

    // Split into two positions: TP1 and TP2
    g_trade.Buy(lots / 2, _Symbol, 0, sl, tp1, InpEAComment + "_TP1");
    g_trade.Buy(lots / 2, _Symbol, 0, sl, tp2, InpEAComment + "_TP2");
}
```

### Mean-Reversion (SMA as target)

```cpp
// SL = bar low/high ± ATR buffer
// TP1 = SMA mean price (primary reversion target)
// TP2 = SMA ± ATR × multiplier (extended target)
double sl  = NormalizeDouble(barLow  - atr * InpSLMulti, _Digits);
double tp1 = NormalizeDouble(meanPrice, _Digits);
double tp2 = NormalizeDouble(meanPrice + atr * InpTP2Multi, _Digits);
```

---

## 4. Risk Management — Position Sizing

```cpp
double CalcLotSize(double slPips)
{
    if(slPips <= 0) return 0;

    double equity    = AccountInfoDouble(ACCOUNT_EQUITY);
    double riskMoney = equity * InpRiskPercent / 100.0;

    double tickVal   = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_VALUE);
    double tickSize  = SymbolInfoDouble(_Symbol, SYMBOL_TRADE_TICK_SIZE);
    double pipValue  = (tickVal / tickSize) * _Point;
    if(pipValue <= 0) return 0;

    double lots    = riskMoney / (slPips * pipValue);
    double minLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MIN);
    double maxLot  = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_MAX);
    double lotStep = SymbolInfoDouble(_Symbol, SYMBOL_VOLUME_STEP);

    lots = MathFloor(lots / lotStep) * lotStep;
    lots = MathMax(lots, minLot);
    lots = MathMin(lots, maxLot);
    return lots;
}
```

### Partial Close + Trail After TP1

```cpp
void ManageOpenTrade()
{
    // TP1 hit (position auto-closed by broker)
    if(!g_tp1Hit && !PositionSelectByTicket(g_ticket1) && g_ticket1 > 0)
    {
        g_tp1Hit = true;
        // Move TP2 SL to breakeven + 5 pips
        if(PositionSelectByTicket(g_ticket2))
        {
            double openPrice = PositionGetDouble(POSITION_PRICE_OPEN);
            bool isLong      = (PositionGetInteger(POSITION_TYPE) == POSITION_TYPE_BUY);
            double bePips    = 5.0 * _Point * 10.0;
            double newSL     = isLong ? openPrice + bePips : openPrice - bePips;
            g_trade.PositionModify(g_ticket2, NormalizeDouble(newSL, _Digits),
                                   PositionGetDouble(POSITION_TP));
        }
    }

    // ATR trailing stop on TP2 after TP1 hit
    if(g_tp1Hit && PositionSelectByTicket(g_ticket2))
    {
        double atr     = GetBuffer(g_atrHandle, 0, 1);
        double trailDist = atr * InpTrailMulti;
        double curSL   = PositionGetDouble(POSITION_SL);
        bool isLong    = (PositionGetInteger(POSITION_TYPE) == POSITION_TYPE_BUY);
        double bid     = SymbolInfoDouble(_Symbol, SYMBOL_BID);

        if(isLong)
        {
            double newSL = NormalizeDouble(bid - trailDist, _Digits);
            if(newSL > curSL + _Point)
                g_trade.PositionModify(g_ticket2, newSL, PositionGetDouble(POSITION_TP));
        }
    }
}
```

---

## 5. Prop Firm Guards

### Daily & Weekly Loss Halt

```cpp
input double InpMaxDailyLoss   = 2.0;  // % of equity — prop firm daily limit
input double InpMaxWeeklyLoss  = 4.0;  // % of equity — prop firm weekly limit

bool IsDailyLossHit()
{
    double equity  = AccountInfoDouble(ACCOUNT_EQUITY);
    double lossPct = (g_dayStartEquity - equity) / g_dayStartEquity * 100.0;
    return (lossPct >= InpMaxDailyLoss);
}

bool IsWeeklyLossHit()
{
    double equity  = AccountInfoDouble(ACCOUNT_EQUITY);
    double lossPct = (g_weekStartEquity - equity) / g_weekStartEquity * 100.0;
    return (lossPct >= InpMaxWeeklyLoss);
}
```

### Consecutive Loss Lock

```cpp
input bool InpUseConsecLock  = true;
input int  InpMaxConsecLoss  = 2;   // Lock after 2 consecutive losses

// After each close: increment g_consecLoss on loss, reset on win
// If g_consecLoss >= InpMaxConsecLoss → g_dayLocked = true → no new entries
```

### Session / News Block

```cpp
bool SessionOK()
{
    MqlDateTime dt;
    TimeToStruct(TimeCurrent(), dt);
    int hour = dt.hour;

    if(InpUseSession && (hour < InpSessionStart || hour >= InpSessionEnd))
        return false;

    // Block NY open volatility
    if(InpAvoidNYOpen && hour >= InpNYBlockStart && hour < InpNYBlockEnd)
        return false;

    return true;
}
```

### Spread Guard

```cpp
bool IsSpreadOK()
{
    double spread = (SymbolInfoDouble(_Symbol, SYMBOL_ASK) -
                     SymbolInfoDouble(_Symbol, SYMBOL_BID)) / _Point / 10.0;
    return (spread <= InpMaxSpreadPips);
}
```

---

## 6. Visualization — Non-Repainting

Always use an `g_objPrefix` (e.g. `"DTM_"`) and delete before recreating. All objects anchored to closed bars or fixed prices.

```cpp
// Entry arrow (use closed bar time, not TimeCurrent for historical accuracy)
void DrawEntryArrow(ENUM_ORDER_TYPE dir, double price)
{
    string name = g_objPrefix + "Entry";
    ObjectDelete(0, name);
    ObjectCreate(0, name, OBJ_ARROW, 0, iTime(_Symbol, PERIOD_CURRENT, 1), price);
    ObjectSetInteger(0, name, OBJPROP_ARROWCODE, (dir == ORDER_TYPE_BUY) ? 233 : 234);
    ObjectSetInteger(0, name, OBJPROP_COLOR,     (dir == ORDER_TYPE_BUY) ? clrLime : clrRed);
    ObjectSetInteger(0, name, OBJPROP_WIDTH, 3);
}

// Horizontal price level (SL/TP/mean)
void DrawHLine(string name, double price, color clr, ENUM_LINE_STYLE style = STYLE_DASH)
{
    ObjectDelete(0, name);
    ObjectCreate(0, name, OBJ_HLINE, 0, 0, price);
    ObjectSetInteger(0, name, OBJPROP_COLOR, clr);
    ObjectSetInteger(0, name, OBJPROP_STYLE, style);
    ObjectSetInteger(0, name, OBJPROP_WIDTH, 1);
}

// Box (e.g. ORB range, Asian session)
void DrawBox(string name, datetime t1, datetime t2, double hi, double lo, color clr)
{
    ObjectDelete(0, name);
    ObjectCreate(0, name, OBJ_RECTANGLE, 0, t1, hi, t2, lo);
    ObjectSetInteger(0, name, OBJPROP_COLOR,        clr);
    ObjectSetInteger(0, name, OBJPROP_FILL,         true);
    ObjectSetInteger(0, name, OBJPROP_BACK,         true);
    ObjectSetInteger(0, name, OBJPROP_TRANSPARENCY, 80);
}

// Clean up all EA objects
void DeleteChartObjects()
{
    for(int i = ObjectsTotal(0) - 1; i >= 0; i--)
    {
        string nm = ObjectName(0, i);
        if(StringFind(nm, g_objPrefix) == 0) ObjectDelete(0, nm);
    }
}
```

### Dashboard Comment Panel

```cpp
void UpdateDashboard(string status)
{
    double equity = AccountInfoDouble(ACCOUNT_EQUITY);
    double dayPnl = equity - g_dayStartEquity;
    string s = "\n+==============================+\n";
    s += "|  " + InpEAComment + "\n";
    s += "+==============================+\n";
    s += "| Status  : " + status + "\n";
    s += "| Equity  : " + DoubleToString(equity, 2) + "\n";
    s += "| Day P&L : " + DoubleToString(dayPnl, 2) + "\n";
    s += "+==============================+\n";
    Comment(s);
}
```

---

## 7. Utility Functions

```cpp
// Count open positions by magic number
int CountPositions()
{
    int count = 0;
    for(int i = 0; i < PositionsTotal(); i++)
        if(PositionGetTicket(i) > 0 &&
           PositionGetInteger(POSITION_MAGIC) == InpMagicNumber &&
           PositionGetString(POSITION_SYMBOL) == _Symbol)
            count++;
    return count;
}

// Close all positions by magic
void CloseAllTrades(string reason = "")
{
    for(int i = PositionsTotal() - 1; i >= 0; i--)
    {
        ulong ticket = PositionGetTicket(i);
        if(PositionGetInteger(POSITION_MAGIC) == InpMagicNumber)
        {
            g_trade.PositionClose(ticket);
            Print("Closed #", ticket, " reason: ", reason);
        }
    }
}

// Parse "HH:MM" string to hour + minute
bool ParseTime(string timeStr, int &hour, int &minute)
{
    string parts[];
    if(StringSplit(timeStr, ':', parts) != 2) return false;
    hour   = (int)StringToInteger(parts[0]);
    minute = (int)StringToInteger(parts[1]);
    return true;
}

// Volume breakout filter
bool IsVolumeOK()
{
    long vol[];
    ArraySetAsSeries(vol, true);
    if(CopyTickVolume(_Symbol, PERIOD_M15, 1, InpVolumeAvgBars + 1, vol) < InpVolumeAvgBars + 1)
        return true;
    long sum = 0;
    for(int i = 1; i <= InpVolumeAvgBars; i++) sum += vol[i];
    return (vol[0] > (double)sum / InpVolumeAvgBars * InpVolumeMult);
}
```

---

## Quick Reference

| Topic | Rule |
|---|---|
| Bar index | Always use `[1]` (closed bar). Never `[0]` |
| Lot sizing | Risk % × Equity ÷ (SL pips × pip value) |
| Daily guard | Check `IsDailyLossHit()` first line of OnTick |
| TP1 | Partial close 50%, move TP2 SL to breakeven |
| TP2 | ATR trailing stop after TP1 |
| Spread | Check before every entry |
| Session | Block NY open, Asian session if scalping |
| Objects | Prefix all, delete before recreate |
| Indicators | Use `GetBuffer()` wrapper, check `!= EMPTY_VALUE` |
| OnInit | Set magic, deviation, filling type |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Using `iClose[0]` for signals | Use `iClose[1]` always |
| No min stop distance check | Validate `MathAbs(price-sl) >= SYMBOL_TRADE_STOPS_LEVEL * _Point` |
| Lot size ignores `VOLUME_STEP` | Always `MathFloor(lots / lotStep) * lotStep` |
| Objects accumulate | Always `ObjectDelete` before `ObjectCreate` |
| No daily equity reset | Call `DailyReset()` at session open every day |
| Circuit breakers after trade logic | Move `IsDailyLossHit()` to top of OnTick |
