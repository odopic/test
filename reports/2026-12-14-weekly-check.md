# Weekly Performance Honesty Check — 2026-12-14

Reporting only. No trading action taken.

## 1. Closed trades

- Total closed trades: **88**
- Wins: 34 (38.64%)
- Losses: 54 (61.36%)

## 2. Averages and expectancy

- Average win: **+$32.31**
- Average loss: **-$12.37**
- Expectancy per trade: win_rate × avg_win + loss_rate × avg_loss = 0.3864 × 32.31 + 0.6136 × (-12.37) = **+$4.89/trade**

## 3. Total realized P&L (all 88 closed trades, since inception)

**+$430.47**

## 4. Unrealized P&L (5 open positions, pre-market prices as of ~8:04am ET today, market not yet open)

| Ticker | Entry | Shares | Price used | Unrealized $ |
|---|---|---|---|---|
| APP | 388.77 | 2 | 453.00 (pre-mkt) | +$128.46 |
| ON | 63.95 | 1.839874 | 63.65 (pre-mkt) | -$0.55 |
| KHC | 24.955 | 40 | 24.68 (pre-mkt) | -$11.00 |
| PYPL | 55.485 | 18 | 55.57 (pre-mkt) | +$1.53 |
| DASH | 171.87 | 5 | 174.00 (pre-mkt) | +$10.65 |

**Total unrealized: +$129.09** (pre-market quotes — will move once regular trading opens at 9:30am ET)

## 5. Net P&L since inception

Realized + unrealized = $430.47 + $129.09 = **+$559.56**

## 6. Trend

No prior weekly-check record was found in `reports/` or git history to compare against — this is the first time this check has been saved as a durable artifact, so there's no quantitative "improving vs. worsening" comparison to make yet. This file is being saved specifically so next week's check has something to diff against.

As additional honest context (not a substitute for the overall number): splitting the 88 closed trades at the 2026-09-21–09-24 protocol change (trailing stops, +20% target, stricter entry confirmation):

- **Before the change** (33 trades, exit_date ≤ 2026-09-24): win rate 12.1%, expectancy **-$3.46/trade**, total -$114.19
- **After the change** (55 trades, exit_date > 2026-09-24): win rate 54.5%, expectancy **+$9.90/trade**, total +$544.66

The blended 88-trade numbers above are dragged down by the pre-change period. Taken at face value, the post-change expectancy is positive and the pre-change expectancy was clearly negative — but 55 trades post-change is still a thin sample for a strategy with a 38-61% blended win/loss split, and this week included a rough stretch (the 2026-12-10 selloff cost six positions a combined -$199.75 in one session). This isn't an excuse to ignore the blended number, just the honest caveat the trigger asked for.
