# Discovery Interview Guide

Interviews are the most important data source in your discovery phase. 
Systems tell you what is happening. People tell you why — and why 
matters more for transformation than what.

This guide provides question sets by role. They are not scripts. 
Use them as starting points and follow the thread of what people 
actually say. The most valuable insights almost always come from 
the unplanned direction a conversation takes, not from the 
prepared questions.

---

## Before Every Interview

Set the context explicitly at the start of every conversation:

*"I'm spending my first few weeks listening before I make any 
plans. Nothing you share with me will be attributed to you 
in any report — I'm looking for patterns, not individuals. 
I want to understand what the real experience is, not just 
the official version. The most useful thing you can do is 
be honest, including about the things that are uncomfortable."*

Then mean it. If you share something that can be traced back 
to an individual without their permission, you will lose the 
trust of everyone who hears about it — and they will hear 
about it.

---

## Interview Guide by Role

---

### Executive Sponsor / VP Engineering / CTO

**Goal:** Understand the mandate, the real motivation behind it, 
the level of ownership vs sponsorship, and what success looks 
like to the person with budget authority.

**Questions:**

**On the mandate:**
- What made this the right time to focus on quality engineering?
- When you say you want to improve quality — what does that 
  mean in practice for you? What would be different?
- Is there a specific incident, customer feedback, or business 
  driver behind this?
- How long are you prepared to invest before expecting to 
  see measurable change?

**On ownership:**
- What will you personally do differently as part of this 
  transformation?
- If a delivery deadline conflicts with quality improvement 
  work, how do you want that resolved?
- How will quality outcomes feature in engineering leadership 
  performance conversations?
- What would cause you to reduce investment in this programme?

**On previous attempts:**
- Has this been tried before? What happened?
- What is your honest read on why previous quality initiatives 
  did not stick?

**On success:**
- If we are sitting here in 18 months and the transformation 
  has worked — what does that look like? What are people 
  saying? What is different about how the organisation works?
- How will you know if this is failing before it is too late 
  to course correct?

---

### Engineering Manager

**Goal:** Understand team-level reality — the gap between policy 
and practice, the actual constraints teams face, and whether 
there is genuine appetite for change at the team level.

**Questions:**

**On current practice:**
- Walk me through how quality works in your team right now — 
  from a developer writing code to something reaching production.
- Where in that process do you feel most confident? 
  Where do you feel least confident?
- How much of your regression testing is automated vs manual? 
  How do you feel about that ratio?
- How long does it take your team to go from "code complete" 
  to "in production"? What is the biggest constraint in that?

**On quality ownership:**
- When a production incident happens, how does your team 
  respond? Who is in the room?
- Do your developers think of quality as part of their job, 
  or as something QE handles?
- How does your team prioritise quality work against 
  feature delivery?

**On blockers:**
- What is the single biggest thing getting in the way of 
  your team delivering with more confidence?
- If you could fix one thing about how quality works in 
  your team tomorrow, what would it be?
- What have you tried before? What happened?

**On change appetite:**
- What would make your team resistant to a new quality 
  initiative?
- What would make them genuinely interested?
- Who in your team would be a natural advocate for 
  better practices?

---

### Senior Developer / Tech Lead

**Goal:** Understand the ground-level engineering reality — 
testability of the codebase, actual CI/CD experience, 
and what developers think about quality practices.

**Questions:**

**On the codebase and testability:**
- How testable is the codebase right now? Where are 
  the hardest parts to test?
- How much unit test coverage exists, and who owns it?
- Are there parts of the system that nobody wants to 
  touch because of the risk of breaking things?
- How much technical debt is actively getting in the way 
  of good testing?

**On CI/CD:**
- How do you feel about the current CI pipeline? 
  Do you trust it?
- How often do builds fail for reasons unrelated to 
  code changes?
- How long does the pipeline take? Does that feel 
  acceptable?
- Have you ever merged something you were not confident 
  in because the pipeline said it was fine?

**On testing practice:**
- When you write a new feature, what testing do you 
  personally write?
- Do you feel like you have enough time to test properly?
- How do you decide what to test and what to skip?
- When QE finds a bug you introduced — what is that 
  experience like?

**On what would actually help:**
- What would make your daily development experience 
  meaningfully better from a quality standpoint?
- What do you think the QE team could do differently 
  that would actually help you ship better software?
- What do you wish QE understood about the constraints 
  you work with?

---

### QE Practitioner (SDET / QE Engineer / Test Engineer)

**Goal:** Understand the lived experience of QE in this 
organisation — their actual influence, the quality of 
their working environment, and what they know about 
the real problems that may not be visible to leadership.

**Questions:**

**On their role and influence:**
- How would you describe your role to someone outside 
  the company?
- At what point in the development process do you 
  typically get involved?
- Do you feel like you have meaningful influence over 
  quality outcomes, or are you mostly catching problems 
  after they have been created?
- When you raise quality concerns, how are they received?

**On the current state:**
- What is the state of the automation suite honestly? 
  What are you proud of and what concerns you?
- What is the most time-consuming and least valuable 
  thing you do regularly?
- What breaks most often and why?
- What have you flagged as a problem that has not 
  been addressed?

**On culture:**
- Do developers in your team take quality seriously? 
  Give me an example either way.
- Have you ever been pressured to sign off on something 
  you were not comfortable with?
- How does the team respond when you find a critical 
  bug late in a cycle?

**On what they need:**
- What would make your job meaningfully better?
- What do you think leadership does not understand 
  about the quality challenges here?
- What has been tried before that you felt had real 
  promise but was not given enough time or support?
- If you were designing the QE function from scratch 
  here, what would you do differently?

---

### Product Manager / Product Owner

**Goal:** Understand quality from the product perspective — 
the customer impact, the commercial trade-offs being made, 
and the level of product ownership around quality outcomes.

**Questions:**

**On customer impact:**
- How often do quality issues surface in customer 
  feedback or support tickets?
- Are there specific areas of the product where 
  quality problems are most visible to customers?
- Has a quality issue ever had a material impact on 
  customer retention or commercial outcomes?

**On trade-offs:**
- How do you make decisions when quality work and 
  feature delivery are competing for the same sprint?
- Do you feel like you have good visibility of the 
  quality risk you are taking when you ship?
- How do you define "done" for a feature from a 
  quality perspective?

**On the relationship with QE:**
- How does QE involvement in your team work currently? 
  What is working and what is not?
- Do you feel like QE understands the product and 
  customer context well enough to prioritise effectively?
- What do you wish was different about how quality 
  works in your product area?

---

### DevOps / Platform Engineer

**Goal:** Understand the infrastructure and pipeline reality — 
environment stability, deployment confidence, and where 
the platform creates or constrains quality practice.

**Questions:**

**On pipelines and environments:**
- How stable are the test environments? How often 
  do environment issues cause test failures?
- How long does full pipeline execution take? 
  What is the biggest bottleneck?
- How easy is it to spin up a clean environment 
  for testing purposes?
- Are environments consistent across dev, test, 
  staging, and production?

**On deployment:**
- How confident is the team in deployments? 
  How often do deployments get rolled back?
- Are there quality gates in the deployment pipeline? 
  What are they, and are they effective?
- How is production monitoring and alerting set up? 
  How quickly are issues detected?

**On collaboration with QE:**
- How does QE interact with the platform function 
  currently?
- Are there things QE asks for that are genuinely 
  difficult to provide? What and why?
- What platform improvements would most benefit 
  quality practices?

---

### Customer Support / Customer Success (if accessible)

**Goal:** Understand the external quality signal — what 
customers actually experience and how that feeds back 
into the engineering organisation.

**Questions:**

- What are the most common quality-related issues 
  customers raise?
- Are there patterns — specific features, time periods, 
  types of customers — where issues cluster?
- When a quality issue is reported, what happens? 
  How does it reach engineering and how quickly?
- Do you feel like quality issues raised by customers 
  get taken seriously by the engineering team?
- Is there a feedback loop that closes — do you find 
  out when reported issues are fixed?
- What would meaningfully reduce the volume of 
  quality-related support interactions?

---

## After Every Interview

Within 24 hours of each interview, write a synthesis note covering:

**Key themes:** What were the 2-3 most important things 
this person told you?

**Surprises:** What did you not expect to hear?

**Tensions:** What did this person say that contradicts 
something another person told you?

**Leads:** What did this person mention that you want 
to explore further?

**Trust signals:** How candid was this person? 
What might they have held back?

Do not wait until all interviews are complete to start 
synthesising. Patterns emerge through the process, and 
early patterns help you ask better questions in later 
interviews.

---

## Cross-Interview Analysis

Once all interviews are complete, look for:

**Consensus areas** — things everyone agrees on, 
regardless of role. These are your most reliable findings.

**Perception gaps** — places where leadership and 
practitioners describe reality differently. These are 
often your most important findings.

**Silence patterns** — topics nobody raised unprompted. 
Sometimes this means they are fine. Sometimes it means 
they are so normalised they have stopped being visible.

**Energy concentrations** — who is frustrated enough 
to want change? Who has already been doing the right 
things quietly? These are your internal champions.

---

*Back to: [Current State Assessment](./current-state-assessment.md)*  
*Next: [Stakeholder Mapping](./stakeholder-mapping.md)*
