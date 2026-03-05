# F-073: RAM Factor Weight Validation Constraints

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Ensure that when admins configure a RAM, the sum of all Factor Weights equals exactly 100%. Abort save if not.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_factor`
* **Developer Challenge:** Cross-record validation Business Rules on configuration tables.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that Ensure that when admins configure a RAM, the sum of all Factor Weights equals exactly 100%. Abort save if not.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_factor`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_factor]
    Actor -->|Executes Action| T0
```
