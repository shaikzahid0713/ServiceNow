# F-064: Top-Down vs Bottom-Up Score Reconciler

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Department's Top-Down assessment is "Low" but the Bottom-Up aggregation of its employees is "High", generate an Issue for "Risk Misalignment."

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_grc_issue`
* **Developer Challenge:** Comparing aggregate scores against manual assessment scores post-calculation.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF A DEPARTMENT'S TOP-DOWN ASSESSMENT IS "LOW" BUT THE BOTTOM-UP AGGREGATION OF ITS EMPLOYEES IS "HIGH", THEN verify that generate an Issue for "Risk Misalignment."
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_risk`, `sn_grc_issue`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
