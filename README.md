# 🤖 Binance Sniper Breakout Trading Bot

A sophisticated Node.js trading bot for Binance that implements the **Smart Money Contract (SMC)** strategy with multi-timeframe analysis. This prototype feeds on live Binance data and provides trade signals based on the Sniper Breakout, Retest, and Confirmation strategy.

## 📋 Features

- **Multi-Timeframe Analysis**
  - 4H: Market bias identification (bullish/bearish trend)
  - 15M: Zone detection, BOS (Break of Structure), CHOCH (Change of Character)
  - 5M: Sniper entry confirmation with technical indicators

- **Smart Money Contract Strategy**
  - Consolidation zone detection
  - Break of Structure (BOS) identification
  - Change of Character (CHOCH) detection
  - Support and resistance level tracking

- **Technical Indicators**
  - EMA 9 & EMA 50 (trend confirmation)
  - RSI 14 (momentum analysis)
  - Custom zone detection algorithms

- **Risk Management** (2-6% Plan)
  - 1% risk per trade
  - 2% maximum daily loss limit
  - 6% maximum weekly loss limit
  - Minimum 1.5:1 Risk:Reward ratio
  - Automatic trading halt when limits reached

- **Trade Execution & Tracking**
  - Real-time Binance API integration
  - Live candle data streaming
  - Automatic position entry and exit
  - Stop Loss and Take Profit management

- **Comprehensive Reporting**
  - Daily, weekly, and overall statistics
  - Win rate tracking
  - Profit factor analysis
  - CSV and JSON export options

## 📦 Installation

### Prerequisites
- Node.js v16.0.0 or higher
- npm or yarn package manager
- Binance API credentials (API Key & Secret)

### Setup Steps

1. **Clone and Navigate**
```bash
cd "d:\education\projects\TRADING BOT VS"
```

2. **Install Dependencies**
```bash
npm install
```

3. **Configure Environment**
Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

Edit `.env` and add your Binance credentials:
```env
BINANCE_API_KEY=your_api_key_here
BINANCE_API_SECRET=your_api_secret_here
MODE=paper
DRY_RUN=true
```

4. **Generate Binance API Credentials**
   - Go to https://www.binance.com/en/account/api-management
   - Create a new API key
   - Enable "Spot & Margin Trading" permission
   - Copy your API Key and Secret to `.env`

## 🚀 Running the Bot

### Development Mode (Dry Run - No Real Trades)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```

## ⚙️ Configuration

Edit `config/config.js` to customize:

```javascript
{
  symbol: 'BNBUSDT',           // Trading pair
  timezone: 'America/New_York', // Trading timezone
  
  riskManagement: {
    dailyLossLimit: 2,         // 2% max daily loss
    weeklyLossLimit: 6,        // 6% max weekly loss
    riskPerTrade: 1,           // 1% risk per trade
    minRiskReward: 1.5         // Minimum 1:5 R:R
  },
  
  indicators: {
    ema9: 9,                   // EMA period
    ema50: 50,                 // EMA period
    rsi14: 14                  // RSI period
  },
  
  strategy: {
    minZoneSize: 0.001,        // Minimum consolidation zone size
    retestThreshold: 0.0005,   // Retest tolerance
    confirmationBars: 2,       // Confirmation candles
    bosThreshold: 0.0002       // BOS sensitivity
  }
}
```

## 📊 Strategy Explanation

### 1. Macro Bias (4H Timeframe)
- Analyzes EMA 9, EMA 50, and RSI 14 on 4-hour candles
- Determines if market is in **BULLISH** or **BEARISH** bias
- This bias filters out counter-trend trades

### 2. Zone Detection (15M Timeframe)
- Identifies consolidation zones (areas where price moved sideways)
- Detects **BOS** (Break of Structure) when price breaks zone boundaries
- Identifies **CHOCH** (Change of Character) for trend reversals
- Applies Smart Money Contract principles

### 3. Entry Confirmation (5M Timeframe)
- Waits for retest of zone boundary
- Confirms entry with EMA alignment (EMA 9 > EMA 50 for buys)
- Validates RSI doesn't indicate overbought/oversold extremes
- Ensures 5M signal aligns with 15M signal

### 4. Risk Management
- **Stop Loss**: Placed just beyond zone boundary
- **Take Profit**: Set at last Higher High (for buys) or Lower Low (for sells)
- **Position Sizing**: Calculated to maintain 1% risk per trade
- **Trading Halt**: Stops trading if daily/weekly loss limits reached

## 📈 Trade Workflow

```
1. Load live 4H, 15M, 5M candle data
   ↓
2. Analyze 4H bias (bullish/bearish)
   ↓
3. Find consolidation zones in 15M
   ↓
4. Check for BOS/CHOCH on 15M
   ↓
5. Validate signal matches in 5M
   ↓
6. Confirm minimum R:R (1:1.5)
   ↓
7. ENTER trade with position size
   ↓
8. Monitor position for SL/TP exit
   ↓
9. Close position and record trade
   ↓
10. Update daily/weekly P&L tracking
```

## 📁 Project Structure

```
src/
├── index.js                    # Main entry point
├── bot.js                      # Main bot controller
├── config/
│   └── config.js              # Configuration settings
├── api/
│   └── binanceAPI.js          # Binance API integration
├── indicators/
│   └── technicalIndicators.js # EMA, RSI calculations
├── strategy/
│   ├── sniperBreakout.js      # Main strategy engine
│   └── zoneDetection.js       # Zone, BOS, CHOCH detection
├── risk-management/
│   └── riskManager.js         # 2-6% risk management
└── reporting/
    └── tradeReporter.js       # Trade analytics & reporting
```

## 🔍 Monitoring & Reports

The bot generates real-time reports accessible in:

### Console Output
```
📈 Signal Generated:
   Type: BUY
   Confidence: 87.50%
   Entry: 612.45
   Stop Loss: 611.20
   Take Profit: 620.50

✅ Position Closed:
   Exit Price: 620.50
   Exit Reason: Take Profit Hit
   P&L: $102.45 (1.67%)
   Duration: 145 minutes
```

### Files Generated
- `logs/report_*.json` - Detailed trade report
- `logs/trades_*.csv` - Trade history in CSV format
- `logs/` directory contains all session logs

## 📊 Example Report Output

```
=== TRADING BOT REPORT ===

Symbol: BNBUSDT
Total Trades: 42
Wins: 31 | Losses: 11
Win Rate: 73.81%
Total P&L: $1,245.67 (12.46%)
Avg P&L: $29.66
Avg Risk:Reward: 1.82
Profit Factor: 2.45
Max Profit: $156.78
Max Loss: -$89.45

========================
```

## ⚠️ Important Notes

### Paper Trading (Recommended First)
- Set `DRY_RUN=true` in `.env`
- Bot will generate signals but NOT place real orders
- Perfect for testing and validation

### Live Trading (After Validation)
- Set `DRY_RUN=false` in `.env`
- Enable real order placement
- **USE SMALL AMOUNTS FIRST** to verify bot behavior
- Assume all losses when trading live

### Risk Warnings
- This bot trades with real money when enabled
- Past performance is not indicative of future results
- Always monitor the bot during trading
- Start with small position sizes
- Verify all configuration before going live

## 🛠️ Troubleshooting

### Bot won't start
- Check `.env` file has valid Binance API credentials
- Verify Node.js version is 16+
- Run `npm install` to ensure all dependencies installed

### API Connection Errors
- Verify internet connection
- Check API credentials are correct
- Ensure Binance API key has "Spot Trading" permission
- Check Binance API status: https://status.binance.com/

### No signals generated
- Check market conditions (may not meet all criteria)
- Verify candle data is loading (check console output)
- Review `config.js` strategy parameters
- Ensure timezone is correct

### Position not closing
- Manual close available via console commands
- Check if SL/TP prices are realistic
- Verify market is actively trading

## 📞 Support & Development

For issues or feature requests:
1. Check logs in `logs/` directory
2. Review console output for error messages
3. Verify configuration in `config/config.js`

## 📝 License

MIT License - See LICENSE file

## ⚡ Quick Start Command

```bash
# Copy environment template
cp .env.example .env

# Edit with your credentials
# Then run in paper trading mode
npm run dev
```

---

**Remember**: This bot is a prototype for live data analysis. Always test thoroughly in paper trading mode before using real capital. Trade at your own risk.
