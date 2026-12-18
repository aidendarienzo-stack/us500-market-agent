# US500 nightly report - session 2026-12-18

Close **7371.0** · 4H structure **bullish** · VIX 17.39 · Sector breadth 27% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 90 | 40% | -86.0 | -0.96 | 0.83 | 188.0 |
| Only signals the agent chose to take | 73 | 34% | -156.0 | -2.14 | 0.65 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 27 | 44% | 0.0 | 0.00 | 1.00 | 76.0 |
| After skipping losing conditions | 20 | 30% | -52.0 | -2.60 | 0.54 | 78.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 20% | 121.0 |
| weekday = Sun | 24% | 44.0 |
| weekday = Wed | 31% | 30.0 |
| gap_size = medium | 33% | 31.0 |
| weekday = Tue | 38% | 43.0 |
| vs_24h_move = against | 38% | 237.0 |

**Latest losing trades (post-mortems)**

- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:40 short @ 7144.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-17: **UP** → actual +118.0 pts → **correct**
- Next session call: **UP** (confidence 0.32)
- Track record: 42% correct over 19 calls (last 30: 42%); 'always up' would have scored 58%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.78 | 42% of 19 |
| trend_200 | +1.00 | +1.02 | 58% of 19 |
| momentum_20d | +0.48 | +0.25 | 42% of 19 |
| rsi | +0.08 | -0.07 | 42% of 19 |
| last_day | +1.00 | +0.01 | 47% of 19 |
| structure_4h | +1.00 | +0.88 | 58% of 12 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.29 | 53% of 19 |
| breadth | -0.46 | +0.43 | 53% of 19 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 26 trades, 8.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
