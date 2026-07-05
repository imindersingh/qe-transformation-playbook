# Shifting Left in Practice

Shift left is one of the most cited concepts 
in modern quality engineering and one of the 
least well implemented. Every organisation 
says they do it. Far fewer actually do.

The concept is simple: move quality activities 
earlier in the development lifecycle so that 
defects are prevented or detected before they 
become expensive to fix.

The implementation is harder — because shift 
left requires developers to change how they work, 
not just QE. And changing how developers work 
requires structural, cultural, and tooling 
changes that go well beyond "QE joins sprints earlier."

This document covers what shift left looks like 
in practice — not in theory.

---

## What Shift Left Is Not

**It is not QE attending more ceremonies.**  
A QE practitioner who sits in planning 
and refinement but has no influence on 
how stories are designed or how 
acceptance criteria are written 
has not shifted anything left. 
They have added overhead.

**It is not testing earlier in the sprint.**  
Starting manual testing on day 3 
instead of day 8 of a sprint is 
an improvement in timing. It is not 
shift left. Shift left means quality 
thinking happens before code is written, 
not just before the sprint ends.

**It is not a QE responsibility alone.**  
Shift left changes what developers do — 
specifically, it asks developers to 
think about quality, testability, 
and edge cases during design 
and implementation. QE enables this. 
Developers own it.

---

## The Shift Left Spectrum

```
FURTHEST LEFT                                  FURTHEST RIGHT
│                                                           │
│ Requirements  Design   Development  Integration   Release │
│                                                           │
│ ←─── Where quality thinking should start                 │
│                                                           │
│         Where most organisations currently have it ───►  │
```

Genuine shift left means quality 
is present at requirements — not 
just at the testing phase.

---

## In Practice: Where Shift Left Happens

### At requirements and story writing

**What good looks like:**
- Acceptance criteria are written with 
  testability in mind — specific, 
  measurable, unambiguous
- Non-functional requirements (performance, 
  security, accessibility) are captured 
  alongside functional requirements
- Edge cases and error paths are considered 
  at the story level, not discovered in testing
- "Definition of ready" for a story includes 
  testable acceptance criteria

**What QE does here:**
- Review stories before sprint planning
- Challenge acceptance criteria that are 
  ambiguous, untestable, or missing error paths
- Add quality-specific criteria — 
  "what happens if the API is slow?", 
  "what happens if the user enters invalid data?"
- Flag dependencies that will affect testing — 
  test data requirements, environment needs

**The three-amigos practice:**  
The most effective structural mechanism 
for shift left at the story level. 
See: [Ways of Working](../03-operating-model/ways-of-working.md)

---

### At design and architecture

**What good looks like:**
- Testability is a first-class design consideration
- New services are designed with observable 
  interfaces — logging, metrics, health endpoints
- Dependencies are injectable — 
  services are not hard-wired to their 
  downstream dependencies
- Architectural decisions include 
  a quality perspective — 
  "how will we test this?"

**What QE does here:**
- Participates in design sessions and 
  architecture reviews
- Raises testability concerns before 
  implementation: "if we build it this way, 
  we will only be able to test it through 
  the UI — is that acceptable?"
- Contributes to Architecture Decision Records 
  (ADRs) where quality is material to the decision
- Asks for observability requirements 
  alongside functional requirements

**The conversation to have:**  
"This design makes testing very difficult 
at the unit and integration level. 
Here is what I would suggest instead, 
and here is why it gives us more 
confidence at lower cost."

Not: "this is untestable." 
That closes conversations. 
"Here is how we could make this testable" opens them.

---

### At development

**What good looks like:**
- Developers write unit tests alongside 
  production code — not after, not as 
  a separate task at the end of the sprint
- Test-Driven Development (TDD) is practised 
  in areas of high complexity or high risk
- Developers consider edge cases and 
  error paths during implementation, 
  not just the happy path
- Pull requests include test coverage 
  for new behaviour as a standard expectation

**What QE does here:**
- Pairs with developers on complex 
  testing scenarios
- Reviews pull requests for test coverage 
  and test quality — not just functionality
- Provides fast answers on acceptance 
  criteria questions — being available 
  during development, not just at the end
- Writes API and integration tests 
  in parallel with development

**The hardest shift:**  
Getting developers to write unit tests 
consistently is the most culturally 
difficult part of shift left. 
It requires that unit test writing 
is explicitly part of the definition 
of done, is enforced through code review, 
and is modelled by senior engineers. 
QE can enable and coach this — 
but the expectation must come from 
engineering leadership, not QE alone.

---

### At code review

**What good looks like:**
- Test coverage is a standard dimension 
  of code review — not optional
- Reviewers check for missing error path tests, 
  not just functional coverage
- Testability of the implementation 
  is reviewed alongside correctness
- PRs with insufficient test coverage 
  are not merged

**What QE does here:**
- Participates in code review — 
  not for every PR, but for high-risk changes
- Provides a quality perspective: 
  "this change is missing tests for 
  the null case and the timeout path"
- Helps developers understand what 
  good test coverage looks like in 
  specific scenarios

---

## Enabling Shift Left — The Enablement Stack

Shift left requires QE to build 
the conditions in which it can happen. 
This is the enablement work that 
makes individual practice changes stick.

### Developer testing skills

Developers who do not know how to write 
good unit tests will not write them — 
or will write tests that are ineffective. 
QE's role is to build this capability.

Practical enablement:
- Pairing sessions on unit test writing 
  for complex scenarios
- Code examples of well-structured tests 
  in the languages and frameworks the team uses
- Test design workshops — not lectures, 
  but collaborative sessions where 
  real code from the team is used
- PR review feedback that teaches, 
  not just corrects

### Tooling that makes good practice easy

If writing a good unit test is harder 
than not writing one, developers 
will not write them. Reduce friction:

- Test utilities and helpers that 
  make common setup patterns simple
- Factory builders for test data 
  that are easy to find and use
- Local development environment 
  that makes tests fast to run
- IDE integration that shows coverage 
  as code is written

### Fast feedback loops

A developer who runs tests and waits 
10 minutes for a result has already 
context-switched. Fast local test 
execution is a prerequisite for 
test-first development.

Target: unit tests run in under 30 seconds 
locally. Integration tests in under 2 minutes. 
If they do not, this becomes a priority 
technical task — not a QE preference.

---

## The Shift Left Maturity Curve

```
LEVEL 1 — REACTIVE
QE involved after development is complete.
Testing is a phase, not a practice.
Defects found late. High rework cost.

LEVEL 2 — SPRINT INTEGRATION
QE attends ceremonies. Testing starts
during the sprint. Some parallelism
between dev and test.

LEVEL 3 — STORY-LEVEL SHIFT
Three-amigos practice. Testable acceptance
criteria. QE involved in story design.
Some test-first development.

LEVEL 4 — DESIGN-LEVEL SHIFT
QE in architectural conversations.
Testability as a design criterion.
Developers writing unit tests consistently.
Test coverage in PR review.

LEVEL 5 — ORGANISATION-LEVEL SHIFT
Quality thinking is embedded in how
engineers work, independent of QE prompting.
QE focuses on complex, systemic, and
strategic quality work.
```

Most organisations start at Level 1 or 2. 
The transformation goal for most 
is Level 3-4. Level 5 is the mature state — 
achievable, but it requires the cultural 
change described in [The Culture Problem](../06-culture/the-culture-problem.md).

---

*Back to: [Pipeline Quality Gates](./pipeline-quality-gates.md)*  
*Next: [Killing the Zombie Suite](./killing-the-zombie-suite.md)*
