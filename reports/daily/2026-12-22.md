# US500 nightly report - session 2026-12-22

Close **7389.5** · 4H structure **bullish** · VIX 17.35 · Sector breadth 45% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 93 | 41% | -74.0 | -0.80 | 0.86 | 188.0 |
| Only signals the agent chose to take | 76 | 36% | -144.0 | -1.89 | 0.69 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 20 | 60% | 56.0 | 2.80 | 1.88 | 40.0 |
| After skipping losing conditions | 11 | 36% | -16.0 | -1.45 | 0.71 | 48.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 22% | 122.0 |
| weekday = Wed | 28% | 27.0 |
| weekday = Sun | 29% | 46.0 |
| gap_size = medium | 32% | 33.0 |
| vs_24h_move = against | 40% | 240.0 |
| volatility = low | 41% | 232.0 |

**Latest losing trades (post-mortems)**

- 2026-12-21 11:00 long @ 7424.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-21: **UP** → actual -27.8 pts → **WRONG**
- Next session call: **UP** (confidence 0.32)
- Track record: 43% correct over 21 calls (last 30: 43%); 'always up' would have scored 57%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.81 | 43% of 21 |
| trend_200 | +1.00 | +0.99 | 57% of 21 |
| momentum_20d | +0.37 | +0.21 | 43% of 21 |
| rsi | +0.10 | -0.07 | 43% of 21 |
| last_day | -0.34 | -0.02 | 48% of 21 |
| structure_4h | +1.00 | +0.84 | 57% of 14 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.26 | 52% of 21 |
| breadth | -0.09 | +0.43 | 52% of 21 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 20 trades, 56.0 pts. **Edge holds on unseen data.**
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
