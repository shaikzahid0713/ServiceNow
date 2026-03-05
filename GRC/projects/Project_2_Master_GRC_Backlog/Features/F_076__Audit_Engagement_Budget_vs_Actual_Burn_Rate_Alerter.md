# F-076: Audit Engagement Budget vs Actual Burn Rate Alerter

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If the sum of Time Card hours * Auditor Hourly Rate exceeds the Engagement Budget before the Fieldwork phase is 50% complete, send an alert.

## Technical Details
* **Tables Involved:** `time_card`, `sn_audit_engagement`
* **Developer Challenge:** Calculating burn rates dynamically using financial rollups.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF THE SUM OF TIME CARD HOURS * AUDITOR HOURLY RATE EXCEEDS THE ENGAGEMENT BUDGET BEFORE THE FIELDWORK PHASE IS 50% COMPLETE, THEN verify that send an alert.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`time_card`, `sn_audit_engagement`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[time_card]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
