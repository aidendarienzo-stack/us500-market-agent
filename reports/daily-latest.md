# US500 nightly report - session 2026-12-09

Close **7271.8** · 4H structure **bearish** · VIX 20.73 · Sector breadth 82% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 44 | 34% | -88.0 | -2.00 | 0.66 | 162.0 |
| Only signals the agent chose to take | 32 | 25% | -120.0 | -3.75 | 0.43 | 170.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 24 | 38% | -30.0 | -1.25 | 0.75 | 82.0 |
| After skipping losing conditions | 15 | 33% | -30.0 | -2.00 | 0.62 | 70.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 17% | 68.0 |
| weekday = Fri | 19% | 25.0 |
| volatility = low | 28% | 100.0 |
| vs_24h_move = against | 30% | 112.0 |
| weekday = Wed | 33% | 28.0 |
| direction = long | 33% | 97.0 |

**Latest losing trades (post-mortems)**

- 2026-12-07 22:30 short @ 7239.0, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-07 20:10 short @ 7219.5, -10.0 pts. Conditions: direction short, session Asia / overnight, weekday Mon, gap_size medium, volatility low, entry_stretch near level, vs_24h_move with
- 2026-12-04 09:05 short @ 7365.8, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch extended, vs_24h_move against
- 2026-12-04 08:25 short @ 7374.0, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against
- 2026-12-04 08:10 short @ 7373.2, -10.0 pts. Conditions: direction short, session London / pre-market, weekday Fri, gap_size large, volatility low, entry_stretch near level, vs_24h_move against

## Daily bias model

- Call for the session after 2026-12-08: **DOWN** → actual +20.2 pts → **WRONG**
- Next session call: **DOWN** (confidence 0.24)
- Track record: 33% correct over 12 calls (last 30: 33%); 'always up' would have scored 58%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.90 | 42% of 12 |
| trend_200 | +1.00 | +0.90 | 58% of 12 |
| momentum_20d | -0.72 | +0.37 | 42% of 12 |
| rsi | -0.13 | -0.03 | 42% of 12 |
| last_day | +0.14 | +0.03 | 58% of 12 |
| structure_4h | -1.00 | +0.89 | 50% of 8 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | -0.64 | +0.39 | 50% of 12 |
| breadth | +0.64 | +0.50 | 67% of 12 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 24 trades, -30.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
