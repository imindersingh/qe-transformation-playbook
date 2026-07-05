# Defining Your North Star

Every transformation needs a destination. Not a list of 
deliverables. Not a set of capability targets. A clear, 
communicable picture of what the organisation looks like 
when quality engineering is genuinely working — and why 
that matters to the people in the room.

This is your north star. It is the thing you come back 
to when priorities drift, when quick wins start to feel 
like the point, when someone asks whether the 
transformation is still necessary.

Defining it well is harder than it sounds. And getting 
it wrong — too vague, too technical, too disconnected 
from what the business actually cares about — is one 
of the quieter reasons transformations lose momentum.

---

## What a North Star Is Not

**It is not an automation target.**  
"80% automated test coverage" is not a north star. 
It is a proxy metric. Organisations that optimise 
for it produce 80% automated test coverage and 
unchanged production incident rates.

**It is not a tool adoption goal.**  
"All teams using [framework X] by Q3" is a 
programme milestone. It says nothing about why 
it matters or what changes as a result.

**It is not a team-size ambition.**  
"Double the QE headcount" is a resourcing decision. 
It is not a quality vision.

**It is not generic.**  
"We want to be a high-quality engineering organisation" 
is something every organisation believes about itself 
already. It does not create direction.

---

## What a North Star Is

A north star for QE transformation answers three 
questions in plain language:

1. **What does confidence look like for us?**  
   When engineers and product leaders say they are 
   confident in what they are shipping — what does 
   that actually mean? What evidence exists? 
   What has changed in how they work?

2. **Who owns quality in the future state?**  
   Not "QE owns quality" and not the vague 
   "everyone owns quality." A specific, honest 
   description of how ownership is distributed — 
   what developers own, what QE owns, what product 
   owns, and what the organisation collectively owns.

3. **What does the customer experience that is 
   different?**  
   Quality engineering exists to serve customers 
   through the reliability, correctness, and 
   confidence of the software they use. 
   If your north star does not connect to customer 
   experience, it is an internal engineering goal — 
   which is fine, but it will not sustain 
   organisational commitment when things get hard.

---

## How to Define Your North Star

### Step 1: Gather input before you draft

Your north star will not survive if it is written 
in isolation and handed down. It needs to reflect 
the perspectives of the people who have to live 
inside it.

In your discovery interviews, you will have asked 
what success looks like. Synthesise those answers. 
Look for:

- Language that recurs across multiple stakeholders
- The version of success that engineers and 
  leadership would both recognise as theirs
- The specific outcomes that matter most in your 
  industry and organisation context

In a financial services organisation, confidence 
in release is often framed in terms of regulatory 
risk and customer trust. In a SaaS product company, 
it may be framed around deployment frequency and 
customer retention. In healthcare, it is often 
about patient safety and compliance. 

Your north star should use the language of 
your organisation's actual concerns.

### Step 2: Draft in outcome terms

Write the north star as a picture of the future 
state, not a list of actions to get there. 
Use present tense — as if you are describing 
how things already work.

**Prompt to get started:**

*"It is [date 18-24 months from now]. 
The transformation has worked. 
What is different about how this organisation 
builds and ships software? 
What are engineers saying? 
What is leadership saying? 
What are customers experiencing? 
What does a new engineer notice about how 
quality works here?"*

Write freely. Edit later.

### Step 3: Test it against the right questions

Before you commit to a north star, test it:

- **Can an engineer who builds features understand 
  why this matters to them personally?**  
  If not, it is too abstract.

- **Can your executive sponsor articulate it in 
  their own words without reading it?**  
  If not, it is too complex.

- **Does it say something different from what 
  the organisation already believes about itself?**  
  If not, it will not create movement.

- **Is it achievable in 18-24 months, or is it 
  a 5-year vision dressed as a near-term goal?**  
  Both are valid, but they require different 
  levels of ambition in the roadmap.

- **Does it create any tension or trade-offs?**  
  A north star with no tension is probably 
  not pointing at anything real. 
  Real quality improvement costs something — 
  time, speed of feature delivery in the short term, 
  willingness to slow down and fix rather than 
  accelerate and accumulate.

### Step 4: Connect it to the business

This is the step most QE leaders skip. The north 
star needs a business case — not a detailed ROI 
model, but a clear statement of what the 
organisation gains and what the cost of not 
getting there is.

The business case for quality improvement typically 
lives in one or more of:

**Reliability and incident cost:**  
Production incidents are expensive. Calculate the 
average cost of a major incident — engineering time 
to resolve, customer impact, commercial consequences, 
management time. Then look at incident frequency. 
Even modest improvement in defect escape rate 
produces significant ROI.

**Delivery speed:**  
Counterintuitively, the organisations that move 
fastest are the ones with the strongest quality 
practices. The rework cost, the late-cycle bug 
fixing, the manual regression cycles — these are 
what make delivery slow. Better quality practice 
removes the drag, not adds to it.

**Regulatory and compliance risk:**  
In financial services and healthcare, the cost 
of a quality failure is not just reputational. 
It is regulatory. Fines, remediation programmes, 
audit findings — these are quantifiable and 
they make the business case for quality 
investment straightforward.

**Engineering talent:**  
Good engineers want to work in high-quality 
engineering environments. Poor quality practices — 
fragile codebases, untrustworthy pipelines, 
constant fire-fighting — drive attrition and 
make hiring harder. This is a real cost that 
is rarely quantified.

---

## Example North Stars

These are illustrative — not templates to copy. 
The language, emphasis, and specific outcomes should 
reflect your organisation's context.

---

**Example 1 — Enterprise SaaS, scaling from startup:**

*"In 18 months, our engineering teams ship to 
production multiple times per week with confidence — 
not because QE checks everything, but because quality 
is built into how we work. Developers write tests as 
a natural part of building features. Our pipelines 
give fast, reliable feedback. Our QE function spends 
its time on the hard problems — complex scenarios, 
edge cases, new capabilities — not repeating what 
automation should handle. Our customers experience 
fewer defects, faster fixes when things do go wrong, 
and a product that they trust."*

---

**Example 2 — Financial services, regulatory context:**

*"In 24 months, we release with a level of confidence 
that is evidenced, not assumed. Our test strategy 
maps to risk — we know which parts of our system 
carry the most regulatory and customer exposure, 
and our quality investment reflects that. Our audit 
trail is complete and automated, not assembled 
manually before each review. Engineering managers 
own quality outcomes in their domains, and our 
QE function is the capability that enables them 
to do so — not the team that does it for them."*

---

**Example 3 — Transformation rescue situation:**

*"In 12 months, we have moved from a place where 
production releases feel like a risk to a place 
where they feel like a routine. Our regression 
cycle has gone from days to hours. Our engineers 
trust the pipeline. Our QE team is no longer 
spending the majority of their time maintaining 
a test suite that nobody believes in. 
We have not fixed everything — but we have 
established the practices and the culture that 
mean we can fix the rest ourselves."*

---

## Using the North Star

Once defined, the north star has three jobs:

**1. Alignment anchor**  
When stakeholders disagree about priorities, 
the north star is the reference point. 
"Does this move us toward that future state or away from it?"

**2. Decision filter**  
When you are evaluating tools, practices, or 
initiatives, test them against the north star. 
Not "is this good practice in general" but 
"does this help this organisation get to 
where we said we were going."

**3. Progress narrative**  
As the transformation progresses, you use the 
north star to tell the story of where you were, 
what has changed, and how far there is still to go. 
It makes progress communicable to people who 
are not close to the day-to-day work.

---

## When to Revisit It

A north star is not permanent. Revisit it at 
the start of each new phase, and whenever 
something significant changes — leadership, 
strategy, the business context, what you have 
learned from the transformation itself.

The goal is not to hold rigidly to the original 
vision but to always be able to answer the 
question: *where are we going, and why does 
it matter?*

---

*Next: [Quick Wins vs Deep Change](./quick-wins-vs-deep-change.md)*  
*Also: [The Phased Roadmap Model](./phased-roadmap-model.md)*
