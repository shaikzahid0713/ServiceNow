# F-055: Risk Acceptance Expiration & Re-evaluation Engine

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Risk Acceptances expire after 1 year. 30 days prior, force a new Risk Assessment. If the score increased, the system denies the ability to accept the risk again.

## Technical Details
* **Tables Involved:** `sn_risk_risk_response`, `sn_risk_advanced_risk_assessment`
* **Developer Challenge:** Complex state machine logic crossing multiple tables.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Risk Acceptances expire after 1 year. 30 days prior, force a new Risk Assessment. If the score increased, the system denies the ability to accept the risk again.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_risk_response`, `sn_risk_advanced_risk_assessment`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_risk_response]
    Actor -->|Executes Action| T0
    T1[sn_risk_advanced_risk_assessment]
    T0 -.->|Updates/Triggers| T1
```
