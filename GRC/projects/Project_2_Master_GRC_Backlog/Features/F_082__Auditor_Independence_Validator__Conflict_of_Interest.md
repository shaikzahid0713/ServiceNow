# F-082: Auditor Independence Validator (Conflict of Interest)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent an auditor from being assigned an Engagement if their own `sn_grc_profile` belongs to the Department being audited.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`, `sys_user`
* **Developer Challenge:** Comparing the assigned_to's HR data against the Engagement's scoped Entities.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Prevent an auditor from being assigned an Engagement if their own `sn_grc_profile` belongs to the Department being audited.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_engagement`, `sys_user`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
