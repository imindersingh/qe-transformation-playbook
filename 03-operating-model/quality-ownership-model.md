# Quality Ownership Model

"Everyone owns quality" is one of the most repeated 
and least acted-upon statements in software engineering. 
It sounds right. It rarely produces the behaviour it 
implies.

The problem is not the sentiment. The problem is that 
"everyone owns it" without further definition means 
nobody owns any specific part of it — and in practice, 
it defaults to QE owning all of it while developers 
and product own none of it.

This document describes a practical ownership model 
for quality that distributes responsibility clearly 
across roles — not equally, but appropriately — 
and explains what needs to change structurally 
for that distribution to stick.

---

## Why Ownership Matters More Than Responsibility

There is a difference between being responsible 
for something and owning it.

Responsibility is assigned. You can tell someone 
they are responsible for writing unit tests 
and they will nod and continue as before.

Ownership is felt. Someone who owns quality 
outcomes in their area does not wait to be 
told. They raise concerns without prompting. 
They invest time in it even under pressure. 
They feel the impact of quality failures personally.

The goal of a QE transformation is not to 
reassign responsibility on an org chart. 
It is to build genuine ownership across 
the engineering organisation — the kind 
that persists when the QE team is not 
in the room.

---

## The Ownership Map

Quality ownership operates at four levels. 
Each level has a different scope, 
a different type of ownership, 
and a different failure mode when 
ownership is absent.

```
┌─────────────────────────────────────────────────────┐
│  ORGANISATIONAL LEVEL                               │
│  Quality as a strategic outcome                     │
│  Owner: Engineering leadership / CTO / VP Eng       │
├─────────────────────────────────────────────────────┤
│  FUNCTION LEVEL                                     │
│  Quality engineering capability and standards       │
│  Owner: Head of QE / QE Community                  │
├─────────────────────────────────────────────────────┤
│  TEAM LEVEL                                         │
│  Quality of what the team ships                     │
│  Owner: Engineering team (dev + QE + product)       │
├─────────────────────────────────────────────────────┤
│  INDIVIDUAL LEVEL                                   │
│  Quality of what I write and build                  │
│  Owner: Individual engineer / QE practitioner       │
└─────────────────────────────────────────────────────┘
```

---

## Ownership at Each Level

### Organisational Level: Leadership

**What leadership owns:**
- The definition of what quality means 
  for this organisation in business terms
- The structural conditions that make 
  quality investment possible
  (protected time, budget, headcount)
- Quality outcomes in their own performance metrics
- The cultural signal that quality is 
  non-negotiable — demonstrated through 
  decisions under pressure, not statements 
  in presentations

**What leadership commonly does instead:**
- Delegates quality ownership entirely to QE
- Treats quality as a cost to be optimised 
  rather than a capability to be built
- Measures delivery velocity but not 
  delivery confidence
- Endorses quality initiatives without 
  protecting them when they create friction

**The ownership test for leadership:**
When a deadline conflicts with quality work, 
does leadership protect the quality work 
or deprioritise it?

If the answer is consistently "deprioritise it," 
leadership does not own quality outcomes — 
they have delegated them and will invoke 
them only when something goes wrong.

---

### Function Level: QE

**What QE owns:**
- The quality engineering strategy and capability
- Standards, tooling, and frameworks 
  that enable good practice across teams
- The expertise that the organisation draws on 
  to solve quality problems
- Building the capability in others to 
  need QE less for routine work over time

**What QE does not own:**
- The quality of software it did not build
- All testing across all teams
- The release decision
- Production stability 
  (they contribute to it; they do not own it)

**The common ownership trap:**
QE ends up owning everything because 
they care the most and step up when 
others do not. This is well-intentioned 
and counterproductive. Every time QE 
absorbs an ownership gap, they reduce 
the pressure on developers and managers 
to fill it themselves.

The hardest discipline in a QE transformation 
is knowing when not to fix things — 
when the right move is to name the gap, 
surface the risk, and let the team feel 
the consequence of not owning it.

---

### Team Level: Engineering Team

**What the team owns:**
- The quality of everything the team ships
- The decision to release — including 
  the quality information that informs it
- The test coverage for their product area
- The response to production issues 
  in their domain
- The technical debt that is affecting 
  quality in their codebase

**How this changes from the gatekeeper model:**
In the gatekeeper model, the team hands 
work to QE and waits for a verdict. 
In the ownership model, the team makes 
the release decision informed by quality 
evidence — some of which QE provides, 
some of which developers provide, 
some of which comes from monitoring 
and observability.

QE within the team is not the quality 
approver. They are the quality expert 
who helps the team understand and 
manage quality risk.

**What the engineering manager owns specifically:**
- Quality outcomes appear in team OKRs 
  and are reviewed regularly
- Quality work is protected when 
  delivery pressure increases
- Developers are held accountable for 
  their quality responsibilities
- Quality risks are surfaced to 
  leadership, not hidden

---

### Individual Level: Developer

**What individual developers own:**
- The testability of their code
- Unit tests for their implementations
- Integration tests for the interfaces 
  they create
- Not merging code that breaks 
  existing tests
- Raising quality concerns during 
  design — not after implementation

**The shift this requires:**
Most developers in organisations that 
have had centralised QE have learned — 
reasonably — that testing is not their 
job. Shifting this mindset requires 
three things acting together:

1. **Clarity** — it is made explicit 
   that unit and integration tests 
   are developer responsibilities, 
   not optional extras
2. **Enablement** — QE helps developers 
   become good at testing, rather than 
   doing it for them
3. **Accountability** — engineering 
   managers hold this expectation 
   in practice, not just in principle

Without all three, the shift in individual 
ownership does not happen.

---

## The Ownership Transition

Moving from QE-owned quality to distributed 
ownership is not a single transition. 
It is a gradual shift that happens 
differently in each team and each domain.

The transition model:

```
STAGE 1: QE DOES                        STAGE 2: QE LEADS,           STAGE 3: TEAM DOES,
                                         TEAM PARTICIPATES             QE ENABLES

- QE writes most tests                  - QE designs approach         - Team writes own tests
- QE leads all test planning            - QE pairs with devs          - QE focuses on complex
- QE owns the automation suite          - Team takes ownership          and cross-cutting work
- Team waits for QE verdict              of parts of the suite        - QE coaches, reviews,
                                        - Team contributes to           raises the bar
                                          release decisions

Appropriate for:                        Appropriate for:              Appropriate for:
Early transformation, new teams,        Mid-transformation,           Mature teams, high
legacy codebases with no                teams building                quality culture,
existing test practice                  quality capability            embedded practice
```

The transition pace is set by the team, 
not by the QE transformation roadmap. 
Forcing Stage 3 before a team has the 
capability and confidence for it 
produces quality failures, not 
quality ownership.

---

## What Breaks Distributed Ownership

### 1. Rescuing too quickly

When a team does not test something 
and QE catches it, QE faces a choice: 
fix it themselves (fast, visible, 
reinforces the gatekeeper dynamic) 
or give it back to the team to fix 
(slower, creates friction, but builds ownership).

The right answer depends on risk and 
context. But QE teams that always rescue 
— because it is faster and they care — 
never create the conditions for teams 
to feel the consequence of not owning quality.

### 2. Invisible quality standards

If the quality expectations for developers 
are not written down, agreed, and visible, 
they will be inconsistently applied. 
One engineering manager will hold their 
team to high standards. Another will not. 
The inconsistency undermines the ownership model.

Quality standards need to be explicit, 
lightweight, and owned by the engineering 
organisation — not handed down by QE 
as a set of rules.

### 3. Measuring QE, not teams

If quality metrics are reported as 
"QE metrics" — things QE is measured on — 
rather than "engineering metrics" — 
things the whole team is measured on — 
the ownership model is being undermined 
by the measurement system.

Defect escape rate belongs to the 
engineering team. Deployment stability 
belongs to the engineering team. 
Change failure rate belongs to 
the engineering team. 
QE helps improve these numbers. 
They are not QE numbers.

### 4. Leadership bypassing the team

When a production issue happens and 
leadership calls QE — rather than the 
engineering team — to understand what 
happened and what will change, they 
are signalling where quality ownership 
actually lives in their minds.

This is worth surfacing directly 
with your sponsor: in a distributed 
ownership model, production quality 
conversations go to the engineering 
team first. QE is a participant, 
not the primary respondent.

---

## Signals That Ownership Is Shifting

These are the observable behaviours that 
indicate the ownership transition is working. 
They are not metrics — they are things 
you notice in how people talk and act.

**Early signals (first 3-6 months):**
- Developers ask QE questions during 
  design rather than after implementation
- At least one engineering manager 
  references quality outcomes in 
  their own leadership conversations
- A developer catches and fixes a bug 
  in their own code before QE sees it 
  and treats this as normal, not exceptional

**Mid-term signals (6-12 months):**
- Teams raise quality concerns in 
  sprint planning without QE prompting
- Engineering managers push back on 
  delivery commitments that would 
  compromise quality — without 
  being asked to by QE
- Developers write tests for complex 
  scenarios they once would have 
  handed to QE

**Mature signals (12-24 months):**
- A new team member is onboarded 
  into quality practices by the team, 
  not by QE
- Quality is discussed in engineering 
  all-hands without QE initiating it
- The QE team is routinely working 
  on the hardest, most complex quality 
  problems — because the routine is 
  handled by the teams themselves

---

*Back to: [Roles and Responsibilities](./roles-and-responsibilities.md)*  
*Next: [Ways of Working](./ways-of-working.md)*
