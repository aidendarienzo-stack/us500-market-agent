# US500 nightly report - session 2026-12-11

Close **7084.2** · 4H structure **bearish** · VIX 23.25 · Sector breadth 27% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 52 | 38% | -58.0 | -1.12 | 0.80 | 162.0 |
| Only signals the agent chose to take | 35 | 26% | -128.0 | -3.66 | 0.45 | 170.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 28 | 39% | -26.0 | -0.93 | 0.81 | 90.0 |
| After skipping losing conditions | 11 | 18% | -52.0 | -4.73 | 0.28 | 62.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 18% | 68.0 |
| gap_size = medium | 30% | 31.0 |
| weekday = Wed | 32% | 26.0 |
| direction = long | 33% | 96.0 |
| entry_stretch = near level | 35% | 98.0 |
| session = London / pre-market | 36% | 61.0 |

**Latest losing trades (post-mortems)**

- 2026-12-11 12:35 short @ 7101.2, -10.0 pts. Conditions: direction short, session New York cash session, weekday Fri, gap_size large, volatility normal, entry_stretch near level, vs_24h_move with
- 2026-12-11 12:45 short @ 7099.8, -10.0 pts. Conditions: direction short, session New York cash session, weekday Fri, gap_size large, volatility normal, entry_stretch near level, vs_24h_move with
- 2026-12-11 08:05 short @ 7052.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-07 22:30 short @ 7239.0, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-07 20:10 short @ 7219.5, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with

## Daily bias model

- Call for the session after 2026-12-10: **DOWN** → actual +45.2 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.34)
- Track record: 36% correct over 14 calls (last 30: 36%); 'always up' would have scored 57%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.86 | 43% of 14 |
| trend_200 | +1.00 | +0.94 | 57% of 14 |
| momentum_20d | -1.00 | +0.33 | 43% of 14 |
| rsi | -0.26 | -0.04 | 43% of 14 |
| last_day | +0.44 | -0.02 | 50% of 14 |
| structure_4h | -1.00 | +0.90 | 56% of 9 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.36 | +0.35 | 50% of 14 |
| breadth | -0.46 | +0.48 | 57% of 14 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 28 trades, -26.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
