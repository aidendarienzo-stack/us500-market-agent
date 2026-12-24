# US500 nightly report - session 2026-12-24

Close **7494.2** · 4H structure **bearish** · VIX 14.82 · Sector breadth 64% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 95 | 41% | -72.0 | -0.76 | 0.86 | 188.0 |
| Only signals the agent chose to take | 78 | 36% | -142.0 | -1.82 | 0.70 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 18 | 39% | 17.0 | 0.94 | 1.19 | 40.0 |
| After skipping losing conditions | 7 | 29% | -10.0 | -1.43 | 0.75 | 16.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 19% | 121.0 |
| weekday = Wed | 28% | 34.0 |
| weekday = Sun | 29% | 46.0 |
| gap_size = medium | 32% | 36.0 |
| weekday = Tue | 35% | 46.0 |
| vs_24h_move = against | 38% | 243.0 |

**Latest losing trades (post-mortems)**

- 2026-12-23 07:30 short @ 7393.2, -8.0 pts. Conditions: direction short, session London / pre-market, weekday Wed, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-23: **UP** → actual +40.5 pts → **correct**
- Next session call: **UP** (confidence 0.37)
- Track record: 48% correct over 23 calls (last 30: 48%); 'always up' would have scored 61%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | +1.00 | +0.81 | 43% of 23 |
| trend_200 | +1.00 | +1.01 | 61% of 23 |
| momentum_20d | +0.83 | +0.22 | 48% of 23 |
| rsi | +0.18 | -0.07 | 48% of 23 |
| last_day | +0.71 | -0.02 | 48% of 23 |
| structure_4h | -1.00 | +0.84 | 56% of 16 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.28 | 57% of 23 |
| breadth | +0.27 | +0.43 | 48% of 23 |

## Strategy backtest

Best settings on older data: target **15**, stop **8**, 5m swing 3. On newer unseen data: 18 trades, 17.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
