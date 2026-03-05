# F-091  Time Card Lock after Engagement Closure

🔗 **Related Story:** [STRY001091](../Stories/STRY001091/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Once an Audit Engagement moves to "Closed", prevent any further Time Cards from being submitted against its tasks.

## Technical Details
* **Tables Involved:** `time_card`, `sn_audit_task`
* **Developer Challenge:** Data Policies crossing application scopes (Time Card vs Audit).


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[time_card]
    Actor -->|Executes Action| T0
    T1[sn_audit_task]
    T0 -.->|Updates/Triggers| T1
```
