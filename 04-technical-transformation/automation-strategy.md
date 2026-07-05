# Automation Strategy

Automation is not the goal. Confidence is the goal. 
Automation is one of the tools that builds it.

This distinction matters because organisations 
that treat automation as the goal make different — 
and consistently worse — decisions than those 
that treat it as a means. They automate the wrong 
things, at the wrong layer, with the wrong ownership, 
and then conclude that automation does not work 
when it fails to deliver the confidence they expected.

This document describes an automation strategy 
built around the right goal — and the principles 
that make it sustainable.

---

## Core Principles

### 1. Automate to enable, not to replace

Automation should free QE and developers to 
do higher-value work — exploratory testing, 
architectural quality thinking, complex 
scenario design. It should not be positioned 
as a replacement for human judgement, 
and it should not be measured by the 
volume of automation produced.

### 2. Right layer, right reason

Every automated test should exist because it 
catches something that tests at another layer 
would not catch, or catches it faster 
and more reliably. Tests that duplicate 
coverage from a lower layer at a higher layer 
are waste — they slow pipelines, increase 
maintenance burden, and dilute the signal.

### 3. Align to the engineering stack

The language and tooling of your automation 
should align to the languages the engineering 
team works in. See: [Test Strategy Evolution](./test-strategy-evolution.md). 
This is the single most important decision 
for long-term maintainability.

### 4. Start small, prove it, scale it

The worst automation suites are the ones 
that were designed at scale before they 
were proven at small. Build the smallest 
framework that is clean and principled, 
prove the approach with a focused set 
of tests, then scale the structure 
rather than reinventing it.

### 5. Treat test code as production code

The standards that apply to production code — 
code review, refactoring, naming conventions, 
SOLID principles, DRY — apply to test code. 
Automation suites that are not maintained 
to engineering standards accumulate debt 
faster than production code because the 
pressure to address that debt is lower.

---

## The Automation Portfolio

Think of automation not as a single suite 
but as a portfolio of different test types, 
each with different characteristics, 
owners, and purposes.

| Type | Speed | Stability | Owner | Purpose |
|---|---|---|---|---|
| Unit | Seconds | Very high | Developer | Business logic, edge cases |
| Integration | Minutes | High | Dev + QE | Component interactions |
| Contract | Minutes | High | Dev + QE | Service interface agreements |
| API / Service | Minutes | High | QE | Journey coverage at service layer |
| UI / E2E | Minutes-Hours | Medium | QE | Critical user journeys, visual |
| Performance | Hours | Medium | QE + DevOps | Load, throughput, response time |
| Security | Variable | Medium | QE + Security | Vulnerability scanning, OWASP |

Managing this portfolio means making 
explicit decisions about:
- What belongs in each category
- What the target volume and coverage 
  is for each
- How each feeds into the CI/CD pipeline
- Who reviews and maintains each layer

---

## Framework Design Patterns

### The Screenplay Pattern

The Screenplay Pattern is worth knowing 
for complex automation suites — particularly 
those where the same actors perform 
different tasks across multiple journeys.

It organises automation around:
- **Actors** — who is performing the action 
  (a user, a service, a system)
- **Tasks** — what the actor is trying to achieve 
  (high-level, business-language actions)
- **Interactions** — the low-level technical 
  steps that implement a task
- **Questions** — assertions about the state 
  of the system

The benefit is separation of concerns: 
business-level test intent is separated 
from technical implementation, making 
tests readable to non-engineers and 
maintainable when the implementation changes.

The overhead is real — Screenplay adds 
structural complexity that is overkill 
for small suites. Evaluate against the 
scale and longevity of what you are building.

### Page Object Model (for UI automation)

For UI automation, Page Object Model 
remains the most widely applicable pattern:
- Each page or significant component 
  has a corresponding class
- Selectors are defined once in the 
  page object, not scattered through tests
- Test logic interacts with page objects, 
  not directly with the browser

The extension of this — the Page Component Model — 
is worth adopting for component-heavy 
frontends where UI elements repeat 
across pages (navigation, modals, 
forms, tables).

### Builder Pattern for Test Data

```java
// Example structure — language-agnostic principle
User testUser = User.builder()
    .withName("Test User")
    .withEmail("test@example.com")
    .withRole(Role.STANDARD)
    .withAccountStatus(AccountStatus.ACTIVE)
    .build();
```

Builders make test data construction 
readable, maintainable, and flexible. 
Defaults cover the common case. 
Overrides handle specific scenarios. 
No magic strings scattered through tests.

In Java, Lombok's `@Builder` annotation 
removes the boilerplate of builder 
implementation while keeping the 
clean construction syntax.

---

## CI/CD Integration

### Where each layer runs

```
On every commit / PR:
├── Unit tests (full suite — must be fast)
├── Linting and static analysis
├── Security scanning (dependency check)
└── Contract tests (consumer side)

On merge to main / integration branch:
├── Integration tests
├── API / service tests (full suite)
├── Contract verification (provider side)
└── Smoke E2E (critical paths only — fast subset)

On release candidate / nightly:
├── Full E2E suite
├── Performance tests (baseline validation)
├── Security tests (DAST)
└── Accessibility tests
```

### Pipeline quality gates

A quality gate is a condition that must 
be met before the pipeline proceeds. 
The gates should be proportionate to 
the risk of the change and the cost 
of fixing a failure at that stage.

Reasonable gates:
- Unit test pass rate: 100% 
  (no partial pass acceptable)
- Integration test pass rate: 100%
- Code coverage: meets or exceeds agreed threshold
- No new critical or high security vulnerabilities
- Performance regression: no degradation 
  beyond agreed tolerance

What to avoid:
- Gates so strict they are regularly 
  bypassed with overrides
- Gates that measure volume 
  (test count) rather than quality
- Gates that apply the same standard 
  to all changes regardless of risk

### Flakiness policy

A flaky test is worse than no test. 
It produces noise, destroys pipeline trust, 
and eventually gets skipped or deleted — 
taking its coverage with it.

Establish a flakiness policy:

```
Flakiness threshold: If a test fails 
more than X% of runs on unchanged code, 
it is classified as flaky.

Flaky test response:
1. Quarantine immediately — move to 
   a separate suite that does not 
   block the pipeline
2. Raise a ticket with P1 priority
3. Investigate and fix within [X] days
4. If not fixed within [X] days, delete 
   and replace with a reliable alternative

Zero tolerance for skipped tests 
without a ticket: every skip must 
have a linked issue with a due date.
```

The policy only works if it is enforced. 
A flakiness threshold that is acknowledged 
and not acted on is decoration.

---

## Automation in Legacy Codebases

Legacy codebases present specific challenges 
that a clean framework design does not account for:

**Tight coupling:** Code that was not designed 
for testability is hard to test at the unit level. 
The instinct is to go straight to E2E — 
resist it. Characterisation tests at a higher 
level can document current behaviour 
while refactoring improves testability over time.

**Shared state:** Legacy systems often have 
global state, shared databases, and 
inter-service dependencies that make 
test isolation difficult. Address this 
incrementally — one service, one module 
at a time — rather than trying to 
solve the whole problem at once.

**No API layer:** Systems built before 
service-oriented architecture may have 
no clean API to test against. 
In this case, the pragmatic approach 
is UI tests while the architecture 
evolves — but with an explicit plan 
to reduce them as API surfaces emerge.

**The seam strategy:**  
Michael Feathers' concept of "seams" — 
places in the code where behaviour 
can be changed without modifying 
the code directly — is the most 
practical framework for introducing 
testability into legacy code. 
Find the seams. Test at the seams. 
Expand coverage as the architecture improves.

---

## Measuring Automation Health

Automation coverage percentage is 
a misleading metric. It measures 
what exists, not whether it works.

More useful measures:

**Defect detection rate:**  
What percentage of defects found 
in production were not caught by automation? 
This is the metric that tells you 
whether your automation is covering 
the right things.

**Pipeline reliability:**  
What percentage of pipeline failures 
are due to genuine code issues vs 
flakiness, environment problems, 
or test infrastructure failures? 
Target: >95% of failures are genuine.

**Feedback speed:**  
How long from commit to meaningful 
quality signal? 
Target: under 10 minutes for 
fast suite (unit + integration), 
under 30 minutes for full pre-merge suite.

**Maintenance cost:**  
What proportion of QE time is spent 
maintaining existing automation 
vs writing new tests? 
If maintenance exceeds 30-40% of QE time, 
the suite has accumulated significant debt.

**Suite growth vs retirement rate:**  
Are tests being added and retired 
at a healthy ratio? 
A suite that only grows becomes 
slower and harder to maintain over time.

---

*Back to: [Test Strategy Evolution](./test-strategy-evolution.md)*  
*Next: [Pipeline Quality Gates](./pipeline-quality-gates.md)*
