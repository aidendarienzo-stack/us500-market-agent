# US500 nightly report - session 2026-12-15

Close **6967.0** · 4H structure **range** · VIX 25.40 · Sector breadth 18% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 86 | 38% | -112.0 | -1.30 | 0.77 | 188.0 |
| Only signals the agent chose to take | 69 | 32% | -182.0 | -2.64 | 0.59 | 258.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 28 | 36% | -44.0 | -1.57 | 0.69 | 90.0 |
| After skipping losing conditions | 17 | 24% | -64.0 | -3.76 | 0.38 | 86.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 17% | 120.0 |
| weekday = Sun | 24% | 44.0 |
| gap_size = medium | 30% | 31.0 |
| weekday = Wed | 32% | 26.0 |
| direction = long | 33% | 96.0 |
| volatility = low | 37% | 216.0 |

**Latest losing trades (post-mortems)**

- 2026-12-14 09:35 short @ 7150.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 07:20 short @ 7146.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:15 short @ 7145.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility normal, entry_stretch extended, vs_24h_move against
- 2026-12-14 07:40 short @ 7144.5, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-14 08:35 short @ 7143.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-14: **DOWN** → actual -111.8 pts → **correct**
- Next session call: **DOWN** (confidence 0.20)
- Track record: 44% correct over 16 calls (last 30: 44%); 'always up' would have scored 50%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.89 | 50% of 16 |
| trend_200 | +1.00 | +0.91 | 50% of 16 |
| momentum_20d | -1.00 | +0.35 | 50% of 16 |
| rsi | -0.35 | -0.04 | 50% of 16 |
| last_day | -0.35 | -0.03 | 44% of 16 |
| structure_4h | +0.00 | +0.93 | 64% of 11 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.82 | +0.36 | 56% of 16 |
| breadth | -0.64 | +0.50 | 62% of 16 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 28 trades, -44.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
