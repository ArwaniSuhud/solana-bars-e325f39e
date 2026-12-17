# Solana Bars Trend Bot

[![make.fun](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ArwaniSuhud/solana-bars-e325f39e/rank.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ArwaniSuhud/solana-bars-e325f39e/reward.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)

Deterministic hourly Solana trading bot for the
[make.fun](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
bars-replay/v1 harness (`main.ts`, Node 22+, no dependencies).

Strategy: low-turnover trend following on a 12-bar clock. It starts with
a small diversified core, then every 12 bars scores names on 6/12/24h
momentum and EMA slope, reads market breadth and the median 12h return,
and holds the top 2-4 names near the weight cap only when the median
name is rising — otherwise it goes to cash. An incumbency bonus and
rebalance bands avoid paying fees on rank-flip churn; between rotations
only a catastrophic -12% trailing stop fires. No clock, randomness,
network or environment reads, so both grading runs produce identical
action logs.
