# F-086: Audit Resource Over-allocation Preventer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an auditor is booked for 40 hours on Engagement A, abort the resource plan if Engagement B tries to book them for 20 hours in the same week.

## Technical Details
* **Tables Involved:** `resource_plan`, `sn_audit_engagement`
* **Developer Challenge:** Hooking into the SPM Resource Management APIs.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF AN AUDITOR IS BOOKED FOR 40 HOURS ON ENGAGEMENT A, THEN verify that abort the resource plan if Engagement B tries to book them for 20 hours in the same week.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`resource_plan`, `sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[resource_plan]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
