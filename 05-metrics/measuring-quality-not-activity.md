# Measuring Quality, Not Activity

What you measure determines what behaviour 
you get. In quality engineering, measurement 
is frequently pointed at the wrong things — 
producing teams that optimise for looking 
good on metrics rather than actually 
improving quality outcomes.

This document establishes the metrics 
framework this playbook advocates: 
outcome-focused, honest about what 
is and is not measurable, and designed 
to drive the right behaviour rather 
than the right numbers.

---

## The Measurement Trap

The most common QE metrics tell you 
what happened, not whether quality improved:

| Metric | What it measures | What it incentivises |
|---|---|---|
| Test case count | Volume of tests written | Writing more tests |
| Automation coverage % | Tests as proportion of code lines | Automating easy things first |
| Defects found in QE | How much QE caught | Finding bugs late, not preventing them |
| Test pass rate | Proportion of tests currently passing | Disabling failing tests |
| Number of automated tests | Volume of automation | Adding rather than improving |

None of these are useless. All of them 
are incomplete. Used alone, they produce 
teams that measure well and improve poorly.

---

## The Metrics That Matter

### Defect Escape Rate

**What it measures:**  
The proportion of defects that reach 
production vs those caught before release.

**Why it matters:**  
This is the most direct measure of 
whether your quality practices are working. 
An organisation with a high defect escape rate 
has a quality problem regardless of how 
many tests it has.

**How to measure:**  
`Defects in production / (Defects in production + Defects caught pre-production)`

**Target direction:** Down, over time.  
**Baseline first:** Most organisations 
do not know their current escape rate. 
Establishing the baseline is the first step.

---

### Mean Time to Detect (MTTD)

**What it measures:**  
How long between when a defect is introduced 
and when it is detected.

**Why it matters:**  
The faster you detect, the cheaper the fix. 
A defect detected in the developer's 
local environment costs minutes. 
The same defect detected in production 
costs hours or days. MTTD captures 
how far left your detection actually is.

**How to measure:**  
Requires tracking when defects were 
introduced (commit timestamp where possible) 
and when detected. 
Approximate buckets are useful even 
if precision is limited:
- Detected in development (pre-PR)
- Detected in CI/CD pipeline
- Detected in QA environment
- Detected in staging
- Detected in production

**Target direction:** Move detections earlier.

---

### Change Failure Rate

**What it measures:**  
The proportion of deployments that result 
in degraded service, requiring a hotfix, 
rollback, or patch.

**Why it matters:**  
This is a DORA metric that directly 
connects quality practice to 
delivery outcomes. A high change 
failure rate means releases are 
not being adequately validated 
before reaching production.

**Industry benchmarks (DORA):**
- Elite: <5% change failure rate
- High: 5-15%
- Medium: 10-15%
- Low: >15%

---

### Deployment Frequency

**What it measures:**  
How often code is deployed to production.

**Why it matters for QE:**  
Higher deployment frequency with stable 
or improving quality is the goal of 
a mature QE transformation. 
It indicates that quality processes 
are enabling delivery, not constraining it.

The common misconception is that 
better quality practice means slower 
delivery. The data consistently 
shows the opposite — organisations 
with better quality practices 
deploy more frequently.

---

### Mean Time to Recover (MTTR)

**What it measures:**  
How long it takes to restore service 
after a quality-related incident.

**Why it matters:**  
Not all defects are preventable. 
MTTR measures how well the organisation 
detects and responds when they do reach production. 
Good observability, clear incident processes, 
and practiced rollback procedures 
all improve MTTR.

---

### Test Suite Health Metrics

These are the operational metrics 
for the automation estate itself.

| Metric | Description | Target |
|---|---|---|
| Flakiness rate | % of tests that fail on unchanged code | <2% |
| Pipeline duration | Time from commit to quality signal | <10 min (fast gate) |
| Skip rate | % of tests currently skipped | 0% (or declining with active tickets) |
| Suite maintenance time | % of QE time on maintenance vs new capability | <30% |
| Test pyramid ratio | Distribution across unit:integration:API:UI | Pyramid shape |

---

### Team Quality Confidence

**What it measures:**  
How confident engineering teams feel 
in what they are shipping — subjective, 
but consistently valuable.

**How to measure:**  
Simple, regular survey. One question:  
*"On a scale of 1-10, how confident 
are you in the quality of what your 
team shipped this sprint?"*

Run it every sprint or every month. 
Track the trend, not the absolute number. 
Follow up on low scores with direct 
conversations — the score tells you 
something is wrong; the conversation 
tells you what.

This metric is uncomfortable for 
some stakeholders because it is 
subjective. That is precisely why 
it is valuable — it captures things 
that objective metrics miss.

---

## The Metrics Rollout

Not all of these should be introduced 
at once. The sequence matters:

**Phase 1 (Discover/Activate):**  
Baseline defect escape rate and 
change failure rate. Establish 
test suite health metrics. 
Introduce team confidence survey.

**Phase 2 (Scale):**  
Track MTTD distribution. 
Connect quality metrics to 
engineering leadership reporting. 
Establish DORA baseline.

**Phase 3 (Optimise):**  
All metrics in active use. 
Quality outcome trends reviewed 
in leadership forums. 
Metrics driving investment decisions, 
not just reporting status.

---

*Next: [DORA and Quality](./dora-and-quality.md)*  
*Templates: [Quality Metrics Framework](./templates/quality-metrics-framework.md)*
