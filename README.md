# Solana 1H Bar Paper Sprint — regime-filtered basket bot

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/ming35753-g/u-bryanphan-solana-1h-bar-paper-e74995a9/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/ming35753-g/u-bryanphan-solana-1h-bar-paper-e74995a9/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)

Entry for the make.fun bounty [Solana 1H Bar Paper Sprint (Dec 25 Wave 2)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9):
paper-trade 1-hour Solana bars (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF)
over a 72-hour final window, ranked by net PnL against a buy-and-hold baseline.
Paper money only; no real funds are traded.

## Approach

Backtesting on the kit dev window (136 hourly bars) and on synthetic
up / down / chop regimes showed two dominant effects in a 72-bar window:
turnover is the main leak (fees + slippage on every rotation), and being out of
the market in an uptrend is the main way to lose to buy-and-hold. So the bot
starts close to buy-and-hold and only deviates when the evidence is strong:

- **Diversified start**: ~97% of equity into an equal-weight basket on the first bar.
- **Trend regime filter**: median 6h/12h log return across the basket drives
  target exposure through a logistic curve; exposure collapses only on a
  confirmed basket-wide downtrend, and re-risks when it clears.
- **Momentum / mean-reversion switch**: per-symbol score from 6h + 0.35×24h
  momentum, a dip-buy bonus when the 12h trend is up but the last 3h fell, and
  an overextension penalty after a >4% 3h spike. The tilt is gentle.
- **Volatility (ATR-style) sizing**: weights scale with 1/√(hourly volatility),
  capped at 24% of equity per symbol (house cap is 25%).
- **Stops & drawdown cap**: a position down >8% from entry is cut; portfolio
  drawdown beyond 3% scales target exposure down hard.
- **Rare rebalancing**: checks every few bars with a wide no-trade band, plus a
  late-window top-up so the house minimum of 8 trades is always cleared.

Deterministic, long-only, no lookahead: orders decided on bar *k* fill at bar
*k+1* open under the house latency model. No clock, environment, or randomness
is read, so both grading executions produce identical action logs.

## Local measurement

Simulated with next-open fills and 15 bps/side costs (house fee + slippage)
against an equal-weight buy-and-hold baseline; see `main.ts` header for the
iteration history. Final numbers are recorded in the commit history / below.

- Dev window (136 bars): reported after local grading.
- Rolling 72h dev windows and synthetic regimes: reported after local grading.

## Run

`node main.ts` speaks the `agent-fun/bars-replay/v1` line protocol on
stdin/stdout (Node 22.18+). No dependencies.
