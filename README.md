# Gold Grid Strategy EA

A sophisticated MetaTrader 5 Expert Advisor implementing an automated grid trading strategy specifically optimized for Gold (XAUUSD) market dynamics.

## 📋 Description

The Gold Grid Strategy EA is an algorithmic trading system designed to capitalize on Gold's price oscillations within a defined range. This Expert Advisor employs a systematic approach to place sell orders at predetermined price levels, creating a "grid" of trading opportunities.

### What Makes This EA Unique

**🎯 Range-Focused Approach**: Unlike traditional grid systems that operate indefinitely, this EA focuses specifically on the $3000-$3600 Gold price range, where historical data shows significant support and resistance levels.

**💡 Sell-Only Strategy**: The EA exclusively places sell orders, making it ideal for ranging or slightly bearish market conditions. This approach is based on the premise that Gold often experiences pullbacks from psychological resistance levels.

**⚡ Precision Execution**: Each grid level is precisely calculated with $10 intervals, ensuring systematic coverage of the entire range without gaps or overlaps.

### Market Philosophy

This strategy is built on several key market observations:
- Gold exhibits mean-reverting behavior within established ranges
- Psychological price levels (round numbers) often act as temporary resistance
- Small, consistent profits can compound effectively over time
- Grid strategies perform well in sideways or mildly trending markets

### Risk Profile

- **Strategy Type**: Range-bound, mean reversion
- **Market Bias**: Neutral to slightly bearish
- **Time Horizon**: Short to medium-term holds
- **Risk Level**: Moderate to High (due to no stop losses)
- **Capital Requirements**: Moderate (requires buffer for multiple positions)

## 📈 Strategy Overview

This EA implements a **sell-only grid strategy** for Gold trading within a defined price range. The strategy places sell orders at regular intervals (every $10) and closes them when price moves favorably by $9.

### Key Features
- ✅ **Grid-based Trading**: Automatic sell orders every $10 increment
- ✅ **Range-bound Strategy**: Operates within $3000-$3600 range
- ✅ **Fixed Take Profit**: $9 profit target per trade
- ✅ **Position Management**: Prevents duplicate orders at same levels
- ✅ **Configurable Parameters**: Customizable lot size, grid spacing, and limits

## 🔧 Configuration Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `LotSize` | 0.1 | Trading volume for each order |
| `GridStep` | 10.0 | Distance between grid levels ($) |
| `MinPrice` | 3000.0 | Minimum price for grid range |
| `MaxPrice` | 3600.0 | Maximum price for grid range |
| `TakeProfitPoints` | 900 | Take profit in points (900 = $9) |
| `MaxOrders` | 20 | Maximum number of concurrent orders |
| `EA_Comment` | "Gold Grid" | Comment prefix for trade identification |

## 📊 How It Works

1. **Grid Level Calculation**: Creates grid levels from $3000 to $3600 every $10
   - Example levels: 3010, 3020, 3030, 3040, 3050, etc.

2. **Order Placement**: When price approaches a grid level (within $5), places a sell order

3. **Take Profit**: Each sell order targets $9 profit below entry price
   - Example: Sell at 3010 → TP at 3001

4. **Risk Management**: 
   - No stop loss (typical for grid strategies)
   - Maximum order limit to control exposure
   - Range-bound operation only

## ⚠️ Risk Warning

**Grid trading carries significant risks:**
- Potential for large drawdowns during strong trending markets
- No stop loss protection
- Multiple positions can accumulate losses
- Requires sufficient account balance to withstand adverse price movements

**Always test thoroughly on demo accounts before live trading.**

## 🚀 Installation & Setup

### Prerequisites
- MetaTrader 5 platform
- Gold (XAUUSD) trading account
- Sufficient account balance for grid trading

### Installation Steps

1. **Download the EA file**
   ```
   Gold_Grid_EA.mq5
   ```

2. **Install in MT5**
   - Copy file to: `MT5_Data_Folder/MQL5/Experts/`
   - Or use MetaEditor: File → Open → Select the .mq5 file

3. **Compile the Code**
   - Open in MetaEditor (F4)
   - Press F7 to compile
   - Check for any compilation errors

4. **Attach to Chart**
   - Open Gold (XAUUSD) chart
   - Drag EA from Navigator to chart
   - Configure parameters as needed
   - Enable "Allow automated trading"

## 🧪 Testing Recommendations

### Strategy Tester Setup
- **Symbol**: XAUUSD
- **Timeframe**: M1 or M5
- **Test Period**: Choose period with price within 3000-3600 range
- **Model**: "Every tick based on real ticks" for accurate results

### Recommended Test Parameters
```
LotSize = 0.01          // Small size for testing
GridStep = 10.0         // Keep default
MinPrice = 3000.0       // Adjust based on test data
MaxPrice = 3600.0       // Adjust based on test data
TakeProfitPoints = 900  // $9 target
MaxOrders = 10          // Lower limit for testing
```

## 📈 Backtesting Results

*Add your backtesting results here after testing*

## 🔄 Version History

### v1.0 (Current)
- Initial release
- Basic grid functionality
- Sell-only strategy
- Fixed $9 take profit
- Range-bound operation (3000-3600)

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements:
- Additional risk management features
- Buy grid implementation
- Dynamic grid sizing
- Enhanced position management

## 📝 License

This project is for educational purposes. Use at your own risk.

## 📞 Support

For questions or issues:
- Create an issue in this repository
- Test thoroughly before live trading
- Always use proper risk management

## ⚡ Quick Start Example

```mql5
// Basic setup for $1000 account
LotSize = 0.01
GridStep = 10.0
MaxOrders = 5
TakeProfitPoints = 900
```

---

**Disclaimer**: Trading involves substantial risk. Past performance does not guarantee future results. Always trade responsibly and within your risk tolerance.
