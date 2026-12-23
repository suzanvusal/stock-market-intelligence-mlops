# Daily Market Intelligence — 2026-12-23

- Generated: 2026-12-23 14:29 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-23 | 342.93 | 0.27% | 42.98 | Middle range (30-70) | 344.56 | 345.52 | Below both SMAs |
| MSFT | 2026-12-23 | 458.95 | 0.04% | 43.92 | Middle range (30-70) | 459.59 | 498.11 | Below both SMAs |
| QQQ | 2026-12-23 | 674.66 | -0.49% | 53.36 | Middle range (30-70) | 651.98 | 674.11 | Above both SMAs |
| RY.TO | 2026-12-23 | 262.16 | 1.21% | 39.27 | Middle range (30-70) | 264.08 | 274.52 | Below both SMAs |
| SHOP.TO | 2026-12-23 | 255.79 | 2.52% | 81.19 | High RSI (>70) | 219.21 | 218.85 | Above both SMAs |
| SPY | 2026-12-23 | 732.62 | 0.16% | 48.22 | Middle range (30-70) | 718.70 | 737.88 | Mixed / between SMAs |
| VFV.TO | 2026-12-23 | 187.75 | 0.09% | 51.12 | Middle range (30-70) | 183.84 | 186.92 | Above both SMAs |
| XEQT.TO | 2026-12-23 | 44.48 | 0.38% | 48.91 | Middle range (30-70) | 43.88 | 44.45 | Above both SMAs |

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

- **AAPL:** accuracy 0.488; balanced accuracy 0.562; test samples 41; test positive-target rate 0.415.
- **MSFT:** accuracy 0.439; balanced accuracy 0.500; test samples 41; test positive-target rate 0.439.
- **QQQ:** accuracy 0.512; balanced accuracy 0.519; test samples 41; test positive-target rate 0.512.
- **RY.TO:** accuracy 0.439; balanced accuracy 0.409; test samples 41; test positive-target rate 0.439.
- **SHOP.TO:** accuracy 0.610; balanced accuracy 0.562; test samples 41; test positive-target rate 0.561.
- **SPY:** accuracy 0.488; balanced accuracy 0.481; test samples 41; test positive-target rate 0.512.
- **VFV.TO:** accuracy 0.439; balanced accuracy 0.463; test samples 41; test positive-target rate 0.537.
- **XEQT.TO:** accuracy 0.561; balanced accuracy 0.570; test samples 41; test positive-target rate 0.488.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
