# F-071: Risk Velocity Metric Calculator

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate the "Velocity" of a risk (How fast an incident occurs after identification) based on the time diff between Risk creation and the first Risk Event.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_event`
* **Developer Challenge:** Date/Time math and storing results in custom fields safely.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Calculate the "Velocity" of a risk (How fast an incident occurs after identification) based on the time diff between Risk creation and the first Risk Event.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_risk`, `sn_risk_advanced_risk_event`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_event]
    T0 -.->|Updates/Triggers| T1
```
