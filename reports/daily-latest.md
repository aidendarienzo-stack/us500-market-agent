# US500 nightly report - session 2026-12-02

Close **7405.0** · 4H structure **bullish** · VIX 18.38 · Sector breadth 82% above 50-day

## Did the agent learn from its mistakes?

| Ledger (live paper trades) | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| Every signal | 31 | 29% | -90.0 | -2.90 | 0.52 | 160.0 |
| Only signals the agent chose to take | 24 | 21% | -106.0 | -4.42 | 0.35 | 136.0 |

If the second row beats the first, skipping its past losing conditions is working.

**On unseen backtest data** (the filter learned only from older data):

| | Trades | Win rate | Total pts | Avg pts | Profit factor | Max DD |
|---|---|---|---|---|---|---|
| All signals | 18 | 39% | -18.0 | -1.00 | 0.80 | 52.0 |
| After skipping losing conditions | 14 | 36% | -22.0 | -1.57 | 0.69 | 44.0 |

Mistake filter is **OFF** for live alerts (it has not proven it helps yet, so every signal is alerted).

**Conditions that have lost the most** (backtest + live, live counts 3x):

| Condition | Win rate | Weighted trades |
|---|---|---|
| session = Asia / overnight | 15% | 58.0 |
| weekday = Tue | 21% | 31.0 |
| vs_24h_move = against | 23% | 81.0 |
| weekday = Wed | 23% | 24.0 |
| volatility = normal | 27% | 46.0 |
| direction = long | 30% | 93.0 |

**Latest losing trades (post-mortems)**

- 2026-11-30 13:00 long @ 7370.0, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size large, volatility low, entry_stretch extended, vs_24h_move with
- 2026-11-30 11:20 long @ 7351.5, -8.0 pts. Conditions: direction long, session New York cash session, weekday Mon, gap_size medium, volatility normal, entry_stretch extended, vs_24h_move with
- 2026-11-30 08:05 long @ 7347.2, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with
- 2026-11-30 05:25 long @ 7346.2, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with
- 2026-11-30 05:40 long @ 7346.8, -8.0 pts. Conditions: direction long, session London / pre-market, weekday Mon, gap_size large, volatility low, entry_stretch near level, vs_24h_move with

## Daily bias model

- Call for the session after 2026-12-01: **UP** → actual -11.2 pts → **WRONG**
- Next session call: **UP** (confidence 0.34)
- Track record: 43% correct over 7 calls (last 30: 43%); 'always up' would have scored 57%

| Signal | Today | Learned weight | Hit rate |
|---|---|---|---|
| trend_50 | -1.00 | +0.91 | 43% of 7 |
| trend_200 | +1.00 | +0.89 | 57% of 7 |
| momentum_20d | -0.51 | +0.39 | 43% of 7 |
| rsi | -0.03 | -0.02 | 43% of 7 |
| last_day | -0.14 | +0.02 | 57% of 7 |
| structure_4h | +1.00 | +1.02 | 75% of 4 |
| fvg_position | +0.00 | +0.47 | 25% of 4 |
| vix_change_5d | +1.00 | +0.50 | 71% of 7 |
| breadth | +0.64 | +0.52 | 71% of 7 |

## Strategy backtest

Best settings on older data: target **10**, stop **8**, 5m swing 3. On newer unseen data: 18 trades, -18.0 pts. **No proven edge on unseen data yet** - alerts use your default 12/10.
Full grid: [backtest.md](../backtest.md)

[Open your TradingView chart](https://www.tradingview.com/chart/M4XmmecI/?symbol=PEPPERSTONE%3AUS500) · Research only, not financial advice.
