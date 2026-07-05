# AI Readiness for QE Teams

Introducing AI tooling into a QE function 
that is not ready for it produces one of 
two outcomes: tools that are adopted 
enthusiastically and used poorly, 
or tools that are adopted and quietly abandoned. 
Neither advances the transformation.

This document describes what readiness 
for AI-augmented QE looks like — 
the foundations that need to be in place 
before AI tools genuinely accelerate 
rather than confuse.

---

## The Readiness Prerequisites

### 1. Clear quality practices already exist

AI tools work best as accelerators 
of existing good practice, 
not as substitutes for practice 
that does not yet exist.

A QE team that does not have 
a defined approach to test design 
will not get a defined approach 
from AI suggestions. 
A team that does not have 
coding standards for test code 
will not get consistent code 
from AI generation.

**The readiness check:**  
Can the team describe how they 
approach test design for a new feature, 
without looking at a document? 
If not, establish the approach first.

---

### 2. Engineering standards are documented

AI coding assistants rely on context. 
The context they use is:
- What is already in the codebase 
  (existing code as examples)
- What instructions have been provided 
  (system prompts, project instructions)
- What the developer provides 
  in their prompt

Teams that have documented their 
engineering standards — naming conventions, 
patterns, framework structure, 
coding principles — can provide 
AI with rich, accurate context 
and get consistent, standards-aligned output.

Teams that have undocumented, 
inconsistent standards will get 
AI output that varies in style 
and approach because the AI 
is inferring from inconsistent examples.

**The readiness check:**  
Does a new team member have access 
to documented standards they can follow 
without asking? If not, 
document before introducing AI tools.

---

### 3. The team understands what AI can and cannot do

AI literacy within the QE team — 
not deep technical knowledge of 
how models work, but practical 
understanding of capabilities and limitations — 
is a prerequisite for productive use.

The specific understandings that matter:

- **AI does not understand your system.** 
  It generates plausible output 
  based on the context it is given. 
  It has no knowledge of your 
  architectural decisions, 
  your risk profile, or 
  your domain constraints.

- **AI-generated output must be reviewed.** 
  Not skimmed — reviewed. 
  Test code that looks correct 
  may not test what it claims to test. 
  A generated test that asserts 
  the wrong thing is worse than 
  no test at all — it gives false confidence.

- **Prompt quality determines output quality.** 
  Generic prompts produce generic output. 
  Rich, specific prompts with context 
  produce useful, specific output. 
  Learning to prompt well is 
  a skill that takes investment.

- **AI works within the constraints you set.** 
  Without constraints, it makes choices 
  you may not agree with. 
  With clear constraints — 
  "use RestAssured, follow our builder pattern 
  for test data, structure tests 
  using the Arrange-Act-Assert pattern" — 
  it works within your standards.

---

### 4. A human-in-the-loop workflow is defined

Before any AI tool is adopted, 
define the workflow in which it operates — 
specifically, where the human review 
checkpoints are.

The workflow that works:

```
1. DEFINE — Human defines the task,
   provides context, sets constraints

2. GENERATE — AI produces first output

3. REVIEW — Human reviews critically,
   not just reads

4. REFINE — Human corrects, adjusts,
   requests changes

5. VALIDATE — Human validates the final
   output meets the actual requirement

6. INTEGRATE — Output is integrated
   with the same review rigour as
   human-produced code
```

AI tools that are used without 
this structure — where generation 
goes directly to integration — 
produce code that deteriorates 
in quality over time and becomes 
progressively harder to maintain.

---

## The AI Introduction Roadmap

### Phase 1: Individual experimentation (Week 1-4)

Give team members access to AI tools 
and structured time to experiment — 
not on production code, but on 
real scenarios in a safe context.

Set specific experiments:
- Generate test scenarios for a 
  user story you know well. 
  Evaluate the quality. 
  What did it get right? 
  What did it miss?
- Generate boilerplate for 
  a page object or API client. 
  Review against your standards. 
  What does it do well?
- Use Copilot to complete 
  test data factory code. 
  How close is the suggestion 
  to what you would have written?

Capture learnings from each experiment. 
These become the team's practical 
understanding of where the tools add value.

### Phase 2: Workflow integration (Month 2-3)

Based on Phase 1 learnings, 
integrate AI into specific workflows 
where value was demonstrated.

Start with the highest-value, 
lowest-risk integration point — 
typically scenario generation 
in test planning or boilerplate 
generation in framework work.

Define the workflow explicitly: 
when AI is used, how the output 
is reviewed, what the acceptance 
criteria for AI-generated content are.

### Phase 3: Standards and guidelines (Month 3-4)

Produce the team's practical guide 
to AI-assisted QE — what tools, 
for what tasks, with what guardrails.

This is not a lengthy document. 
It is a concise reference that answers:
- Which tools are approved for use?
- For which tasks is AI assistance recommended?
- What context should always be provided?
- What review process applies to AI output?
- What are the anti-patterns — 
  how should AI not be used?

### Phase 4: Broader enablement (Month 4+)

Share the team's practical learnings 
with the broader engineering organisation — 
through the Community of Practice, 
through pairing, through documentation.

QE's experience with AI tooling 
positions them as internal experts 
on responsible AI-assisted development. 
This is a genuine capability 
the QE function can offer 
that extends beyond testing.

---

## Project-Level AI Configuration

The most impactful single investment 
for improving AI output quality 
in a codebase is good project-level 
configuration.

For GitHub Copilot:

```markdown
# .github/copilot-instructions.md

## Project Context
[Brief description of the system being built]

## Technology Stack
[Languages, frameworks, key libraries]

## Testing Standards
- Framework: [e.g. RestAssured for API, Playwright for UI]
- Language: [e.g. Java 17]
- Test structure: Arrange-Act-Assert
- Naming convention: should_[expected]_when_[condition]
- Test data: use factory classes, never hardcode test data
- Assertions: use AssertJ for fluent assertions

## Code Standards
[Key conventions the team follows]

## What to Avoid
[Anti-patterns specific to this codebase]
```

Well-configured project instructions 
change the quality of AI suggestions 
significantly — the AI generates 
code that fits the team's patterns 
rather than generic patterns.

---

*Back to: [Where AI Helps and Where It Doesn't](./where-ai-helps-where-it-doesnt.md)*  
*Related: QE AI Playbook (separate repo)*
