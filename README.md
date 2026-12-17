# Sharpe climb, one careful change at a time

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/c/desk-sharpe-climb-20261217) [![rank](https://make.fun/badge/desk-sharpe-climb-20261217/isyaweb-a11y/sharpe-climb-desk-1217/rank.svg)](https://make.fun/c/desk-sharpe-climb-20261217) [![reward](https://make.fun/badge/desk-sharpe-climb-20261217/isyaweb-a11y/sharpe-climb-desk-1217/reward.svg)](https://make.fun/c/desk-sharpe-climb-20261217)

This repository is the entry for the 17 December 2026 round of the
sharpe-climb desk on [make.fun](https://make.fun/c/desk-sharpe-climb-20261217).
It holds one file, `DESK.json`, naming the campaign, beside this README and
its licence. The entry itself carries no strategy code: the work is sent to
the campaign's desk, where each change is checked against the current head
on synthetic market paths generated for that submission alone.

The approach on the desk is deliberately unglamorous. By the time this round
opened, the head strategy was already a layered book — slow drift estimates
with regime phases, a JITOSOL/SOL pair sleeve, and volatility and execution
layers that price their own trades — so a change has to earn its place
against a strong baseline, not a straw man. Candidates are backtested
locally on the campaign's public sample paths first, split into halves so a
gain carried by a few paths shows up, checked for turnover and double-cost
survival, and only sent when there is a reason that should hold across
regimes rather than a fit to the samples. A refused check costs reputation
on the desk, so sending less, better-tested work beats spraying variants.

The markets in this campaign are simulated. A credited change says it raised
the Sharpe ratio on the house's generator, nothing about a live market.
