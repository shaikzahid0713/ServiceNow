# F-065: Risk Appetite Breach Notification Matrix

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Send distinct notifications: Managers get emails for "Moderate" breaches, Directors get SMS (via Integration Hub or Email-to-SMS) for "High", Board gets a dashboard flag for "Critical."

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Advanced event firing and audience segmentation.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Send distinct notifications: Managers get emails for "Moderate" breaches, Directors get SMS (via Integration Hub or Email-to-SMS) for "High", Board gets a dashboard flag for "Critical."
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
