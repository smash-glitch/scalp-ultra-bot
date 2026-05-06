# ⚡ Scalp Ultra — EMA Cross Bot | Binance 1M

A high-speed scalping bot for **Binance Futures** that scans all USDT pairs on the 1-minute timeframe using an EMA crossover strategy. Built to run entirely in the browser with no server required.

## 🔍 Strategy

Enters trades when a fast EMA crosses over/under a slow EMA, confirming short-term momentum shifts. Exits via configurable stop-loss and take-profit levels.

- **LONG** — Fast EMA crosses above Slow EMA
- **SHORT** — Fast EMA crosses below Slow EMA

## ⚙️ Configuration

| Parameter | Description |
|---|---|
| Fast EMA | Short period EMA (e.g. 8) |
| Slow EMA | Long period EMA (e.g. 21) |
| USDT/Trade | Position size |
| Leverage | Multiplier (1x–125x) |
| Stop Loss (%) | Max loss per trade |
| Take Profit (%) | Target profit per trade |
| Max Trades | Concurrent position limit |
| Scan Speed (ms) | How fast it cycles through pairs |

## 🚀 Usage

1. Open `index.html` in your browser
2. Enter your Binance Futures **API Key** and **Secret**
3. Set your risk parameters
4. Click **CONECTAR** — bot starts scanning all USDT pairs

> ⚠️ Runs in **Paper Mode** without API keys. Switch to live mode only with a funded Binance Futures account.

## 🛠️ Tech Stack

- Vanilla JavaScript
- Binance Futures REST API
- Pure HTML/CSS — no install needed

## ⚠️ Disclaimer

Scalping is high-risk. This bot is for educational purposes. Use real funds only if you understand the risks involved.
