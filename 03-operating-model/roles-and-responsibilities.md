# Roles and Responsibilities

Clarity of role is one of the most undervalued 
enablers of a successful QE transformation. 
When people are unclear about who owns what, 
quality work falls into gaps — not because 
nobody cares, but because everyone assumes 
someone else is handling it.

This document defines the roles that operate 
within the hybrid QE model, what each role 
is responsible for, and — equally importantly — 
what each role is not responsible for.

The "not responsible for" sections are 
deliberate. In QE, scope creep is endemic. 
QE practitioners end up owning things that 
should belong to developers or product 
because nobody else stepped up. 
Naming what QE does not own is as 
important as naming what it does.

---

## Role: Head / Director of Quality Engineering

### What this role is

The Head of QE owns the quality engineering 
strategy for the organisation. This is a 
leadership role — primarily concerned with 
organisational design, stakeholder relationships, 
transformation direction, and building the 
conditions in which quality engineering can 
thrive. It is not primarily a technical role, 
though technical credibility is essential.

### Core responsibilities

**Strategy and direction:**
- Own and evolve the QE transformation roadmap
- Define and maintain the quality engineering 
  north star
- Align QE strategy with engineering and 
  business strategy
- Make the case for quality investment to 
  executive leadership in business outcome terms

**Operating model:**
- Design and evolve the hybrid operating model
- Own the relationship between embedded QE 
  practitioners and the engineering teams 
  they sit within
- Ensure the Quality Engineering Community 
  is healthy, valuable, and genuinely enabling

**Stakeholder leadership:**
- Build and maintain relationships with 
  VP/Director Engineering, CPO, and CTO
- Participate in engineering leadership forums
- Ensure quality outcomes are visible in 
  leadership conversations
- Create the structural conditions for 
  quality ownership to distribute beyond QE

**People:**
- Develop QE practitioners at all levels
- Own hiring strategy and role design for the QE function
- Create career pathways that retain strong practitioners
- Coach and develop QE leads and principal engineers

**Metrics and governance:**
- Own the quality metrics framework
- Ensure quality outcomes are reported 
  honestly and acted on
- Establish OKRs with leadership
- Hold the function accountable to outcomes, 
  not activity

### What this role does not own

- Day-to-day test execution or automation 
  (this belongs with embedded QEs and developers)
- Prescribing tooling choices to teams 
  (the community sets standards; teams adapt)
- Being the person who signs off releases 
  (this belongs with engineering teams)
- Fixing production incidents directly 
  (this is an engineering team responsibility 
  that QE supports through better prevention)

---

## Role: Principal SDET / QE Lead

### What this role is

The Principal SDET or QE Lead is the 
technical authority within the QE function. 
This role bridges strategy and practice — 
deep enough in the technical work to 
design solutions and make credible 
recommendations, senior enough to drive 
cross-team initiatives and mentor others.

In smaller functions, the Head of QE and 
Principal SDET may be the same person. 
In larger functions, Principals operate 
as multipliers — their impact comes through 
enabling and elevating others, not through 
their own direct output.

### Core responsibilities

**Technical strategy:**
- Design the test architecture and automation 
  strategy for the organisation
- Evaluate and recommend tooling and frameworks
- Set technical standards for the QE function
- Define the testing pyramid target and 
  the path to get there

**Enablement:**
- Support and coach embedded QEs 
  on technical challenges
- Review and shape automation frameworks 
  used across teams
- Produce technical playbooks and runbooks 
  that embedded QEs can use independently
- Lead community sessions on technical topics

**Cross-cutting quality work:**
- Lead complex, high-value quality initiatives 
  that span multiple teams
  (performance testing strategy, contract 
  testing implementation, security test 
  integration)
- Contribute to architectural decisions 
  from a testability perspective
- Review designs for testability before 
  implementation begins

**Mentoring and development:**
- Mentor SDETs and QE engineers on 
  technical growth
- Define technical career levels and 
  growth criteria within QE
- Conduct technical interviews for QE hiring

### What this role does not own

- Line management of QE practitioners 
  (unless explicitly combined with QE Lead)
- All automation work across all teams 
  (their job is to enable, not to build everything)
- Being the single point of failure for 
  technical quality decisions

---

## Role: Embedded SDET / QE Engineer

### What this role is

The embedded QE practitioner is the 
day-to-day quality engineering presence 
within a product or engineering team. 
This is not a tester bolted onto a 
scrum team. It is a quality engineering 
practitioner who understands the system 
being built, contributes to design 
and architecture conversations, 
builds and maintains test automation, 
and — critically — builds quality 
capability in the developers they 
work alongside.

### Core responsibilities

**Within the team:**
- Participate in all team ceremonies — 
  planning, refinement, design discussions
- Contribute to story definition from 
  a quality and testability perspective 
  (three-amigos practice)
- Design test approaches for new features 
  before implementation begins
- Build, maintain, and extend automation 
  at the appropriate layers for the team
- Conduct exploratory testing on complex 
  or high-risk changes
- Support the team's CI pipeline — 
  ensure tests run reliably and 
  failures are acted on
- Raise quality risks and concerns 
  visibly and early

**Capability building within the team:**
- Coach developers on unit and 
  integration test writing
- Pair with developers on testing 
  complex scenarios
- Create documentation and runbooks 
  the team can use independently
- Progressively transfer ownership 
  of routine testing to developers

**Community connection:**
- Attend and contribute to QE 
  Community of Practice sessions
- Bring learnings and problems from 
  their team to the community
- Apply community standards and 
  shared tooling within their team
- Share practices that work with 
  other embedded QEs

### What this role does not own

- All testing for the team 
  (developers own unit and integration tests; 
  QE enables and extends, not replaces)
- Sign-off decisions on whether to release 
  (this is a team decision; QE provides 
  quality information to inform it)
- Production incident response 
  (they may support investigation; 
  they do not own the response)
- Backlog prioritisation 
  (they inform it with quality perspective; 
  the team and product own it)

---

## Role: QE Community of Practice Lead

### What this role is

The CoP Lead is responsible for the health, 
direction, and value of the Quality Engineering 
Community. This is not necessarily the most 
senior QE person — it should rotate to 
develop leadership across the function.

The CoP Lead facilitates, does not direct. 
Their job is to create the conditions for 
the community to generate value, not to 
produce that value themselves.

### Core responsibilities

- Own the CoP calendar and cadence
- Facilitate regular sessions with 
  a clear agenda and outcomes
- Curate learning topics based on 
  what embedded QEs need
- Connect community members who 
  are solving similar problems
- Communicate community outputs 
  to the broader engineering organisation
- Measure community health 
  (attendance, contribution, value reported)
- Rotate facilitation and ownership 
  of sessions to develop others

### What this role does not own

- Setting QE strategy 
  (that belongs with the Head of QE)
- Technical standards 
  (that belongs with the Principal SDET)
- Line management of community members
- Making decisions for the community — 
  the CoP Lead facilitates consensus, 
  does not impose direction

---

## Role: Developer (Quality Responsibilities)

One of the most important things a QE 
transformation does is clarify what 
developers own in the quality system — 
not just what QE owns.

### Developer quality responsibilities

**Non-negotiable ownership:**
- Unit tests for all new code
- Integration tests for external 
  dependencies and service interfaces
- Fixing broken tests before merging
- Not merging code that reduces 
  coverage below agreed thresholds
- Raising testability concerns 
  during design (not after implementation)

**Expected contributions:**
- Participation in three-amigos 
  or equivalent test planning
- Writing acceptance criteria that 
  include testability considerations
- Supporting QE in understanding 
  the system and its edge cases
- Taking on exploratory testing 
  of their own features before 
  QE involvement

**Not expected (initially) but developed toward:**
- Owning API and integration test suites 
  for their service areas
- Running exploratory testing sessions 
  independently
- Contributing to test architecture decisions

### Why this needs to be named explicitly

Developers who do not know they own 
unit and integration testing will not 
write them. Not because they are lazy — 
because the system around them has not 
made it clear this is their job.

Naming developer quality responsibilities 
explicitly, agreeing them with engineering 
managers, and measuring against them is 
what makes the ownership shift real 
rather than rhetorical.

---

## Role: Engineering Manager (Quality Responsibilities)

### Engineering manager quality responsibilities

- Include quality outcomes in team OKRs 
  and sprint goals
- Protect time for quality improvement 
  work — not just delivery
- Attend QE reviews and quality discussions 
  as an active participant, not an observer
- Escalate quality risks to leadership 
  rather than absorbing them silently
- Hold developers accountable for 
  their quality responsibilities
- Provide feedback to QE leadership 
  on embedded QE effectiveness
- Champion quality investment to 
  their own leadership

### What engineering managers are not responsible for

- Knowing how to test — they are 
  responsible for quality outcomes, 
  not quality methodology
- Running the QE function within their team — 
  that is the embedded QE's role
- Sole accountability for quality — 
  this is shared with developers, 
  QE, and product

---

## The RACI at a Glance

| Activity | Head of QE | Principal SDET | Embedded QE | Developer | Eng Manager |
|---|---|---|---|---|---|
| QE strategy | A | C | I | I | C |
| Test architecture | C | A | C | C | I |
| Feature test design | I | C | A | C | I |
| Unit test writing | I | I | C | A | I |
| Integration test writing | I | C | A/C | C | I |
| API/contract test writing | I | A | A | C | I |
| UI/E2E test writing | I | C | A | C | I |
| Performance test strategy | A | A | C | C | I |
| CI pipeline quality | C | A | C | C | I |
| Release decision | I | I | C | C | A |
| Quality metrics | A | C | C | I | C |
| Community of practice | A | C | C | I | I |
| Developer coaching | I | C | A | I | C |
| Hiring (QE) | A | C | I | I | I |

**R** = Responsible (does the work)  
**A** = Accountable (owns the outcome)  
**C** = Consulted (input required)  
**I** = Informed (kept in the loop)

---

## Templates

### Role Definition Template

Use this when formalising a QE role or 
reviewing an existing job description.

```
ROLE TITLE:
LEVEL: [Junior / Mid / Senior / Principal / Lead / Director]
REPORTING TO:
TEAM CONTEXT: [Centralised / Embedded / CoP Lead]

PURPOSE:
[One sentence on why this role exists and what 
changes as a result of it being done well.]

CORE RESPONSIBILITIES:
(List as outcomes, not activities)
1.
2.
3.
4.
5.

KEY RELATIONSHIPS:
- With engineering team:
- With QE community:
- With product:
- With QE leadership:

WHAT GOOD LOOKS LIKE IN 90 DAYS:
(Specific, observable, not generic)
1.
2.
3.

WHAT THIS ROLE DOES NOT OWN:
1.
2.
3.

SKILLS AND EXPERIENCE:
Essential:
Desirable:

CAREER GROWTH FROM THIS ROLE:
[Where this role leads, and what development 
is available within it]
```

---

*Back to: [Team Topologies for QE](./team-topologies-for-qe.md)*  
*Next: [Quality Ownership Model](./quality-ownership-model.md)*
