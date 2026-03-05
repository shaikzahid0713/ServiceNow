# F-091: Time Card Lock after Engagement Closure

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Once an Audit Engagement moves to "Closed", prevent any further Time Cards from being submitted against its tasks.

## Technical Details
* **Tables Involved:** `time_card`, `sn_audit_task`
* **Developer Challenge:** Data Policies crossing application scopes (Time Card vs Audit).

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Once an Audit Engagement moves to "Closed", prevent any further Time Cards from being submitted against its tasks.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`time_card`, `sn_audit_task`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[time_card]
    Actor -->|Executes Action| T0
    T1[sn_audit_task]
    T0 -.->|Updates/Triggers| T1
```
