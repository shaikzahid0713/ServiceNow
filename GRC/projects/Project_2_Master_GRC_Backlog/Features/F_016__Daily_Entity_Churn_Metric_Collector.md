# F-016  Daily Entity Churn Metric Collector

🔗 **Related Story:** [STRY001016](../Stories/STRY001016/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Create a custom Metric that logs how many Entities were created, retired, or updated each day for dashboard trending.

## Technical Details
* **Tables Involved:** `metric_definition`, `metric_instance`
* **Developer Challenge:** Writing a scheduled job to aggregate this data daily without bogging down the system.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[metric_definition]
    Actor -->|Executes Action| T0
    T1[metric_instance]
    T0 -.->|Updates/Triggers| T1
```
