# F-056: Residual Risk > Tolerance Hard Stop

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an assessment results in a Residual Risk score higher than the defined Corporate Tolerance, block the "Accept" response option via Client Script.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Client-side validation reading server-side RAM configuration limits via GlideAjax.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) or System is executing the workflow, IF AN ASSESSMENT RESULTS IN A RESIDUAL RISK SCORE HIGHER THAN THE DEFINED CORPORATE TOLERANCE, THEN verify that block the "Accept" response option via Client Script.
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
