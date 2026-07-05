# Killing the Zombie Suite

A zombie suite is an automation suite that is 
technically alive but functionally dead. 
It runs. It produces results. Nobody trusts 
those results. Tests fail intermittently 
for reasons unrelated to code changes. 
The failure rate is high enough that 
engineers have stopped looking at the output. 
Tests are skipped to keep the pipeline green. 
New tests are added without removing old ones. 
The suite grows and slows.

This is one of the most common situations 
you inherit in a QE transformation. 
Both Bottomline and Breck presented versions 
of this — massive E2E suites built over years 
of delivery pressure, with little pause to 
review structure, apply coding principles, 
or retire what was no longer earning its place.

This document covers how to diagnose, 
triage, and recover a zombie suite — 
and how to prevent the next one.

---

## How Zombie Suites Are Created

Understanding the origin is important 
because the same conditions create them 
every time. Without addressing the conditions, 
you will build a second zombie suite 
while recovering the first.

### The creation pattern

**Phase 1: Momentum**  
The suite is started with good intentions. 
Tests are written for the most critical journeys. 
They run and pass. Confidence is high.

**Phase 2: Pressure**  
Delivery pace increases. Tests are added 
quickly to keep up with new features — 
without pausing to review the structure, 
refactor shared code, or retire obsolete tests. 
Tactical gets tests in. Nobody circles back.

**Phase 3: Accumulation**  
The suite grows. It slows. Some tests begin 
to fail intermittently — environment issues, 
timing dependencies, selector fragility in UI tests. 
These are marked as flaky and 
noted for investigation. The investigation 
never happens because delivery is always more urgent.

**Phase 4: Decay**  
Failing tests are skipped. Skipped tests 
are not fixed. The skip count grows. 
Engineers stop trusting results because 
they cannot distinguish genuine failures 
from flakiness. The suite runs but 
provides no meaningful signal.

**Phase 5: Zombie**  
The suite exists. Nobody believes in it. 
New tests are added because there is 
no formal decision to stop — but 
they are added to a broken foundation 
and become unreliable faster than 
tests once did. The organisation 
has a lot of automation and 
no confidence.

---

## Diagnosing the Zombie

Before taking action, understand 
what you actually have.

### The zombie health check

Run these diagnostic questions 
across the existing suite:

**1. What is the failure rate on 
unchanged code?**  
Run the suite 5 times against a 
stable codebase. What percentage 
of tests fail at least once? 
If it is above 10%, the suite 
has a serious reliability problem.

**2. What is the skip count?**  
How many tests are currently skipped, 
marked as pending, or have soft assertions 
that never actually fail? 
List them. Each one was skipped 
for a reason — usually "we'll fix it later."

**3. When were tests last updated?**  
Look at commit history. What percentage 
of test files have not been touched 
in 6+ months? Tests that are not 
maintained are tests that drift 
from what they are supposed to test.

**4. How long does the full suite take?**  
Measure it. Then measure what value 
it provides in proportion to that time. 
A suite that takes 3 hours and catches 
10% of defects is a poor investment.

**5. What does the test pyramid look like?**  
Plot the actual distribution of tests 
by layer. Most zombie suites are top-heavy — 
heavily weighted to E2E with little 
below them.

**6. What coverage does the suite actually provide?**  
Not line coverage — journey coverage. 
Map the test suite against the critical 
user journeys of the system. 
What is covered, what is not, 
and what is covered multiple times 
at the wrong layer?

---

## The Triage Framework

Not everything in a zombie suite is dead. 
Before deleting anything, classify 
what you have.

### Category A: Keep and maintain

Tests that:
- Catch real defects when they exist
- Cover critical paths with no equivalent 
  coverage at a lower layer
- Run reliably on unchanged code
- Are maintained to a reasonable standard

These are the core of your recovered suite. 
Protect them.

### Category B: Fix or replace

Tests that:
- Cover important scenarios but are currently 
  flaky or slow
- Have good intent but poor implementation 
  (brittle selectors, timing dependencies, 
  shared state)
- Could be replaced by more reliable 
  coverage at a lower layer

These need investment — either a fix 
in the existing test, or replacement 
with a better-placed equivalent.

### Category C: Delete

Tests that:
- Have been skipped for more than [X] weeks 
  with no active fix in progress
- Duplicate coverage from a lower, 
  more reliable layer
- Test functionality that no longer exists
- Are so poorly implemented they cannot 
  be meaningfully fixed without rewriting

Deleting tests is not failure. 
Maintaining tests that provide 
no signal is waste.

**The delete conversation:**  
People resist deleting tests. 
"We spent time writing those" 
is the common objection. 
The counter is simple: a test 
that nobody trusts provides no value. 
The time spent maintaining it is 
greater than the value it delivers. 
Deleting it is not losing coverage — 
it is removing noise that obscures 
the signal from the tests that work.

---

## The Recovery Plan

### Phase 1: Stop the bleeding (Week 1-2)

Before improving, stop making it worse.

- **Freeze additions to the zombie suite.**  
  No new tests added to the existing structure 
  until triage is complete. New test needs 
  go into a separate, clean structure.

- **Quarantine the flaky tests.**  
  Move all tests above the flakiness 
  threshold into a quarantine suite 
  that runs separately and does not 
  block the pipeline. This immediately 
  improves pipeline signal.

- **Make the skip list visible.**  
  Document every skipped test with 
  the reason for the skip and 
  the date it was skipped. 
  Visibility creates accountability.

### Phase 2: Triage and classify (Week 2-4)

Work through the full suite using 
the triage framework above. 
Classify every test as A, B, or C.

Involve developers in this process. 
They know which tests have been 
blocking pipelines and which 
have caught real bugs. 
Their input on what is worth 
recovering is valuable.

### Phase 3: Execute on the triage (Month 2-3)

**For Category A tests:**  
Move to a clean framework structure 
(if the existing one is beyond recovery). 
Apply coding standards. Document them.

**For Category B tests:**  
Fix the most valuable first. 
Set a deadline — if a B-category test 
is not fixed within [X] weeks, 
it becomes C.

**For Category C tests:**  
Delete them. Track the count of deleted tests 
alongside the suite size metric — 
a suite that shrinks while maintaining 
confidence is a sign of improvement, 
not regression.

### Phase 4: Rebuild the foundation (Month 3+)

With the zombie cleared, rebuild 
on a better foundation:

- Apply the test pyramid — invest in 
  API and integration coverage that 
  replaces E2E where possible
- Apply coding standards to test code — 
  review, refactor, remove duplication
- Implement the flakiness policy 
  from the start — zero tolerance 
  for skip-and-move-on
- Set a coverage ratio target for 
  the layers — and hold to it

---

## The Continuous Improvement Imperative

The zombie suite is a symptom of 
a deeper structural failure: 
no protected time for continuous improvement.

Teams that are entirely delivery-focused — 
feature factories where every sprint 
is consumed by new functionality — 
will produce zombie suites. Not because 
they are careless, but because without 
deliberate time to pause, review, 
and improve, tactical decisions 
accumulate into strategic debt.

**The fix requires senior management buy-in.**  
A set percentage of team capacity — 
typically 10-20% — must be protected 
for improvement work: addressing tech debt, 
refactoring the test suite, improving 
automation architecture, innovating 
on tooling. This cannot be QE's fight alone. 
It requires engineering leadership to 
value and protect improvement time 
the way they protect feature delivery time.

Without this, the cycle repeats. 
You recover the zombie suite. 
Delivery pressure resumes. 
Nobody has time to maintain 
what was built. The new suite 
starts its slow journey toward 
zombie status.

**The continuous improvement model:**

```
ALLOCATE improvement time explicitly
    (10-20% of team capacity, protected)

CATEGORISE improvement work:
    - Suite health (flakiness, performance)
    - Coding standards and refactoring
    - New tooling or technique evaluation
    - Strategic coverage improvements

REVIEW regularly
    (monthly suite health review — 
     metrics, skip list, flakiness rate)

RETIRE proactively
    (tests that no longer earn their place 
     are removed, not accumulated)

REPEAT
```

This is not a one-time clean-up. 
It is a discipline that, once established, 
prevents the zombie from returning.

---

## Preventing the Next Zombie

### Code standards for test code

Apply the same standards to test code 
as production code:

- **DRY:** Duplicated setup code becomes 
  fixtures or factories. 
  Duplicated assertion logic becomes helpers.
- **Naming:** Test names describe behaviour, 
  not implementation. 
  `should_return_error_when_user_not_found` 
  not `test_getUserById_error`.
- **Single responsibility:** 
  One test tests one thing. 
  Tests that validate multiple 
  unrelated scenarios become multiple tests.
- **No magic values:** 
  Strings and numbers in test code 
  are constants or are produced by factories.

### The PR gate for test quality

Test code quality is reviewed in pull requests 
with the same rigour as production code:

- Does the test actually test what 
  the test name says it tests?
- Is there duplication that should be 
  abstracted?
- Is the test independent? 
  Does it set up and tear down its own state?
- Will this test still be meaningful 
  in six months?

### The regular suite health review

Monthly. 30 minutes. 
The metrics reviewed each time:

- Total test count by layer 
  (is the pyramid maintaining its shape?)
- Flakiness rate 
  (is it above threshold? Which tests?)
- Skip count 
  (has it grown? What are the open tickets?)
- Pipeline duration 
  (is it getting faster or slower?)
- Maintenance time 
  (what proportion of QE time is 
  spent on suite maintenance?)

These reviews are not post-mortems. 
They are preventive hygiene. 
A suite that is reviewed monthly 
does not become a zombie.

---

*Back to: [Shifting Left in Practice](./shifting-left-in-practice.md)*  
*Also: [Anti-Patterns](../anti-patterns/transformation-anti-patterns.md)*
