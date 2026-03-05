# F-093: Remediation Cost vs Risk Benefit Analyzer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If the estimated cost to fix a Remediation Task exceeds the Financial Impact of the related Risk, flag the task for "Risk Acceptance Consideration."

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`, `sn_risk_risk`
* **Developer Challenge:** Dot-walking through `Issue -> Control -> Risk` to compare currency values.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, IF THE ESTIMATED COST TO FIX A REMEDIATION TASK EXCEEDS THE FINANCIAL IMPACT OF THE RELATED RISK, THEN verify that flag the task for "Risk Acceptance Consideration."
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_remediation_task`, `sn_risk_risk`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
