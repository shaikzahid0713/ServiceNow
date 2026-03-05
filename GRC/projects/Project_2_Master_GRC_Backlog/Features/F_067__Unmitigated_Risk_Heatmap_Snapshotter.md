# F-067: Unmitigated Risk Heatmap Snapshotter

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Take a snapshot of the Risk Heatmap data at 11:59 PM on the last day of the quarter and store it for historical trend reporting.

## Technical Details
* **Tables Involved:** `sn_risk_risk`
* **Developer Challenge:** Custom snapshot tables and data preservation scripts.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Take a snapshot of the Risk Heatmap data at 11:59 PM on the last day of the quarter and store it for historical trend reporting.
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
