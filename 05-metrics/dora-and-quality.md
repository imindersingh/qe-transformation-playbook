# DORA Metrics and Quality Engineering

The DORA (DevOps Research and Assessment) metrics 
are the most well-evidenced set of engineering 
performance indicators available. They emerged 
from research into what distinguishes high-performing 
engineering organisations from low-performing ones — 
and quality practice is central to the difference.

Understanding DORA is important for QE transformation 
leaders for a specific reason: it provides a 
business-level framework for quality that goes 
beyond test metrics. DORA metrics appear in 
CTO and VP Engineering conversations. 
Using them fluently connects QE investment 
to outcomes those stakeholders already care about.

---

## The Four DORA Metrics

### 1. Deployment Frequency

How often the organisation deploys to production.

**Elite:** Multiple times per day  
**High:** Between once per day and once per week  
**Medium:** Between once per week and once per month  
**Low:** Between once per month and once every six months

**The QE connection:**  
High deployment frequency with high quality 
requires automated, reliable quality gates. 
Manual testing as the primary quality mechanism 
physically cannot support frequent deployments. 
Organisations that want to increase deployment 
frequency must improve their automated quality 
practice — this is the business case for automation 
investment stated in DORA terms.

---

### 2. Lead Time for Changes

The time from code committed to code 
successfully running in production.

**Elite:** Less than one hour  
**High:** Between one day and one week  
**Medium:** Between one week and one month  
**Low:** Between one month and six months

**The QE connection:**  
Long lead times are often attributed 
to slow pipelines, long manual testing cycles, 
and complex sign-off processes. 
Each of these is a quality engineering problem. 
Reducing lead time for changes requires 
faster, more reliable automated testing 
and leaner release validation practices.

---

### 3. Change Failure Rate

The proportion of deployments that cause 
a failure in production.

**Elite:** 0-15% change failure rate  
**High:** 16-30%  
**Medium/Low:** 16-30% (same range in 2023 report)

**The QE connection:**  
This is the most direct DORA connection 
to quality engineering outcomes. 
A high change failure rate means 
the quality practices in the pipeline 
are not catching failures that are 
reaching production. Improving change 
failure rate is core QE work — 
better test coverage at the right layers, 
better contract testing between services, 
better pre-production environment fidelity.

---

### 4. Failed Deployment Recovery Time (MTTR)

How long it takes to restore service 
after a production incident.

**Elite:** Less than one hour  
**High:** Less than one day  
**Medium:** Between one day and one week  
**Low:** Between one week and one month

**The QE connection:**  
Recovery time is influenced by 
how quickly issues are detected 
(observability and monitoring), 
how quickly root cause is identified 
(diagnostic capability), and 
how quickly a fix can be validated 
and deployed (pipeline efficiency). 
All three are quality engineering concerns.

---

## What the Research Shows

The consistent finding from DORA research 
is counterintuitive to organisations 
that treat quality and speed as trade-offs:

**Elite performers deploy more frequently 
AND have lower change failure rates.**

This is not a coincidence. The practices 
that enable high deployment frequency — 
automated testing, reliable pipelines, 
shift-left quality practices, continuous 
integration — are the same practices 
that produce better quality outcomes.

The organisations that move slowly 
in the name of quality are, 
on the evidence, achieving neither speed nor quality. 
They are accepting delivery drag 
without receiving quality benefit — 
because their quality practices 
are manual, late-cycle, and insufficiently automated.

This is the business case for QE transformation 
stated in the language of engineering performance research.

---

## Using DORA in Transformation Conversations

### With executive sponsors

*"The research on high-performing engineering 
organisations shows that the practices 
associated with frequent, reliable deployment 
are the same ones we are building through 
this transformation. Elite performers have 
significantly lower change failure rates 
and recover from incidents faster than 
low performers — not despite moving quickly, 
but because of how they move."*

### With engineering managers sceptical 
of quality investment

*"DORA data shows that investing in 
automated testing and shift-left practices 
is associated with higher deployment frequency, 
not lower. The trade-off between quality 
and speed is not supported by the evidence 
from organisations that have actually made this investment."*

### With leadership reviewing transformation ROI

Track your organisation's DORA metrics 
before and after transformation phases. 
Movement on change failure rate and 
lead time for changes is observable, 
attributable to specific practice improvements, 
and speaks in the language of delivery 
performance rather than test metrics.

---

## Limitations and Honest Caveats

DORA metrics are powerful and sometimes 
oversimplified. A few honest caveats:

**Gaming is possible:**  
An organisation can improve its deployment 
frequency by deploying small, low-risk changes 
frequently while batching large, complex changes. 
The number goes up; the quality of the signal 
is uncertain.

**Context matters:**  
A financial services organisation with 
regulatory release constraints will have 
different baseline DORA numbers than 
a SaaS startup. The direction of travel 
matters more than the absolute position.

**Correlation, not causation:**  
DORA identifies what high performers do. 
Adopting those practices does not 
guarantee high performance — 
it creates the conditions for it.

Use DORA as a compass, not a scoreboard.

---

*Back to: [Measuring Quality Not Activity](./measuring-quality-not-activity.md)*  
*Templates: [Quality Metrics Framework](./templates/quality-metrics-framework.md)*
