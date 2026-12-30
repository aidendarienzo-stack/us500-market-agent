# US500 nightly report - session 2026-12-30

Close **7388.2** · 4H structure **bearish** · VIX 16.82 · Sector breadth 45% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 101 | 40% | -97.0 | -0.96 | 0.83 | 188.0 |
| Only signals the agent chose to take | 84 | 34% | -167.0 | -1.99 | 0.67 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 16 | 44% | 33.0 | 2.06 | 1.46 | 40.0 |
| After skipping losing conditions | 4 | 25% | -9.0 | -2.25 | 0.62 | 24.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 20% | 134.0 |
| gap_size = small | 24% | 7.0 |
| gap_size = medium | 27% | 43.0 |
| weekday = Tue | 28% | 58.0 |
| weekday = Sun | 29% | 46.0 |
| weekday = Wed | 35% | 38.0 |

**Latest losing trades (post-mortems)**

- 2026-12-29 22:05 short @ 7458.8, -8.0 pts. Conditions: direction short, session Asia / overnight, weekday Tue, gap_size large, volatility low, entry_stretch extended, vs_24h_move with
- 2026-12-29 23:00 short @ 7458.0, -8.0 pts. Conditions: direction short, session Asia / overnight, weekday Tue, gap_size large, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-29 07:35 long @ 7474.0, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Tue, gap_size medium, volatility low, entry_stretch extended, vs_24h_move with
- 2026-12-29 10:05 long @ 7478.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Tue, gap_size small, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-28 21:35 long @ 7478.0, -8.0 pts. Conditions: direction long, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch extended, vs_24h_move with

## Daily bias model

- Call for the session after 2026-12-29: **UP** → actual -64.2 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.67)
- Track record: 42% correct over 26 calls (last 30: 42%); 'always up' would have scored 54%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.66 | 38% of 26 |
| trend_200 | -1.00 | +1.06 | 62% of 26 |
| momentum_20d | -0.07 | +0.14 | 42% of 26 |
| rsi | +0.06 | -0.09 | 42% of 26 |
| last_day | -0.90 | -0.03 | 50% of 26 |
| structure_4h | -1.00 | +0.89 | 59% of 17 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +0.15 | +0.18 | 50% of 26 |
| breadth | -0.09 | +0.39 | 42% of 26 |

## Strategy backtest

Best settings on older data: target **15**, stop **8**, 5m swing 3. On newer unseen data: 16 trades, 33.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
