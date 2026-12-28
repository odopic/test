# Weekly Performance Honesty Check — 2026-12-28

Reporting only. No trading action taken.

## 1. Closed trades

- Total closed trades: **99** (up from 97 last week)
- Wins: 37 (37.37%)
- Losses: 62 (62.63%)

The 2 trades that closed since last Monday's check were both wins: DDOG (+$113.15, standing trailing stop filled 12/22 well above entry) and PAYX (+$4.33, small win on the already-breached-level edge case, 12/21).

## 2. Averages and expectancy

- Average win: **+$35.16**
- Average loss: **-$12.76**
- Expectancy per trade: win_rate × avg_win + loss_rate × avg_loss = 0.3737 × 35.16 + 0.6263 × (-12.76) = **+$5.15/trade**

## 3. Total realized P&L (all 99 closed trades, since inception)

**+$509.92** (up from +$392.44 last week, entirely from the 2 new wins)

## 4. Unrealized P&L (6 open positions, quotes as of ~8:05am ET today — pre-market, regular session not yet open)

| Ticker | Entry | Shares | Price used | Unrealized $ |
|---|---|---|---|---|
| CDW | 170.52 | 5 | 188.05 (pre-mkt) | +$87.65 |
| GILD | 155.6356 | 6 | 164.71 (pre-mkt) | +$54.45 |
| ORLY | 85.935 | 11 | 90.75 (pre-mkt) | +$52.97 |
| TMUS | 156.3767 | 5 | 174.5087 (pre-mkt) | +$90.66 |
| AZN | 175.84 | 0.203764 | 177.83 (pre-mkt) | +$0.41 |
| AMGN | 474.62 | 2 | 479.3934 (pre-mkt) | +$9.55 |

**Total unrealized: +$295.67** (pre-market quotes — will move once regular trading opens at 9:30am ET; note DDOG, which carried a large unrealized gain last week, is no longer in this list since it closed/realized on 12/22)

## 5. Net P&L since inception

Realized + unrealized = $509.92 + $295.67 = **+$805.59**

## 6. Trend vs. last week (2026-12-21 check)

Plain comparison, no spin:

| Metric | 2026-12-21 | 2026-12-28 | Change |
|---|---|---|---|
| Closed trades | 97 | 99 | +2 |
| Win rate | 36.08% | 37.37% | up 1.29 pts |
| Avg win | +$33.81 | +$35.16 | up |
| Avg loss | -$12.76 | -$12.76 | flat |
| Expectancy/trade | +$4.05 | +$5.15 | **up ~27%** |
| Total realized P&L | +$392.44 | +$509.92 | **up $117.48** |
| Unrealized P&L | +$304.94 | +$295.67 | down $9.27 |
| Net P&L | +$697.38 | +$805.59 | up $108.21 |

Expectancy and win rate both improved this week, unlike last week's decline. But this is a thin, lumpy read: almost the entire improvement comes from 2 closed trades, and 1 of those (DDOG, +$113.15) is doing most of the work on its own — it was sitting as the single largest unrealized gain last week ($150.23) and simply converted to realized P&L when its trailing stop filled, rather than reflecting a new edge showing up. Strip DDOG out and this week's net change is close to flat. Net P&L is up, but about a third of that ($9.27) is actually unrealized P&L going down, offset by the larger realized gain.

**Note on the pre/post-2026-09-21 protocol split:** I attempted to recompute the before/after breakdown from the raw `portfolio_state.json` data this week (entry_date before vs. on/after 2026-09-21) and got different absolute numbers than what was reported last week (31 pre-change trades / -$55.80 total vs. last week's stated 33 trades / -$114.19; 68 post-change / +$565.72 vs. last week's 64 / +$506.63). The jump is larger than the 2 new trades closed this week can explain, which means either this week's or a prior week's classification of some trades was inconsistent — I can't reconcile it without redoing the historical reports. I'm flagging this rather than presenting a trend line I'm not confident in. Treat this week's split (31 pre-change, win rate 16.1%, expectancy -$1.90/trade; 68 post-change, win rate 47.1%, expectancy +$8.32/trade) as a fresh, independently-verified baseline rather than a continuation of last week's numbers.

Bottom line: the headline numbers (expectancy, win rate, realized P&L) all moved in the right direction this week, but the entire move is attributable to 2 trades, one of which was just a large pre-existing unrealized gain converting to realized. That's not a reason to discount it — a win is a win — but it isn't evidence of a strengthening edge either. 99 closed trades is still a fairly thin sample for drawing firm conclusions, particularly in the post-change bucket (68 trades).
