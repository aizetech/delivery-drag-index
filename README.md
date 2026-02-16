# Delivery Drag Index (DDI)

The Delivery Drag Index (DDI) is a lightweight diagnostic benchmark for delivery friction in software teams. Its purpose is to make hidden process bottlenecks visible, so teams can discuss delivery risk with a shared language and prioritize interventions with clearer evidence.

DDI measures five drag categories (Decision, Review, Infrastructure, Release, Debt) plus operational signals for waiting time, unblock speed, and merge-to-production flow.

Primary hub page: https://aizetech.nl/delivery-drag-index  
Survey: https://tally.so/r/EkQQB2

## What DDI is and is not

- DDI is a fast diagnostic lens for delivery friction.
- DDI is not a replacement for DORA, SPACE, or flow metrics.
- DDI is designed to surface likely bottlenecks early and guide where deeper analysis should start.

## Current status

- Cycle: 1 (preliminary)
- Valid responses: n=14
- Next public milestone: n=50 valid responses

## Cycle 1 snapshot

- Review Drag (>24h PR cycle time): 71.4% (10/14)
- Teams losing 3+ hours/week waiting: 85.7% (12/14)
- Average DDI score: 47.9/100

Full stats: [`data/cycle-1-summary.md`](./data/cycle-1-summary.md)

## Scoring in 30 seconds

- 9 questions are asked.
- 8 questions are scored (team size is segmentation only).

| Component | Scoring |
|---|---|
| 5 drag questions (Yes/No) | 0 or 10 points each |
| Lost Time | 0 to 20 points |
| Unblock Speed | 0 to 15 points |
| Iteration Confidence | 0 to 15 points |
| Total DDI score | 0 to 100 |

Details: [`methodology.md`](./methodology.md)

## Core files

- Methodology: [`methodology.md`](./methodology.md)
- Data contract and schema versioning: [`data/schema.md`](./data/schema.md)
- Cycle data summary: [`data/cycle-1-summary.md`](./data/cycle-1-summary.md)
- Version history: [`changelog.md`](./changelog.md)
- Contribution guide: [`CONTRIBUTING.md`](./CONTRIBUTING.md)

## How to cite

Use this format:

```text
Duzgun, B. (2026). Delivery Drag Index (DDI), v1.0 (Cycle 1 preliminary).
https://github.com/aizetech/delivery-drag-index
```

If citing a specific cycle summary, include the file path and access date.

## Privacy

Survey responses are anonymous by default. Email is optional and only used when respondents want benchmark follow-up context.

## License

All licensing and trademark terms are defined in `LICENSE`.
