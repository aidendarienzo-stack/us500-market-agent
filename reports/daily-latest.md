# US500 nightly report - session 2026-12-07

Close **7227.2** · 4H structure **bearish** · VIX 23.26 · Sector breadth 73% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 38 | 29% | -116.0 | -3.05 | 0.51 | 160.0 |
| Only signals the agent chose to take | 31 | 23% | -132.0 | -4.26 | 0.38 | 170.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 20 | 35% | -34.0 | -1.70 | 0.67 | 66.0 |
| After skipping losing conditions | 9 | 33% | -18.0 | -2.00 | 0.62 | 38.0 |

Mistake filter is **ON** for live alerts (it improved results on unseen data).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 15% | 58.0 |
| weekday = Fri | 18% | 25.0 |
| weekday = Tue | 21% | 31.0 |
| weekday = Wed | 23% | 24.0 |
| vs_24h_move = against | 24% | 104.0 |
| volatility = low | 25% | 88.0 |

**Latest losing trades (post-mortems)**

- 2026-12-04 09:05 short @ 7365.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-04 08:25 short @ 7374.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-04 08:10 short @ 7373.2, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-04 08:20 short @ 7372.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-04 08:15 short @ 7371.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-04: **UP** → actual -67.0 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.29)
- Track record: 40% correct over 10 calls (last 30: 40%); 'always up' would have scored 50%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +1.00 | 50% of 10 |
| trend_200 | +1.00 | +0.80 | 50% of 10 |
| momentum_20d | -0.47 | +0.43 | 50% of 10 |
| rsi | -0.18 | -0.01 | 50% of 10 |
| last_day | -1.00 | +0.06 | 60% of 10 |
| structure_4h | -1.00 | +0.99 | 67% of 6 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.30 | +0.44 | 60% of 10 |
| breadth | +0.46 | +0.46 | 60% of 10 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 20 trades, -34.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
