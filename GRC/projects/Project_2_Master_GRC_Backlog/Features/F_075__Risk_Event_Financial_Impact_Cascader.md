# F-075: Risk Event Financial Impact Cascader

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A $10,000 risk event logged against an Employee Entity should propagate $10,000 up to the Department Entity, and $10,000 to the Enterprise Entity.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`, `sn_grc_profile`
* **Developer Challenge:** Recursive querying of the Entity hierarchy.

## Acceptance Criteria
* **Tester:** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Risk Manager (`sn_risk.manager`) is logged in, WHEN testing the scenario, THEN verify that A $10,000 risk event logged against an Employee Entity should propagate $10,000 up to the Department Entity, and $10,000 to the Enterprise Entity.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_risk_advanced_risk_event`, `sn_grc_profile`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
