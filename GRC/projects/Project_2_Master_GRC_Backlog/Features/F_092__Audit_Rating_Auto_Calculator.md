# F-092: Audit Rating Auto-Calculator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** The Engagement Rating is calculated at closure: 0 Critical Issues = "Satisfactory", 1-3 = "Needs Improvement", >3 = "Unsatisfactory".

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** Writing the aggregation script that executes upon state change to 'Closed'.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) is logged in, WHEN testing the scenario, THEN verify that The Engagement Rating is calculated at closure: 0 Critical Issues = "Satisfactory", 1-3 = "Needs Improvement", >3 = "Unsatisfactory".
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
