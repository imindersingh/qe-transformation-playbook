# Transformation Anti-Patterns

These are the patterns that kill QE transformations. 
Not theoretical risks — recurring failures 
observed across financial services, healthcare, 
telecoms, and enterprise SaaS, in organisations 
of different sizes, with different tech stacks, 
and different starting points.

The consistency of these patterns across 
different contexts is what makes them worth naming 
explicitly. If you can recognise them early, 
you can address them before they become fatal.

---

## Anti-Pattern 1: UI Automation as the Quality Strategy

**What it looks like:**  
The organisation decides to "automate testing." 
QE builds an E2E suite. The suite grows. 
It becomes the primary — sometimes only — 
automated quality signal. 
After 12-18 months: the suite is slow, 
brittle, and not trusted. 
The organisation concludes that 
"automation doesn't work here."

**Why it happens:**  
UI tests are visible. You can watch them run. 
They map to how people mentally model 
user journeys. They can be owned by QE 
without requiring developers to change 
their behaviour. Every one of these 
properties makes them the path of 
least resistance in the short term.

**Why it fails:**  
E2E tests are the most expensive, 
most brittle, most maintenance-intensive 
form of automation available. 
They are slow by nature — 
a browser must be started, pages loaded, 
interactions simulated. 
They are sensitive to everything — 
UI changes, selector drift, 
timing issues, environment instability. 
They require significant ongoing maintenance 
to stay meaningful.

A suite of 1,000 UI tests covering journeys 
that could be covered at the API layer 
in a fraction of the time and maintenance cost 
is a strategic failure, not a quality asset.

**The fix:**  
Build the pyramid from the bottom. 
Unit tests first — owned by developers. 
Integration and API tests second — 
close to the behaviour, fast and stable. 
UI tests at the top — small, 
targeted at what only UI tests can test.

This requires developers to change their behaviour. 
That is why it is harder. It is also why it works.

---

## Anti-Pattern 2: The Feature Factory

**What it looks like:**  
Every sprint is 100% feature delivery. 
Improvement work — addressing test debt, 
refactoring frameworks, improving pipelines — 
is perpetually deprioritised. 
"We'll do that next sprint" 
becomes a phrase said indefinitely.

Frameworks become brittle. 
Tests accumulate without review. 
The suite grows slower and less reliable. 
QE spends increasing time maintaining 
what exists and decreasing time 
on new capability. Eventually, 
the accumulated debt becomes 
so heavy that it actively impedes delivery.

**Why it happens:**  
Delivery is visible. 
Features ship, stakeholders celebrate. 
Maintenance work is invisible until 
it is catastrophically absent. 
Without a structural commitment 
to improvement time, delivery 
will always crowd it out.

**The fix:**  
A protected percentage of team capacity — 
10-20% — explicitly allocated to 
improvement work. 
Not a vague commitment. 
A specific, protected allocation 
that engineering managers defend 
the same way they defend 
feature delivery time.

This only works if senior management 
genuinely values improvement alongside delivery — 
not in principle, but in how 
they respond when the two compete. 
A protected improvement allocation 
that is raided when timelines tighten 
is not protected. It is decoration.

---

## Anti-Pattern 3: Tactical Without Strategic

**What it looks like:**  
Tests are written quickly to meet 
sprint commitments or demonstrate progress. 
Quick approaches — hardcoded values, 
duplicated setup code, no abstractions — 
are used because they are faster now. 
Nobody circles back to address them 
because the next sprint is already in motion.

Over time: the suite is full of tests 
that work individually but share no patterns, 
have duplicated code in every file, 
use magic strings and numbers throughout, 
and cannot be maintained by anyone 
who did not write them.

**Why it happens:**  
Tactical decisions are made under pressure 
by people who know they are tactical. 
The intent to circle back is genuine. 
The time to do so never materialises 
because the pressure that produced 
the tactical decision is continuous, 
not temporary.

**The fix:**  
The tactical-to-strategic loop must 
be built into the process. 

When a tactical approach is taken:
1. Name it explicitly — 
   "this is a tactical implementation"
2. Create a ticket immediately — 
   not a mental note, a ticket
3. Prioritise the ticket in the 
   next available improvement cycle
4. Do not allow tactical implementations 
   to be treated as done — 
   they are done-with-debt

The regular improvement allocation 
(Anti-Pattern 2 fix) is also the 
structural fix for this pattern — 
time allocated to improvement 
is the time when tactical debt 
gets addressed strategically.

---

## Anti-Pattern 4: The Skipped Test Spiral

**What it looks like:**  
A test starts failing. 
The failure is investigated briefly 
and not quickly understood. 
The test is skipped 
to keep the pipeline green. 
The skip is noted as temporary. 
It is not temporary.

More tests fail for similar reasons. 
They are also skipped. 
The skip count grows. 
Engineers notice that pipeline green 
no longer means anything definitive — 
significant portions of the suite 
are not running. 
Trust in pipeline results decreases. 
Eventually, engineers stop 
reading pipeline results at all.

**Why it happens:**  
Skipping a failing test is fast. 
Investigating and fixing it is slow. 
Under delivery pressure, fast wins. 
The consequence — accumulated skips, 
reduced confidence — manifests 
gradually and is initially 
not attributed to the skipping behaviour.

**The fix:**  
A zero-tolerance skip policy 
with structured exceptions:

- A test may only be skipped 
  if a corresponding ticket exists 
  with a due date
- Skipped tests are reviewed 
  in monthly suite health reviews — 
  every skip on the list, 
  every week it has been skipped, 
  every ticket that is outstanding
- Skipped tests without an 
  active fix in progress within [X] days 
  are deleted — not left indefinitely 
  as technical debt without a plan

The harder cultural fix: 
pipeline green must mean something. 
If skipping is normalised, 
green pipelines are fiction. 
Teams that have learned to 
ignore failing pipelines 
do not un-learn this quickly — 
it requires demonstrated reliability 
over a sustained period.

---

## Anti-Pattern 5: Quality as Second Citizen

**What it looks like:**  
Quality is endorsed at the leadership level. 
The words are right. 
QE has a seat in leadership meetings. 
Quality principles are in the 
engineering handbook.

And then: a deadline approaches. 
Quality work is deprioritised. 
A headcount decision is made 
and QE is cut first. 
A sprint commitment is made 
without accounting for testing time. 
A release is pushed through 
over QE's raised concerns.

It happens once. 
Then it happens again. 
The engineering organisation 
notices the pattern and draws 
the obvious conclusion: 
quality is important in principle 
and negotiable in practice.

**Why it happens:**  
Genuine commitment to quality 
costs something under pressure. 
Leaders who are measured on 
delivery velocity and feature throughput 
will, rationally, make decisions 
that optimise for those things — 
even when they believe in quality in principle.

**The fix:**  
Quality outcomes in leadership OKRs. 
Not quality activity — quality outcomes. 
Change failure rate. 
Defect escape rate. 
Deployment stability. 
When the person making decisions 
under pressure is also measured 
on quality outcomes, 
the decision calculus changes.

This is the fix only QE leadership 
can negotiate — and only with 
a sponsor who genuinely owns the outcomes.

---

## Anti-Pattern 6: QE as Gatekeeper

**What it looks like:**  
QE is the team that validates before release. 
Work is handed over to QE. 
QE tests it. QE signs it off. 
Work proceeds to production.

The consequences: 
developers stop thinking about quality 
because someone else is checking. 
QE becomes a bottleneck 
because everything waits for them. 
The organisation moves slower, 
not faster, as it scales.

**Why it happens:**  
Gatekeeper QE is the default model 
in most organisations because 
it is intuitively legible. 
Someone checks before release. 
It feels like safety. 
And in the short term, for small teams, 
it is often workable.

It does not scale. 
And it creates exactly the ownership gap 
that makes quality fragile — 
when QE is at capacity, 
or a QE practitioner leaves, 
the safety net disappears entirely.

**The fix:**  
Quality ownership distributed to engineering teams. 
QE as enabler and expert, 
not gatekeeper and approver. 
This requires structural change — 
the process cannot include a 
"QE sign-off" step as its primary quality gate — 
and cultural change — 
developers must genuinely own 
the quality of what they build.

---

## Anti-Pattern 7: The Big Bang Framework

**What it looks like:**  
A new automation framework is designed 
comprehensively from the start. 
Architecture is documented. 
Abstractions are built for every 
anticipated use case. 
The framework is feature-complete 
before significant tests are written.

Six months later: the framework 
is complex, the anticipated use cases 
have not all materialised, 
the abstractions are in the wrong places, 
and the team writing tests 
needs to understand the full 
framework architecture 
before they can add a test.

**Why it happens:**  
The impulse to design something 
properly and comprehensively 
is correct. The error is 
applying comprehensive design 
before you understand what 
you are actually designing for.

**The fix:**  
Start small. Build the simplest 
framework that handles the 
first real use cases. 
Refactor as patterns emerge 
from actual usage. 
Scale the structure 
when you understand 
what you are scaling.

"Start small, prove it, scale it" 
is not a compromise — 
it is how frameworks that 
survive contact with reality 
are built.

---

## Anti-Pattern 8: The Transformation That Requires Its Founder

**What it looks like:**  
The transformation is running well. 
Quality practices are improving. 
Teams are engaged. Metrics are moving. 
And then the person who 
led the transformation moves on — 
and within 6-12 months, 
the practices begin to erode. 
The framework is not maintained. 
The community loses energy. 
Leadership stops discussing quality outcomes.

**Why it happens:**  
The transformation was built 
around a person, not embedded 
in a system. The practices 
were sustained by their energy, 
relationships, and attention — 
not by structural reinforcement 
that would outlast their presence.

**The fix:**  
Continuity planning from the start. 
The measure of a successful 
transformation is whether it runs 
when you leave. Build toward that 
from day one:

- Identify and develop the people 
  who will own quality outcomes 
  after you
- Make the community self-leading, 
  not dependent on a single facilitator
- Embed quality in how the organisation 
  is measured and structured — 
  not just in what the QE team does
- Document the approach so it 
  is reproducible without you

A transformation that only works 
while you are there 
is not a transformation. 
It is a very dedicated temporary fix.

---

*These anti-patterns are the reason this playbook exists. 
Recognising them early is the first defence against them. 
Addressing them structurally is the only one that lasts.*
