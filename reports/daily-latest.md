# US500 nightly report - session 2026-12-31

Close **7313.8** · 4H structure **bearish** · VIX 17.69 · Sector breadth 27% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 101 | 40% | -97.0 | -0.96 | 0.83 | 188.0 |
| Only signals the agent chose to take | 84 | 34% | -167.0 | -1.99 | 0.67 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 16 | 38% | 10.0 | 0.62 | 1.12 | 40.0 |
| After skipping losing conditions | 7 | 14% | -33.0 | -4.71 | 0.31 | 48.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 20% | 134.0 |
| gap_size = small | 24% | 7.0 |
| gap_size = medium | 26% | 44.0 |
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

- Call for the session after 2026-12-30: **DOWN** → actual -74.5 pts → **correct**
- Next session call: **DOWN** (confidence 0.75)
- Track record: 44% correct over 27 calls (last 30: 44%); 'always up' would have scored 52%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.68 | 41% of 27 |
| trend_200 | -1.00 | +1.07 | 63% of 27 |
| momentum_20d | -0.27 | +0.15 | 44% of 27 |
| rsi | -0.02 | -0.09 | 41% of 27 |
| last_day | -1.00 | -0.01 | 52% of 27 |
| structure_4h | -1.00 | +0.90 | 61% of 18 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.64 | +0.18 | 48% of 27 |
| breadth | -0.46 | +0.39 | 44% of 27 |

## Strategy backtest

Best settings on older data: target **15**, stop **8**, 5m swing 3. On newer unseen data: 16 trades, 10.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
