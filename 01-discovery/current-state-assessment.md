# Current State Assessment

The current state assessment is the most important thing you will do 
in the first 30 to 60 days. Not the most visible. Not the most 
impressive. The most important.

Everything that follows — the roadmap, the operating model, the 
technical decisions, the stakeholder relationships — is only as good 
as your understanding of the organisation you are actually in, not 
the one you assumed you were joining.

This document describes how to run that assessment rigorously, 
honestly, and in a way that builds trust with the people whose 
cooperation you will need later.

---

## The Principles of Good Discovery

### 1. Listen more than you present

You will have hypotheses. You will have experience from previous 
organisations that makes certain patterns feel familiar. Hold those 
loosely. What looks like a testing pyramid problem is sometimes an 
architecture problem. What looks like a culture problem is sometimes 
a tooling problem. What looks like a tooling problem is almost always 
a people and process problem.

The only way to know which is which is to listen before you diagnose.

### 2. Make it safe to tell you the truth

People in engineering organisations have learned — often painfully — 
that telling leadership about problems creates work and sometimes 
creates blame. Your job in the discovery phase is to be the person 
it is safe to be honest with.

This means: no consequences for what people share. No naming of 
individuals in reports. Active curiosity, not judgement. 
And following up when someone tells you something difficult by 
thanking them for it, not by immediately trying to fix it.

### 3. Look for what is working, not just what is broken

Every organisation has practices that work, individuals who are 
doing the right things quietly, and pockets of good engineering 
culture that never got visibility. Finding these is as important 
as finding the problems — because transformation is built on 
what already exists, not built from scratch.

### 4. Separate symptoms from causes

A slow test suite is a symptom. Brittle tests are a symptom. 
High defect escape rate is a symptom. The causes are almost always 
upstream: architectural decisions, ownership gaps, incentive 
misalignment, or accumulated technical debt that nobody had time 
to address.

Treating symptoms without understanding causes produces 
improvements that do not last.

---

## What You Are Assessing

The current state assessment covers six dimensions. These are not 
independent — they interact, and the interactions are often where 
the most important insights live.

### Dimension 1: Quality Engineering Practice

The current state of testing and quality practices across the 
engineering organisation.

**What to look at:**
- Where does testing happen in the development lifecycle?
- Who is responsible for testing at each stage?
- What layers of testing exist — unit, integration, contract, 
  end-to-end, performance, security?
- What is the ratio between layers? (A pyramid or an ice cream cone?)
- How is test debt managed — or is it?
- What is the current state of the automation estate?
- How much of the regression suite is manual vs automated?
- How long does a full regression cycle take?
- What is the failure rate of automated tests in CI?
- Are there environments for testing, and are they stable?

**Red flags:**
- Automated suites with >20% flakiness rates being run anyway
- Manual regression cycles measured in days or weeks
- No unit test coverage or unit tests owned entirely by QE
- Testing happening only at the end of a sprint or release cycle
- No testing at the API or integration layer — only UI

**Green flags:**
- Developers writing and owning unit and integration tests
- QE involved in story refinement and design conversations
- Automated regression running in minutes, not hours
- Contract testing or consumer-driven testing in place
- Performance testing integrated into pipelines, not run ad-hoc

---

### Dimension 2: Engineering Culture and Ownership

How the engineering organisation collectively thinks about quality.

**What to look at:**
- Do developers consider testability when writing code?
- Who raises quality concerns in sprint planning — QE only, 
  or engineers and product too?
- How does the team respond to production incidents?
- Is there a blameless culture or a blame culture?
- Do engineering managers treat quality metrics as their concern?
- How is technical debt discussed and prioritised?
- What happens to quality work when deadlines tighten?

**The question that tells you most:**
Ask an engineer: *"If a bug reaches production, whose 
responsibility is that?"*

The answer reveals more about quality ownership than any metric.

---

### Dimension 3: CI/CD and Pipeline Maturity

The infrastructure that enables — or constrains — quality practices.

**What to look at:**
- Is there a CI pipeline? Does it run on every commit?
- What quality gates exist in the pipeline?
- How long does the pipeline take end-to-end?
- How often does the pipeline fail for reasons unrelated to 
  code quality? (Flaky infrastructure, environment issues)
- Is deployment automated or manual?
- Are there separate environments for dev, test, staging, production?
- How are environment differences managed?
- Is infrastructure-as-code in use?
- How are secrets and configuration managed across environments?

**The pipeline health question:**
A pipeline that developers do not trust is worse than no pipeline 
at all — it creates alert fatigue and normalises ignoring failures. 
Assess not just whether a pipeline exists but whether the team 
believes in it.

---

### Dimension 4: Test Data and Environment Management

Often the most underestimated constraint on quality practice.

**What to look at:**
- How is test data created, managed, and maintained?
- Are there data dependencies between tests?
- Can tests run in isolation or do they depend on execution order?
- How are test environments provisioned — manually or automated?
- How long does it take to spin up a clean test environment?
- Are environments shared between teams? What are the 
  consequences of that?
- Is production data ever used in test environments?
- How are data privacy requirements handled in test data?

**Why this matters more than most transformations acknowledge:**
In regulated industries — financial services, healthcare — test data 
management is often the primary constraint on automation scale. 
You can have a perfect framework and no ability to run it reliably 
because the data underneath it is unstable, shared, or 
privacy-constrained.

---

### Dimension 5: Metrics and Visibility

What the organisation currently measures and what that is 
actually telling them.

**What to look at:**
- What quality metrics are currently reported?
- Who reports them, to whom, and how often?
- Are metrics used to make decisions or to report status?
- Is there visibility of defect escape rates?
- Are production incidents tracked in a way that connects 
  to quality practices?
- What does the organisation consider a quality success?
- Are DORA metrics in use or understood?

**The visibility gap:**
Most organisations know how many tests they have and roughly 
what their pass rate is. Very few know their defect escape rate, 
their mean time to detect, or how their deployment frequency 
has changed over time. The gap between what is measured and 
what matters is almost always significant.

---

### Dimension 6: Team Structure and Skills

The human system behind the quality practices.

**What to look at:**
- How is QE structured — centralised, embedded, or hybrid?
- What is the ratio of QE to developer across teams?
- What is the skills profile of the QE function?
  (Manual testers, automation engineers, SDETs, performance 
  specialists, security testers)
- Where are the skill gaps most acute?
- Are QE engineers involved in technical architecture decisions?
- Is there a career path for QE practitioners?
- What is attrition like in the QE function?
- How is QE knowledge shared across teams?

---

## How to Run the Assessment

### Week 1-2: Stakeholder Interviews

Before looking at systems, look at people. The interview guide 
in this section covers questions by role — but the meta-principle 
is the same for all of them: you are not auditing, you are 
understanding.

Run interviews with:
- Your executive sponsor
- VP/Director of Engineering (if not your sponsor)
- Engineering managers across key product areas
- Senior developers — the ones others listen to
- QE practitioners at all levels
- Product managers and owners
- DevOps/platform engineers
- If accessible: someone from customer support or success 
  who sees the quality impact externally

Allow 45-60 minutes per interview. Take notes but do not 
record without explicit permission. Synthesise after each 
conversation while it is fresh.

See: [Discovery Interview Guide](./discovery-interview-guide.md)

### Week 2-3: System and Artefact Review

After interviews, go looking for evidence. Opinions are data. 
So is reality — and sometimes they differ.

**Review:**
- The current test suite — size, structure, language, 
  framework, last meaningful update
- CI pipeline configuration and recent run history
- Defect tracking data — volume, age, source, escape rate
- Production incident history — frequency, severity, 
  root cause patterns
- Existing documentation — test strategies, test plans, 
  quality standards (note: their existence and their actual 
  use in practice are often different things)
- Code coverage reports if they exist
- Sprint and release metrics — velocity, rollback frequency, 
  deployment frequency

### Week 3-4: Synthesis and Pattern Identification

This is where individual data points become insight.

**Questions to answer in synthesis:**
- What is the single biggest constraint on quality right now?
- Where is the gap between leadership's perception of quality 
  and the practitioner experience?
- What is working and must be protected in any transformation?
- What is the lowest-effort, highest-impact change available?
- What are the systemic issues that will recur until something 
  structural changes?
- Where is the energy for change — who wants this and is 
  willing to do something about it?

### Week 4+: Current State Report

Produce a current state report that is honest, specific, and 
actionable. Not a presentation that makes things look manageable. 
A document that says what is true.

See: [Current State Report Template](./templates/current-state-report-template.md)

---

## What to Do With What You Find

The current state assessment produces three things:

**1. A shared picture of reality**
The most valuable outcome is not the document. It is the 
conversations the document enables. When you share the findings 
with stakeholders, you are creating — often for the first time — 
a shared, named understanding of what the quality situation 
actually is. That shared picture is the foundation every 
subsequent decision rests on.

**2. A prioritised list of problems**
Not everything you find needs to be fixed. Some things are 
not problems — they are reasonable adaptations. Some things 
are problems but not the right ones to start with. The 
prioritisation framework is:

- **Highest priority:** Things that are actively damaging 
  confidence, slowing delivery, or creating risk
- **Second priority:** Things with high leverage — fixing 
  them unblocks multiple other improvements
- **Third priority:** Things that matter but require 
  structural change before they can be addressed
- **Out of scope for now:** Everything else — document it, 
  revisit it in Phase 3

**3. The foundation for your roadmap**
The roadmap that comes out of discovery is qualitatively 
different from one produced on day one. It reflects the 
organisation's actual constraints, its genuine appetite for 
change, and the specific quick wins that will build the 
credibility needed for deeper transformation.

---

## The Most Common Discovery Mistakes

**Going too fast**
Thirty days feels like a long time when you have energy and 
ideas. It is not long enough to understand a complex 
organisation. Resist the pressure to produce conclusions 
before you have the full picture.

**Sharing findings too early with the wrong people**
What someone tells you in an interview is not necessarily 
something they want shared. Build trust with the findings 
before you circulate them. Share with your sponsor first. 
Let the report land carefully.

**Producing a problem list without acknowledging strengths**
A current state report that is exclusively critical will 
put the organisation on the defensive and make the people 
whose cooperation you need feel attacked. Every organisation 
has things worth keeping. Name them explicitly.

**Letting the assessment become a permanent state**
Discovery has an end date. At some point you move from 
understanding to acting. The risk of extended discovery 
is that you become the person who is always assessing 
and never doing — which creates its own credibility problem.

---

*Next: [Discovery Interview Guide](./discovery-interview-guide.md)*  
*Templates: [Current State Report Template](./templates/current-state-report-template.md)*  
*Also: [Stakeholder Mapping](./stakeholder-mapping.md)*
