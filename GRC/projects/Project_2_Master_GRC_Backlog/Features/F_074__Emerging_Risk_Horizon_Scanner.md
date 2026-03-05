# F-074: Emerging Risk Horizon Scanner

## Detailed Input and Output Explanation
**Input / Trigger Condition:** "Emerging" risks do not impact current scores. Build a scheduled job that automatically converts "Emerging" risks to "Active" on their horizon date.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Extending the OOB state machine to support an "Emerging" state and automated transition.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that "Emerging" risks do not impact current scores. Build a scheduled job that automatically converts "Emerging" risks to "Active" on their horizon date.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_risk`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
```
