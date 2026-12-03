# Stakeholder Quotes to JTBD Transformation Skill

## Purpose
Transform stakeholder quotes from CSV or markdown files into clear, concise Jobs To Be Done (JTBD) statements organized by role and prioritized by business impact.

## Key Concepts
- **Focus on outcomes**, not requested features
- **Separate perspectives** by role: customer, representative, manager, finance
- **Use the pattern**: "When..., I want to..., so that..."
- **Prioritize jobs** by business impact and evidence strength

## Input Sources
- **CSV files** (tab-separated) with columns: `stakeholder`, `quote or observation (evidence)`, `theme`, `business impact`, `confidence`
- **Markdown files** like `stakeholder-evidence-table.md`
- **Direct quotes** pasted individually

## JTBD Statement Format

Each JTBD statement follows this structure:

```
**When** [trigger/situation], **I want to** [desired action], **so that** [outcome/benefit]
```

**Examples from your stakeholder evidence:**

| Evidence | JTBD Statement |
|----------|---|
| **Observation:** "The collections database does not sync with the email tracker, so representatives often re-contact customers who were already promised callbacks." | **When** checking customer contact history, **I want to** see all communications and promised callbacks in one place, **so that** I avoid duplicating outreach. |
| **Observation:** "I cannot tell which customers have already been contacted this month without manually checking three different sheets." | **When** planning customer contact, **I want to** query contact history across all systems at once, **so that** I do not spend time manually checking sheets. |
| **Observation:** "The finance team cannot forecast recovery revenue because they do not trust the activity data." | **When** forecasting recovery revenue, **I want to** access reliable activity data with consistent status definitions, **so that** my forecasts reflect reality. |

## Role-Based Categorization

### Customer / Debtor
- Jobs focused on communication, payment options, negotiation
- Example: "When facing financial hardship, I want clear payment options and time to pay, so that I can resolve the debt without overwhelming hardship."

### Representative / Collections Staff
- Jobs focused on efficiency, information access, decision support
- Example: "When calling a customer, I want to know their full history and any special circumstances, so that I can make appropriate decisions quickly."

### Manager / Operations Lead
- Jobs focused on visibility, compliance, team coordination
- Example: "When managing recovery operations, I want clear performance metrics and consistent processes, so that the team performs predictably."

### Finance / Leadership
- Jobs focused on forecasting, compliance, ROI
- Example: "When planning the recovery program budget, I want accurate activity forecasts, so that we can predict recovery rates and revenue."

## Prioritization Criteria

Rank JTBD statements by:
1. **Business Impact**: Hours/revenue/customers affected
   - High: Weekly impact >8 hours, revenue leakage, majority of team
   - Medium: Weekly impact 2-8 hours, single team affected
   - Low: Occasional impact <2 hours, edge case

2. **Evidence Strength**:
   - **High confidence**: Multiple stakeholders mentioned it, trusted source
   - **Medium confidence**: One trusted stakeholder, corroborated by one other
   - **Low confidence**: Single offhand comment, speculative

3. **Job Priority Score** = Business Impact + Evidence Strength + Frequency

## Workflow

1. **Input**: Read stakeholder-evidence-table or CSV file
2. **Parse**: Extract observation, stakeholder role, theme, business impact, confidence
3. **Transform**: Convert observation into direct JTBD statement
4. **Format**: Write as "**When** [trigger], **I want to** [action], **so that** [outcome]"
5. **Categorize**: Assign to role (Customer/Rep/Manager/Finance)
6. **Score**: Calculate priority based on impact and confidence
7. **Organize**: Group by role, sort by priority score
8. **Output**: Markdown table with observations and corresponding JTBD statements

## Output Structure

```markdown
# Jobs To Be Done (JTBD)

## Representatives & Collections Staff

| Observation | JTBD Statement | Business Impact | Confidence |
|---|---|---|---|
| "The collections database does not sync with the email tracker, so representatives often re-contact customers who were already promised callbacks." | **When** checking customer contact history, **I want to** see all communications and promised callbacks in one place, **so that** I avoid duplicating outreach. | Repeated contact, wasted time | High |
| "I cannot tell which customers have already been contacted this month without manually checking three different sheets." | **When** planning customer contact, **I want to** query contact history across all systems at once, **so that** I do not spend time manually checking sheets. | 2-4 hours/week | High |

## Operations Managers

| Observation | JTBD Statement | Business Impact | Confidence |
|---|---|---|---|
| "I spend more time reading notes from other representatives than I spend actually calling customers." | **When** managing team activity, **I want to** quickly access key customer facts, **so that** I focus on customer contact instead of note-reading. | Reduced calling time | Medium |

## Finance & Compliance

| Observation | JTBD Statement | Business Impact | Confidence |
|---|---|---|---|
| "The finance team cannot forecast recovery revenue because they do not trust the activity data." | **When** forecasting recovery revenue, **I want to** access reliable activity data with consistent status definitions, **so that** my forecasts reflect reality. | Revenue forecasting accuracy | High |
```

## Tips for Quality JTBD Statements

✅ **DO:**
- Start with the trigger/situation (When...)
- Focus on the immediate action needed (I want to...)
- End with the direct benefit (so that...)
- Keep each statement concise and specific
- Translate the observation directly to a job

❌ **DON'T:**
- Over-complicate the statement
- Propose solutions or features
- Use vague or generic language
- Create multiple jobs from one observation
- Add unnecessary context or detail

## Usage

Provide this skill with:
1. File path to `stakeholder-evidence-table.md` or CSV
2. Optional: specific themes or roles to focus on
3. Optional: custom prioritization weights

Output: Structured markdown with JTBD statements organized by role and prioritized by business impact.
