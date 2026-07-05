# Where AI Helps and Where It Doesn't

AI-assisted quality engineering is real, 
useful in specific contexts, and significantly 
overhyped in others. This document gives 
an honest account of where AI is currently 
delivering genuine value in QE workflows, 
where the promise exceeds the reality, 
and how to think about introducing it 
in a way that enhances human judgement 
rather than creating false confidence.

The scepticism here is not technophobia. 
It is the same scepticism that should 
be applied to any tool that is being 
sold as a transformation in itself. 
AI does not fix a broken quality culture. 
In an organisation that is already 
moving in the right direction, 
it can accelerate things considerably.

---

## The Current Honest State

The AI testing tool market is noisy. 
Purpose-built AI testing tools — 
visual AI testing, self-healing selectors, 
AI-generated test suites — are being 
marketed aggressively. Some of them 
deliver real value in narrow contexts. 
Many of them are early, limited, 
and solving a smaller problem than 
their marketing suggests.

The most significant real-world AI 
value in QE right now is not 
coming from purpose-built testing tools. 
It is coming from general-purpose 
AI coding assistants — Copilot, 
Claude Code, and similar — 
used intelligently within well-defined 
workflows and guardrails.

This is not a criticism of purpose-built 
tools. It is a calibration of where 
to invest attention and expectation.

---

## Where AI Genuinely Helps

### Test scenario generation from requirements

Feed a well-defined user story or 
acceptance criteria to an AI assistant 
and ask for test scenarios. 
The output is consistently useful — 
not because the AI understands the domain, 
but because it is very good at 
generating variations, edge cases, 
and negative paths from a given specification.

**What this changes:**  
Test planning speed. What previously 
required a QE practitioner to spend 
30-60 minutes generating scenarios 
now takes 5-10 minutes with AI 
generating a first pass and 
a practitioner reviewing and extending.

**What it does not change:**  
The judgement about which scenarios 
actually matter for this system, 
this risk profile, this context. 
That remains human work.

**How to use it well:**  
Provide rich context — 
the user story, the acceptance criteria, 
the system description, the risk areas. 
AI scenario generation that is 
given minimal context produces 
generic, low-value output. 
Given rich context, it produces 
a genuinely useful starting point.

---

### Boilerplate framework scaffolding

AI assistants are very good at generating 
boilerplate code for test frameworks — 
the structural plumbing of 
page objects, API clients, 
data factories, test fixtures.

**What this changes:**  
Framework setup time. A new framework 
that previously required a week 
of initial scaffolding can be 
standing in a day — not finished, 
but standing. This is particularly 
valuable when embedding QE in a new 
team and needing to demonstrate 
something working quickly.

**How to use it well:**  
The planned and phased approach — 
work with the AI to design the 
structure first, then generate 
section by section, with human 
review at each stage. 
Prompt-and-accept produces 
code that works initially 
and is painful to extend. 
Planned generation produces 
a foundation worth building on.

The workflow that works:
1. Describe what you need to the AI — 
   the framework structure, the patterns, 
   the language and tools
2. Review the proposed structure 
   before any code is generated
3. Generate in phases — 
   one layer at a time
4. Review each phase before proceeding
5. Human in the loop throughout — 
   especially for architectural decisions

---

### Multi-source analysis and synthesis

AI is very good at pulling information 
together from multiple sources and 
producing a structured synthesis. 
In QE, this applies to:

- Analysing test failure patterns 
  across a large suite to identify 
  root cause clusters
- Synthesising defect data to identify 
  systemic quality issues
- Reviewing documentation, code, 
  and acceptance criteria together 
  to identify gaps and inconsistencies
- Summarising incident histories 
  to surface patterns

**What this changes:**  
Analysis time. Tasks that required 
hours of manual data review can be 
completed in minutes with AI assistance.

**What it does not change:**  
The interpretation of what the analysis 
means for the specific system and context. 
That requires domain knowledge 
that AI does not have.

---

### Drafting plans, strategies, and templates

Fast generation of first drafts — 
test strategies, test plans, 
documentation templates, 
defect reports, retrospective summaries. 
AI is very good at producing 
structured drafts that a practitioner 
can review, correct, and adapt.

**The value:**  
Blank page removal. 
A first draft to react to is 
significantly faster to work with 
than starting from nothing.

**The discipline:**  
Every AI-generated draft needs 
human review and adaptation. 
AI drafts are starting points, 
not finished products. 
In QE, this is especially important 
for anything that will be used 
to inform quality decisions — 
the context and judgement that 
AI cannot provide must come 
from the practitioner.

---

### GitHub Copilot in automation development

Copilot in an IDE, used well, 
is a genuine productivity multiplier 
for automation development:

- Completing repetitive patterns 
  in test code
- Suggesting test names 
  based on what is being tested
- Generating fixture and factory code 
  from examples
- Completing assertion patterns
- Suggesting test data values

**The guardrails that matter:**  
Copilot accepts the context it is given. 
Without clear conventions and standards 
in the codebase, it will suggest code 
that is technically correct but 
inconsistent with the team's approach. 
The investment in clear coding standards 
and examples in the codebase pays off 
directly in the quality of AI suggestions.

---

## Where AI Does Not Help (Yet)

### Replacing exploratory testing

Exploratory testing requires 
domain knowledge, curiosity, 
and the ability to follow 
an unexpected thread to find 
something the specification did not anticipate. 
AI can assist with scripted scenario coverage. 
It cannot replace the human practitioner 
who, while testing a payment flow, 
notices that the error message 
reveals information it should not.

### Understanding risk in context

AI can generate test scenarios, 
but it cannot tell you which ones 
matter most for this system, 
in this regulatory context, 
with this customer base. 
Risk judgement requires domain knowledge, 
organisational context, and experience — 
none of which AI currently possesses 
in a way that is reliable for quality-critical decisions.

### Replacing the QE community

AI can answer questions about 
testing techniques. It cannot replace 
the embedded QE who knows the team, 
knows the codebase, knows the history 
of why certain decisions were made, 
and can have a nuanced conversation 
about the right approach for 
a specific problem in a specific context.

### Self-healing test automation (with caveats)

Self-healing selector tools — 
AI that updates test selectors 
when the UI changes — 
solve a real problem and work 
in limited contexts. 
They do not solve the underlying 
issue that makes selector maintenance 
painful: UI tests that are too tightly 
coupled to implementation details.

A self-healing selector tool 
applied to a poorly designed E2E suite 
produces a suite that requires 
less manual maintenance but 
still runs slowly, still fails 
for the wrong reasons, and 
still provides low confidence. 
The fundamental design problem 
is not addressed.

---

## Introducing AI in QE Teams

The introduction of AI tools 
in QE functions follows the same 
principles as any other tool adoption — 
except that the enthusiasm around AI 
creates specific risks of moving 
too fast without appropriate guardrails.

### The guardrails that matter

**Standards and context in the project:**  
AI coding assistants produce better output 
when they have rich context about 
conventions, patterns, and standards. 
Invest in clear instructions, 
example code, and documented patterns 
that AI can use as reference. 
In Copilot terms: good `.github/copilot-instructions.md` 
and example test files in the 
codebase change the quality 
of suggestions significantly.

**Human review is non-negotiable:**  
AI-generated test code must be reviewed 
with the same rigour as developer code. 
The review bar should be identical 
to a PR review — does this test 
actually test what it claims to? 
Is it well-structured? 
Is it maintainable?

**Plan before you generate:**  
The most productive AI-assisted 
automation workflow starts with 
design, not generation. 
Agree the structure, the patterns, 
the approach — then use AI 
to accelerate the implementation. 
AI that is generating into 
a well-defined structure 
produces much better output 
than AI generating from a blank slate.

**Phased delivery with checkpoints:**  
Build AI-generated frameworks 
in phases with explicit review 
points between them. 
Do not generate a complete framework 
and then review it. 
Generate a layer, review it, 
correct it, then generate the next.

---

## The Bottom Line

AI is a genuine productivity tool 
for QE practitioners who use it well. 
"Using it well" means:

- Rich context and constraints — 
  not prompting in a vacuum
- Human review of all AI output — 
  especially test logic
- Planned and phased generation — 
  not prompt-and-accept
- Using AI for speed on well-understood tasks, 
  not for judgement on complex ones

The organisations that will gain 
the most from AI in QE are those 
that already have strong quality 
practices and are using AI 
to accelerate them — not those 
hoping AI will substitute 
for the quality practices they have not built.

---

*Next: [AI Readiness for QE Teams](./ai-readiness-for-qe-teams.md)*  
*Also: [QE AI Playbook](../../qe-ai-playbook/README.md) — separate repo*
