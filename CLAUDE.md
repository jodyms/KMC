# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a MetaTrader 5 (MT5) Expert Advisor (EA) called "KMC" (Key Moving Close strategy) that implements a candle close trading strategy with advanced features including swing high/low stop losses, EMA trend filtering, and martingale position management.

## Development Commands

### Building the Project
```bash
# Compile the MQL5 Expert Advisor
# Note: This requires MetaTrader 5 Terminal with MQL5 IDE
# Open KMC.mq5 in MetaEditor and compile (F7 key)
# The compiled .ex5 file will be generated automatically
```

### Testing
```bash
# Strategy testing is done through MT5 Terminal's Strategy Tester
# Access via: Tools -> Strategy Tester or Ctrl+R
# Select KMC.ex5 for backtesting
```

### File Structure
- `KMC.mq5` - Main Expert Advisor source code
- `KMC.mqproj` - MQL5 project configuration file
- `KMC.ex5` - Compiled Expert Advisor (generated after compilation)

## Architecture Overview

### Core Trading Logic
The EA implements a candle pattern-based strategy with the following key components:

**Signal Generation (Lines 582-776):**
- Bullish signals: Close > Open (green candles)
- Bearish signals: Close < Open (red candles)
- Doji candles are ignored (no trading signal)

**Entry Execution (Lines 636-770):**
- BUY orders on bullish candles
- SELL orders on bearish candles
- Market execution at current ask/bid prices

### Risk Management System

**Stop Loss Strategies:**
1. **Swing High/Low Method** (default): Finds recent swing points over `SwingLookback` period
2. **Candle Method**: Uses signal candle's high/low
3. **Tolerance**: Adds `StopLossTolerancePips` as safety buffer

**Take Profit Options:**
1. **Static TP**: Uses `RiskToRewardRatio` (default 2.0 = 2x SL distance)
2. **Dynamic TP**: Closes positions on EMA crossover signals

**Martingale System:**
- Optional position sizing on losing trades
- Configurable multiplier (default 2.0x)
- Maximum level limits
- Reset on profitable trades

### Trend Filtering

**EMA Filter (Lines 255-285):**
- Fast EMA (default 21 period) vs Slow EMA (default 34 period)
- Uptrend: Fast EMA > Slow EMA
- Downtrend: Fast EMA < Slow EMA
- Filters signals to trade with trend direction

### Key Functions

**Main Entry Points:**
- `OnInit()`: EA initialization and parameter validation
- `OnTick()`: Real-time tick processing and trade management
- `OnDeinit()`: EA cleanup and resource release

**Trading Functions:**
- `AnalyzeCandleAndTrade()`: Main signal analysis and execution
- `CheckEMATrend()`: EMA trend filtering logic
- `FindSwingHigh()/FindSwingLow()`: Swing point detection
- `CheckLastTradeResult()`: Martingale position management

**Utility Functions:**
- `IsNewBar()`: Prevents multiple executions per bar
- `PositionExists()`: Checks for open positions
- `CheckEMACrossAndClosePositions()`: Dynamic TP management

### Parameter Groups

**Basic Settings:**
- `LotSize`: Base position size
- `MagicNumber`: Unique EA identifier
- `Slippage`: Maximum acceptable slippage
- `RiskToRewardRatio`: R:R ratio for static TP

**Stop Loss Settings:**
- `UseSwingHL`: Toggle between swing and candle SL
- `SwingLookback`: Period for swing detection (5-50 recommended)
- `StopLossTolerancePips`: Safety buffer in pips

**Martingale Settings:**
- `UseMartingale`: Enable martingale system
- `MartingaleMultiplier`: Lot size multiplier
- `MaxMartingaleLevel`: Maximum martingale levels (0 = unlimited)

**EMA Trend Filter:**
- `UseEMAFilter`: Enable EMA trend filtering
- `EMA_Fast`/`EMA_Slow`: EMA periods
- `EMA_AppliedPrice`: Price calculation method

## Configuration Notes

- The EA is designed for forex trading but can work on any MT5 symbol
- Default settings are optimized for H1-H4 timeframes
- EMA filtering is enabled by default and recommended
- Martingale is disabled by default due to high risk
- Stop loss swing detection works best with `SwingLookback` between 5-20 candles

## Development Considerations

- All price calculations use symbol-specific point values and digit precision
- The EA includes comprehensive error handling and validation
- Position management uses MQL5's CTrade class for reliable execution
- Historical deal analysis tracks trade results for martingale calculations
- Resource management ensures proper indicator handle cleanup on EA removal