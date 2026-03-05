# F-080: Audit Milestone Slippage Predictor

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If Audit Tasks attached to a Milestone are 20% past their planned end dates, automatically shift the Milestone's end date and all subsequent Milestones forward.

## Technical Details
* **Tables Involved:** `sn_audit_milestone`, `sn_audit_task`
* **Developer Challenge:** Cascading date math without causing endless Business Rule loops.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF AUDIT TASKS ATTACHED TO A MILESTONE ARE 20% PAST THEIR PLANNED END DATES, THEN verify that automatically shift the Milestone's end date and all subsequent Milestones forward.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_milestone`, `sn_audit_task`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_milestone]
    Actor -->|Executes Action| T0
    T1[sn_audit_task]
    T0 -.->|Updates/Triggers| T1
```
