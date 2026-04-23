# Binance Trading Bot (CLI)

## Features
- Place MARKET orders
- Place LIMIT orders
- Command-line interface (CLI)
- Logging system

## Setup
pip install -r requirements.txt

## Run

### Market Order
python -m bot.cli --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

### Limit Order
python -m bot.cli --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 75000

## Logs
Check bot.log for execution history

## Notes
- Uses Binance Futures Testnet
- Errors handled and logged properly
