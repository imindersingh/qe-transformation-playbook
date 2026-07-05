# Team Topologies for Quality Engineering

How you structure QE is a strategic decision, not an 
organisational chart exercise. The structure you choose 
determines who owns quality, how knowledge flows, where 
bottlenecks form, and whether quality practices are 
genuinely embedded or permanently dependent on a 
specialist function to maintain them.

This document describes the three common structural 
models for QE, their trade-offs, and makes the case 
for the hybrid approach that this playbook advocates — 
drawing on Team Topologies thinking to explain why 
certain structures work and others consistently fail.

---

## The Three Models

### Model 1: Centralised QE

All QE practitioners sit in a single function. 
Teams request QE resource for testing activities. 
QE operates as a service provided to engineering.

```
┌─────────────────────────────────────────────────┐
│              CENTRAL QE TEAM                    │
│  QE1  QE2  QE3  QE4  QE5  QE6  QE7  QE8       │
└────────────┬──────────────────┬─────────────────┘
             │                  │
    ┌────────▼────────┐ ┌───────▼─────────┐
    │   Product Team A │ │  Product Team B  │
    │   (no QE)       │ │  (no QE)         │
    └─────────────────┘ └──────────────────┘
```

**Where it appears to work:**
In the early stages of building a QE function, 
when headcount is limited and consistency of 
practice is the priority. In compliance-heavy 
environments where independent verification 
is a regulatory requirement.

**Where it breaks down:**

QE becomes a bottleneck. Teams cannot progress 
work until QE resource is available. QE becomes 
reactive — testing what teams hand over rather 
than shaping what teams build. The organisational 
message is clear, even if unintentional: 
quality is something that happens to your code 
after you write it, not something you build in.

In Team Topologies language, centralised QE is 
a complicated-subsystem team being used as a 
service team. The cognitive load on QE is too 
high — they have to context-switch between 
multiple product domains — and the coupling 
between QE and delivery teams creates exactly 
the coordination overhead that slows things down.

**The fundamental problem:**
Centralised QE cannot scale with the engineering 
organisation without becoming a permanent 
bottleneck. Every new team or product area 
is another queue on the same resource.

---

### Model 2: Fully Embedded QE

QE practitioners sit entirely within product 
or delivery teams. There is no central QE 
function, no shared standards body, 
no cross-cutting quality capability.

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Product Team A │  │  Product Team B │  │  Product Team C │
│  Dev Dev Dev QE │  │  Dev Dev Dev QE │  │  Dev Dev Dev QE │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         (no connection between QE practitioners)
```

**Where it appears to work:**
In small organisations where informal communication 
keeps practices aligned. In highly autonomous team 
structures where standardisation is genuinely 
not needed. When the QE practitioners are 
strong enough to thrive without a community.

**Where it breaks down:**

QE practitioners become isolated. They lose 
connection to a professional peer group. 
Quality practices fragment across teams — 
each team develops its own approach with no 
cross-pollination. Shared tooling and 
infrastructure never gets built because 
nobody owns it. Individual QE engineers 
who leave take their knowledge with them 
and it is not recovered.

In larger organisations, fully embedded QE 
without a central function produces 
a proliferation of similar but incompatible 
approaches, duplicated effort, and QE 
practitioners who feel professionally 
alone in their teams.

**The fundamental problem:**
Without connective tissue between embedded 
practitioners, quality practices fragment 
rather than improve. The organisation 
gets N different approaches to quality 
rather than one that learns and evolves.

---

### Model 3: The Hybrid Model

This is the model this playbook advocates. 
It combines embedded presence with a central 
capability — getting the benefits of both 
without the primary failure modes of either.

```
┌───────────────────────────────────────────────────────────────┐
│              QUALITY ENGINEERING COMMUNITY                    │
│         (Standards · Tooling · Capability · Initiatives)     │
└───────┬───────────────────┬───────────────────┬──────────────┘
        │                   │                   │
        ▼                   ▼                   ▼
┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│ Product Team A│  │ Product Team B│  │ Product Team C│
│               │  │               │  │               │
│ Dev Dev Dev   │  │ Dev Dev Dev   │  │ Dev Dev Dev   │
│     QE  ◄─────┼──┼──── QE ───── ┼──┼─────► QE     │
└───────────────┘  └───────────────┘  └───────────────┘
       Embedded QEs connected through the community,
       owned by their teams, enabled by the centre
```

**How it works:**

Embedded QE practitioners sit within product 
and engineering teams. They understand their 
team's domain deeply. They contribute to 
design and architecture. They own the quality 
of what their team ships.

The central Quality Engineering Community — 
not a governance body, not a reporting line, 
but an enabling function — provides:

- **Shared standards** that embedded QEs 
  contribute to and adopt
- **Shared tooling** that nobody has to 
  build three times
- **A learning community** where practices 
  discovered in one team spread to others
- **Cross-cutting initiatives** that no 
  individual team has the scope or mandate 
  to drive alone
- **Professional development** for QE 
  practitioners who would otherwise be 
  isolated within their teams

**Why this works:**

Embedded QEs are close enough to the work 
to shape it. The community is connected 
enough to the whole to create consistency 
and compound learning.

In Team Topologies terms, the central 
community functions as an enabling team — 
its job is to increase the capability 
of embedded QEs and their teams, 
not to do the work for them. 
This is a fundamentally different 
relationship with the organisation than 
a centralised QE function that acts 
as a service team.

---

## Implementing the Hybrid Model

### Starting configuration

You rarely get to design the hybrid model 
from scratch. More often, you are transitioning 
from centralised QE toward embedded practice 
while standing up the community structure.

The transition typically runs in three stages:

**Stage 1: Establish the community before 
embedding everyone**

Before moving QE practitioners into teams, 
create the connective tissue: a Community of 
Practice with a regular cadence, shared tooling 
foundations, and a documented set of principles 
that will travel with embedded QEs into their teams.

Moving people without this means they fragment 
immediately. The community needs to exist 
before it needs to hold people together.

**Stage 2: Pilot embedding in the highest-readiness teams**

Embed QE in 1-2 teams first. The teams with the 
most engaged engineering managers and the most 
appetite for quality improvement. Document what 
the embedded role actually looks like in practice — 
the activities, the interactions, the contributions 
to architecture and design.

This pilot produces the model that subsequent 
embeddings follow. Without it, each embedding 
is reinvented from scratch.

**Stage 3: Scale embedding while maturing the community**

As more QE practitioners embed, the community 
becomes more important — it is the only thing 
preventing fragmentation. The community's role 
evolves: from providing standards (telling 
embedded QEs what to do) to enabling capability 
(helping embedded QEs solve their teams' 
specific quality problems).

---

## The Community of Practice — Design Principles

The community is only as valuable as what 
it produces for the people in it. 
A community that becomes a reporting 
mechanism or a coordination overhead 
will be deprioritised and eventually 
abandoned.

**Design for learning, not governance**

The community should be where people 
bring real problems and leave with 
better ideas. It should not be where 
people report status or receive directives.

If the agenda for a community session is 
primarily updates from embedded QEs 
to a central function, the model has drifted 
toward centralisation. Reset.

**Make it genuinely cross-functional over time**

The QE Community starts as a QE forum. 
As maturity grows, it should attract 
developers, engineering managers, and 
product people who care about quality. 
When non-QE people choose to attend 
the community because they find it 
useful, the model is working.

**Rotate leadership**

If the community is always run by the 
Head of QE, it will be treated as a 
QE management meeting. Rotating 
ownership of sessions, agenda, and 
initiatives to practitioners creates 
genuine community rather than 
a managed programme.

**Connect to external practice**

Bring external perspectives in — 
conference talks, articles, tools, 
approaches from outside the organisation. 
A community that only looks inward 
will stop learning.

---

## Common Transition Challenges

### "My embedded QE is being used as a manual tester"

This happens when the engineering team does 
not understand the embedded QE role — or 
when the QE practitioner defaults to 
what they are comfortable with.

The fix is two-part: clarity of role 
(the embedded QE's remit is defined 
and agreed with the engineering manager 
before embedding begins) and ongoing 
support from the community to help 
the embedded QE navigate team dynamics.

### "The community is hard to prioritise 
alongside delivery commitments"

Community time will always compete with 
delivery time unless it is protected. 
This requires explicit agreement with 
engineering managers that QE community 
time is part of the role, not optional 
overhead.

If the community cadence is not protected, 
something will always be more urgent. 
That is not a prioritisation failure — 
it is a structural gap.

### "We do not have enough QE headcount 
to embed in every team"

This is common and honest. The hybrid 
model does not require 1:1 QE:team 
coverage to begin. An embedded QE 
shared across two related teams is 
often more effective than spreading 
one QE across five unrelated teams.

The community model is particularly 
valuable in low-headcount situations 
because it extends QE's reach through 
capability building in developer teams — 
reducing the dependency on QE presence 
for routine quality work.

### "Embedded QEs feel like they belong 
to neither team nor the QE function"

Identity split is a real challenge 
for embedded practitioners. They are 
expected to be a full member of their 
delivery team while also maintaining 
connection and accountability to 
the QE community.

Managing this requires: clarity on 
reporting lines (typically to QE 
leadership, with a strong working 
relationship with the engineering manager), 
regular 1:1 between embedded QE and 
QE lead, and community sessions that 
feel genuinely valuable — not an 
obligation on top of delivery work.

---

## Team Topologies Reference

For readers familiar with Team Topologies 
(Skelton and Pais), the hybrid model maps 
as follows:

| Component | Team Topology Type |
|---|---|
| Embedded QE in product team | Part of stream-aligned team |
| Quality Engineering Community | Enabling team |
| Shared tooling/frameworks | Platform capability (often owned by CoP) |
| Central QE (where it still exists) | Complicated subsystem team (transitioning) |

The key shift the hybrid model makes is 
moving QE from a **complicated subsystem team** 
(testing as specialist service) 
to an **enabling team** model (building 
quality capability in stream-aligned teams) 
while maintaining **stream-aligned** presence 
through embedding.

This reduces cognitive load on QE 
(no longer context-switching between 
all teams), reduces coordination overhead 
(embedded QE does not need to be 
requested), and changes the fundamental 
dynamic from QE as service to QE 
as capability builder.

---

*Next: [Roles and Responsibilities](./roles-and-responsibilities.md)*  
*Also: [Quality Ownership Model](./quality-ownership-model.md)*
