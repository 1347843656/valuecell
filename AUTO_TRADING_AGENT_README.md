# Auto Trading Agent Guide

This guide explains how to use the ValueCell Auto Trading Agent for both **paper trading** (simulated) and **real market trading**.

## Table of Contents
- [Overview](#overview)
- [Paper Trading (Simulated)](#paper-trading-simulated)
- [Real Market Trading](#real-market-trading)
- [Configuration](#configuration)
- [Safety Guidelines](#safety-guidelines)

---

## Overview

The Auto Trading Agent supports multiple trading modes:
- **Paper Trading**: Simulated trading with virtual money (default, safe for testing)
- **Real Market Trading**: Live trading with real money on supported exchanges

### Supported Exchanges

| Exchange | Status | Implementation |
|----------|--------|----------------|
| Paper Trading | ✅ Ready | Fully functional simulation |
| Binance | ⚠️ Template Only | Requires implementation |
| OKX | ⚠️ Template Only | Requires implementation |

---

## Paper Trading (Simulated)

Paper trading allows you to test strategies without risking real money.

### Features
- Simulated order execution
- Virtual portfolio management
- Real-time market data
- No real money at risk

### Configuration

The paper trading settings are configured in `python/configs/agents/auto_trading_agent.yaml`:

```yaml
trading:
  default_initial_capital: 100000      # Starting virtual capital (USD)
  default_risk_per_trade: 0.02         # Risk 2% per trade
  default_max_positions: 3             # Maximum concurrent positions
  default_check_interval: 60           # Check interval in seconds
  max_symbols: 10                      # Maximum symbols to track
  max_concurrent_instances: 10         # Max parallel agent instances
```

### Usage

1. **Start the ValueCell application**:
   ```bash
   bash start.sh
   ```

2. **Access the UI**: Open http://localhost:1420

3. **Select Auto Trading Agent** from the agent list

4. **Configure your trading strategy**:
   - Initial capital: $100,000 (default)
   - Risk per trade: 2%
   - Maximum positions: 3

5. **Start trading**: The agent will simulate trades based on your strategy

### Example Paper Trading Workflow

```
1. Agent analyzes market data
2. Identifies trading opportunity (e.g., BTC-USDT)
3. Simulates buy order: 0.5 BTC @ $45,000
4. Tracks position in virtual portfolio
5. Simulates sell order when conditions met
6. Records profit/loss (all virtual)
```

---

## Real Market Trading

**⚠️ WARNING: Real market trading involves real money and real risk!**

### Prerequisites

Before enabling real market trading:

1. **API Keys**: Obtain trading API keys from your exchange
2. **Permissions**: Enable trading permissions on your API keys
3. **IP Whitelist**: Add your IP address to the exchange's whitelist (recommended)
4. **Testing**: Thoroughly test with paper trading first
5. **Risk Management**: Never risk more than you can afford to lose

### Supported Exchanges

#### OKX Exchange

The OKX exchange adapter template has been created at:
`python/valuecell/agents/auto_trading_agent/exchanges/okx_exchange.py`

**Status**: Template only - requires implementation

**To implement OKX trading**:

1. **Install OKX SDK**:
   ```bash
   pip install okx
   ```

2. **Get API credentials from OKX**:
   - Visit: https://www.okx.com/account/my-api
   - Create API key with Trading permissions
   - Save: API Key, Secret Key, and Passphrase
   - Whitelist your IP address (recommended)

3. **Add credentials to `.env`**:
   ```bash
   # OKX API Configuration
   OKX_API_KEY=your_api_key_here
   OKX_API_SECRET=your_secret_key_here
   OKX_API_PASSPHRASE=your_passphrase_here
   OKX_DEMO_MODE=true  # Set to false for live trading
   ```

4. **Implement the OKX adapter**:
   - Open `okx_exchange.py`
   - Search for `TODO` comments (60+ implementation points)
   - Implement each method using OKX API v5
   - Follow the documentation: https://www.okx.com/docs-v5/en/

5. **Key methods to implement**:
   ```python
   # Connection
   async def connect() -> bool

   # Account
   async def get_balance() -> Dict[str, float]
   async def get_asset_balance(asset: str) -> float

   # Trading
   async def place_order(...) -> Order
   async def execute_buy(...) -> Order
   async def execute_sell(...) -> Order

   # Market data
   async def get_current_price(symbol: str) -> float

   # Positions
   async def get_open_positions() -> Dict
   ```

6. **Example OKX initialization** (after implementation):
   ```python
   from valuecell.agents.auto_trading_agent.exchanges import OKXExchange

   exchange = OKXExchange(
       api_key=os.getenv("OKX_API_KEY"),
       api_secret=os.getenv("OKX_API_SECRET"),
       passphrase=os.getenv("OKX_API_PASSPHRASE"),
       demo=True,  # Start with demo mode!
       account_type="1"  # 1=Spot, 3=Futures, 5=Margin
   )

   await exchange.connect()
   ```

#### Binance Exchange

**Status**: Template exists but incomplete

Location: `python/valuecell/agents/auto_trading_agent/exchanges/binance_exchange.py`

Follow similar steps as OKX to implement Binance trading.

---

## Configuration

### Agent Configuration

Edit `python/configs/agents/auto_trading_agent.yaml`:

```yaml
auto_trading_agent:
  name: "Auto Trading Agent"
  description: "Automated trading with technical analysis"

  # Trading parameters
  trading:
    default_initial_capital: 100000
    default_risk_per_trade: 0.02
    default_max_positions: 3
    default_check_interval: 60
    max_symbols: 10
    max_concurrent_instances: 10

  # Market data source
  market_data:
    provider: "yfinance"  # or "xueqiu" with XUEQIU_TOKEN
    update_interval: 60
```

### Exchange Selection

To switch between paper and real trading, modify the agent initialization:

```python
# Paper trading (default)
from valuecell.agents.auto_trading_agent.exchanges import PaperTrading
exchange = PaperTrading(initial_capital=100000)

# Real trading (OKX)
from valuecell.agents.auto_trading_agent.exchanges import OKXExchange
exchange = OKXExchange(
    api_key=your_key,
    api_secret=your_secret,
    passphrase=your_passphrase,
    demo=False  # ⚠️ LIVE TRADING
)
```

---

## Safety Guidelines

### For Paper Trading
✅ Safe to experiment
✅ Test all strategies
✅ No financial risk
✅ Learn trading concepts

### For Real Market Trading

⚠️ **CRITICAL SAFETY RULES**:

1. **Start with Demo Mode**:
   - Always use `demo=True` first
   - Test thoroughly in demo environment
   - Only switch to live after extensive testing

2. **Use Small Amounts**:
   - Start with minimal capital
   - Never trade more than you can afford to lose
   - Use stop-loss orders

3. **API Key Security**:
   - Never share your API keys
   - Use IP whitelisting
   - Disable withdrawal permissions on trading keys
   - Rotate keys regularly

4. **Risk Management**:
   - Set `default_risk_per_trade` conservatively (1-2%)
   - Limit `default_max_positions` (3-5)
   - Use stop-loss and take-profit orders
   - Monitor positions regularly

5. **Testing Checklist**:
   ```
   ☐ Test all strategies in paper trading
   ☐ Test in exchange demo mode
   ☐ Verify order execution logic
   ☐ Test error handling
   ☐ Test connection failures
   ☐ Set up position limits
   ☐ Configure risk parameters
   ☐ Enable monitoring/alerts
   ```

6. **Monitor Your Trades**:
   - Check positions daily
   - Review trade logs
   - Monitor API rate limits
   - Watch for connection issues

7. **Legal Compliance**:
   - Ensure trading is legal in your jurisdiction
   - Understand tax implications
   - Follow exchange terms of service
   - Maintain trade records

---

## Implementation Status

### ✅ Completed
- Paper trading exchange (fully functional)
- OKX exchange template (ready for implementation)
- Binance exchange template (partial)
- Exchange adapter architecture
- Order management system
- Position tracking

### ⚠️ Requires Implementation
- OKX API integration (60+ TODO markers)
- Binance API integration
- Real-time WebSocket connections
- Advanced order types (stop-loss, take-profit)
- Multi-exchange support
- Risk management automation

### 🔮 Future Enhancements
- Bybit exchange support
- Coinbase exchange support
- Portfolio rebalancing
- Advanced analytics
- Backtesting framework

---

## Troubleshooting

### Paper Trading Issues

**Problem**: Agent not executing trades
**Solution**: Check agent configuration and market data connection

**Problem**: Unrealistic results
**Solution**: Paper trading uses simplified execution model

### Real Trading Issues

**Problem**: API connection failed
**Solution**:
- Verify API keys in .env
- Check IP whitelist
- Confirm API permissions

**Problem**: Orders rejected
**Solution**:
- Check account balance
- Verify trading limits
- Review exchange status

**Problem**: Rate limit errors
**Solution**:
- Reduce check_interval
- Implement request throttling
- Check exchange rate limits

---

## Additional Resources

- **OKX API Documentation**: https://www.okx.com/docs-v5/en/
- **Binance API Documentation**: https://binance-docs.github.io/apidocs/
- **ValueCell Documentation**: See main README.md
- **Trading Strategies**: Research before implementing

---

## Disclaimer

**This software is for educational and research purposes.**

- Trading cryptocurrencies involves substantial risk
- Past performance does not guarantee future results
- You are responsible for your own trading decisions
- The authors are not responsible for any financial losses
- Always do your own research (DYOR)
- Consult with a financial advisor before trading

**By using real market trading features, you acknowledge that you understand and accept these risks.**

---

## Support

For issues or questions:
1. Check the main README.md
2. Review the code documentation
3. Open an issue on GitHub
4. Test thoroughly before live trading

**Remember**: Start with paper trading, move to demo mode, then carefully proceed to live trading with small amounts.
