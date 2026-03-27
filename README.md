# mt5-ea-development

A Claude Code skill for **MT5 Expert Advisor development** with MQL5 best practices.

## What it covers

- **Core architecture** — State machine pattern, daily reset, CTrade setup
- **Entry conditions** — Multi-filter confirmation, no-repainting rules (always use bar [1])
- **TP / SL** — ATR-based dynamic stops, R:R multipliers, mean-reversion targets
- **Risk management** — Risk % lot sizing formula, partial closes, ATR trailing stop
- **Prop firm guards** — Daily/weekly loss halt, consecutive loss lock, session blocks, spread filter
- **Visualization** — Non-repainting arrows, boxes, HLines, dashboard comment panel
- **Utilities** — `GetBuffer()`, `CalcLotSize()`, `CloseAllTrades()`, `ParseTime()`, `IsVolumeOK()`

## Install

```bash
npx skillfish add atanasvasilevjourney/mt5-ea-development
```

## Usage

Claude Code will auto-load this skill when you're working on MQL5 EA files. Trigger phrases:
- "build an EA for..."
- "create a prop firm EA..."
- "add risk management to my MT5 EA"
- "fix repainting in my indicator"

## Source

Built from real production EAs (MNQ, Gold, USDJPY) traded on prop firm accounts.
