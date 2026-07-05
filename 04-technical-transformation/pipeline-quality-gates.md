# Pipeline Quality Gates

A quality gate is a checkpoint in your CI/CD pipeline 
that must pass before work proceeds to the next stage. 
Done well, quality gates make the cost of poor quality 
visible immediately — where it is cheapest to fix. 
Done poorly, they become obstacles that teams route 
around, creating the illusion of quality control 
with none of the substance.

This document covers how to design quality gates 
that are trusted, proportionate, and genuinely 
improve outcomes.

---

## The Principle: Fail Fast, Fix Close to Origin

The cost of finding a defect increases 
dramatically the later it is found.

```
Unit test failure:     Minutes to fix
Integration failure:   Hours to fix
QA environment:        Hours to days
Staging:               Days
Production:            Days to weeks + customer impact
                       + incident management
                       + reputational cost
```

Quality gates are the mechanism that 
enforces this principle structurally — 
not through process or manual review, 
but through the pipeline itself.

---

## Gate Design Principles

### Gates must be trusted

A gate that fails regularly for reasons 
unrelated to code quality — flaky tests, 
environment instability, external service 
timeouts — will be bypassed. 
Once teams develop the habit of 
overriding gates, that habit is 
very hard to break.

Before adding a new gate, ask: 
**is this gate reliable enough to be enforced?**  
If not, fix the reliability first.

### Gates must be proportionate

Not every change carries the same risk. 
A documentation update and a change 
to core payment processing should not 
face identical gate requirements. 
Design gates to reflect risk — 
either through branching strategy 
(different gates for different branches) 
or through risk-based triggering 
(run extended suites when specific 
paths change).

### Gates must have owners

A gate that fails and nobody knows 
who is responsible for it will be 
overridden or ignored. 
Every gate should have a clear owner — 
the team or function responsible for 
investigating and resolving failures.

### Gates should get faster over time

As automation matures and architecture 
improves, pipeline duration should 
decrease, not increase. A pipeline 
that grows slower as more tests 
are added is accumulating debt. 
Monitor pipeline duration as a metric.

---

## Gate Architecture

### The fast feedback loop — PR / commit level

This gate runs on every pull request. 
It must complete fast enough to 
be useful before a developer 
moves to another task.

**Target duration:** Under 10 minutes  
**Failure response:** Blocks merge

```
PR QUALITY GATE
├── Linting and code style
├── Static analysis (complexity, duplication)
├── Dependency vulnerability scanning
├── Unit tests (full suite)
├── Build verification
└── Contract tests (consumer side)
```

If this gate takes 20+ minutes, developers 
will stop waiting for it and merge anyway. 
Speed is a feature, not a nice-to-have.

### The integration gate — merge to main

This gate runs after merge to the main 
or integration branch. It validates 
that the change works in context 
with other recent changes.

**Target duration:** Under 30 minutes  
**Failure response:** Alerts team, blocks 
deployment to any environment

```
INTEGRATION GATE
├── Integration tests (service interactions)
├── API / service tests (full suite)
├── Contract verification (provider side)
├── Database migration validation (if applicable)
└── Smoke E2E (critical paths only — small, fast subset)
```

### The deployment gate — release candidate

This gate runs before deployment 
to staging or production. 
It is the most comprehensive 
and the slowest.

**Target duration:** Under 60 minutes  
**Failure response:** Blocks deployment, 
triggers investigation

```
DEPLOYMENT GATE
├── Full E2E suite (parallelised)
├── Performance baseline validation
├── Security scanning (DAST)
├── Accessibility checks
└── Environment health validation
```

### The production gate — post-deployment

Often overlooked but critical. 
A gate that validates deployment 
was successful and production 
is healthy.

```
PRODUCTION GATE
├── Smoke tests against production
├── Synthetic monitoring checks
├── Error rate baseline comparison
└── Key business journey validation
```

Failure here triggers rollback 
or immediate incident response.

---

## Defining Gate Thresholds

### Unit test coverage

Coverage thresholds are frequently misused — 
they incentivise writing tests that 
hit lines rather than tests that 
validate behaviour. Despite this, 
a coverage floor is still worth having 
as a minimum bar.

**Reasonable approach:**
- Set a coverage threshold below 
  the current level — not as an 
  aspiration, but as a floor that 
  prevents regression
- Increase the threshold gradually 
  as coverage improves
- Focus coverage requirements on 
  specific high-risk packages/modules 
  rather than an overall percentage

**What not to do:**
- Set 80% coverage as a target 
  with no context about what the 
  80% covers
- Use coverage as a proxy for 
  test quality — high coverage 
  with bad tests is worse than 
  moderate coverage with good ones

### Test pass rate

Unit and integration tests: 100% pass rate required.  
No partial pass. A 99% pass rate means 
one failing test — and that test 
is failing for a reason.

The exception: quarantined flaky tests 
that are in an active fix process. 
These should run in a separate suite 
that reports results but does not block.

### Performance thresholds

Performance gates should be based on 
baselines, not absolute numbers.

```
Acceptable: Within X% of baseline 
            for this endpoint/journey
Warning: Between X% and Y% degradation
Fail: Greater than Y% degradation
```

The baseline should be updated 
deliberately when performance 
changes intentionally — not 
automatically every run 
(which allows gradual degradation 
to go undetected).

### Security gates

At minimum:
- No new critical or high severity 
  vulnerabilities in dependencies
- No secrets committed to source control
- OWASP Top 10 scan passes on release candidate

Do not block on low/medium severity 
findings — create tickets and manage them 
as technical debt. Blocking on everything 
creates gates that are immediately 
overridden.

---

## When Gates Get Bypassed

Gate bypasses happen. The goal is not 
to make them impossible — it is to 
make them visible, deliberate, 
and followed up.

**Bypass protocol:**

1. Override requires explicit approval 
   from engineering manager 
   (not just the developer who wants to merge)
2. Override is logged — who, when, 
   what gate, what reason
3. A ticket is created at time of override 
   with a due date for resolution
4. Override log is reviewed in 
   the next quality review

If overrides are frequent for the same gate, 
the gate has a reliability problem 
or a calibration problem. 
Fix the gate, not just the symptom.

---

## Pipeline as Quality Documentation

A well-instrumented pipeline is not 
just an enforcement mechanism — 
it is a record of quality state over time.

Track and trend:
- Pipeline pass rate over time
- Most frequently failing test/suite
- Average pipeline duration (by stage)
- Override frequency by gate
- Time from commit to production deployment

These trends tell you whether quality 
is improving — more reliably than 
any single metric snapshot.

---

*Back to: [Automation Strategy](./automation-strategy.md)*  
*Next: [Shifting Left in Practice](./shifting-left-in-practice.md)*
