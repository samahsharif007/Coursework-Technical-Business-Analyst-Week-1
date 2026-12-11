# Phase 1 Backlog: Prioritized by Dependency & ROI

---

## **MUST-HAVE (Foundation + ROI Drivers)**

| Order | Story | Why | ROI Link | To-Be Workflow Step | Scope/Assumption |
|---|---|---|---|---|---|
| **1** | **US-01:** Secure customer login | Blocks all features | Foundation | Customer enters login details (start) | — |
| **2** | **US-02:** Verify customer identity | Security; blocks account access | Foundation | Verify customer identity against account | — |
| **3** | **US-03:** Authorised staff access | Blocks agent portal access | Foundation | Agent accesses agent portal (foundation) | — |
| **4** | **US-24:** Maintain reliable data & availability | Portal trustworthiness; blocks all features | Foundation | All workflow steps depend on data reliability | — |
| **5** | **US-07:** Standardised account status definitions | £54k ROI; unblocks statuses, reporting, callbacks | JTBD 2 (highest) | Apply standard status definitions (agent) | — |
| **6** | **US-08:** Update & record account status | £54k ROI; enables consistent data recording | JTBD 2 | Apply standard status and mandatory fields | — |
| **7** | **US-06:** View unified customer record | JTBD 1; solves 5+ system problem; foundation for agents | JTBD 1 | View unified customer record (agent) | — |
| **8** | **US-21:** View management dashboard | JTBD 5; enables measurement & change management | JTBD 5 | View management reporting & dashboards | — |
| **9** | **US-18:** Record a customer callback | £102k ROI; callback enforcement foundation | JTBD 3 | Record callback task with contact package | — |
| **10** | **US-19:** Assign callback ownership | £102k ROI; clarifies accountability | JTBD 3 | Assign callback ownership & due dates | — |
| **11** | **US-20:** Record callback completion & outcome | £102k ROI; without closure, overdue flags fill with stale items and ROI is lost | JTBD 3 | Record callback outcome and next action | Small story; enables dashboard accuracy |
| **12** | **US-25:** Send agent callback reminders | £102k ROI; reduces missed callbacks | JTBD 3 | View reminders when callback is due | — |
| **13** | **US-04:** View customer account overview | Customer self-service foundation; blocks US-09, US-11 | JTBD 4 | Customer reviews account & chooses action | — |
| **14** | **US-05:** View payment options | Prerequisite for customer decisions | JTBD 4 | Customer reviews payment options available | — |
| **15** | **US-09:** Submit a promise to pay | JTBD 4 self-service path | JTBD 4 | Customer enters promise to pay (amount & date) | — |
| **16** | **US-10:** Record customer promise in agent portal | Closes customer→agent loop; integrates with callbacks | Integration | Agent sees customer promise recorded | — |
| **17** | **US-11:** Make a one-off online payment | JTBD 4 self-service path; reduces contact volume | JTBD 4 | Customer enters payment details with provider | — |
| **18** | **US-12:** Reconcile online payments | Finance/compliance critical: if portal takes money with no reconciliation, balances and chase-up logic are wrong. Compliance exposure. | Compliance/Finance control | Match online payment transactions to customer accounts | **Minimum Viable Control:** Daily manual match or exceptions report flagging unmatched payments for Finance review (not automated two-way posting). Assumption: Finance can review and manually adjust within 24 hours. Effort: ~8–10 days (report logic + Finance process). |
| **19** | **US-22:** Clear confirmations & error messages | Removes adoption friction | Adoption | Customer receives confirmation of promise/payment | — |
| **20** | **US-23:** Accessible & usable portal | Removes adoption friction | Adoption | All workflow steps: portal must be intuitive | — |

**Total: 20 must-have stories**

---

## **SHOULD-HAVE (Phase 1b if capacity)**

| Story | Why | Note | To-Be Workflow Step |
|---|---|---|---|
| **US-17:** Review & reassign overdue callbacks | Team-leader workflow; adds complexity | Include only if pilot feedback demands it | Manager reviews overdue callbacks and reassigns ownership |
| **US-14:** Handle unsuccessful customer contact | Ensures a customer who abandons a journey part-way, or cannot be reached, is not lost; reuses callback date/owner (US-18/19) | Include as a minimal follow-up record only; no contact taxonomy beyond agreed standard statuses | Log abandoned sessions and set next follow-up (exception path) |

**Total: 2 should-have stories**

---

## **COULD-HAVE (low priority)**

| Story | Why low priority | To-Be Workflow Step |
|---|---|---|
| **US-13:** Handle failed customer verification | Infrastructure concern; requires compliance review | Record & track failed verification attempts (exception path) |
| **US-15:** Identify & refer vulnerable customers | Requires compliance approval & handling rules | Flag promise for review by manager (exception path) |
| **US-16:** Escalate suspected fraud or complex cases | Requires specialist routing rules & approval | Escalate to manager for review (exception path) |

**Total: 3 could-have stories**

---

## **Phase 1 Manual Workarounds (Not Built in Portal)**

**Vulnerable Customers & Fraud Cases (Out of Portal Scope):**

During Phase 1, vulnerable customers and suspected fraud cases will be **handled manually outside the portal** by the representatives routing customers to specialised teams:

- **Vulnerable Customer Identification:** Collections representatives will continue to identify vulnerability indicators during phone contact and flag cases manually in the existing system (e.g. email, case notes). Team leads will review flagged cases and route to specialist teams or customer support as needed. *(Portal automation for US-15 deferred to Phase 2 pending governance approval.)*

- **Fraud & Complex Case Escalation:** Collections representatives will identify suspected fraud or complex cases during account review and escalate manually via team leads or compliance channels using existing protocols. No automated routing in Phase 1. *(Portal escalation logic for US-16 deferred to Phase 2 pending specialist team review.)*



