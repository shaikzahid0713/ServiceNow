# F-016: Daily Entity Churn Metric Collector

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Create a custom Metric that logs how many Entities were created, retired, or updated each day for dashboard trending.

## Technical Details
* **Tables Involved:** `metric_definition`, `metric_instance`
* **Developer Challenge:** Writing a scheduled job to aggregate this data daily without bogging down the system.

## Acceptance Criteria
* **Tester:** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the GRC Administrator (`sn_grc.admin`) is logged in, WHEN testing the scenario, THEN verify that Create a custom Metric that logs how many Entities were created, retired, or updated each day for dashboard trending.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`metric_definition`, `metric_instance`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[metric_definition]
    Actor -->|Executes Action| T0
    T1[metric_instance]
    T0 -.->|Updates/Triggers| T1
```
