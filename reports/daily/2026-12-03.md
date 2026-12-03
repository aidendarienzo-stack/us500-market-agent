# US500 nightly report - session 2026-12-03

Close **7413.2** · 4H structure **bullish** · VIX 18.46 · Sector breadth 82% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 32 | 31% | -78.0 | -2.44 | 0.58 | 160.0 |
| Only signals the agent chose to take | 25 | 24% | -94.0 | -3.76 | 0.42 | 136.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 20 | 35% | -8.0 | -0.40 | 0.90 | 40.0 |
| After skipping losing conditions | 13 | 23% | -30.0 | -2.31 | 0.50 | 32.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 14% | 58.0 |
| weekday = Tue | 15% | 31.0 |
| weekday = Wed | 23% | 24.0 |
| gap_size = medium | 23% | 15.0 |
| vs_24h_move = against | 25% | 84.0 |
| volatility = normal | 30% | 50.0 |

**Latest losing trades (post-mortems)**

- 2026-11-30 13:00 long @ 7370.0, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move with
- 2026-11-30 11:20 long @ 7351.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility normal, entry_stretch extended, vs_24h_move with
- 2026-11-30 08:05 long @ 7347.2, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with
- 2026-11-30 05:25 long @ 7346.2, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with
- 2026-11-30 05:40 long @ 7346.8, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with

## Daily bias model

- Call for the session after 2026-12-02: **UP** → actual +8.2 pts → **correct**
- Next session call: **UP** (confidence 0.33)
- Track record: 50% correct over 8 calls (last 30: 50%); 'always up' would have scored 62%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.90 | 38% of 8 |
| trend_200 | +1.00 | +0.90 | 62% of 8 |
| momentum_20d | -0.80 | +0.38 | 38% of 8 |
| rsi | -0.03 | -0.02 | 38% of 8 |
| last_day | -0.02 | +0.01 | 50% of 8 |
| structure_4h | +1.00 | +1.04 | 80% of 5 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.51 | 75% of 8 |
| breadth | +0.64 | +0.52 | 75% of 8 |

## Strategy backtest

Best settings on older data: target **10**, stop **6**, 5m swing 3. On newer unseen data: 20 trades, -8.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
