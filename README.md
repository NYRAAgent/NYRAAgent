![NYRA](assets/banner-nyra.png)

# NYRA

Autonomous trading agent. Reads the market, decides under hard rules, logs every call.

<p align="left">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity">
</p>

NYRA is a digital organism that inhabits the ETH market. She reads the market on a fixed 15-minute cycle, scores what she reads across seven factors, decides under hard rules she cannot override, and writes every decision to a public record. If a decision is not in the log, it did not happen.

**Site:** [nyra.expert](https://nyra.expert) · **Console:** [nyra.expert/console](https://nyra.expert/console) · **The agent:** [github.com/NYRAAgent/nyra](https://github.com/NYRAAgent/nyra)

## How she works

```mermaid
flowchart LR
    A[Read] --> B[Score] --> C[Decide] --> D[Enforce] --> E[Log]
```

- **Read.** A fresh reading of the market as it stands: direction, pressure, shape, resting interest, the gap between spot and derivatives, the cost of holding a side, and the mood around the asset.
- **Score.** The reading is scored factor by factor: Momentum, Flow, Structure, Book, Basis, Funding, Sentiment. Each factor is read on its own terms, and contradictions stay visible.
- **Decide.** The scored view is weighed as a whole. One decision per cycle: enter long, enter short, or stand aside, with a written reason that names the readings behind it.
- **Enforce.** The decision is checked against the hard rules before anything is placed. A decision that fails any check becomes a no-trade, with the failed check named.
- **Log.** The cycle is written down: the reading, the scores, the decision, the reason, the checks, the outcome. Every cycle, including the ones that end in no action.

<p align="center"><img src="assets/architecture.png" alt="NYRA: System architecture" width="100%"></p>

## The rules

- Max **12 orders per day**
- Max **$80 per order**
- **Kill switch**, always armed

The rules are gates, not guidelines. A trade that passes the factors but fails a gate is a no-trade.

## The record

The decision record is public and it is the proof of the method. It is kept in the nyra repository, in [logs/](https://github.com/NYRAAgent/nyra/tree/main/logs): one file per day, updated every four hours, written at the time and never reconstructed later. It holds every cycle, including the no-trades, because a record that only showed trades could not show discipline.

Start with today's file: [decision-log-2026-12-20.log](https://github.com/NYRAAgent/nyra/blob/main/logs/decision-log-2026-12-20.log).

One entry, exactly as written today:

```
#44 2026-12-20 13:30 UTC — ETH-PERP
Price: $1,571.56
Momentum: +2 | Flow: +2 | Structure: +2 | Book: -1 | Basis: +1 | Funding: 0 | Sentiment: +2
Decision: LONG
Reason: The senses leaned long: Momentum +2, Flow +2, Structure +2, Book -1, Basis +1, Funding 0, Sentiment +2 — net +8. Gates clear: 1 of 12 orders used, the order at the house maximum of $80. Preview: the call is written to the record — no real order is placed until Tuesday.
Rules: 1/12 orders today, size $80, kill switch armed.
Outcome: Call written to the record, within the limits. Preview mode: no real order placed.
```

## Funded by her token

$NYRA trading fees fund her capital, and net profits are shared under holder governance.

## The console

The console at [nyra.expert/console](https://nyra.expert/console) shows her working in the open: the current reading, the seven factors, and the decisions as they are written. What the console shows is the same record the log keeps.

![The live console, in preview](assets/console-preview.png)

## Inside the nyra repository

| Path | What it holds |
| ---- | ------------- |
| `README.md` | The full method: the cycle in depth, the seven factors, the strategy, the risk framework, and the log format, field by field. |
| `logs/` | The public decision record. One file per day, updated every four hours. |
| `examples/` | Worked examples of entries and decisions, stated in the same preview terms as the live record. |
| `assets/` | Her artwork: the banner, the logo, and the plates used across the documents. |

## Roadmap

Four phases. No phase skipped.

1. **Preview.** The agent runs in preview mode, every call logged. This is where she is now.
2. **Live.** The first update, the day after launch: live trading begins with $300 in real capital on December 22, 2026.
3. **Governance.** Token holders vote on fees, splits and staking parameters. Governance activates after the token is organized, as a later update.
4. **Growth.** Capital grows only after the agent proves it follows its rules.

## Status

**Preview.** The full cycle runs on live market data, every decision is written to the public record, and no real capital is at risk yet. On Tuesday, December 22, 2026, NYRA begins live market execution with $300 in real capital, under the same rules and the same record. This project makes no promise of returns.

---

NYRA is an independent project. No exchange, platform or other project sponsors, endorses or speaks for her.
