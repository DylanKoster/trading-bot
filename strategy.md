# Cost-aware long-term trend strategy

This project is a research bot with an optional, explicitly gated Alpaca automatic execution runner. It evaluates daily bars, places strategy orders only when live mode is enabled, and tracks the positions and orders it opened. It does not promise profits. Backtests are hypothetical: historical data can be wrong, markets change, and live execution adds spreads, latency, partial fills, taxes, and outages.

## Design goal

The signal model is long-only and uses daily EMA, RSI, ATR, and a rising 200-day SMA trend filter. Automatic entries, exits, and candidate rankings use completed daily bars; quotes are used for order pricing and broker stop management. The scanner can rotate out of a weaker holding when a stronger eligible candidate clears the configured score advantage. It is intended for unleveraged stocks first, with spot crypto as an optional higher-risk research experiment. The scanner risks a fixed fraction of equity per position and refuses to open a position when the order cannot fit the buying-power budget.

## Entry

In the backtest, a completed daily close schedules a buy for the next bar's open when all conditions hold. The automatic runner uses the same completed-bar signal and submits only during regular market hours:

1. The close is above the 200-day SMA, and that average is higher than it was 20 sessions ago: the long-term trend is positive.
2. 10-day EMA is above the 30-day EMA: the shorter-term trend is also positive.
3. RSI(14) is between 45 and 68: momentum is positive but not extremely extended.
4. ATR(14) exists: volatility is available for sizing and the stop.

The backtest's next-open execution avoids look-ahead bias from using a closing price that was not known at order time. Its trailing stop is checked against each day's low before being updated from that day's close, so the close cannot create a stop that is then tested against an earlier low from the same bar.

## Exit and risk

- Initial stop: entry price minus 2.5 ATR.
- Trailing stop: the highest closing price since entry minus 2.5 ATR. It only moves upward.
- Indicator exit: the backtest schedules an exit for the next open when the fast EMA falls below the slow EMA. High RSI alone does not close a winning position. The live runner applies the completed-bar exit during regular market hours and can also exit to rotate into a stronger candidate.
- Position sizing: the smaller of (a) `riskPerTrade` of current equity divided by the ATR stop distance, (b) `maxPositionPct` of equity, and (c) the remaining portfolio/buying-power budget. The default automatic stock configuration risks 0.5% per trade, allows up to 50% total long allocation across at most 5 positions, with a 10% per-position cap. Stocks are whole-share by default; crypto can use decimals.
- No leverage, shorting, pyramiding, or overnight financing is modeled.

## Fees and execution assumptions

Every buy and sell includes the configured platform fee and price slippage. A monthly platform fee, if configured, is charged on the first bar of each calendar month. The default stock profile estimates zero commission for Alpaca US equity orders. The default crypto profile uses Kraken Pro spot entry-tier taker pricing: 0.80%; maker pricing is available as a separate profile.

The model uses a conservative taker-like assumption for market/open and stop fills. It does not assume maker rebates, tax treatment, dividends, bid/ask spread beyond the slippage setting, or favorable partial fills.

## What to validate before risking money

Run the strategy on multiple symbols and market regimes, keep a true out-of-sample period, vary fees/slippage, and compare with buy-and-hold. Paper trade for long enough to observe rejected orders, data gaps, and execution differences. If a result is only profitable before fees or only on the supplied sample, it is not evidence of a durable edge.
