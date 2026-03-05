# F-023  Departmental Risk Aggregation Metric

🔗 **Related Story:** [STRY001023](../Stories/STRY001023/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Create a scheduled job that sums the risk scores of all Employee Entities in a Department and stamps it on a custom field on the `cmn_department` table.

## Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_risk_risk`, `cmn_department`
* **Developer Challenge:** Complex aggregation math using GlideAggregate across multiple joins.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
    T2[cmn_department]
    T1 -.->|Updates/Triggers| T2
```
