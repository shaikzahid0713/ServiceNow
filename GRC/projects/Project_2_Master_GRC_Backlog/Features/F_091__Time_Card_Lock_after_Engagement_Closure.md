# F-091  Time Card Lock after Engagement Closure

🔗 **Related Story:** [STRY001091](../Stories/STRY001091.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Once an Audit Engagement moves to "Closed", prevent any further Time Cards from being submitted against its tasks.

## Technical Details
* **Tables Involved:** `time_card`, `sn_audit_task`
* **Developer Challenge:** Data Policies crossing application scopes (Time Card vs Audit).

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[time_card]
    Actor -->|Executes Action| T0
    T1[sn_audit_task]
    T0 -.->|Updates/Triggers| T1
```
