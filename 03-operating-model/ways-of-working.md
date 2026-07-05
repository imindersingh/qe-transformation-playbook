# Ways of Working

Strategy and structure only matter when they translate 
into how people actually work day to day. This document 
describes the operational rhythms, practices, and 
interactions that make the hybrid QE model function 
in practice — not in theory.

These are not rules. They are patterns that have 
worked. Adapt them to your organisation's context, 
cadence, and culture.

---

## The Embedded QE Week

An embedded QE practitioner's week is not a 
test execution schedule. It is a blend of 
team contribution, quality engineering work, 
and community connection.

A healthy week looks roughly like this — 
the exact distribution shifts based on 
where the team is in its delivery cycle:

```
┌──────────────────────────────────────────────────────────┐
│  TYPICAL EMBEDDED QE WEEK                               │
├──────────────┬──────────────────────────────────────────┤
│  40-50%      │  Team delivery work                      │
│              │  Sprint ceremonies, story analysis,      │
│              │  test design, automation, exploratory    │
│              │  testing, pairing with developers        │
├──────────────┬──────────────────────────────────────────┤
│  20-30%      │  Quality engineering capability work     │
│              │  Framework improvements, documentation,  │
│              │  pipeline work, tech debt in the suite   │
├──────────────┬──────────────────────────────────────────┤
│  10-20%      │  Community and growth                    │
│              │  CoP sessions, cross-team collaboration, │
│              │  learning, mentoring, knowledge sharing  │
├──────────────┬──────────────────────────────────────────┤
│  10%         │  Coaching and enablement                 │
│              │  Developer pairing on testing,           │
│              │  reviewing test PRs, capability building │
└──────────────┴──────────────────────────────────────────┘
```

**What is notably absent:** A block of time 
labelled "manual regression testing." 
In a mature embedded model, manual regression 
as a scheduled activity is replaced by 
targeted exploratory testing on new and 
changed areas, with regression handled 
by the automated suite.

---

## The Sprint Lifecycle — QE Touchpoints

Quality engineering is not a phase at the 
end of a sprint. It is a thread that runs 
through the entire cycle.

### Sprint Planning

**QE contribution:**
- Raise quality risks for stories being 
  brought into the sprint
- Identify stories with testing complexity 
  that needs time accounting for
- Flag dependencies on test data, 
  environments, or other teams that 
  could block testing
- Ensure acceptance criteria are 
  testable — push back on vague criteria 
  before they become ambiguous implementations

**What good looks like:**  
QE raises a quality concern that causes 
the team to reconsider the scope of a story 
or add a technical task. Not every sprint — 
but regularly enough to demonstrate the value 
of quality thinking at the planning stage.

---

### Story Refinement — Three Amigos

The three-amigos practice brings together 
product (what we want), development (how 
we build it), and quality (how we know 
it works) before work begins.

**The QE role in three amigos:**
- Ask "what could go wrong?" and make 
  the answer part of the acceptance criteria
- Identify edge cases and boundary conditions 
  before implementation
- Define what test coverage will look like 
  for the story — not all the test cases, 
  but the approach
- Raise testability concerns: 
  "how will we test this if it is built this way?"

**What good looks like:**  
Stories arrive in a sprint with clear, 
testable acceptance criteria that include 
error paths, edge cases, and 
non-functional considerations. Developers 
start implementation knowing what 
"done and tested" looks like.

**What poor three-amigos looks like:**  
A session where QE generates a long list 
of test cases in isolation, or where 
QE attendance is treated as a sign-off 
checkpoint rather than a collaborative 
design activity.

---

### Development Phase

**QE role during development:**
- Be available for questions on 
  acceptance criteria and edge cases
- Review test coverage in pull requests — 
  not just that tests exist, but that 
  they test the right things
- Write API and integration tests in 
  parallel with development, not after
- Raise concerns about testability 
  of the implementation if they 
  emerge during development

**What good looks like:**  
QE reviews a pull request and comments 
on test coverage — positively when 
it is thorough, constructively when 
it is missing something. The developer 
addresses the comment before merging.

---

### Testing and Validation

**What QE does in this phase:**
- Exploratory testing of new and 
  changed functionality
- Validation of acceptance criteria 
  — particularly the non-obvious paths
- Regression validation on areas 
  most likely to be affected by changes
- Review of automated suite results 
  — investigating failures, not 
  just checking for green

**What QE does not do in this phase 
(in a mature model):**
- Execute scripted manual regression 
  test cases against unchanged functionality
- Test every story independently 
  — developer testing should have 
  covered the core scenarios

**The distinction:**  
Exploratory testing is high-value QE work — 
it applies judgement, experience, and 
systemic thinking to find things that 
scripted tests and developers would miss. 
Executing scripted regression test cases 
is not — it is a task that automation 
should be handling.

---

### Sprint Review and Retrospective

**QE contribution to sprint review:**
- Report on quality outcomes for the sprint, 
  not just test pass rates
  - What did we find? When did we find it?
  - What reached production with confidence?
  - What quality risks remain?

**QE contribution to retrospective:**
- Surface quality-related friction points 
  that affected the sprint
- Celebrate quality practices that worked well
- Propose one quality improvement for 
  the next sprint

**What good looks like:**  
Quality is a standing topic in the retrospective — 
not because QE raises it every time, 
but because the team has internalised it 
as something worth reflecting on.

---

## The Quality Engineering Community — Operating Rhythm

The community runs on a regular cadence 
with a structure that protects its 
learning purpose.

### Weekly: Async check-in

A lightweight async communication — 
Slack, Teams, or equivalent — where 
embedded QEs share:
- One thing they are working on
- One blocker or challenge
- One thing they learned or found useful

This keeps the community connected 
between synchronous sessions 
without adding meeting overhead.

### Bi-weekly or Monthly: Community session

60-90 minutes. Synchronous. 
Structured agenda with discipline 
to protect learning time.

**Agenda structure:**
```
5 min   — Check-in / what's live across teams
20 min  — Learning session 
          (rotating host, any topic relevant 
          to the community)
20 min  — Problem-solving session 
          (one embedded QE brings a real 
          challenge; group works on it together)
10 min  — Standards and tooling updates 
          (new decisions, changes to shared 
          frameworks — not status updates)
5 min   — Closing / actions
```

**What this session is not:**
- A status reporting meeting
- A forum for the Head of QE to 
  cascade information downward
- A place to resolve process disputes 
  that should be resolved one-to-one

**What happens to actions:**  
Community session actions are tracked 
in a shared, visible space — not in 
someone's personal notes. They are 
reviewed at the next session.

### Quarterly: Community retrospective and planning

90-120 minutes. Reflects on the 
community itself:
- What is working about how we operate?
- What should we change?
- What do we want to focus on 
  next quarter as a community?
- What cross-cutting initiatives 
  do we want to drive?

This is also the point at which 
CoP leadership rotates if the 
community has that practice.

---

## QE and Engineering Leadership — Interaction Cadence

### With the Head of QE's executive sponsor

**Format:** 1:1 conversation  
**Frequency:** Bi-weekly  
**Content:**
- Transformation progress and blockers
- Decisions that need sponsor intervention
- Risks that need leadership awareness
- Wins worth amplifying at leadership level

**What to avoid:** Making this a status 
report. The sponsor has other ways 
to track progress. This time is for 
the conversations that require their 
direct involvement.

### With engineering managers (embedded QE)

**Format:** Regular 1:1 or team quality review  
**Frequency:** Weekly or bi-weekly  
**Content:**
- Quality state of the team's delivery
- Risks the EM should be aware of
- Progress on any quality improvement work
- Any friction between QE expectations 
  and team realities

**The relationship that matters most:**  
The embedded QE and their engineering 
manager need to have a strong working 
relationship. If this is strained, 
the embedding will not work — 
regardless of how good the QE 
practitioner is.

### With engineering leadership (Head of QE)

**Format:** Engineering leadership forum attendance  
**Frequency:** Monthly or as the forum meets  
**Content:**
- Quality outcomes across the engineering org
- Systemic quality risks
- Transformation progress at a portfolio level
- Decisions that need engineering leadership input

**The signal to watch:**  
If quality is only on the agenda when 
QE puts it there, quality is still 
a QE concern, not an engineering concern. 
The goal is for engineering leaders 
to raise quality topics independently.

---

## Pull Requests — Quality Standards

Defining what quality review looks like 
in a pull request is one of the most 
practical things a QE function can do. 
It makes quality standards concrete 
and reviewable.

### What QE reviews in a PR

**Test coverage:**
- Are there tests for the new behaviour?
- Are there tests for the failure paths, 
  not just the happy path?
- Are the tests testing the right things 
  at the right layer?
  (Unit test for business logic, 
  integration test for external calls, 
  not UI test for everything)

**Test quality:**
- Are tests independent and idempotent?
- Are they readable — does the test name 
  describe what is being tested?
- Are there magic numbers or strings 
  that should be constants or fixtures?
- Is there test setup that is 
  duplicated and should be shared?

**Testability of the implementation:**
- Has the implementation been designed 
  to be testable, or has testability 
  been an afterthought?
- Are there dependencies that should 
  be injectable but are not?
- Are there side effects that make 
  testing difficult?

### What QE does not block PRs for

Not every PR needs QE review. Define 
the threshold clearly:

- Documentation-only changes: no QE review needed
- Configuration changes: light review 
  (are there tests for the config behaviour?)
- Small bug fixes with clear test coverage: 
  developer review sufficient
- New features or significant changes: 
  QE review expected

Blocking everything creates a bottleneck. 
Blocking nothing creates a gap. 
Define the threshold, communicate it, 
and stick to it.

---

## Definition of Done — Quality Criteria

The Definition of Done is where quality 
expectations become concrete and shared. 
QE should own the quality criteria within 
the DoD, but the DoD itself belongs 
to the whole team.

### Baseline quality criteria for DoD

```
□ Unit tests written and passing for new code
□ Integration tests written for external dependencies
□ Acceptance criteria verified (all paths, including error paths)
□ No new test failures introduced
□ No reduction in agreed coverage thresholds
□ Exploratory testing completed on changed functionality
□ Performance impact considered for significant changes
□ Security considerations reviewed for data-handling changes
□ Documentation updated where relevant
□ Accessibility criteria met for UI changes
□ Feature flag / rollout strategy defined for significant changes
```

**Adapt, do not copy:**  
This baseline is a starting point. 
Add criteria that reflect your 
team's specific quality concerns. 
Remove criteria that are not yet 
achievable — an aspirational DoD 
that nobody follows is worse 
than a realistic one that is.

---

*Back to: [Quality Ownership Model](./quality-ownership-model.md)*  
*Also: [Roles and Responsibilities](./roles-and-responsibilities.md)*  
*Next section: [Technical Transformation](../04-technical-transformation/test-strategy-evolution.md)*
