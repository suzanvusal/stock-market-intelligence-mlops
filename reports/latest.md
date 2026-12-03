# Daily Market Intelligence — 2026-12-03

- Generated: 2026-12-03 10:42 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-03 | 344.56 | -1.82% | 38.82 | Middle range (30-70) | 350.90 | 344.27 | Mixed / between SMAs |
| MSFT | 2026-12-03 | 467.28 | -1.94% | 20.19 | Low RSI (<30) | 504.80 | 516.89 | Below both SMAs |
| QQQ | 2026-12-03 | 668.97 | 0.41% | 44.87 | Middle range (30-70) | 659.24 | 699.97 | Mixed / between SMAs |
| RY.TO | 2026-12-03 | 265.19 | -1.10% | 24.85 | Low RSI (<30) | 275.59 | 278.37 | Below both SMAs |
| SHOP.TO | 2026-12-03 | 199.22 | -1.86% | 44.00 | Middle range (30-70) | 200.65 | 216.62 | Below both SMAs |
| SPY | 2026-12-03 | 735.73 | -0.42% | 41.84 | Middle range (30-70) | 734.16 | 754.61 | Mixed / between SMAs |
| VFV.TO | 2026-12-03 | 186.82 | -0.19% | 43.30 | Middle range (30-70) | 186.19 | 190.05 | Mixed / between SMAs |
| XEQT.TO | 2026-12-03 | 44.61 | 0.04% | 43.61 | Middle range (30-70) | 44.28 | 45.00 | Mixed / between SMAs |

### How to read the indicators

- **Above both SMAs:** the latest close is above both its 20-day and 50-day averages. This describes recent price positioning, not a guaranteed future direction.
- **Below both SMAs:** the latest close is below both averages.
- **Mixed / between SMAs:** the close is not above both or below both.
- **RSI below 30:** conventionally considered a low RSI reading. It does not guarantee a rebound.
- **RSI above 70:** conventionally considered a high RSI reading. It does not guarantee a reversal.
- **RSI 30-70:** the middle range under these simple thresholds.
- **Daily return:** the percentage price change for the latest bar; it can be negative even when the close is above both averages.

These labels describe historical data and are not standalone buy/sell signals.

## Baseline model experiment

- **AAPL:** accuracy 0.512; balanced accuracy 0.492; test samples 41; test positive-target rate 0.463.
- **MSFT:** accuracy 0.439; balanced accuracy 0.438; test samples 41; test positive-target rate 0.463.
- **QQQ:** accuracy 0.512; balanced accuracy 0.480; test samples 41; test positive-target rate 0.415.
- **RY.TO:** accuracy 0.585; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.537; balanced accuracy 0.538; test samples 41; test positive-target rate 0.488.
- **SPY:** accuracy 0.463; balanced accuracy 0.456; test samples 41; test positive-target rate 0.415.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.434; test samples 41; test positive-target rate 0.439.
- **XEQT.TO:** accuracy 0.585; balanced accuracy 0.612; test samples 41; test positive-target rate 0.439.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
