# US500 nightly report - session 2026-12-29

Close **7452.5** · 4H structure **range** · VIX 15.55 · Sector breadth 73% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 98 | 40% | -96.0 | -0.98 | 0.82 | 188.0 |
| Only signals the agent chose to take | 81 | 35% | -166.0 | -2.05 | 0.66 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 17 | 41% | 25.0 | 1.47 | 1.31 | 32.0 |
| After skipping losing conditions | 4 | 25% | -9.0 | -2.25 | 0.62 | 24.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 19% | 123.0 |
| gap_size = small | 24% | 7.0 |
| gap_size = medium | 27% | 42.0 |
| weekday = Wed | 28% | 34.0 |
| weekday = Sun | 29% | 46.0 |
| weekday = Tue | 32% | 51.0 |

**Latest losing trades (post-mortems)**

- 2026-12-29 07:35 long @ 7474.0, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Tue, gap_size medium, volatility low, entry_stretch extended, vs_24h_move with
- 2026-12-29 10:05 long @ 7478.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Tue, gap_size small, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-28 21:35 long @ 7478.0, -8.0 pts. Conditions: direction long, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch extended, vs_24h_move with
- 2026-12-23 07:30 short @ 7393.2, -8.0 pts. Conditions: direction short, session London / pre-market, weekday Wed, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with

## Daily bias model

- Call for the session after 2026-12-28: **UP** → actual -30.2 pts → **WRONG**
- Next session call: **UP** (confidence 0.01)
- Track record: 44% correct over 25 calls (last 30: 44%); 'always up' would have scored 56%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | +1.00 | +0.71 | 40% of 25 |
| trend_200 | -1.00 | +1.01 | 60% of 25 |
| momentum_20d | +0.28 | +0.16 | 44% of 25 |
| rsi | +0.13 | -0.09 | 44% of 25 |
| last_day | -0.37 | -0.04 | 48% of 25 |
| structure_4h | +0.00 | +0.89 | 59% of 17 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +0.43 | +0.20 | 52% of 25 |
| breadth | +0.46 | +0.41 | 44% of 25 |

## Strategy backtest

Best settings on older data: target **15**, stop **8**, 5m swing 3. On newer unseen data: 17 trades, 25.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
