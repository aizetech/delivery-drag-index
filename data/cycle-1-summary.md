# Cycle 1 Summary — Preliminary Findings

- Collection period: February 2026
- Valid sample: n=14 (19 submissions total, 5 internal test entries excluded)
- Survey version: v1.0

## Overall

| Metric | Value |
|---|---|
| Average DDI score | 47.9/100 |
| Median DDI score | 50.0/100 |
| Score range | 15-85 |

## Drag prevalence (Yes responses)

| Drag category | Value |
|---|---|
| Review Drag | 71.4% (10/14) |
| Release Drag | 50.0% (7/14) |
| Infrastructure Drag | 42.9% (6/14) |
| Debt Drag | 42.9% (6/14) |
| Decision Drag | 35.7% (5/14) |

## Operational distributions

### Lost Time (hours/week lost waiting)

| Bucket | Count | Percent |
|---|---:|---:|
| 0-2 hours | 2 | 14.3% |
| 3-5 hours | 8 | 57.1% |
| 5-10 hours | 0 | 0.0% |
| 10+ hours | 4 | 28.6% |

3+ hours/week lost waiting: 85.7% (12/14).

### Unblock Speed

Note: one valid submission has missing unblock-speed value; percentages below use n=13 answered responses.

| Bucket | Count | Percent |
|---|---:|---:|
| Same day | 2 | 15.4% |
| 1-2 days | 6 | 46.2% |
| 3+ days | 5 | 38.5% |

### Iteration Confidence (merge to production)

| Bucket | Count | Percent |
|---|---:|---:|
| < 1 Hour (Automated) | 2 | 14.3% |
| Same Day | 3 | 21.4% |
| 1-2 Days | 3 | 21.4% |
| Weekly or slower | 6 | 42.9% |

## Cohort averages

| Cohort | n | Avg score | Range |
|---|---:|---:|---|
| 1-10 devs | 4 | 28.8 | 15-50 |
| 11-50 devs | 2 | 72.5 | 70-75 |
| 51-150 devs | 5 | 52.0 | 15-85 |
| 150+ devs | 3 | 50.0 | 30-70 |

Small teams (1-10) show lowest drag, likely due to fewer coordination points and direct communication paths. Mid-size teams (11-50) show highest average drag, suggesting rapid scaling challenges and process formalization lag. Scale-up teams (51-150) display high variance (15-85 range), indicating divergent approaches to delivery operations at this inflection point.

## Data quality policy

Public metrics are computed from valid submissions only. Internal tests, duplicates, and obvious spam are excluded before publication.

## Limits

- Small sample size (n=14)
- Self-selection bias
- Self-reported answers
- Early distribution-channel bias

Treat this cycle as directional, not definitive.
