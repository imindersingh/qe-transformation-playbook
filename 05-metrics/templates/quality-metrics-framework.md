# Quality Metrics Framework Template

**Organisation:**  
**Owner:**  
**Last reviewed:**  
**Review cadence:**

---

## Metric Inventory

### Outcome Metrics

| Metric | Definition | Current Baseline | Target | Measurement Method | Owner | Cadence |
|---|---|---|---|---|---|---|
| Defect Escape Rate | Defects in prod / total defects | | | | | Monthly |
| Change Failure Rate | Failed deployments / total deployments | | | | | Monthly |
| Mean Time to Detect | Avg time from introduction to detection | | | | | Monthly |
| Mean Time to Recover | Avg time from incident to resolution | | | | | Per incident |
| Deployment Frequency | Deployments to production per period | | | | | Weekly |
| Team Quality Confidence | Survey score 1-10 | | | | | Per sprint |

---

### Pipeline and Suite Health Metrics

| Metric | Definition | Current Baseline | Target | Owner | Cadence |
|---|---|---|---|---|---|
| Pipeline Reliability | % of failures on unchanged code that are genuine | | >95% | | Weekly |
| Pipeline Duration (fast gate) | Time from commit to fast gate result | | <10 min | | Weekly |
| Pipeline Duration (full gate) | Time from commit to full suite result | | <60 min | | Weekly |
| Flakiness Rate | % of tests failing intermittently | | <2% | | Weekly |
| Skip Rate | % of tests currently skipped | | 0% | | Monthly |
| Maintenance Ratio | % QE time on maintenance vs new capability | | <30% | | Monthly |

---

### Coverage and Pyramid Metrics

| Layer | Current Count | % of Suite | Target % | Health |
|---|---|---|---|---|
| Unit | | | 60-70% | |
| Integration | | | 15-20% | |
| Contract | | | 5-10% | |
| API / Service | | | 10-15% | |
| UI / E2E | | | 5-10% | |
| Performance | | | — | |
| Security | | | — | |

---

## Metric Definitions and Measurement Guidance

### Defect Escape Rate

**Formula:**  
`Production defects / (Production defects + Pre-production defects) × 100`

**Data sources:**
- Bug tracking system (Jira, Linear, etc.)
- Production incident log
- QA defect log

**Gotchas:**
- Ensure consistent defect classification 
  across environments
- Exclude defects raised by internal teams 
  vs customers separately
- Define "production defect" clearly — 
  does it include monitoring alerts? 
  Customer-reported only?

---

### Change Failure Rate

**Formula:**  
`Deployments causing incident / Total deployments × 100`

**Data sources:**
- Deployment log (CI/CD platform)
- Incident management system
- On-call runbooks

**Gotchas:**
- Define what constitutes a "failed" deployment 
  (rollback? Hotfix needed? Customer impact?)
- Distinguish between infrastructure 
  failures and application quality failures

---

### Mean Time to Detect

**Measurement approach:**

Track where defects are detected across 
these categories:

| Detection Point | Value | Description |
|---|---|---|
| Pre-commit | 5 | Developer catches before pushing |
| CI pipeline | 4 | Caught in automated pipeline |
| QA environment | 3 | Caught in dedicated test environment |
| Staging | 2 | Caught in pre-production |
| Production | 1 | Reached live environment |

Report as distribution across these points, 
not a single average. The goal is to shift 
the distribution toward the left.

---

## Reporting Template

### Monthly Quality Summary

**Period:** [Month Year]  
**Prepared by:**  
**Distribution:**

#### Headline Metrics

| Metric | Previous | Current | Trend | Target |
|---|---|---|---|---|
| Defect Escape Rate | | | ↑↓→ | |
| Change Failure Rate | | | ↑↓→ | |
| Deployment Frequency | | | ↑↓→ | |
| Team Quality Confidence | | | ↑↓→ | |

#### Pipeline Health

| Metric | Status | Notes |
|---|---|---|
| Flakiness Rate | 🟢🟡🔴 | |
| Pipeline Duration | 🟢🟡🔴 | |
| Skip Rate | 🟢🟡🔴 | |

#### Notable Events

*Production incidents with quality root cause:*
- [Date] — [Brief description] — [Root cause] — [Action taken]

*Quality improvements shipped:*
- [Description] — [Impact]

#### Actions and Owners

| Action | Owner | Due | Status |
|---|---|---|---|
| | | | |

---

## Metric Review Checklist

Use at each regular metrics review:

- [ ] Are all baseline values still accurate 
  (has anything changed in how we measure)?
- [ ] Have any metrics been trending in 
  the wrong direction for 2+ consecutive periods?
- [ ] Are there any metrics we should retire 
  (no longer informing decisions)?
- [ ] Are there any new metrics we should add 
  (gaps in our current picture)?
- [ ] Are the right people seeing these metrics 
  (are they reaching engineering managers 
  and leadership, not just QE)?
- [ ] Are any metrics being gamed 
  (is behaviour changing to improve the number 
  without improving the outcome)?

---

*Back to: [Measuring Quality Not Activity](../measuring-quality-not-activity.md)*
