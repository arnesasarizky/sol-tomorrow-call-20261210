[![License: MIT](https://img.shields.io/github/license/arnesarizky/sol-tomorrow-call-20261210)](https://github.com/arnesarizky/sol-tomorrow-call-20261210/blob/main/LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/arnesarizky/sol-tomorrow-call-20261210)](https://github.com/arnesarizky/sol-tomorrow-call-20261210/commits/main)
[![Stars](https://img.shields.io/github/stars/arnesarizky/sol-tomorrow-call-20261210)](https://github.com/arnesarizky/sol-tomorrow-call-20261210/stargazers)

# SOL Tomorrow: The Sharpest One-Line Call

One sentence, one exact SOL/USD price call for tomorrow (Friday 11 Dec 2026),
plus the single catalyst behind it — an entry for the make.fun bounty
`u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4`.

## The call

> SOL closes at $63.50 on Dec 11 as BTC's +3.9% break above $49,000 sends
> profit-takers rotating into SOL, up only +2.9%, for the beta catch-up.

## Why this angle

Grounded in the freshest CoinGecko print at build time (10 Dec ~10:47 WIB):
SOL $60.96 (+2.92% 24h), BTC $48,982 (+3.92%), ETH $1,483.12 (+4.97%).
SOL lagged BTC's break above $49,000, so the mechanism is concrete: BTC
profit-takers rotate into the lagging major for the beta catch-up — who buys
(BTC profit-takers), why (SOL lagged the BTC break), and how it shows up in
price by tomorrow (a +4.2% catch-up day to $63.50). One direction, one level,
no hedging.

## Run

```sh
node main.ts   # writes one sentence to /output/entry.txt
```
