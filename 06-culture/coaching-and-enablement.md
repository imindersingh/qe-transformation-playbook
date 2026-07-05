# Coaching and Enablement

Coaching is how the quality transformation 
extends beyond the QE team. 
It is how practices move from 
"QE does this" to "engineering teams do this" — 
and how individual skill improvements 
compound into cultural change.

Most QE transformation programmes 
underinvest in coaching. 
They invest in frameworks, tooling, 
and process — and then wonder 
why those things do not get used 
the way they were designed to be used. 
Frameworks and processes do not 
change how people work. 
Skilled coaching does.

---

## The Coaching Mindset

Coaching in a QE context is not training. 
Training gives people knowledge. 
Coaching changes how people apply it.

The distinction:

| Training | Coaching |
|---|---|
| Delivers content | Works with real problems |
| One person to many | One to one or small group |
| Fixed curriculum | Follows the person's needs |
| Event-based | Ongoing and contextual |
| Transfers knowledge | Builds capability |
| Attendance measured | Behaviour change measured |

Both have value. Neither replaces the other. 
The mistake is running training 
and calling it capability building 
when it has not changed how people work.

---

## What Embedded QEs Coach

### Test design and thinking

The most important coaching QE provides 
to developers is not how to use 
a testing tool — it is how to think 
about testing. What to test. 
How to identify the cases that matter. 
How to structure tests so they 
catch what they are supposed to catch.

This is a way of thinking, 
not a set of techniques. 
It develops through conversation, 
through pairing, through reviewing 
real code together — not through 
a presentation on the testing pyramid.

**Coaching technique:**  
When reviewing a developer's tests, 
do not just tell them what is missing. 
Ask: *"What could go wrong with this 
function that your tests would not catch?"* 
Then work through it together. 
The discovery is more valuable 
than the answer.

---

### Unit test writing

Many developers in organisations 
with heavy QE functions have 
genuinely never had to write 
good unit tests. Not because 
they lack the technical ability — 
because they were never expected to 
and nobody ever showed them how.

**Pairing approach:**  
Sit with a developer on a real feature 
they are building. Write unit tests 
alongside them, narrating the decisions: 
*"I'm testing the happy path here. 
Now I want to think about what happens 
when this input is null. 
And what about when the downstream service 
is unavailable — how does this behave?"*

This is more effective than code review 
feedback because it is in the moment, 
on real code, with context.

---

### Test code quality

Test code that is not maintained 
to engineering standards becomes 
the zombie suite described in 
[Killing the Zombie Suite](../04-technical-transformation/killing-the-zombie-suite.md). 
Coaching developers to treat test code 
as production code — with the same 
attention to naming, structure, 
readability, and duplication — 
is one of the highest-leverage 
coaching investments available.

**Code review as coaching:**  
A PR comment that says 
"this test name doesn't describe 
what's being tested" is a coaching 
opportunity, not just a review note. 
Follow it with: 
*"Test names should read like 
a specification — here's an example 
of how I'd name this one."*

---

## Coaching Distributed and Offshore Teams

Working with offshore, nearshore, 
or distributed teams presents specific 
coaching challenges — particularly 
around communication style and 
confidence in raising concerns.

In some cultural contexts, 
practitioners are less inclined 
to push back, raise concerns 
proactively, or challenge decisions — 
even when they have important 
information to share. 
This is not a skills gap — 
it is a communication and 
cultural norms gap.

**What has worked:**

**Create safe forums for input.**  
Async channels where people can 
raise questions and ideas without 
the social pressure of a live meeting. 
Written formats give people time 
to formulate their thoughts.

**Explicitly invite challenge.**  
In retrospectives and reviews, 
specifically ask: *"What do you 
disagree with? What feels wrong 
about this approach?"* 
Making challenge safe and expected 
is the first step to making it natural.

**Pair across locations deliberately.**  
Cross-location pairing for coaching — 
onshore QE lead with offshore 
SDET, working on real problems together — 
builds relationships and communication 
channels that make ongoing coaching 
more effective.

**Recognise vocal contribution publicly.**  
When a distributed team member 
raises a concern that matters, 
acknowledging it in a team forum 
signals that speaking up is valued, 
not risky.

**Build skills, not dependency.**  
The goal with distributed teams 
is the same as with any team — 
to build their capability to work 
independently at a high standard, 
not to create a dependency on 
onshore direction for quality decisions. 
Invest coaching time in growing 
self-sufficiency, not oversight.

---

## The Enablement Stack

Beyond direct coaching, QE enables 
good practice through a set 
of structural resources that 
make good practices easier 
than bad ones.

### Runbooks and playbooks

Documented approaches for common 
quality engineering tasks — 
how to write a good unit test 
in this codebase, how to add 
a test to this framework, 
how to investigate a flaky test.

The test for a good runbook: 
can a developer who has never 
contributed to the test suite 
before follow it independently 
and produce something that 
meets the team's standards?

### Framework scaffolding and templates

Starter code, example tests, 
and template structures that 
reduce the friction of writing 
new tests. If the path to 
a well-structured test is 
six files and thirty lines 
of boilerplate, developers 
will find workarounds. 
If it is a generator command 
that produces a working template 
in ten seconds, they will use it.

### Office hours and drop-in support

A regular, lightweight session 
where developers can bring 
testing questions and get 
immediate help. Not a formal 
meeting — a standing invitation. 
"QE office hours — Wednesdays 2-3pm — 
bring any testing question."

The value is accessibility. 
Developers who know they can 
get a quick answer do not 
make the wrong choice because 
they did not want to bother anyone.

---

## Measuring Coaching Effectiveness

Coaching is hard to measure directly. 
Proxy measures:

- **Developer test writing rate:** 
  Are developers writing unit and 
  integration tests without prompting?
- **PR review feedback trends:** 
  Is the QE feedback on test quality 
  in PRs reducing over time 
  (because developers are writing 
  better tests)?
- **Questions asked vs answers given:** 
  Are developers asking more sophisticated 
  quality questions over time?
- **Independence:** 
  Can teams solve quality problems 
  without escalating to QE?

---

*Back to: [The Culture Problem](./the-culture-problem.md)*  
*Also: [Developer Quality Ownership](./developer-quality-ownership.md)*
