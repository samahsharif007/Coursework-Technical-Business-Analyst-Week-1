## Phase 1 – Scope Definition

Phase 1 delivers a minimum viable customer-facing and agent-facing debt recovery portal.

The customer-facing portal will allow customers to securely access their account information, view their outstanding balance, submit a promise to pay or make a one-off online payment, and receive confirmation of the outcome.

The agent-facing portal will allow collections representatives and managers to access unified customer records, use standardised account statuses and mandatory fields, manage callbacks and review basic management reporting.

Where a customer abandons a portal journey part-way, or a representative cannot reach a customer, Phase 1 records a follow-up with a due date and owner using the existing callback process (US-14). Phase 1 prioritises the essential customer self-service and internal operational capabilities needed to improve debt resolution and recovery processes. Advanced customer features, recurring payment arrangements and complex analytics will be considered for later releases.


# ADKAR assessment

Phase 1 introduces changes for customers, collections representatives, Finance and Compliance staff, and team leaders. Customers will need to understand how to access and use the new self-service portal, while employees will need to adapt to the updated internal portal and processes.

| ADKAR element | Collections representatives | Customers / borrowers | Finance and Compliance staff | Team leaders / supervisors |
|---|---|---|---|---|
| Awareness | Medium – need to understand why account records, callback processes and customer interactions are changing. | High – need to understand that they can access account information, make promises to pay and submit payments online. | Medium – need to understand how customer payments, promises and standardised data affect financial reporting and compliance. | Medium – need to understand both portals, the updated processes and management reporting. |
| Desire | Medium – may welcome less manual administration but worry about additional responsibilities or monitoring. | Medium – may value the convenience of resolving their debt online but some may prefer speaking to a representative or have concerns about using online services. | Medium – likely to support better data and payment visibility but may be concerned about payment security, accuracy and compliance. | Medium – may welcome improved visibility and reduced manual work but worry about implementation and adoption. |
| Knowledge | Medium – need training on the internal portal, unified customer records, standard statuses, callback management and handling online promises and payments. | Low – need clear instructions on accessing the portal, viewing account information, making promises to pay and submitting payments. | Medium – need guidance on payment reconciliation, reporting, data definitions, controls and compliance requirements. | Medium – need training on management dashboards, callback performance, customer portal activity and payment reporting. |
| Ability | Medium – incomplete information or complicated processes could encourage staff to bypass the portal or rely on existing workarounds. | Low – customers need an accessible, secure and straightforward portal, with support available if they struggle to use it. | Medium – need reliable payment data, appropriate access and reporting tools to monitor transactions and controls. | Medium – need time, access and clear responsibilities to monitor adoption and operational performance. |
| Reinforcement | High risk – without ongoing support, representatives may return to spreadsheets and old working practices. | Medium – customers need confidence that payments and promises are recorded correctly and that online account information remains reliable. | Medium – regular reconciliation, data-quality checks and compliance reviews will help maintain improvements. | High risk – management must continue reviewing results, supporting adoption and addressing issues. |

## Change Risks and Mitigations

- **Data quality issues prevent portal launch.** Legacy data may contain errors, duplicates or missing fields. Mitigate: conduct data audit before pilot and agree a "ready" threshold (e.g. 95% completeness) with Finance and Compliance before go-live.

- **Representatives revert to old working practices.** Staff may continue using spreadsheets without active management. Mitigate: assign manager accountability, monitor portal usage weekly during pilot and schedule regular reinforcement conversations beyond one-off training.

- **Customer adoption is low.** Customers may distrust online payments or lack digital confidence. Mitigate: provide clear guidance and support materials, publish security confirmation, offer phone/email support and pilot with engaged segments first.

- **Payment reconciliation breaks down.** Online payments may not sync correctly with customer records, creating duplicate or missing transactions. Mitigate: test thoroughly before launch, define daily reconciliation checks with assigned ownership and ensure Finance has real-time access to reports.

- **Compliance approval delays implementation.** Finance, Compliance or Legal may object to data handling or security measures. Mitigate: engage them early in the prototype phase, present detailed safeguards and get sign-off on key design decisions during planning, not during delivery.

# Phase 1 scope

# In scope – customer-facing and agent-facing portals

Phase 1 will provide two connected portal experiences:

Customer-facing portal: allows customers to access their account information and take action to resolve their debt without always needing to contact a representative.

Agent-facing portal: allows collections representatives and managers to manage customer accounts, contact history, callbacks, account statuses and operational reporting.

| Priority JTBD | Phase 1 capability | Scope decision |
|---|---|---|
| 1. Unified Customer Record | Agent-facing portal with a unified customer view showing contact history, previous actions and available account information. | Include |
| 2. Reliable Activity Data | Standard account statuses, mandatory fields and consistent data definitions within the agent-facing portal. | Include – highest priority |
| 3. Callback Enforcement & Escalation | Record callback dates, assign ownership, send reminders and flag overdue callbacks. | Include |
| 4. Self-Service Resolution for Engaged Customers | Customer-facing portal allowing customers to access account information, view available payment options, make a promise to pay and submit online payments. | Include |
| 5. Management Visibility & Performance Monitoring | Basic management dashboard showing overdue callbacks, standardised status usage and customer portal activity. | Include |

# Portal capabilities

**Customers will be able to:**

Securely log in to access their account.

View their available account information and outstanding balance.

View available payment options and instructions.

Record a promise to pay, including the intended payment amount and date.

Make a one-off online payment through a secure payment provider.

Receive confirmation of a submitted promise or payment.

View relevant payment and promise history where the information is available.

**Agent-facing portal capabilities**

Collections representatives and managers will be able to:

Access a unified customer record showing contact history and previous actions.

View customer account information and recorded promises and payments.

Apply standardised account statuses and complete mandatory fields.

Record and manage callback dates and ownership.

Receive reminders and identify overdue callbacks.

Monitor customer interactions and self-service activity.

Access basic management reporting and performance dashboards.

Portal users: Customers, collections representatives, team leaders and authorised Finance/Compliance users where appropriate.

# Out of scope

| Excluded capability | Reason for exclusion |
|---|---|
| Automated payment plans and affordability decisions | Phase 1 allows customers to make a promise to pay and submit one-off payments. Automated assessment of affordability or automated payment-plan decisions require further financial, operational and compliance assessment. |
| Automated specialist or high-risk case routing | Vulnerable customers and complex cases need carefully agreed handling rules. Automated decisions before compliance approval could create customer harm or compliance risks. |
| Full replacement of legacy systems | High cost and complexity. Phase 1 will use existing systems and data where possible rather than attempting a major technology replacement. |
| Automated duplicate-contact prevention | Existing duplicate-check flags do not prove that duplicate contact has occurred. Actual repeat-contact patterns need validating before automated prevention rules are developed. |
| Advanced AI-driven debt recovery decisions | Automated decisions about customer circumstances, affordability or recovery action would require further assessment, governance and approval. |

# Assumptions

The scope depends on the following assumptions being true:

Existing account information, including balances and relevant contact history, can be accessed from the legacy system and relevant spreadsheets.

Account balances and payment information can be kept sufficiently accurate and up to date for customers to rely on the portal.

The organisation can agree one standard set of account statuses and mandatory data fields.

A secure customer authentication process can be introduced to prevent unauthorised access to account information.

A secure payment provider or payment gateway can be integrated to process online payments.

Payment confirmations and transaction information can be passed back into the internal debt recovery system or portal.

Customers can record promises to pay with an intended amount and date.

Callback dates and ownership can be recorded consistently.

Representatives will be involved in testing and given enough training to use the new portal.

Finance and Compliance will approve customer-facing information, payment processes, data fields, reporting requirements and callback rules.

Phase 1 can be delivered without replacing the existing core debt recovery system.

Both portals can securely access and display the relevant information from existing systems.

Customer support or an alternative contact route will remain available for customers who cannot or do not want to use the self-service portal.

# Dependencies and constraints

| Dependency / constraint | Why it matters |
|---|---|
| Legacy data availability | Customer records, account balances and contact history must be accessible and sufficiently accurate to support both portals. |
| Data quality | Missing or inconsistent records must be identified and corrected where necessary before reliable account information and reporting can be introduced. |
| Customer authentication and security | Customers must be able to access only their own account information. Appropriate security, access controls and data protection measures are required. |
| Payment provider integration | A secure payment provider must be selected and integrated to process online payments. |
| Payment reconciliation | Online transactions must be accurately recorded and reconciled with customer accounts to avoid incorrect balances or missed payments. |
| Finance and Compliance approval | Customer-facing information, payment processes, mandatory fields, access permissions, customer contact rules and treatment of vulnerable customers must be approved before implementation. |
| Customer accessibility and usability | The portal must be easy to understand and accessible to customers with different levels of digital confidence and ability. |
| Product and Delivery capacity | The team must confirm that both portals, their integrations, authentication and payment functionality can be delivered using available resources. |
| Representative involvement | Staff must test the agent-facing portal and updated processes to ensure they support real working practices. |
| Management reporting | Dashboard measures and baseline figures must be agreed before the pilot so management can measure improvements. |
| Pilot results | The portals should not be rolled out widely until testing confirms that customer access, payment processing, promise recording and internal follow-ups work correctly. |

# Why this scope is credible

This scope addresses both the internal operational problems and the customer difficulties identified in the evidence.

The agent-facing portal prioritises standardised account statuses, callback reminders and a unified customer record. These capabilities address evidence that representatives currently work with up to five separate customer records, that there are 19 inconsistent status labels and that callback dates are not consistently enforced.

The customer-facing portal addresses the customer need to understand their payment options and resolve their debts without repeatedly contacting the organisation. Customers will be able to access account information, make a promise to pay and submit online payments. This supports the self-service resolution JTBD and provides an alternative to relying entirely on telephone contact.

The solution uses two connected portals rather than replacing the existing debt recovery system. However, adding customer authentication, payment integration, payment reconciliation and customer-facing account information increases delivery complexity compared with an agent-only solution.

The workbook estimates of approximately £54,000 for standardised statuses and £102,000 for callback reminders relate to the previously identified internal opportunities. They should not be treated as the full cost of the revised Phase 1 scope. Additional costs for customer portal development, authentication, payment integration, security, testing and ongoing support must be estimated and approved.

Capacity benefits should not be presented as guaranteed cash savings. Representative testing, customer usability testing, payment testing, a controlled pilot, management reporting and Finance and Compliance approval will help reduce delivery, financial and adoption risks.

## Deliverable planning

| Deliverable | Completion | Time required | Main tasks |
|---|---|---|---|
| To-Be workflow | Day 2 morning | 4–5 hours | Main process, agent escalation, compliance/legal review, manager intervention and exception paths. |
| Jira backlog | Day 2 afternoon – Day 3 morning | 4–5 hours | User stories, acceptance criteria, dependencies, priorities and realistic complexity estimates. |
| Annotated prototype | Day 3 afternoon | 3–3.5 hours | Customer record, account statuses, callback management and management dashboard. |
| Consistency check | Day 3 end | 30 minutes | Check prototype screens against Jira stories and acceptance criteria. Identify missing or inconsistent features. |
| Executive briefing deck and notes | Day 4 morning and early afternoon | 3–4 hours | Use Pyramid Principle structure, link recommendations to evidence, workflow, Jira stories, costs and benefits. |
| Recording | Day 4 afternoon | 1–1.5 hours | Rehearse, record and check audio and timing. |
| Final review and submission | Day 4 final session | 1 hour | Check consistency across all deliverables, formatting, completeness and submission requirements. |
