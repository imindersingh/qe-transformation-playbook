# Quick Wins vs Deep Change

One of the most consistent tensions in QE transformation 
is the balance between quick wins and deep change. 
Get this wrong in either direction and the transformation 
fails — just in different ways.

**Too many quick wins, not enough deep change:** 
You build credibility but never convert it into 
structural improvement. The transformation produces 
a series of visible successes that do not add up 
to a different organisation. After 12 months, 
things look better but feel the same.

**Too much deep change, not enough quick wins:** 
You lose the organisation before the transformation 
takes root. Deep structural change requires sustained 
investment of attention and patience. Without early 
evidence that something is working, that investment 
dries up — and so does the mandate.

The discipline is knowing which type of work you 
are doing, why, and what it needs to connect to.

---

## What Makes a Good Quick Win

A quick win is not just something easy. Easy things 
that do not matter are not wins — they are activity.

A genuine quick win has four properties:

### 1. Visible
Someone outside the QE team can see the difference. 
This matters because transformation only builds 
credibility when the right people observe improvement. 
A technical fix that only QE notices is not a quick win 
in the transformation sense, even if it is genuinely 
valuable.

### 2. Attributable
It is clear what changed, who drove it, and why it 
improved. Ambiguous improvements do not build the 
narrative you need. You should be able to say: 
*"Before we did X, Y was happening. After X, Y changed 
to Z. Here is the evidence."*

### 3. Sustainable
The improvement does not require constant QE 
intervention to maintain. A quick win that immediately 
starts degrading without ongoing effort is not a win — 
it is a dependency. The test is: can the team own 
this without you?

### 4. Connective
The quick win points toward the deeper change you 
are working toward. It is not a one-off — it is 
a first step that makes the next step more credible.

The best quick wins are ones that make someone say: 
*"If that worked, I wonder what else is possible."*

---

## Quick Win Categories and Examples

### Pipeline and Feedback Speed

These are often the highest-impact quick wins 
available because they affect every developer, 
every day. A pipeline that gives faster, 
more reliable feedback changes behaviour 
without requiring anyone to change their mindset.

**Examples:**
- Identify and fix the top 5 most flaky tests — 
  measure the reduction in false failure rate
- Split the test suite into fast (< 5 mins) and 
  slow layers, run fast suite on every commit
- Parallelise the test suite to reduce pipeline 
  duration by 40-60%
- Fix environment instability that is causing 
  noise in CI results
- Remove or tag tests that have not been 
  maintained and are producing no signal

**Why these work as quick wins:**  
Developers feel the benefit immediately. 
Engineering managers see the CI metrics change. 
The improvement is measurable before and after.

---

### Visibility Improvements

Making previously invisible quality information 
visible is one of the most impactful things you 
can do early. People cannot act on data they 
cannot see.

**Examples:**
- Introduce a simple quality dashboard showing 
  defect escape rate, pipeline reliability, 
  and deployment frequency — even if rough
- Create a baseline of the current defect 
  escape rate — most teams genuinely do not know it
- Run a first production incident review using 
  a structured, blameless format and circulate 
  the output
- Map the current test pyramid shape visually — 
  show teams what their testing actually looks 
  like vs what they think it looks like

**Why these work as quick wins:**  
They create shared reality. Leadership and teams 
often have very different perceptions of quality — 
visibility closes that gap and creates the 
motivation for change.

---

### Practice Introductions

Small, contained changes to how teams work that 
demonstrate a better approach without requiring 
large structural change.

**Examples:**
- Run a three-amigos session for one team for 
  one sprint — document what it produced
- Write the first API-level automated tests 
  in an area that only had UI coverage — 
  show the speed and reliability difference
- Introduce a pre-commit check for a specific 
  quality concern — linting, security scanning, 
  unit test coverage
- Run a test design workshop with a developer 
  team — not to lecture, but to do it together

**Why these work as quick wins:**  
They are experiential. Teams that experience 
a better practice — rather than being told 
about it — are far more likely to adopt it. 
The three-amigos session that a team actually 
tries and finds useful is worth ten presentations 
about why it matters.

---

### Debt Reduction

Targeted removal of the things that most impede 
good quality practice. This is different from 
general technical debt reduction — it is 
specifically about clearing the obstacles that 
are preventing quality improvement.

**Examples:**
- Retire test cases that have not run, not been 
  maintained, or have never caught a real bug — 
  and document the reduction in suite size 
  without reduction in coverage
- Identify and fix the most significant test 
  data issues blocking reliable test execution
- Remove hard-coded environment dependencies 
  from tests that prevent them running in CI
- Consolidate duplicate test coverage that 
  was created independently by different teams

**Why these work as quick wins:**  
Removing things that are causing pain and noise 
is often faster and more impactful than adding 
new things. And it demonstrates that transformation 
is about quality of practice, not volume of activity.

---

## What Deep Change Looks Like

Deep change is structural. It changes how the 
organisation is wired — not just what it does, 
but how it thinks, how it is measured, and 
how it is set up.

Deep change takes longer, is harder to attribute 
to a specific action, and is much harder to 
reverse once embedded. That is both the challenge 
and the point.

### Deep Change Category 1: Ownership Shift

Moving from QE as gatekeeper to quality as 
engineering-wide responsibility.

This does not happen because you announce it. 
It happens because:
- Developers are writing and owning tests 
  at the unit and integration layer
- Test planning is a three-way conversation 
  involving QE, dev, and product from the start
- Engineering managers have quality outcomes 
  in their OKRs
- Production incidents are reviewed by the 
  full team, not escalated to QE

**Timeline:** 6-18 months to genuinely embed.  
**How you know it is working:** QE is no longer 
the only person raising quality concerns in 
sprint ceremonies.

---

### Deep Change Category 2: Architecture and Testability

The codebase changes to support better testing. 
New features are designed with testability as 
a first-class consideration.

This requires QE to be in architectural 
conversations. It requires developers to 
value testability as a design property. 
It often requires addressing legacy architectural 
decisions that made testing hard — 
tight coupling, shared state, 
untestable business logic.

**Timeline:** 12-24 months in most codebases.  
**How you know it is working:** New features 
arrive in QE with unit tests already written 
and integration touchpoints already identified.

---

### Deep Change Category 3: Metrics and Incentives

What gets measured changes what gets done. 
Deep change in metrics means:
- Quality outcomes replace quality activity 
  in leadership reporting
- Engineering managers are measured on 
  deployment stability, not just delivery velocity
- QE practitioners are evaluated on 
  engineering impact, not test case count
- The organisation tracks and acts on 
  defect escape rate, not just defects found

**Timeline:** Can be introduced faster but 
takes 6-12 months to change behaviour.  
**How you know it is working:** Leadership 
asks about change failure rate without 
being prompted by QE.

---

### Deep Change Category 4: Culture

The hardest and the most important. Culture 
changes when behaviour changes and the new 
behaviour is reinforced rather than punished.

Cultural deep change in quality engineering means:
- Quality trade-offs are discussed openly, 
  not quietly made and hidden
- Raising quality concerns is seen as 
  engineering professionalism, not a blocker
- A production incident triggers curiosity 
  about systemic causes, not blame about 
  who missed it
- New engineers are onboarded into quality 
  practices as part of standard engineering culture

**Timeline:** 18-36 months.  
**How you know it is working:** The practices 
continue and evolve when the people who 
introduced them move on.

---

## The Connection Between the Two

Quick wins without deep change produce temporary 
improvement and eventual disillusionment.

Deep change without quick wins produces 
organisational fatigue and mandate withdrawal 
before the change can take root.

The model:

```
Quick wins  →  Build credibility
             →  Create space for deep change
             →  Fund the next phase of investment
             →  Demonstrate that change is possible

Deep change →  Make the improvement structural
             →  Remove the need for quick wins in that area
             →  Enable the next level of quick wins
             →  Create the culture that sustains itself
```

Every quick win should be traceable to a deep 
change it is enabling or evidencing. Every deep 
change should be supported by quick wins that 
demonstrate it is working.

When you are planning your Activate phase, 
map your quick wins to the deep changes they 
connect to. If a quick win does not connect 
to anything structural, it is entertainment, 
not transformation.

---

## A Practical Prioritisation Framework

When evaluating a potential quick win or 
improvement initiative, score it:

| Criterion | Score 1 | Score 2 | Score 3 |
|---|---|---|---|
| Visibility | Only QE sees it | Engineering team sees it | Leadership and teams see it |
| Speed | 3+ months | 4-8 weeks | 1-3 weeks |
| Sustainability | Requires constant QE effort | Some QE maintenance | Team owns it |
| Connects to deep change | Standalone | Loosely connected | Directly enables structural change |
| Stakeholder impact | Neutral | Positive for one key stakeholder | Positive for multiple key stakeholders |

**Score 12-15:** Do this first.  
**Score 8-11:** Do this in Phase 2-3.  
**Score below 8:** Validate the purpose before committing.

---

*Back to: [Phased Roadmap Model](./phased-roadmap-model.md)*  
*Templates: [Transformation Roadmap Template](./templates/transformation-roadmap-template.md)*
