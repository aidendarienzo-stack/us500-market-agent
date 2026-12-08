# US500 nightly report - session 2026-12-08

Close **7251.5** · 4H structure **bearish** · VIX 21.83 · Sector breadth 73% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 42 | 31% | -112.0 | -2.67 | 0.56 | 162.0 |
| Only signals the agent chose to take | 32 | 25% | -120.0 | -3.75 | 0.43 | 170.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 24 | 33% | -48.0 | -2.00 | 0.62 | 90.0 |
| After skipping losing conditions | 12 | 33% | -24.0 | -2.00 | 0.62 | 54.0 |

Mistake filter is **ON** for live alerts (it improved results on unseen data).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 14% | 65.0 |
| weekday = Fri | 19% | 25.0 |
| weekday = Wed | 23% | 24.0 |
| vs_24h_move = against | 24% | 105.0 |
| volatility = low | 26% | 98.0 |
| direction = long | 33% | 98.0 |

**Latest losing trades (post-mortems)**

- 2026-12-07 22:30 short @ 7239.0, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-07 20:10 short @ 7219.5, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-04 09:05 short @ 7365.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-04 08:25 short @ 7374.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-04 08:10 short @ 7373.2, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-07: **DOWN** → actual +24.2 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.32)
- Track record: 36% correct over 11 calls (last 30: 36%); 'always up' would have scored 55%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.95 | 45% of 11 |
| trend_200 | +1.00 | +0.85 | 55% of 11 |
| momentum_20d | -0.85 | +0.41 | 45% of 11 |
| rsi | -0.15 | -0.02 | 45% of 11 |
| last_day | +0.28 | +0.01 | 55% of 11 |
| structure_4h | -1.00 | +0.94 | 57% of 7 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.67 | +0.42 | 55% of 11 |
| breadth | +0.46 | +0.48 | 64% of 11 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 24 trades, -48.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
