# F-054: KRI (Key Risk Indicator) Threshold Breach Auto-Assessor

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a KRI passes its "Red" threshold, automatically spawn a new Advanced Risk Assessment for the Entity, bypassing the usual quarterly schedule.

## Technical Details
* **Tables Involved:** `sn_risk_indicator`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Linking the Indicator Engine to the ARA instantiation API.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, WHEN A KRI PASSES ITS "RED" THRESHOLD, THEN verify that automatically spawn a new Advanced Risk Assessment for the Entity, bypassing the usual quarterly schedule.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_indicator`, `sn_risk_advanced_risk_assessment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_indicator]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
