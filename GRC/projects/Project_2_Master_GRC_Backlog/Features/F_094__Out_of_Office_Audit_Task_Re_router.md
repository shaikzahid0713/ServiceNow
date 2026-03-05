# F-094: Out-of-Office Audit Task Re-router

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor is marked OOO, their open Control Tests are automatically distributed round-robin to other auditors on the engagement.

## Technical Details
* **Tables Involved:** `sn_audit_task`, `sn_audit_engagement`
* **Developer Challenge:** Writing a round-robin assignment algorithm using arrays of available users.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF AN AUDITOR IS MARKED OOO, THEN verify that their open Control Tests are automatically distributed round-robin to other auditors on the engagement.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_task`, `sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
