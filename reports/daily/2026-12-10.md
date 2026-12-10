# US500 nightly report - session 2026-12-10

Close **7039.0** · 4H structure **range** · VIX 26.23 · Sector breadth 36% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 44 | 34% | -88.0 | -2.00 | 0.66 | 162.0 |
| Only signals the agent chose to take | 32 | 25% | -120.0 | -3.75 | 0.43 | 170.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 24 | 38% | -30.0 | -1.25 | 0.75 | 82.0 |
| After skipping losing conditions | 16 | 38% | -20.0 | -1.25 | 0.75 | 60.0 |

Mistake filter is **ON** for live alerts (it improved results on unseen data).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 17% | 68.0 |
| weekday = Fri | 19% | 25.0 |
| volatility = low | 29% | 99.0 |
| vs_24h_move = against | 29% | 111.0 |
| weekday = Wed | 32% | 26.0 |
| direction = long | 33% | 95.0 |

**Latest losing trades (post-mortems)**

- 2026-12-07 22:30 short @ 7239.0, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-07 20:10 short @ 7219.5, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-04 09:05 short @ 7365.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-04 08:25 short @ 7374.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-04 08:10 short @ 7373.2, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-09: **DOWN** → actual -232.8 pts → **correct**
- Next session call: **DOWN** (confidence 0.21)
- Track record: 38% correct over 13 calls (last 30: 38%); 'always up' would have scored 54%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.91 | 46% of 13 |
| trend_200 | +1.00 | +0.89 | 54% of 13 |
| momentum_20d | -1.00 | +0.38 | 46% of 13 |
| rsi | -0.31 | -0.03 | 46% of 13 |
| last_day | -1.00 | +0.03 | 54% of 13 |
| structure_4h | +0.00 | +0.90 | 56% of 9 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -1.00 | +0.40 | 54% of 13 |
| breadth | -0.27 | +0.50 | 62% of 13 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 24 trades, -30.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
