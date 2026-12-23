# US500 nightly report - session 2026-12-23

Close **7453.8** · 4H structure **bearish** · VIX 15.68 · Sector breadth 45% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 95 | 41% | -72.0 | -0.76 | 0.86 | 188.0 |
| Only signals the agent chose to take | 78 | 36% | -142.0 | -1.82 | 0.70 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 21 | 62% | 66.0 | 3.14 | 2.03 | 40.0 |
| After skipping losing conditions | 9 | 44% | 0.0 | 0.00 | 1.00 | 32.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 21% | 121.0 |
| weekday = Sun | 29% | 46.0 |
| weekday = Wed | 34% | 34.0 |
| gap_size = medium | 38% | 37.0 |
| vs_24h_move = against | 39% | 243.0 |
| volatility = low | 41% | 238.0 |

**Latest losing trades (post-mortems)**

- 2026-12-23 07:30 short @ 7393.2, -8.0 pts. Conditions: direction short, session London / pre-market, weekday Wed, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-22: **UP** → actual +64.2 pts → **correct**
- Next session call: **UP** (confidence 0.31)
- Track record: 46% correct over 22 calls (last 30: 46%); 'always up' would have scored 59%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | +1.00 | +0.80 | 41% of 22 |
| trend_200 | +1.00 | +1.00 | 59% of 22 |
| momentum_20d | +0.66 | +0.22 | 45% of 22 |
| rsi | +0.14 | -0.07 | 45% of 22 |
| last_day | +0.95 | -0.03 | 45% of 22 |
| structure_4h | -1.00 | +0.85 | 60% of 15 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.27 | 55% of 22 |
| breadth | -0.09 | +0.43 | 50% of 22 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 21 trades, 66.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
