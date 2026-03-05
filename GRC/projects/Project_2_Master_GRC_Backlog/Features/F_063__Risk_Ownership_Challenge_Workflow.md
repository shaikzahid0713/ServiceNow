# F-063: Risk Ownership Challenge Workflow

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Allow an employee to click "Challenge Ownership" on a Risk. Routes to GRC Admin, suspending the risk SLA until resolved.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Adding custom states and SLA pause conditions to the Risk table.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Allow an employee to click "Challenge Ownership" on a Risk. Routes to GRC Admin, suspending the risk SLA until resolved.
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
