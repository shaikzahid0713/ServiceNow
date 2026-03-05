# F-100: Audit Closeout Checklist Enforcer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent closing an Engagement unless: All Issues have Remediation Tasks, Timecards are approved, and the Final Report attachment exists.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** A massive `onBefore` update Business Rule performing multiple aggregate checks across 4 different tables.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that Prevent closing an Engagement unless: All Issues have Remediation Tasks, Timecards are approved, and the Final Report attachment exists.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
```
