# F-095: Audit Plan Carry-over Logic

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Audit Plan ends the year with Engagements still in "Draft", auto-clone those engagements into the next year's Audit Plan.

## Technical Details
* **Tables Involved:** `sn_audit_plan`, `sn_audit_engagement`
* **Developer Challenge:** Deep cloning related records (scope, tasks) using GlideRecord.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF AN AUDIT PLAN ENDS THE YEAR WITH ENGAGEMENTS STILL IN "DRAFT", THEN verify that auto-clone those engagements into the next year's Audit Plan.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_plan`, `sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_plan]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
