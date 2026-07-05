# Current State Report Template

**Organisation:**  
**Assessment Period:**  
**Prepared by:**  
**Date:**  
**Version:**  
**Distribution:** [List stakeholders who should receive this]

---

> **How to use this template**
>
> This is a structured template, not a form to fill in. 
> The headings and prompts are guides — adapt them to 
> reflect what you actually found. A good current state 
> report is specific, honest, and actionable. A report 
> full of hedged language and generic observations 
> is worth nothing.
>
> Remove this guidance block before sharing.

---

## Executive Summary

*2-3 paragraphs maximum. Write this last. It should be 
the most honest thing in the document.*

**The situation:** What is the headline quality position 
of this organisation right now? Not in technical detail — 
in terms of what it means for the business, for delivery 
confidence, and for the teams doing the work.

**The opportunity:** What is the most important thing 
that could change, and what would it unlock?

**The ask:** What does this organisation need to commit 
to — from leadership specifically — for meaningful 
improvement to happen?

---

## Assessment Scope and Method

**Teams and areas assessed:**
- [Team / Area 1]
- [Team / Area 2]
- [Team / Area 3]

**Assessment activities:**
- Stakeholder interviews: [X interviews across Y roles]
- System and artefact review: [CI/CD, test suite, 
  defect data, production incidents]
- Direct observation: [Sprint ceremonies, deployments, 
  test execution if applicable]
- Documentation review: [Existing strategies, plans, 
  standards]

**Scope limitations:**
*What was not covered, and why. Be explicit. 
A scoped assessment is fine; an invisible scope 
is a credibility risk.*

---

## Current State Findings

### 1. Quality Engineering Practice

**Summary:**  
*One paragraph on the overall state of QE practice.*

**What is working:**
- [Specific, named example]
- [Specific, named example]

**What is not working:**
- [Specific, named example with evidence]
- [Specific, named example with evidence]

**The most significant concern in this area:**  
*One clear, direct statement. No hedging.*

---

### 2. Engineering Culture and Quality Ownership

**Summary:**  
*One paragraph on how quality is owned — or not — 
across the engineering organisation.*

**What is working:**
- [Specific, named example]

**What is not working:**
- [Specific, named example with evidence]

**Notable finding:**  
*Something from the interviews that illustrates the 
culture reality. Can be anonymised but should be specific.*

> *Example: "In multiple interviews across different 
> teams, developers described quality as 'QE's job' 
> rather than a shared responsibility. This was 
> not framed as a complaint — it reflects how the 
> organisation has been structured."*

---

### 3. CI/CD and Pipeline Maturity

**Current pipeline overview:**

| Dimension | Current State | Assessment |
|---|---|---|
| CI pipeline exists | Yes / No / Partial | 🟢 / 🟡 / 🔴 |
| Runs on every commit | Yes / No / Sometimes | 🟢 / 🟡 / 🔴 |
| Pipeline duration | [X minutes] | 🟢 / 🟡 / 🔴 |
| Pipeline reliability | [X% pass rate on green code] | 🟢 / 🟡 / 🔴 |
| Quality gates present | Yes / No / Limited | 🟢 / 🟡 / 🔴 |
| Deployment automated | Yes / No / Partial | 🟢 / 🟡 / 🔴 |
| Environment parity | High / Medium / Low | 🟢 / 🟡 / 🔴 |

**Key finding:**  
*The single most important thing about the pipeline 
state right now.*

---

### 4. Test Suite Assessment

**Current automation landscape:**

| Layer | Exists | Owned by | Approximate count | Health |
|---|---|---|---|---|
| Unit tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| Integration tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| Contract tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| API tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| UI / E2E tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| Performance tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |
| Security tests | Yes / No | Dev / QE / Both | [~X] | 🟢 / 🟡 / 🔴 |

**Test pyramid shape:**

*Describe the actual shape — pyramid, inverted pyramid, 
ice cream cone, hourglass. Be specific about what this 
means for confidence and maintenance cost.*

**Most significant test suite concern:**  
*Direct statement with evidence.*

---

### 5. Test Data and Environment Management

**Environment health:**

| Environment | Stability | Parity with Prod | Provisioning |
|---|---|---|---|
| Development | 🟢 / 🟡 / 🔴 | High / Medium / Low | [Manual / Auto] |
| Test / QA | 🟢 / 🟡 / 🔴 | High / Medium / Low | [Manual / Auto] |
| Staging | 🟢 / 🟡 / 🔴 | High / Medium / Low | [Manual / Auto] |

**Test data:**
- How test data is created: [Manual / Scripts / Factories / Synthetic / Prod copy]
- Test data stability: [Stable / Frequently breaks tests / Significant constraint]
- Data privacy compliance: [In place / Partial / Risk]
- Cross-team data contention: [None / Occasional / Frequent blocker]

**Key finding:**  
*If environment and data issues are blocking quality 
practice, say so directly here.*

---

### 6. Metrics and Visibility

**What is currently measured:**

| Metric | Measured | Reported to | Used for decisions |
|---|---|---|---|
| Test pass rate | Yes / No | [Who] | Yes / No |
| Automation coverage | Yes / No | [Who] | Yes / No |
| Defect escape rate | Yes / No | [Who] | Yes / No |
| Production incident rate | Yes / No | [Who] | Yes / No |
| Deployment frequency | Yes / No | [Who] | Yes / No |
| Change failure rate | Yes / No | [Who] | Yes / No |
| Mean time to detect | Yes / No | [Who] | Yes / No |
| Mean time to resolve | Yes / No | [Who] | Yes / No |

**Assessment:**  
*Are the right things being measured? Is measurement 
driving behaviour — and if so, is it the right behaviour?*

---

### 7. Team Structure and Skills

**Current QE structure:**  
*Describe the model — centralised, embedded, hybrid.*

**Headcount and distribution:**

| Team / Area | QE Headcount | Developer Headcount | Ratio |
|---|---|---|---|
| [Team 1] | [X] | [X] | 1:[X] |
| [Team 2] | [X] | [X] | 1:[X] |
| Central / Shared | [X] | — | — |

**Skills assessment:**

| Capability | Current Strength | Gap |
|---|---|---|
| Manual / exploratory testing | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Test automation (API) | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Test automation (UI) | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Performance testing | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Security testing | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Contract / consumer testing | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Observability / monitoring | 🟢 / 🟡 / 🔴 | [Description if gap] |
| AI-assisted testing | 🟢 / 🟡 / 🔴 | [Description if gap] |
| Coaching and enablement | 🟢 / 🟡 / 🔴 | [Description if gap] |

---

## Perception vs Reality

*This section documents the most important gaps between 
what leadership believes and what practitioners experience. 
Handle carefully — this is often the most sensitive and 
most valuable part of the report.*

| Area | Leadership Perception | Practitioner Reality |
|---|---|---|
| [e.g. Automation coverage] | [e.g. "We have good coverage"] | [e.g. "The suite is largely unmaintained and widely mistrusted"] |
| [e.g. Testing time in sprint] | [e.g. "Teams have time to test properly"] | [e.g. "Testing is regularly cut to meet sprint commitments"] |
| [e.g. QE influence] | [e.g. "QE is involved early"] | [e.g. "QE typically joins after development is complete"] |

---

## What Is Working — Protect This

*Every organisation has good practices. Name them 
explicitly. This is not politeness — it is critical 
information. Transformation that destroys what works 
is worse than no transformation.*

1. [Specific practice, team, or individual approach 
   that is working and must be preserved or built on]
2. [Specific practice]
3. [Specific practice]

---

## Priority Findings

*Ranked by impact and urgency. Maximum 5. 
If you have more than 5, you have not prioritised.*

### Priority 1: [Name of finding]

**What is happening:**  
**Evidence:**  
**Impact:**  
**If unaddressed:**  

---

### Priority 2: [Name of finding]

**What is happening:**  
**Evidence:**  
**Impact:**  
**If unaddressed:**  

---

### Priority 3: [Name of finding]

**What is happening:**  
**Evidence:**  
**Impact:**  
**If unaddressed:**  

---

## What This Organisation Needs Next

*This is not the roadmap — that comes from strategy 
and planning. This is the directional statement: 
given everything above, what are the most important 
shifts that need to happen?*

**In the first 90 days:**  
*What needs to start, stop, or change immediately.*

**In the next 6 months:**  
*What structural or cultural changes need to be 
underway.*

**What leadership needs to do:**  
*Specifically. Not "support the transformation" — 
name the actual actions.*

---

## Risks to Doing Nothing

*Name the cost of the status quo. Explicitly. 
This is often what makes the report land.*

| Risk | Likelihood | Impact |
|---|---|---|
| [Specific risk] | High / Medium / Low | High / Medium / Low |
| [Specific risk] | High / Medium / Low | High / Medium / Low |
| [Specific risk] | High / Medium / Low | High / Medium / Low |

---

## Appendix

**Interview participants:** [Roles only, not names]  
**Documents reviewed:**  
**Systems accessed:**  
**Assumptions and limitations:**

---

*This report was produced as part of the QE 
Transformation Discovery Phase. Questions or 
challenges to these findings are welcomed — 
the goal is accuracy, not consensus.*
