# F-060: Monte Carlo Simulation Data Prep Script

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Export the last 5 years of Employee Risk Events into a specific JSON format payload, storing it in a custom table for external Monte Carlo simulation tools to pull.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Constructing complex JSON payloads systematically via a Scheduled Job.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Export the last 5 years of Employee Risk Events into a specific JSON format payload, storing it in a custom table for external Monte Carlo simulation tools to pull.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_risk_event`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
