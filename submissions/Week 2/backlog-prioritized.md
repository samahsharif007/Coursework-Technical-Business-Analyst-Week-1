# Phase 1 Backlog: Prioritized by Dependency & ROI

---

## **MUST-HAVE (Foundation + ROI Drivers)**

| Order | Story | Why | ROI Link | To-Be Workflow Step |
|---|---|---|---|---|
| **1** | **US-01:** Secure customer login | Blocks all features | Foundation | Customer enters login details (start) |
| **2** | **US-02:** Verify customer identity | Security; blocks account access | Foundation | Verify customer identity against account |
| **3** | **US-03:** Authorised staff access | Blocks agent portal access | Foundation | Agent accesses agent portal (foundation) |
| **4** | **US-24:** Maintain reliable data & availability | Portal trustworthiness; blocks all features | Foundation | All workflow steps depend on data reliability |
| **5** | **US-07:** Standardised account status definitions | £54k ROI; unblocks statuses, reporting, callbacks | JTBD 2 (highest) | Apply standard status definitions (agent) |
| **6** | **US-08:** Update & record account status | £54k ROI; enables consistent data recording | JTBD 2 | Apply standard status and mandatory fields |
| **7** | **US-06:** View unified customer record | JTBD 1; solves 5+ system problem; foundation for agents | JTBD 1 | View unified customer record (agent) |
| **8** | **US-21:** View management dashboard | JTBD 5; enables measurement & change management | JTBD 5 | View management reporting & dashboards |
| **9** | **US-18:** Record a customer callback | £102k ROI; callback enforcement foundation | JTBD 3 | Record callback task with contact package |
| **10** | **US-19:** Assign callback ownership | £102k ROI; clarifies accountability | JTBD 3 | Assign callback ownership & due dates |
| **11** | **US-25:** Send agent callback reminders | £102k ROI; reduces missed callbacks | JTBD 3 | View reminders when callback is due |
| **12** | **US-04:** View customer account overview | Customer self-service foundation; blocks US-09, US-11 | JTBD 4 | Customer reviews account & chooses action |
| **13** | **US-05:** View payment options | Prerequisite for customer decisions | JTBD 4 | Customer reviews payment options available |
| **14** | **US-09:** Submit a promise to pay | JTBD 4 self-service path | JTBD 4 | Customer enters promise to pay (amount & date) |
| **15** | **US-10:** Record customer promise in agent portal | Closes customer→agent loop; integrates with callbacks | Integration | Agent sees customer promise recorded |
| **16** | **US-11:** Make a one-off online payment | JTBD 4 self-service path; reduces contact volume | JTBD 4 | Customer enters payment details with provider |
| **17** | **US-22:** Clear confirmations & error messages | Removes adoption friction | Adoption | Customer receives confirmation of promise/payment |
| **18** | **US-23:** Accessible & usable portal | Removes adoption friction | Adoption | All workflow steps: portal must be intuitive |

**Total: 18 must-have stories**

---

## **SHOULD-HAVE (Phase 1b if capacity)**

| Story | Why | Note | To-Be Workflow Step |
|---|---|---|---|
| **US-12:** Reconcile online payments | Handled manually | Defer to post-launch if needed | Match online payment transactions to customer accounts |
| **US-17:** Review & reassign overdue callbacks | Team-leader workflow; handled manually | Include only if pilot feedback demands it | Manager reviews overdue callbacks and reassigns ownership |

**Total: 2 should-have stories**

---

## **COULD-HAVE (Phase 2)**

| Story | Why Phase 2 | To-Be Workflow Step |
|---|---|---|
| **US-13:** Handle failed customer verification | Infrastructure concern; requires compliance review. Done outside of portal. | Record & track failed verification attempts (exception path) |
| **US-14:** Handle unsuccessful customer contact | Exceeds callback scope; needs contact taxonomy. Done outside of portal. | Log abandoned sessions and set next follow-up (exception path) |
| **US-15:** Identify & refer vulnerable customers | Requires compliance approval outside of portal. | Flag promise for review by manager (exception path) |
| **US-16:** Escalate suspected fraud or complex cases | Requires specialist routing rules outside of portal.  | Escalate to manager for review (exception path) |
| **US-20:** Record callback completion & outcome | Phase 1 covers dates/ownership; outcomes are Phase 2 | Record callback outcome and next action (follow-up) |

**Total: 5 could-have stories**

