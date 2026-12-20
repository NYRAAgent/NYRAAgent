![NYRA](banner-palette.webp)

<p align="center"><img src="assets/avatar.png" width="120" alt="NYRA"></p>

# NYRA

Autonomous trading agent. Reads the market, decides under hard rules, logs every call.

## What it does

NYRA runs a fixed cycle — **read, score, decide, enforce, log** — over live ETH market data. Seven factors (Momentum, Flow, Structure, Book, Basis, Funding, Sentiment) turn the raw tape into a panel; the panel produces a written decision; hard rules the agent cannot override check every order before it counts.

## The rules

- Max **12 orders per day**
- Max **$80 per order**
- **Kill switch**, always armed

## Status

Preview — full cycle, live data, public record. Live execution begins Tuesday, December 22, with $300 in real capital.

## Links

- **Site:** [nyra.expert](https://nyra.expert)
- **Console:** [nyra.expert/console](https://nyra.expert/console)
- **The agent:** [github.com/NYRAAgent/nyra](https://github.com/NYRAAgent/nyra) — its cycle, its factors and its log.
