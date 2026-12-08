# JTBD Prioritization Analysis

## Priority Matrix

| JTBD | Frequency of Evidence | Business Impact | Portal Relevance | Priority |
|---|---|---|---|---|
| Unified customer record (single source of truth) | High (5+ mentions) | High (duplicated work) | High (portal is the view) | **HIGH** |
| Reliable activity data with consistent statuses | High (4+ mentions) | High (forecasting, reporting) | High (portal enforces it) | **HIGH** |
| Callback enforcement & escalation | High (3+ mentions) | High (delayed recovery) | High (portal schedules/reminds) | **HIGH** |
| Know what was promised before calling | High (2+ mentions) | High (reduces re-contact) | High (portal displays history) | **HIGH** |
| Vulnerable customer handling with human judgment | High (2+ mentions) | High (compliance risk) | Medium (portal escalates) | **HIGH** |
| Avoid re-contact | High (1+ mention) | High (customer friction) | High (portal prevents) | **HIGH** |
| Fast context access for managers | Medium (1 mention) | Medium (time savings) | Medium (portal provides) | Medium |
| Customer self-service enablement | Medium (1 mention) | Medium (reduce workload) | High (portal enables) | Medium |
| Workflow bottlenecks (Friday pileup) | Medium (1 mention) | Medium (backlogs) | Low (process, not portal) | Medium |
| System trust & change adoption | High (5+ mentions) | High (adoption risk) | Medium (depends on delivery) | Medium |
| Shift handoff clarity | Medium (1 mention) | Medium (20% loss) | Medium (portal can assign) | Medium |
| Dispute escalation | Medium (1 mention) | Medium (compliance) | Medium (portal escalates) | Medium |

---

## Top 4 Priority JTBD

### Unified Customer Record (Single Source of Truth)

**JTBD:** **When** managing a customer account, **I want to** work with a single record of their contact history, **so that** I don't duplicate outreach or waste time checking multiple systems.

**Why it matters:**
Representatives currently work with up to 5 separate records per customer (SN-010), forcing manual checks across systems. This creates repeated contact (SN-011), wasted time checking sheets (SN-063), and reduced time for actual customer calls (SN-094).

**Evidence:**
- **SN-011** (Christopher Richards, Representative): "The collections database does not sync with the email tracker, so representatives often re-contact customers who were already promised callbacks."
- **SN-010** (Mr Philip Stone, Service Design Lead): "A single customer can have five separate records in the system from different entry points."
- **SN-063** (Mr Martyn Akhtar, Operations Analyst): "I cannot tell which customers have already been contacted this month without manually checking three different sheets."
- **SN-094** (Thomas Wright, Operations Manager): "I spend more time reading notes from other representatives than I spend actually calling customers."

**Note on Impact:** Stakeholders report "wasted time" and "repeated contact" but do not specify hours per week. This is an inference, not measured data.

---

### Reliable Activity Data with Consistent Status Definitions

**JTBD:** **When** monitoring recovery operations, **I want to** access activity data with consistent, standard status definitions, **so that** I can forecast revenue and monitor performance accurately.

**Why it matters:**
Different representatives use different status codes (SN-122), making reporting meaningless. This prevents finance from forecasting revenue (SN-070). Data quality issues also cause operational teams to stop generating reports (SN-012).

**Evidence:**
- **SN-070** (Daniel Farmer, Finance Analyst): "The finance team cannot forecast recovery revenue because they do not trust the activity data."
- **SN-085** (Jacqueline Norris, Operations Analyst): "There is no standard definition of what each status actually means across the team."
- **SN-122** (Dr Louis Sinclair, Service Design Lead): "Different representatives use different status codes, which makes reporting meaningless."
- **SN-012** (Andrea Lamb, Representative): "The data quality is so poor that we stopped running management reports altogether."

---

### Callback Enforcement & Escalation (Prevent Cases from Getting Stuck)

**JTBD:** **When** tracking promised callbacks, **I want to** ensure they are followed up by the due date, **so that** cases don't sit indefinitely unresolved.

**Why it matters:**
Promised callback dates are never enforced or recorded (SN-007), causing cases to get stuck in "pending callback" status indefinitely (SN-053). This directly delays recovery—customers wait for callbacks that never come and cases age. *(Note: "Revenue is lost" is an inference from delayed recovery, not stated directly.)*

**Evidence:**
- **SN-053** (Dr Louis Sinclair, Service Design Lead): "Cases get stuck in 'pending callback' status indefinitely because the callback date is never enforced."
- **SN-007** (Lawrence Bennett, Finance Analyst): "We have cases sitting in 'awaiting callback' status for months because the promised date was never recorded."

---

### Self-Service Resolution for Engaged Customers (Customer Job)

**JTBD:** **When** wanting to resolve my debt, **I want to** know my payment options upfront without needing to call, **so that** I can settle my account on my own terms.

**Why it matters:**
One stakeholder estimates ~40% of customers want to self-resolve their debt (SN-099), though this is unverified. Many customers don't know they can pay online and think calling is the only option (SN-017), leading to repeated calls (SN-002, SN-028). Enabling self-service could reduce representative workload and improve customer choice (hypothesis).

**Evidence:**
- **SN-099** (Tracy Field, Compliance Liaison): "The portal could work brilliantly for the 40% of customers who want to resolve this themselves."
- **SN-017** (Eleanor Clark, Service Design Lead): "Most customers do not even know they can pay online; they think they have to call."
- **SN-002** (Daniel Okoye, Finance Business Partner): "Customers call back three times because they do not remember what they were told on the first call."
- **SN-028** (Diana White, Representative): "Customers go through the contact process multiple times because we have no way to prevent re-contact."


---

## Why These Four Rank Highest

| Criterion | Evidence |
|-----------|---|
| **Multiple sources** | Job #1: 4 stakeholders (SN-011, SN-010, SN-063, SN-094). Job #2: 4 stakeholders (SN-070, SN-085, SN-122, SN-012). Job #3: 3 stakeholders (SN-118, SN-053, SN-007). Job #4: 4 stakeholders (SN-099, SN-017, SN-002, SN-028). |
| **Business impact** | Job #1: Wasted rep time on manual checks. Job #2: Blocks forecasting and performance monitoring. Job #3: Delays recovery indefinitely. Job #4: 40% of customers want to self-resolve. |
| **Dependencies** | Job #1 → Job #2 → Job #3 (data unified → reliable reporting → consistent callback tracking). Job #4 independent (customer-facing). |


---

## Scoring Methodology

**Frequency of Evidence:**
- High: 3+ independent stakeholders across roles
- Medium: 1–2 stakeholders  
- Low: Single mention

**Business Impact:**
- High: Revenue-blocking (recovery delays, wasted time, compliance risk)
- Medium: Efficiency or customer experience impact
- Low: Edge cases or minor issues

**Priority = Frequency + Business Impact**
- High + High = **TOP PRIORITY**
- High + Medium or Medium + Medium = **MEDIUM PRIORITY**
