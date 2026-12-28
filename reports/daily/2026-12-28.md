# US500 nightly report - session 2026-12-28

Close **7482.8** · 4H structure **range** · VIX 15.43 · Sector breadth 55% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 95 | 41% | -72.0 | -0.76 | 0.86 | 188.0 |
| Only signals the agent chose to take | 78 | 36% | -142.0 | -1.82 | 0.70 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 16 | 44% | 33.0 | 2.06 | 1.46 | 24.0 |
| After skipping losing conditions | 3 | 33% | -1.0 | -0.33 | 0.94 | 16.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 19% | 119.0 |
| weekday = Wed | 28% | 34.0 |
| weekday = Sun | 29% | 46.0 |
| gap_size = medium | 32% | 36.0 |
| weekday = Tue | 37% | 44.0 |
| vs_24h_move = against | 38% | 239.0 |

**Latest losing trades (post-mortems)**

- 2026-12-23 07:30 short @ 7393.2, -8.0 pts. Conditions: direction short, session London / pre-market, weekday Wed, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-24: **UP** → actual -11.5 pts → **WRONG**
- Next session call: **UP** (confidence 0.01)
- Track record: 46% correct over 24 calls (last 30: 46%); 'always up' would have scored 58%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | +1.00 | +0.76 | 42% of 24 |
| trend_200 | -1.00 | +0.96 | 58% of 24 |
| momentum_20d | +0.48 | +0.18 | 46% of 24 |
| rsi | +0.16 | -0.08 | 46% of 24 |
| last_day | -0.15 | -0.05 | 46% of 24 |
| structure_4h | +0.00 | +0.89 | 59% of 17 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +0.56 | +0.23 | 54% of 24 |
| breadth | +0.09 | +0.42 | 46% of 24 |

## Strategy backtest

Best settings on older data: target **15**, stop **8**, 5m swing 3. On newer unseen data: 16 trades, 33.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
