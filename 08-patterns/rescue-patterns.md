# Rescue Patterns

Some transformations do not start 
from a position of planned improvement. 
They start from crisis — 
a failing automation estate, 
a team that has lost confidence 
in its own quality practices, 
an organisation that has accumulated 
so much quality debt that 
routine delivery has become painful.

This document covers the rescue pattern — 
how to walk into a difficult situation, 
stabilise it, and begin transformation 
from a deficit position.

The scenarios described here are drawn 
from real experience: inheriting large, 
brittle UI automation estates 
built over years of delivery pressure, 
with little investment in maintenance, 
structure, or continuous improvement.

---

## Recognising a Rescue Situation

A rescue situation is not just 
a low-maturity organisation. 
It is one where quality problems 
are actively impeding delivery — 
where the current state is causing 
visible, immediate damage.

Signs you are in a rescue:

- The automation suite is failing 
  more than it is passing 
  on unchanged code
- Tests are being skipped 
  at an increasing rate 
  to keep pipelines green
- The team has stopped trusting 
  quality signals entirely
- Production incidents are 
  occurring at a rate that 
  is consuming engineering capacity
- Manual regression cycles 
  have become so painful 
  that releases are being delayed
- QE practitioners are 
  demoralised and burnt out 
  from maintaining an 
  unwinnable situation

---

## The Rescue Approach

### Step 0: Resist the urge to fix everything

The rescue instinct is to dive in 
and start fixing. This is understandable 
and counterproductive in the first week.

Before fixing anything, understand 
what you are working with. 
A week of rapid assessment — 
not the full 30-60 day discovery, 
but a focused triage — 
produces a clearer picture 
of where to start.

The exception: if there is an active 
production crisis that requires 
immediate response, respond to it. 
Then do the assessment.

### Step 1: Stabilise (Week 1-2)

Stabilisation means stopping 
the active bleeding before 
beginning to heal.

**For a failing automation suite:**
- Quarantine tests that are failing 
  for reasons unrelated to code — 
  environment issues, flakiness, 
  obsolete coverage. Move them 
  out of the blocking pipeline 
  into a separate suite.
- Make the skip list visible. 
  Every skipped test documented 
  with a reason and a date.
- Freeze additions to the 
  existing suite structure. 
  Nothing new goes into 
  the broken foundation.
- Identify the 20% of tests 
  providing 80% of genuine value — 
  protect these explicitly.

**For a team in production crisis:**
- Get into the incident cadence — 
  understand what is happening, 
  what the patterns are, 
  and what the detection gap is
- Introduce the simplest 
  monitoring improvement 
  that gives earlier warning
- Run a blameless postmortem 
  on the most recent significant incident — 
  this sets the cultural tone 
  for how quality problems 
  will be addressed going forward

**For a demoralised team:**
- Listen before proposing. 
  Practitioners who have been 
  in a painful situation know 
  where the worst problems are. 
  Ask them.
- Acknowledge the situation directly — 
  do not minimise what has 
  been hard about working 
  in this environment
- Identify one thing you can 
  fix in the first week 
  that makes someone's daily 
  work meaningfully better. 
  Deliver it.

---

### Step 2: Quick wins — faster here than usual

In a rescue, the timeline for 
quick wins compresses. 
You cannot afford a 60-day 
discovery before delivering value — 
the organisation needs evidence 
within weeks that things can improve.

This does not mean skipping assessment — 
it means running a focused rapid 
assessment and overlapping 
stabilisation with early wins.

**Rescue quick wins:**

*Pipeline signal restoration:*  
Fix or quarantine the flaky tests 
that are destroying pipeline trust. 
A pipeline that teams believe in — 
even if smaller — is worth more 
than a comprehensive suite 
that nobody trusts.

*Fastest feedback point:*  
Identify the one place in the 
pipeline where feedback is 
slowest and fix it. 
A 4-hour full suite run 
becomes a 30-minute blocking 
fast suite + 4-hour non-blocking 
extended suite.

*The visible win:*  
Find the quality problem 
that is most visible to 
the most senior stakeholder 
and solve it. 
Not the most important problem — 
the most visible one. 
This is political capital, 
not engineering purity. 
Use it deliberately.

---

### Step 3: Assess properly

Once stable, run the full 
current state assessment — 
but with the rapid triage 
already completed, 
this goes faster.

The rescue assessment has 
specific additional dimensions:

**What broke the previous approach?**  
Not just what the current state is, 
but how it got here. 
The conditions that produced 
the current situation will 
produce it again unless 
they are addressed.

**What is the appetite for change?**  
A team that has been through 
a difficult quality situation 
often has high appetite for change — 
they are living the consequences 
of the current state and want it to be different. 
Capture this energy while it is present. 
It will fade if the transformation 
does not deliver improvement quickly enough.

**What is the trust baseline?**  
Has leadership been through 
previous failed quality initiatives? 
Is there cynicism from practitioners 
who have seen improvement programmes 
come and go? 
Map this explicitly. 
The rescue trust baseline 
is lower than a standard transformation — 
your credibility timeline is shorter.

---

### Step 4: The rescue roadmap

The rescue roadmap follows the same 
four-phase model — but with different 
timelines and different priorities.

**Discover:** Compressed to 2-4 weeks. 
You cannot afford 60 days 
of pure assessment.

**Activate:** Begins overlapping with Discover. 
Quick wins start in week 2-3, 
not after discovery is complete.

**Scale:** Begins once the foundation 
is genuinely stable — not just 
quieter than it was.

**Optimise:** Does not start 
until Scale is well underway. 
Rescue situations often rush 
to optimise before things 
are properly stable. Resist it.

---

## The Inherited Zombie Estate

The most common rescue scenario 
for a QE transformation leader 
entering a new organisation is 
inheriting a large, brittle 
UI automation estate.

The pattern is consistent: 
built over years of delivery pressure, 
hundreds or thousands of E2E tests, 
minimal structure, poor coding standards, 
slow runtime, high flakiness rate, 
and little investment in maintenance — 
because maintenance was always 
deprioritised in favour of 
adding new tests for new features.

**The specific challenge:**  
These estates are often 
the pride of the previous QE function — 
"we have X thousand automated tests" 
is cited as evidence of quality investment. 
Engaging with the reality of the estate 
(it is slow, brittle, and not trusted) 
requires doing so without 
making people feel their work 
is being dismissed.

**The approach:**

Acknowledge what it took to build this. 
Acknowledge that it grew under 
delivery pressure without 
sufficient time for maintenance. 
Acknowledge that this is 
a common pattern, not a failure 
of individuals.

Then: "Here is what we need to 
do differently going forward, 
and here is what we need to 
address in the existing estate 
to recover the confidence 
it was meant to provide."

See: [Killing the Zombie Suite](../04-technical-transformation/killing-the-zombie-suite.md)

---

## Working With Offshore and Distributed Teams

Distributed team rescue situations 
carry additional complexity — 
communication barriers, 
cultural differences in 
how quality concerns are raised, 
and coordination overhead 
across time zones.

**What makes distributed rescue harder:**

*Communication latency:*  
Problems that would be surfaced 
immediately in a co-located team 
accumulate before being raised 
across time zones. 
Establish async channels where 
concerns can be raised without 
waiting for a meeting.

*Cultural communication styles:*  
In some cultural contexts, 
practitioners are less likely 
to raise concerns proactively — 
particularly about decisions 
made by senior colleagues 
or delivery commitments 
already made.

Coaching for more vocal, 
proactive concern-raising 
takes deliberate investment. 
Create the explicit expectation 
that raising a quality risk early 
is valued behaviour — 
not just acceptable, but recognised.

*Skill variation:*  
Distributed teams — particularly 
with significant consulting 
or contract contingent 
alongside permanent staff — 
often have significant skill variation. 
Assess individually, coach to gaps, 
build peer learning within the distributed team.

*Building trust across distance:*  
Trust that enables honest conversation 
about quality problems builds 
more slowly across time zones 
and cultural distances. 
Invest in it deliberately — 
regular 1:1s across locations, 
recognition of contributions 
in shared forums, 
creating visibility for 
distributed practitioners 
in onshore leadership conversations.

---

## The Rescue Mindset

Rescue situations require 
a specific mindset 
that is different from 
a planned transformation:

**Act before the full picture is clear.**  
You will never have complete information. 
Stabilise with what you know, 
learn as you go.

**Manage energy carefully.**  
Rescue situations are high-intensity. 
They burn people out — 
including the person leading them. 
Pace the work. 
Protect your team's capacity.

**Celebrate small wins loudly.**  
In a situation where things 
have been going wrong for a long time, 
visible improvement matters 
disproportionately. 
Make progress visible.

**Do not over-promise.**  
The instinct in a rescue 
is to give people hope 
by promising a specific outcome 
by a specific date. 
Be honest about what you know 
and what you do not. 
An honest "it will take longer 
than we would like, and here 
is why" is better than 
a promise that cannot be kept.

---

*Related: [Killing the Zombie Suite](../04-technical-transformation/killing-the-zombie-suite.md)*  
*Also: [Why Transformations Fail](../00-foundation/why-transformations-fail.md)*
