# Data Contract (Cycle 1)

## Schema Versioning

- **Current Schema: v1.0**
- Changes to the survey instrument or scoring logic trigger a schema version bump to maintain longitudinal validity.

This file defines how DDI response rows are treated for public aggregates.

## Source and scope

- Source: Tally survey exports
- Cycle: 1
- Public summary file: `data/cycle-1-summary.md`

## Row-level inclusion rules

A submission is considered valid for Cycle 1 if it meets all of the following:

1. Has a unique submission identifier
2. Includes team-size cohort and enough answered items to compute a valid total score
3. Is not flagged as internal test data, duplicate, or obvious spam

## Missing-value handling

- Overall score metrics use rows with a valid total DDI score.
- Per-question distributions use per-metric denominators.
- If a field is missing in an otherwise valid row, that row is excluded only from that metric's denominator.

Example in Cycle 1:
- One valid row is missing `Unblock Speed`.
- Therefore `Unblock Speed` percentages use `n=13`, while overall score stats use `n=14`.

## Internal test data policy

- Internal test submissions are excluded from primary respondent aggregates.
- If future persona or synthetic benchmarks are published, they must be labeled separately from respondent-derived metrics.

## Publication policy

- Publish aggregate metrics only.
- Do not publish raw respondent-level data with email or identifying fields.
