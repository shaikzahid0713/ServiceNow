# F-062: Cross-Departmental Risk Contagion Alerts

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If IT Risk goes Critical, send a warning to HR Risk Owners, as system outages affect payroll.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Graph mapping business service relationships and traversing them via script.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF IT RISK GOES CRITICAL, THEN verify that send a warning to HR Risk Owners, as system outages affect payroll.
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
