# OKR Framework for Quality Engineering

OKRs — Objectives and Key Results — are one of the most 
useful tools available to a QE transformation, and one 
of the most commonly misused.

Misused, they produce quality teams that are measured 
on the wrong things and optimise accordingly. Well-designed, 
they align quality investment with business outcomes, 
make QE impact visible, and create the shared accountability 
between QE and engineering leadership that transformations 
need.

This document provides a framework for setting QE OKRs 
at different levels of the organisation, with examples 
grounded in outcome rather than activity.

---

## The Principles

### Measure outcomes, not outputs

The most common OKR mistake in QE is measuring 
what QE does rather than what changes as a result.

| Output (wrong) | Outcome (right) |
|---|---|
| Automate 200 test cases | Reduce regression cycle from 3 days to 4 hours |
| Achieve 80% code coverage | Reduce defect escape rate by 30% |
| Run performance tests monthly | 99th percentile response time within SLA at peak load |
| Deliver QE onboarding programme | Developers write unit tests without QE prompting |
| Create test strategy documentation | Test strategy reviewed and signed off by 3 engineering teams |

### Connect to things leadership cares about

QE OKRs that only QE cares about are a missed 
opportunity. The most powerful quality OKRs are 
the ones that appear in engineering director 
and VP-level conversations — because they connect 
to delivery confidence, customer experience, 
and commercial outcomes.

### Involve the right people in setting them

OKRs set in isolation by QE are QE commitments. 
OKRs set jointly between QE and engineering 
leadership are shared commitments. 
The difference in ownership is significant.

### Be honest about what is in and out of QE's control

A key result that depends entirely on QE action 
is fine. A key result that depends on engineering 
teams changing their behaviour requires 
those teams to be part of setting it.

---

## OKR Structure by Level

### Level 1: QE Function OKRs

These are the headline OKRs for the quality 
engineering function as a whole. 
They should connect directly to the 
transformation's north star.

**Frequency:** Quarterly, aligned with engineering 
planning cycles.  
**Set by:** Head/Director of QE with 
executive sponsor alignment.  
**Reviewed by:** Engineering leadership.

---

**Example: Transformation Phase 2 (Activate)**

*Objective: Demonstrate that better quality practices 
produce measurably better outcomes in pilot teams.*

Key Results:
- KR1: Reduce CI pipeline failure rate (non-code-related) 
  from [baseline]% to <5% in pilot team A
- KR2: Baseline defect escape rate across 3 product 
  areas by end of quarter
- KR3: At least 2 engineering managers actively 
  advocate for broader rollout of pilot practices 
  (measured by their attendance/contribution to 
  QE planning sessions)
- KR4: Pilot team B has API test coverage for 
  all critical integration touchpoints, 
  with suite running in CI in under 8 minutes

---

**Example: Transformation Phase 3 (Scale)**

*Objective: Embed quality ownership across engineering 
teams so that quality outcomes are driven by teams, 
not policed by QE.*

Key Results:
- KR1: 4 engineering teams have quality outcomes 
  included in their own team OKRs
- KR2: Defect escape rate across the estate 
  reduces from [baseline] to [target] 
- KR3: Mean time to detect production issues 
  reduces from [baseline] to [target]
- KR4: QE Community of Practice is attended by 
  engineers from at least 6 teams for 3 consecutive months
- KR5: 0 teams still running a manual-only 
  regression cycle by end of quarter

---

**Example: Mature transformation / Optimise phase**

*Objective: Quality engineering drives continuous 
improvement across the engineering organisation 
with high autonomy and low QE overhead.*

Key Results:
- KR1: Deployment frequency increases by [X]% 
  quarter-on-quarter with no increase in change 
  failure rate
- KR2: QE team spends >60% of time on 
  complex/high-value work (exploratory, performance, 
  security, AI-assisted) vs routine 
  (measured via team allocation tracking)
- KR3: New features arrive with unit tests and 
  integration test coverage written by developers 
  in >80% of cases
- KR4: Customer-facing defect rate reduces 
  by [X]% year-on-year

---

### Level 2: Embedded QE / Team-Level OKRs

These OKRs are set jointly between the embedded 
QE practitioner and the engineering team. 
They should connect to both the team's delivery 
goals and the broader transformation OKRs.

**Frequency:** Quarterly, aligned with team planning.  
**Set by:** Embedded QE with engineering manager.  
**Reviewed by:** Engineering manager and QE lead.

---

**Example: Team with strong delivery pace, 
weak quality foundation**

*Objective: Build the quality foundation that 
allows this team to move faster with confidence.*

Key Results:
- KR1: Unit test coverage for [core service] 
  increases from [baseline]% to 70%
- KR2: Team adopts three-amigos for all 
  stories > [X] points for 2 consecutive sprints
- KR3: Zero manual-only test cases for 
  new features shipped this quarter
- KR4: Flaky test count in team's suite 
  reduces from [baseline] to <3

---

**Example: Team with legacy codebase and test debt**

*Objective: Reduce the cost and risk of working 
in legacy areas without stopping delivery.*

Key Results:
- KR1: Characterisation tests written for 
  [top 3 highest-risk legacy modules]
- KR2: Test suite for [legacy service] 
  runs in CI without manual intervention
- KR3: No new features shipped without 
  integration test coverage at the API layer
- KR4: Team can deploy [legacy service] 
  independently from [coupled service] at least once

---

### Level 3: QE Community of Practice OKRs

The CoP OKRs focus on capability-building, 
knowledge sharing, and cross-team improvement. 
These are distinct from delivery OKRs — 
they measure the health and impact of the 
QE function as a learning community.

**Frequency:** Quarterly.  
**Set by:** CoP leads (which should rotate, 
not be permanently owned by the Head of QE).  
**Reviewed by:** QE team and invited engineering managers.

---

**Example CoP OKRs:**

*Objective: Build quality engineering capability 
across the organisation, not just within the QE function.*

Key Results:
- KR1: 3 learning sessions delivered by 
  developers (not QE) on quality topics they 
  own in their teams
- KR2: Shared testing framework is adopted 
  by [X] teams with documented setup time 
  under [Y] hours
- KR3: QE contribution to architectural 
  decision records (ADRs) in at least 4 teams 
  this quarter
- KR4: At least 2 QE practitioners complete 
  an upskilling goal in a capability area 
  outside their current specialism

---

## What to Avoid

### Vanity OKRs

Key results that look good but do not change anything.

*Example:* "QE strategy document published and 
distributed to all engineering teams."

A document is not an outcome. Replace with: 
"QE strategy reviewed and actioned by 4 engineering 
managers, evidenced by changes to their team's 
testing approach."

---

### Unilateral OKRs

Key results that QE sets for other people's 
behaviour without involving them.

*Example:* "All developers write unit tests 
for every feature."

This is not a QE key result — it is a demand 
on developers. If developers are not part of 
setting it, they are not accountable for it. 
Replace with a QE-owned enablement key result: 
"Unit testing skills session delivered to 
[X] developer teams, with [Y]% reporting 
improved confidence in test design."

---

### Output OKRs dressed as outcomes

Key results that measure activity volume 
rather than change in state.

*Example:* "200 automated tests added to the 
regression suite."

Replace with: "Regression cycle reduced from 
[X hours] to [Y hours] with no reduction in 
defect detection rate."

---

### Unmeasurable Key Results

Key results with no credible measurement method.

*Example:* "QE is seen as a strategic partner 
by engineering leadership."

If you cannot measure it, it is an aspiration, 
not a key result. Replace with something observable: 
"QE invited to participate in engineering 
leadership planning sessions for 2 consecutive quarters."

---

## The OKR Review Cadence

| Review Type | Frequency | Participants | Focus |
|---|---|---|---|
| Weekly check-in | Weekly | QE leads | Progress blockers, confidence rating |
| Mid-quarter review | 6 weeks in | QE + sponsor | At-risk KRs, early wins to amplify |
| End-of-quarter review | Quarterly | QE + engineering leadership | Results, learnings, next quarter |
| Annual review | Annually | QE + exec sponsor | Progress toward north star, strategic adjustments |

### Confidence Ratings

At each weekly check-in, rate each KR:

- 🟢 **On track** — likely to achieve
- 🟡 **At risk** — needs attention or plan adjustment
- 🔴 **Off track** — needs intervention or reset

Red ratings are not failures — they are information. 
The right response to a red rating is an honest 
conversation about what is blocking progress 
and what needs to change, not pressure to 
make it green without addressing the root.

---

## OKR Template

```
OBJECTIVE:
[A qualitative statement of what you are trying 
to achieve this quarter. Inspiring but specific 
to your context. Not a list of tasks.]

KEY RESULT 1:
Metric: [What you are measuring]
Baseline: [Current state]
Target: [End-of-quarter target]
Owner: [Who is accountable]
Measurement method: [How you will know]

KEY RESULT 2:
[Same structure]

KEY RESULT 3:
[Same structure]

CONFIDENCE RATING: [🟢 🟡 🔴] as of [date]

BLOCKERS:
[What is getting in the way, if anything]

DEPENDENCIES:
[What this key result depends on that is 
outside QE's direct control]
```

---

*Back to: [Transformation Roadmap Template](./transformation-roadmap-template.md)*  
*Also: [Metrics and Outcomes](../05-metrics/measuring-quality-not-activity.md)*
