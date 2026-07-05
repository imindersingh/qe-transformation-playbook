# The Phased Transformation Roadmap Model

A transformation roadmap is not a project plan. It is not 
a Gantt chart with QE deliverables mapped against sprints. 
It is a strategic model for how an organisation moves from 
where it is to where it needs to be — accounting for the 
political, cultural, and technical realities that a project 
plan ignores.

This document describes the four-phase model that underpins 
this playbook and explains how to apply it to your specific 
context. The phases are not rigid timelines. They are stages 
of organisational readiness, and the pace through them is 
set by the organisation, not by the plan.

---

## The Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   PHASE 1          PHASE 2          PHASE 3          PHASE 4               │
│   DISCOVER         ACTIVATE         SCALE            OPTIMISE              │
│                                                                             │
│   30-60 days       60-120 days      6-18 months      Ongoing               │
│                                                                             │
│   Understand       Earn the right   Expand what      Make it lean,         │
│   current state    to transform     is working       sustain without       │
│   honestly         by delivering    across the       you in the room       │
│                    value first      organisation                            │
│                                                                             │
│   Output:          Output:          Output:          Output:               │
│   Current state    Credibility +    Embedded         Self-sustaining       │
│   report +         proof points +   practices +      quality culture       │
│   stakeholder      pilot team       capable teams    + continuous          │
│   map              results          + CoE running    improvement           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Why This Sequence Matters

The temptation in every transformation is to skip ahead. 
Discovery feels slow. Activate feels small. Leadership wants 
Scale from week one. Resist all of it.

Each phase exists because the next phase requires something 
the previous one produces:

- **Scale requires credibility** — and credibility requires 
  visible proof from Activate that the approach works
- **Activate requires direction** — and direction requires 
  the honest picture that only Discover produces
- **Optimise requires embedded practice** — and embedded 
  practice requires the time and coverage that Scale provides

Skipping phases does not save time. It produces a faster 
route to the point where the transformation stalls.

---

## Phase 1: Discover

**Purpose:** Build a shared, honest picture of the current 
state before making any commitments about what comes next.

**Duration:** 30-60 days, depending on organisation size 
and complexity.

**The work:**

Interviews across all levels and functions. System and 
artefact review. Synthesis and pattern identification. 
Current state report. Stakeholder mapping. Initial 
relationship building with the people whose cooperation 
you will need.

This phase produces no solutions. That is intentional. 
The discipline of not problem-solving during discovery is 
what separates a rigorous assessment from a confirmation 
of the assumptions you arrived with.

See: [Current State Assessment](../01-discovery/current-state-assessment.md)

**What good looks like at the end of Phase 1:**
- A current state report that stakeholders recognise 
  as accurate — including the uncomfortable parts
- A clear picture of where the energy for change exists
- 3-5 prioritised problems with root causes understood
- At least one engineering manager willing to pilot 
  new practices
- Leadership alignment on what the transformation 
  is actually for

**What should worry you:**
- Pressure to start building or fixing things immediately
- A current state report that reads as entirely positive
- Inability to get time with key stakeholders
- Discovery extending beyond 60 days without a clear end

---

## Phase 2: Activate

**Purpose:** Earn the right to transform by delivering 
visible, meaningful value before asking for large 
investment or wide organisational change.

**Duration:** 60-120 days.

**The philosophy:**

This is the phase most transformation programmes skip 
and most transformation programmes miss. The instinct 
is to go wide quickly — to start changing practices 
across multiple teams simultaneously. The problem is 
that wide change before demonstrated value produces 
resistance at scale.

Activate is deliberately narrow. You pick one or two 
teams, you deliver something genuinely useful to them, 
and you make that visible. The goal is not just the 
improvement itself — it is the evidence of improvement 
that makes the next conversation easier.

**Choosing your pilot:**

The best pilot team for Activate is not the team with 
the most problems. It is the team with a motivated 
engineering manager, some appetite for change, and 
enough stability to absorb new practices without 
being overwhelmed.

A successful Activate with a mid-maturity team is 
worth more than a failed one with the team that 
needed it most.

**The work:**

Select 2-3 high-leverage quick wins from your 
discovery findings. These should be:

- **Visible:** Leadership and teams can see the difference
- **Attributable:** It is clear what changed and why
- **Sustainable:** They do not require constant QE 
  intervention to maintain
- **Connective:** They point toward the deeper changes 
  that Phase 3 will make

Typical Activate wins by category:

*Pipeline and feedback speed:*
- Reducing a slow, painful CI pipeline by addressing 
  the biggest bottlenecks
- Separating fast and slow test suites so developers 
  get faster feedback
- Fixing or retiring the most flaky tests to restore 
  trust in the suite

*Visibility:*
- Introducing a simple quality dashboard that shows 
  what was previously invisible
- Establishing a lightweight defect escape rate 
  metric and baseline
- Running a first blameless postmortem and making 
  the output visible

*Practice:*
- Introducing API-level automation where only UI 
  tests existed
- Running a test strategy session with a developer 
  team — the first time QE and dev have planned 
  testing together
- Establishing a three-amigos practice in one team

*Capability:*
- Running a testing skills session for developers 
  that they found genuinely useful (not a lecture)
- Pairing QE and developers on test writing

**What good looks like at the end of Phase 2:**
- At least one team can point to a specific, named 
  improvement in their quality practice
- At least one engineering manager is actively 
  advocating for broader rollout
- You have a story to tell — specific, measurable, 
  honest about what it took
- Leadership has seen evidence, not just progress 
  updates
- You know which practices are worth scaling and 
  which need rethinking

**What should worry you:**
- Quick wins that required too much QE effort to maintain
- Improvements that the team does not understand or 
  cannot explain without you
- A pilot that succeeded technically but did not 
  change how the team thinks
- No visible interest from other teams in what 
  the pilot delivered

---

## Phase 3: Scale

**Purpose:** Take what worked in Activate and embed it 
systematically across the engineering organisation, while 
building the structural and cultural foundations that 
make quality self-sustaining.

**Duration:** 6-18 months, depending on organisation size.

**The work:**

Scale is where the transformation becomes structural. 
The practices piloted in Activate are now designed for 
repeatability — documented, tooled, trained, and 
embedded in the ways teams work.

This phase runs on three tracks simultaneously:

**Track 1: Practice rollout**
Expanding the practices that worked in Activate to 
additional teams. Not by copying exactly — by adapting 
to each team's context. What worked for a small, 
greenfield team may need significant adjustment for 
a large, legacy codebase team.

The rollout sequence should be driven by readiness 
and appetite, not by geography or team size. Teams 
that want to improve get support first. Teams that 
are resistant get influence through peer example, 
not mandated change.

**Track 2: Capability building**
Investing in the skills of the broader engineering 
organisation, not just the QE function. Developer 
testing skills. Test design thinking. Understanding 
of the testing pyramid and why it matters.

This happens through:
- Embedded QE coaching within teams
- Community of Practice sessions — learning shared 
  across the QE function and with willing developers
- Tooling and frameworks that make good practices 
  easier than bad ones
- Documentation and runbooks that teams own, 
  not QE produces for them

**Track 3: Structural change**
The operating model shifts during Scale. The hybrid 
model — embedded QEs with a central Quality Engineering 
Community — takes shape. Roles are clarified. The 
Community of Practice moves from being a QE-internal 
meeting to a cross-functional forum.

Quality metrics are introduced into engineering 
leadership conversations. OKRs for quality outcomes 
are established. The conversation moves from 
"how much testing are we doing" to "how confident 
are we in what we are shipping."

**What good looks like at the end of Phase 3:**
- Multiple teams have visibly improved quality 
  practices — not because QE told them to, but 
  because they chose to
- The QE Community of Practice runs with genuine 
  energy and cross-team participation
- Engineering managers discuss quality outcomes 
  in their own leadership conversations
- The test pyramid shape is improving across 
  the estate — more unit and integration tests, 
  leaner UI suites
- Defect escape rates are trending in the right 
  direction
- QE practitioners are doing more complex, 
  high-value work and less repetitive manual testing

**What should worry you:**
- Teams improving their metrics without improving 
  their practices (gaming the measurement)
- QE still being the sole driver of quality 
  conversations at team level
- Capability building that is not sticking — 
  training that does not change behaviour
- The Community of Practice becoming a reporting 
  mechanism rather than a learning one

---

## Phase 4: Optimise

**Purpose:** Review what has been built, make it lean, 
remove what is no longer earning its place, and create 
the conditions for the transformation to continue 
without you driving it.

**Duration:** Ongoing — this is a continuous mode, 
not a final phase.

**The work:**

Optimise is the phase where you move from building 
a transformation to sustaining a culture. The focus 
shifts from expanding practices to deepening them — 
from broad adoption to genuine maturity.

**Lean review:**
Not everything built in Scale needs to survive. 
Some practices will have been adopted but not 
embedded. Some frameworks will have grown beyond 
what they need to be. Some metrics will have served 
their purpose as early measures and need replacing 
with more mature signals.

Regularly ask: Is this still earning its place? 
Is this the simplest version that does what we need? 
What would we remove if we were starting fresh?

**Continuity planning:**
The test of a successful transformation is whether 
it runs when you leave. Optimise is where you 
deliberately build that continuity:

- Senior QE practitioners and engineering managers 
  who can own quality outcomes without you
- A Community of Practice with its own leadership 
  and agenda
- Quality Engineering embedded in engineering 
  career frameworks and hiring criteria
- Documentation and standards owned by teams, 
  not maintained by QE centrally

**The hardest part of Optimise:**
Letting go. Transformation leaders who have built 
something often struggle to step back from it — 
because stepping back feels like abandoning it. 
But a transformation that requires its founder's 
presence to function is not complete.

The goal is to make yourself redundant in the 
best possible sense: the organisation does not 
need you to tell it how to think about quality 
anymore, because it already knows.

**What good looks like in Optimise:**
- Quality is discussed in engineering forums 
  without QE initiating the conversation
- New team members are onboarded into quality 
  practices as part of standard engineering onboarding
- The QE team is spending the majority of their 
  time on complex, high-value, non-routine work
- Quality outcomes are stable and improving without 
  requiring escalation or intervention
- The organisation can identify and address quality 
  problems itself, without waiting for QE to name them

---

## Adapting the Model

### Greenfield vs legacy organisations

In a genuinely greenfield context — a new engineering 
function, a startup scaling its practices — the phases 
compress. Discover is shorter because there is less to 
assess. Activate may run in parallel with early Scale 
activity. The cultural resistance that characterises 
Phase 2 in established orgs is lower.

The risk in greenfield is different: moving too fast, 
building too much infrastructure before you understand 
what you actually need.

### Regulated industries

In financial services, healthcare, and similar domains, 
compliance requirements shape the transformation. 
Discovery must include a regulatory and audit 
dimension. Quick wins in Activate should include 
improvements in evidence generation and traceability — 
these land well with leadership because they reduce 
audit risk. Scale must account for change management 
processes that regulated environments require.

### Rescue situations

If you are walking into a failing quality situation — 
a team in crisis, a production environment with serious 
instability, an automation suite that has collapsed — 
the model applies but with an emergency prefix.

Before running any phase properly, you stabilise: 
find the one or two things causing the most immediate 
pain and address them. Then begin Discover properly. 
Rescue situations often require visible action in the 
first two weeks, which means your first quick wins 
come before your current state report is complete.

See: [Rescue Patterns](../08-patterns/rescue-patterns.md)

---

## The Roadmap Artefact

The roadmap document that accompanies this model 
is not a timeline of tasks. It is a communicable 
picture of where you are, where you are going, 
and what needs to be true at each stage.

See: [Transformation Roadmap Template](./templates/transformation-roadmap-template.md)

---

*Next: [Defining Your North Star](./defining-your-north-star.md)*  
*Templates: [Transformation Roadmap Template](./templates/transformation-roadmap-template.md)*  
*Also: [Quick Wins vs Deep Change](./quick-wins-vs-deep-change.md)*
