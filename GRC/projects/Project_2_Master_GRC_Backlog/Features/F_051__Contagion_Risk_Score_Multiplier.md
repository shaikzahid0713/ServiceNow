# F-051: Contagion Risk Score Multiplier

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If 3 or more employees in the same department have a "High" risk for "Phishing", automatically apply a 1.5x "Contagion Multiplier" to the overall Department Entity risk score.

## Technical Details
* **Tables Involved:** `sn_risk_risk`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Building custom RAM script includes to look at sibling Entities during calculation.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF 3 OR MORE EMPLOYEES IN THE SAME DEPARTMENT HAVE A "HIGH" RISK FOR "PHISHING", THEN verify that automatically apply a 1.5x "Contagion Multiplier" to the overall Department Entity risk score.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_risk`, `sn_risk_advanced_risk_assessment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
