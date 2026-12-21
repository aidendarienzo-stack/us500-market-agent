# US500 nightly report - session 2026-12-21

Close **7417.2** · 4H structure **bullish** · VIX 17.00 · Sector breadth 36% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 92 | 40% | -84.0 | -0.91 | 0.84 | 188.0 |
| Only signals the agent chose to take | 75 | 35% | -154.0 | -2.05 | 0.67 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 19 | 58% | 46.0 | 2.42 | 1.72 | 40.0 |
| After skipping losing conditions | 11 | 36% | -16.0 | -1.45 | 0.71 | 48.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 22% | 123.0 |
| weekday = Wed | 28% | 27.0 |
| weekday = Sun | 29% | 47.0 |
| gap_size = medium | 32% | 33.0 |
| weekday = Tue | 38% | 43.0 |
| vs_24h_move = against | 39% | 236.0 |

**Latest losing trades (post-mortems)**

- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-18: **UP** → actual +46.2 pts → **correct**
- Next session call: **UP** (confidence 0.39)
- Track record: 45% correct over 20 calls (last 30: 45%); 'always up' would have scored 60%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.76 | 40% of 20 |
| trend_200 | +1.00 | +1.04 | 60% of 20 |
| momentum_20d | +1.00 | +0.26 | 45% of 20 |
| rsi | +0.12 | -0.07 | 45% of 20 |
| last_day | +1.00 | +0.03 | 50% of 20 |
| structure_4h | +1.00 | +0.89 | 62% of 13 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.31 | 55% of 20 |
| breadth | -0.27 | +0.42 | 50% of 20 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 19 trades, 46.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
