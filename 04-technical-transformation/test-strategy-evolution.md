# Test Strategy Evolution

A test strategy is not a document you write once 
and file. It is a living description of how your 
organisation thinks about quality — what you test, 
why, at which layer, with what tools, and who owns it.

Most organisations have one of two problems: 
no test strategy at all, or a test strategy document 
that was written three years ago, approved once, 
and has not been looked at since. Both are the same 
problem — the organisation is making testing decisions 
without a shared framework for thinking about them.

This document describes how test strategy evolves 
through a transformation, and what a mature strategy 
looks like at each stage.

---

## What a Test Strategy Actually Is

A test strategy answers five questions:

1. **What are we protecting?**  
   What are the highest-risk areas of the system — 
   where a defect causes the most damage to users, 
   to the business, or to regulatory standing?

2. **What testing layers do we use and why?**  
   Not just "we have unit tests, integration tests, 
   and E2E tests" — but why we have them in the 
   proportions we do, and what each layer is 
   specifically responsible for catching.

3. **Who owns each layer?**  
   Developers, QE, or both — and what does 
   ownership mean in practice?

4. **How does testing connect to the pipeline?**  
   What runs where, at what speed, with what 
   quality gates?

5. **How do we know when the strategy is working?**  
   What metrics tell us the strategy is giving us 
   confidence, and what would tell us it needs to change?

A test strategy that does not answer all five 
questions is incomplete.

---

## The Testing Pyramid — and Why Shape Matters

The testing pyramid is not a new concept. 
It is frequently discussed and rarely implemented 
correctly. In most organisations that have 
inherited a testing estate rather than 
designed one, the actual shape looks nothing 
like a pyramid.

```
IDEAL SHAPE                    COMMON REALITY

        /\                          /‾‾‾‾‾‾‾\
       /E2E\                       /   E2E    \
      /──────\                    /────────────\
     /  API   \                  /     API      \
    /──────────\                /────────────────\
   / Integration\              (almost nothing here)
  /──────────────\            ──────────────────────
 /   Unit Tests   \               few unit tests
/──────────────────\

Fast, cheap, reliable          Slow, brittle, expensive
High confidence                Low confidence
```

**The ice cream cone:**  
Heavy at the top (E2E), light at the bottom. 
The most expensive, most brittle, most 
maintenance-intensive tests are carrying 
the most responsibility. This is the shape 
that produces the "automation doesn't work here" 
conclusion — because it genuinely does not work 
well in this shape.

**Why organisations end up here:**  
E2E tests are visible. You can watch them run. 
They test what users actually do. They can be 
written by QE without requiring developers 
to change how they work. Every one of these 
properties makes them the path of least resistance 
— and the path toward an unsustainable suite.

---

## Layer-by-Layer Strategy

### Unit Tests

**What they test:** Individual functions, classes, 
and components in isolation. Business logic, 
edge cases, error handling.

**Who owns them:** Developers. Non-negotiable. 
Unit tests that are owned by QE are a sign 
that something has gone wrong structurally.

**What good looks like:**
- Fast — full unit suite runs in seconds, 
  not minutes
- High coverage of business logic 
  (not necessarily high line coverage — 
  coverage of meaningful behaviour)
- Written alongside the code, not after
- Test names that describe behaviour, 
  not implementation

**Common failure modes:**
- Unit tests that test implementation 
  rather than behaviour — brittle under refactoring
- Unit tests that are actually integration tests 
  because the code has not been designed 
  for testability
- No unit tests at all, because QE "handles testing"

---

### Integration Tests

**What they test:** How components interact — 
service-to-service calls, database interactions, 
message queue consumption, external API calls.

**Who owns them:** Shared between developers 
and QE. Developers own integration tests 
for the interfaces they create. QE owns 
cross-service integration scenarios 
and edge cases across boundaries.

**What good looks like:**
- Contract-based where appropriate — 
  testing the interface, not the implementation 
  of the downstream service
- Independent — each test sets up and 
  tears down its own state
- Targeted — testing the integration point, 
  not re-testing business logic 
  already covered at unit level
- Runnable in CI without manual environment setup

**Common failure modes:**
- Integration tests that require a full 
  environment to run — making them slow, 
  environment-dependent, and rarely run
- Integration tests that duplicate unit test 
  scenarios rather than testing the integration point
- No integration tests at all, 
  leaving E2E to catch integration failures

---

### Contract Tests

**What they test:** The agreement between a 
consumer and a provider — ensuring that 
the interface a service exposes matches 
what consuming services expect.

**Tools:** Pact is the most mature framework 
for consumer-driven contract testing. 
PactFlow adds a broker layer for 
managing contracts across services.

**Why this matters in microservice architectures:**  
In a distributed system, integration tests 
can only test against a version of a dependency 
that you deployed in your test environment. 
If that version does not match production, 
your integration tests are not testing reality. 
Contract tests shift this — the consumer 
defines what it expects, the provider 
verifies it can meet that expectation, 
and the contract is versioned independently 
of the service.

**Who owns them:** The consuming service team 
owns the consumer contract. The providing 
service team owns verification of the provider.

---

### API / Service Tests

**What they test:** The behaviour of a service 
through its API — not through the UI, 
not through a downstream consumer. 
Directly against the interface.

**Why this layer matters:**  
API tests are faster than E2E tests, 
more stable than UI tests, and test 
closer to where the business logic lives. 
For most systems, a well-designed API 
test layer catches the majority of 
defects that E2E tests would catch — 
at a fraction of the maintenance cost.

**Tools:** RestAssured (Java/.NET — strong DSL 
that makes tests readable and maintainable), 
Supertest (Node), Requests + pytest (Python), 
Pact for contract scenarios.

**What good looks like:**
- Tests organised by domain and journey, 
  not by endpoint
- Comprehensive coverage of business flows 
  including error paths
- Auth and session handling tested 
  independently of business logic
- Schema validation included — 
  not just status codes

---

### UI / End-to-End Tests

**What they test:** Critical user journeys 
through the full stack — from the UI 
through to the database and back. 
The most realistic but most expensive 
form of testing.

**The principle:** UI tests should test 
what only UI tests can test — the user 
experience layer, visual behaviour, 
accessibility, the integration of 
all layers together. They should not 
be used as a substitute for API or 
integration tests.

**Tools:** Playwright. Feature-rich, 
actively developed, strong cross-browser 
support, excellent async handling, 
and increasingly strong AI-assisted 
test generation capabilities. 
For most new automation work involving UI, 
Playwright is the right choice.

**What good looks like:**
- Small number of tests covering critical paths — 
  not hundreds of tests covering every scenario
- Stable — not reliant on brittle selectors 
  or timing-dependent waits
- Fast enough to run in CI — 
  parallelised where needed
- Each test is independent — 
  no shared state between tests

**The lean suite principle:**  
If you have more than 200-300 UI E2E tests, 
start asking hard questions about what 
each one is earning. Many of them 
are probably duplicating API-level 
coverage at much higher cost.

---

### Performance Tests

**What they test:** System behaviour under load — 
response times, throughput, resource consumption, 
breaking points.

**The strategic shift:** Performance testing 
should not be a one-off activity before 
a major release. It should be integrated 
into the pipeline at appropriate triggers — 
not on every commit, but on merge to main, 
on release candidate, and on significant 
architectural changes.

See: Performance Playbook (separate repo)

---

## Choosing Your Tech Stack

### The primary principle: align to the company's stack

This is the most important framework decision 
and the most commonly ignored one.

If the backend is Java and you introduce 
a Python test framework, you have created 
a skills dependency. When QEs leave, 
the framework is maintained by people 
who do not know Python. When developers 
are asked to contribute tests, they face 
a language barrier. The framework becomes 
a QE island rather than an engineering asset.

**Align to the language the engineering 
team already works in.** The exceptions 
are narrow — if QE skills are strong in 
a language and developer contribution 
to tests is not part of the plan, 
there is more flexibility. But wherever 
the plan is for devs and QEs to co-own 
test code, they must be in a shared language.

### Framework selection criteria

**Easy to use:** Can a developer who 
has not used the framework before 
write a meaningful test within a day?

**Easy to maintain:** When the system 
changes, how much of the test code changes? 
Is test code readable enough that the 
person maintaining it understands 
what it is testing and why?

**Easy to scale:** Can the framework 
handle 10x the current test volume 
without architectural rework? 
Can it run in parallel? 
Can it be extended without 
rewriting the core?

### Start small, build, scale

This is a principle, not a phase. 
At every point in framework development, 
the question is: what is the simplest 
thing that works and can be built on?

A framework that is overengineered 
from day one is as problematic as 
one that is underengineered. 
The right approach is an initial 
structure that is clean and principled, 
with room to grow — not one that 
anticipates every future need 
from the start.

---

## BDD — When and How

Behaviour-Driven Development frameworks 
(Cucumber, Gherkin, SpecFlow, Gauge) 
are frequently adopted and frequently misused.

**When BDD adds value:**
- When product, business, and engineering 
  genuinely collaborate on writing scenarios
- When the feature files are living 
  documentation that non-technical stakeholders 
  read and validate
- When the organisation has the discipline 
  to maintain scenarios alongside code changes

**When BDD creates overhead without value:**
- When QE writes all the scenarios alone 
  and developers just implement the steps
- When Gherkin syntax becomes a constraint 
  that makes tests harder to write and read
- When feature files are generated after 
  the fact to satisfy a process requirement

**Gauge as an alternative:**  
Gauge offers a BDD-adjacent approach 
with more flexibility — you write your 
own DSL through markdown-based specifications 
without the syntactic constraints of Gherkin. 
For teams that find Cucumber's rigid 
Given/When/Then structure limiting, 
Gauge is worth evaluating.

**The honest take:**  
BDD works well when the whole team 
uses it as a communication tool. 
It fails when it is a QE framework 
with a Gherkin wrapper.

---

## Test Data Strategy

Test data is consistently the most 
underestimated constraint on automation scale. 
A well-designed framework with poor 
test data is an unreliable framework.

### The factory pattern

The factory pattern is the most maintainable 
approach to test data creation. Rather than 
maintaining static data sets or writing 
bespoke setup code per test, factories 
create test data programmatically 
with sensible defaults and flexible overrides.

**In Java:** Lombok with the Builder pattern 
provides clean, readable test data construction. 
Factory classes wrap the builders and provide 
domain-specific creation methods.

**The principle across all languages:**  
Test data should be created as close 
to the test as possible, be independent 
from other tests, and be cleaned up 
after the test runs. Tests that share 
state through test data are tests 
that fail for reasons unrelated to 
the code being tested.

### In regulated environments

Financial services and healthcare 
introduce data privacy constraints 
that make test data management 
significantly more complex:

- Production data cannot be used 
  in test environments without masking
- Personally identifiable information 
  must be synthetic or anonymised
- Data residency requirements may 
  restrict where test data can be stored

In these environments, a synthetic 
data generation strategy is not optional — 
it is a compliance requirement. 
Build it early. It becomes a constraint 
that shapes the entire automation approach 
if left until later.

---

*Next: [Automation Strategy](./automation-strategy.md)*
