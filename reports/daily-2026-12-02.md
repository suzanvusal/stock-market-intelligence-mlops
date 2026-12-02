# Daily Market Intelligence — 2026-12-02

- Generated: 2026-12-02 06:38 EST
- Purpose: educational market observation, not investment advice.
- Prices are daily adjusted OHLCV from the configured public data source.

## Watchlist overview

| Symbol | Last date | Close | Daily return | RSI (14) | RSI interpretation | SMA 20 | SMA 50 | Trend |
|---|---:|---:|---:|---:|---|---:|---:|---|
| AAPL | 2026-12-01 | 351.19 | -0.79% | 53.13 | Middle range (30-70) | 350.17 | 343.89 | Above both SMAs |
| MSFT | 2026-12-01 | 475.46 | -2.41% | 20.27 | Low RSI (<30) | 511.35 | 517.95 | Below both SMAs |
| QQQ | 2026-12-01 | 670.01 | 1.80% | 48.80 | Middle range (30-70) | 661.34 | 703.04 | Mixed / between SMAs |
| RY.TO | 2026-12-01 | 264.72 | -1.50% | 19.42 | Low RSI (<30) | 277.85 | 279.01 | Below both SMAs |
| SHOP.TO | 2026-12-01 | 201.29 | 2.69% | 43.42 | Middle range (30-70) | 201.24 | 216.74 | Mixed / between SMAs |
| SPY | 2026-12-01 | 739.05 | 0.84% | 46.13 | Middle range (30-70) | 736.48 | 755.94 | Mixed / between SMAs |
| VFV.TO | 2026-12-01 | 187.62 | 0.76% | 42.75 | Middle range (30-70) | 186.15 | 190.30 | Mixed / between SMAs |
| XEQT.TO | 2026-12-01 | 44.48 | 0.61% | 40.59 | Middle range (30-70) | 44.29 | 45.05 | Mixed / between SMAs |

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

- **AAPL:** accuracy 0.512; balanced accuracy 0.506; test samples 41; test positive-target rate 0.488.
- **MSFT:** accuracy 0.512; balanced accuracy 0.500; test samples 41; test positive-target rate 0.488.
- **QQQ:** accuracy 0.488; balanced accuracy 0.465; test samples 41; test positive-target rate 0.439.
- **RY.TO:** accuracy 0.585; balanced accuracy 0.500; test samples 41; test positive-target rate 0.415.
- **SHOP.TO:** accuracy 0.512; balanced accuracy 0.513; test samples 41; test positive-target rate 0.512.
- **SPY:** accuracy 0.463; balanced accuracy 0.457; test samples 41; test positive-target rate 0.463.
- **VFV.TO:** accuracy 0.463; balanced accuracy 0.461; test samples 41; test positive-target rate 0.488.
- **XEQT.TO:** accuracy 0.634; balanced accuracy 0.662; test samples 41; test positive-target rate 0.415.

Model metrics are historical holdout results, not a forecast guarantee or a buy/sell recommendation.

## Data retrieval issues

- None recorded.

## Notes

- Daily bars can be delayed or revised. Check timestamps and provider terms.
- Indicators summarize past prices and are not standalone decision rules.
- No transaction costs, taxes, slippage, or portfolio constraints are modeled.
