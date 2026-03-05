# F-057: Inherent Risk Auto-Calculator based on Employee Access

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Inherent Risk based on AD groups. If an employee has "Domain Admin", their Inherent Risk is statically locked to "Critical".

## Technical Details
* **Tables Involved:** `sys_user_grmember`, `sn_risk_risk`
* **Developer Challenge:** Mapping core platform ITSM access levels directly into ARA factor inputs.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, CALCULATE INHERENT RISK BASED ON AD GROUPS. IF AN EMPLOYEE HAS "DOMAIN ADMIN", THEN verify that their Inherent Risk is statically locked to "Critical".
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sys_user_grmember`, `sn_risk_risk`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sys_user_grmember]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
