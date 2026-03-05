# F-059: Historical Risk Event Decay Factor

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A Risk Event from 3 years ago should impact today's RAM calculations 75% less than a Risk Event from yesterday.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`, `sn_risk_advanced_ram`
* **Developer Challenge:** Implementing custom time-decay calculus in a RAM Scripting Factor.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that A Risk Event from 3 years ago should impact today's RAM calculations 75% less than a Risk Event from yesterday.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_risk_event`, `sn_risk_advanced_ram`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_ram]
    T0 -.->|Updates/Triggers| T1
```
