# F-089: Repeat Audit Finding Multiplier

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Control fails in 2023 and fails again in the 2024 Audit, the resulting Issue must automatically be flagged "Repeat Finding" and severity bumped to Critical.

## Technical Details
* **Tables Involved:** `sn_grc_issue`, `sn_audit_engagement`
* **Developer Challenge:** Querying historical engagements to match Entity/Control pairs.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF A CONTROL FAILS IN 2023 AND FAILS AGAIN IN THE 2024 AUDIT, THEN verify that the resulting Issue must automatically be flagged "Repeat Finding" and severity bumped to Critical.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_issue`, `sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
