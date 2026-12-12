# TradeForge

TradeForge is a command-line interface (CLI) trading bot built for the Binance Testnet.

The bot supports market, limit, stop-limit, OCO, and TWAP orders. All actions and errors are recorded in `bot.log`.

## Setup Instructions

1.  **Navigate to the project folder:**
    ```bash
    cd /path/to/your/tradeforge
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install required libraries:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set API Keys:**
    You must set your API keys as environment variables in your terminal *before* running the bot.
    ```bash
    export BINANCE_API_KEY="your_api_key_here"
    export BINANCE_API_SECRET="your_secret_key_here"
    ```

## How to Run the Bot

All commands are run from the main project directory.

### Place a Market Order
Buys or sells immediately at the current market price.

**Usage:**
`python3 -m src.main market <SYMBOL> <SIDE> <QUANTITY>`

**Example:**
```bash
python3 -m src.main market BTCUSDT BUY 0.01
```

### Place a Limit Order
Buys or sells once the market reaches a specified price.

**Usage:**
`python3 -m src.main limit <SYMBOL> <SIDE> <QUANTITY> <PRICE>`

**Example:**
```bash
python3 -m src.main limit BTCUSDT BUY 0.01 60000
```

### Place a Stop-Limit Order
Places a limit order once the market price crosses a trigger (stop) price.

**Usage:**
`python3 -m src.main stoplimit <SYMBOL> <SIDE> <QUANTITY> <PRICE> <STOP_PRICE>`

**Example:**
```bash
python3 -m src.main stoplimit BTCUSDT SELL 0.01 58000 58500
```

### Place an OCO Order
Places a take-profit (limit) order and a stop-loss (stop-limit) order together; when one fills, the other is cancelled.

**Usage:**
`python3 -m src.main oco <SYMBOL> <SIDE> <QUANTITY> <PRICE> <STOP_PRICE> <STOP_LIMIT_PRICE>`

**Example:**
```bash
python3 -m src.main oco BTCUSDT SELL 0.01 62000 58000 57900
```

### Place a TWAP Order
Splits a total quantity into 10 equal market orders spread evenly over a given duration, to reduce market impact.

**Usage:**
`python3 -m src.main twap <SYMBOL> <SIDE> <TOTAL_QUANTITY> <DURATION_MINUTES>`

**Example:**
```bash
python3 -m src.main twap BTCUSDT BUY 0.1 10
```

## Note on Stop-Limit Orders

The code for `stoplimit` is implemented in `src/advanced/stop_limit.py`. It previously sent `type='STOP_LIMIT'` to the Binance API, which isn't a real Binance order type (the valid spot types are `LIMIT`, `MARKET`, `STOP_LOSS`, `STOP_LOSS_LIMIT`, `TAKE_PROFIT`, `TAKE_PROFIT_LIMIT`, and `LIMIT_MAKER`) — that's what triggered the `APIError(code=-1116): Invalid orderType` response, on the testnet or otherwise. It now sends `STOP_LOSS_LIMIT`, the correct type for this order.
