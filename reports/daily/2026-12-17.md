# US500 nightly report - session 2026-12-17

Close **7253.0** · 4H structure **range** · VIX 20.38 · Sector breadth 18% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 87 | 38% | -122.0 | -1.40 | 0.76 | 188.0 |
| Only signals the agent chose to take | 70 | 31% | -192.0 | -2.74 | 0.58 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 24 | 42% | -12.0 | -0.50 | 0.89 | 70.0 |
| After skipping losing conditions | 17 | 29% | -46.0 | -2.71 | 0.52 | 72.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 18% | 117.0 |
| weekday = Sun | 24% | 44.0 |
| weekday = Wed | 31% | 30.0 |
| direction = long | 33% | 95.0 |
| gap_size = medium | 33% | 31.0 |
| volatility = low | 37% | 213.0 |

**Latest losing trades (post-mortems)**

- 2026-12-16 14:45 short @ 7038.5, -10.0 pts. Conditions: direction short, session New York cash session, weekday Wed, gap_size large, volatility high, entry_stretch extended, vs_24h_move against
- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:40 short @ 7144.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-16: **DOWN** → actual +211.2 pts → **WRONG**
- Next session call: **UP** (confidence 0.04)
- Track record: 39% correct over 18 calls (last 30: 39%); 'always up' would have scored 56%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.79 | 44% of 18 |
| trend_200 | +1.00 | +1.01 | 56% of 18 |
| momentum_20d | -0.24 | +0.26 | 44% of 18 |
| rsi | -0.01 | -0.07 | 44% of 18 |
| last_day | +1.00 | +0.00 | 44% of 18 |
| structure_4h | +0.00 | +0.88 | 58% of 12 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.28 | 50% of 18 |
| breadth | -0.64 | +0.43 | 56% of 18 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 24 trades, -12.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
