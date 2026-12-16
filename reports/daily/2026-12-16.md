# US500 nightly report - session 2026-12-16

Close **7041.8** · 4H structure **bearish** · VIX 23.77 · Sector breadth 18% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 87 | 38% | -122.0 | -1.40 | 0.76 | 188.0 |
| Only signals the agent chose to take | 70 | 31% | -192.0 | -2.74 | 0.58 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 28 | 39% | -26.0 | -0.93 | 0.81 | 82.0 |
| After skipping losing conditions | 14 | 14% | -76.0 | -5.43 | 0.21 | 76.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 18% | 117.0 |
| weekday = Sun | 24% | 44.0 |
| weekday = Wed | 31% | 30.0 |
| direction = long | 33% | 96.0 |
| gap_size = medium | 33% | 31.0 |
| volatility = low | 37% | 214.0 |

**Latest losing trades (post-mortems)**

- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:40 short @ 7144.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-15: **DOWN** → actual +74.8 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.37)
- Track record: 41% correct over 17 calls (last 30: 41%); 'always up' would have scored 53%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.84 | 47% of 17 |
| trend_200 | +1.00 | +0.96 | 53% of 17 |
| momentum_20d | -0.86 | +0.30 | 47% of 17 |
| rsi | -0.22 | -0.05 | 47% of 17 |
| last_day | +1.00 | -0.05 | 41% of 17 |
| structure_4h | -1.00 | +0.93 | 64% of 11 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.73 | +0.32 | 53% of 17 |
| breadth | -0.64 | +0.47 | 59% of 17 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 28 trades, -26.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
