# US500 nightly report - session 2026-12-14

Close **7078.8** · 4H structure **bearish** · VIX 24.61 · Sector breadth 18% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 86 | 38% | -112.0 | -1.30 | 0.77 | 188.0 |
| Only signals the agent chose to take | 69 | 32% | -182.0 | -2.64 | 0.59 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 33 | 42% | -12.0 | -0.36 | 0.92 | 90.0 |
| After skipping losing conditions | 11 | 18% | -52.0 | -4.73 | 0.28 | 62.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 17% | 120.0 |
| weekday = Sun | 24% | 44.0 |
| gap_size = medium | 30% | 31.0 |
| weekday = Wed | 32% | 26.0 |
| direction = long | 33% | 96.0 |
| volatility = low | 37% | 215.0 |

**Latest losing trades (post-mortems)**

- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:40 short @ 7144.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 08:35 short @ 7143.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-11: **DOWN** → actual -5.5 pts → **correct**
- Next session call: **DOWN** (confidence 0.36)
- Track record: 40% correct over 15 calls (last 30: 40%); 'always up' would have scored 53%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.88 | 47% of 15 |
| trend_200 | +1.00 | +0.93 | 53% of 15 |
| momentum_20d | -1.00 | +0.34 | 47% of 15 |
| rsi | -0.27 | -0.04 | 47% of 15 |
| last_day | +0.14 | -0.03 | 47% of 15 |
| structure_4h | -1.00 | +0.91 | 60% of 10 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.29 | +0.35 | 53% of 15 |
| breadth | -0.64 | +0.49 | 60% of 15 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 33 trades, -12.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
