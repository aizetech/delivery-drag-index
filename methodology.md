# DDI Methodology

This document details the complete survey instrument, drag category definitions, and scoring system for the Delivery Drag Index.

## Survey Structure

The DDI consists of 9 questions organized into three sections:

1. **Team Context** (1 question) — Team size cohort
2. **Five Drag Categories** (5 questions) — Binary yes/no indicators
3. **Operational Metrics** (3 questions) — Scaled measurements of time and velocity

## Complete Survey Questions

### Section 1: Team Context

#### Q1: Engineering Team Size

**Question**: Which cohort matches your current team structure?

**Options**:
- A: 1-10 Devs (Seed)
- B: 11-50 Devs (Series A/B)
- C: 51-150 Devs (Scale-up)
- D: 150+ Devs (Enterprise)

**Purpose**: Segment results for meaningful cohort comparisons.

---

### Section 2: Five Drag Categories

Each drag category is worth **10 points** if answered "Yes", **0 points** if answered "No".

#### Q2: Decision Drag

**Question**: In the last 30 days, has a feature been "ready for production" but sat idle for >48 hours awaiting a final sign-off or stakeholder approval?

**Options**:
- A: Yes → **10 points**
- B: No → **0 points**

**What it measures**: Delay between technical completion and business approval. Indicates unclear decision authority or stakeholder bottlenecks.

---

#### Q3: Review Drag

**Question**: Is your team's average Pull Request (PR) cycle time—from first commit to merge—currently longer than 24 hours?

**Options**:
- A: Yes → **10 points**
- B: No → **0 points**

**What it measures**: Code review throughput. 24-hour threshold represents one business day; exceeding it suggests review capacity, context switching, or unclear ownership issues.

---

#### Q4: Infrastructure Drag

**Question**: Do engineers have to wait on a ticket or another team to provision cloud resources, databases, or staging environments?

**Options**:
- A: Yes → **10 points**
- B: No → **0 points**

**What it measures**: Self-service infrastructure maturity. Indicates dependency on ops/platform teams for routine provisioning.

---

#### Q5: Release Drag

**Question**: Does your deployment process require a manual "Go/No-Go" meeting or a human QA gate before hitting production?

**Options**:
- A: Yes → **10 points**
- B: No → **0 points**

**What it measures**: Deployment automation and confidence. Manual gates suggest insufficient automated testing, monitoring, or rollback capabilities.

---

#### Q6: Debt Drag

**Question**: In your last sprint, did you have to drop planned feature work to handle an urgent bug or outage?

**Options**:
- A: Yes → **10 points**
- B: No → **0 points**

**What it measures**: Technical debt and system stability. Unplanned work interruptions indicate quality issues or insufficient buffer capacity.

---

### Section 3: Operational Metrics

These questions use scaled scoring to capture gradients of severity.

#### Q7: The "Lost Time"

**Question**: Estimate: How many hours per week do you lose to "Waiting" (CI, builds, reviews, approvals)?

**Options**:
- A: 0-2 hours → **0 points**
- B: 3-5 hours → **5 points**
- C: 5-10 hours → **10 points**
- D: 10+ hours → **20 points**

**What it measures**: Total idle time per engineer per week. Captures cumulative impact of all wait states in the delivery pipeline.

---

#### Q8: The "Unblock" Speed

**Question**: When you are blocked by an external dependency, how long does it usually take to get unblocked?

**Options**:
- A: Same day → **0 points**
- B: 1-2 days → **5 points**
- C: 3+ days → **15 points**

**What it measures**: Cross-team coordination and dependency resolution speed. Longer unblock times indicate organizational friction or unclear escalation paths.

---

#### Q9: Iteration Confidence

**Question**: Once code is reviewed and merged, how long does it typically take to go live in Production?

**Options**:
- A: < 1 Hour (Automated) → **0 points**
- B: Same Day → **0 points**
- C: 1-2 Days → **5 points**
- D: Weekly or slower → **15 points**

**What it measures**: Deployment frequency and automation maturity. Time-to-production reflects confidence in release process and rollback capabilities.

---

## Scoring System

### Score Calculation

**Total DDI Score** = Sum of all question scores

**Formula**:
```
DDI = Decision_Drag + Review_Drag + Infrastructure_Drag + Release_Drag + Debt_Drag
      + Lost_Time + Unblock_Speed + Iteration_Confidence
```

**Score Range**: 0-100 points

### Score Interpretation

| Score Range | Interpretation | Characteristics |
|-------------|----------------|-----------------|
| 0-20 | **Low Drag** | Highly automated, self-service infrastructure, fast feedback loops |
| 21-40 | **Moderate Drag** | Some bottlenecks present, room for optimization |
| 41-60 | **High Drag** | Multiple constraints active, velocity significantly impacted |
| 61-80 | **Severe Drag** | Systemic issues, likely multiple organizational and technical bottlenecks |
| 81-100 | **Critical Drag** | Delivery system is critically constrained, urgent intervention needed |

**Note**: Interpretation is contextual. A score of 50 in a 10-person startup may have different causes than the same score in a 150-person scale-up.

### Example Score Calculation

**Example Team**:
- Decision Drag: No → 0
- Review Drag: Yes → 10
- Infrastructure Drag: Yes → 10
- Release Drag: No → 0
- Debt Drag: Yes → 10
- Lost Time: 5-10 hours → 10
- Unblock Speed: 1-2 days → 5
- Iteration Confidence: 1-2 Days → 5

**Total Score**: 0 + 10 + 10 + 0 + 10 + 10 + 5 + 5 = **50 points**

**Interpretation**: High drag. Primary issues are review bottleneck, infrastructure provisioning delays, and technical debt interruptions. Combined with significant lost time, this team likely needs process and tooling interventions.

---

## Drag Category Definitions

### Decision Drag

**Definition**: Features technically complete but waiting for business sign-off, stakeholder approval, or final go-ahead.

**Common Causes**:
- Unclear decision authority
- Stakeholder unavailability
- Lack of trust in technical judgment
- Over-involved product/business review

**Typical Interventions**:
- Define RACI for feature approvals
- Establish "approve by default" policies for low-risk changes
- Implement time-boxed approval windows

---

### Review Drag

**Definition**: Pull requests sitting in review queue for extended periods before merge.

**Common Causes**:
- Insufficient reviewer capacity
- Large PR sizes requiring extensive review
- Unclear code ownership
- Context switching between review and feature work
- Lack of review prioritization

**Typical Interventions**:
- Establish PR size limits
- Implement code ownership (CODEOWNERS)
- Create review SLAs by priority
- Use Ship-Show-Ask review triage

---

### Infrastructure Drag

**Definition**: Engineers blocked waiting for infrastructure resources to be provisioned.

**Common Causes**:
- Manual provisioning workflows
- Centralized ops/platform bottleneck
- Lack of self-service tooling
- Security/compliance approval gates

**Typical Interventions**:
- Implement Infrastructure as Code
- Provide self-service provisioning with guardrails
- Automate common provisioning requests
- Pre-provision environments

---

### Release Drag

**Definition**: Deployment process requires manual approval meetings or human QA gates.

**Common Causes**:
- Low confidence in automated testing
- Fear of production incidents
- Compliance requirements (real or perceived)
- Legacy release processes

**Typical Interventions**:
- Increase automated test coverage
- Implement feature flags for risk mitigation
- Establish progressive rollout strategies
- Create clear rollback procedures

---

### Debt Drag

**Definition**: Planned work interrupted by urgent bugs, outages, or technical debt firefighting.

**Common Causes**:
- Insufficient quality practices
- Technical debt accumulation
- Inadequate monitoring/alerting
- Lack of buffer capacity for maintenance

**Typical Interventions**:
- Reserve capacity for debt reduction (e.g., 20% time)
- Implement stability metrics and SLOs
- Establish bug severity triage
- Prevent new debt through quality gates

---

## Data Quality Criteria

Survey responses are included in aggregate statistics if they meet these criteria:

1. **Usable responses**: At least 8 of 9 questions answered and a valid total score present
2. **Non-duplicate**: Unique submission ID
3. **Valid patterns**: Response patterns consistent with real team behavior
4. **Manual review**: Responses reviewed for spam, test submissions, or obvious gaming

Internal test submissions are excluded from primary aggregate statistics. Any future comparative benchmarks will be labeled separately from respondent data.

---

## Survey Evolution

The DDI survey is versioned. Changes to questions, scoring, or categories are documented in [changelog.md](./changelog.md).

**Current Version**: v1.0 (Cycle 1, February 2026)

Future iterations may:
- Add new drag categories (e.g., Coordination Drag, Documentation Drag)
- Refine scoring weights based on statistical analysis
- Introduce sub-categories for deeper diagnosis
- Add contextual questions (e.g., AI tooling adoption, deployment frequency)

Changes will be tracked transparently, and historical data will be preserved with version context.

---

_For questions about methodology, contact berkan.duzgun@aizetech.nl_
