# F-072: Control Failure to Risk Score Ingester

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Map Control compliance percentage directly into a RAM Factor. E.g., 50% compliance = Factor score of 5.

## Technical Details
* **Tables Involved:** `sn_compliance_control`, `sn_risk_advanced_ram`
* **Developer Challenge:** Writing the custom script logic inside the RAM configuration UI.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Map Control compliance percentage directly into a RAM Factor. E.g., 50% compliance = Factor score of 5.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_compliance_control`, `sn_risk_advanced_ram`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_ram]
    T0 -.->|Updates/Triggers| T1
```
