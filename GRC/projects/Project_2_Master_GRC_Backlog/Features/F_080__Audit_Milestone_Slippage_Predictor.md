# F-080  Audit Milestone Slippage Predictor

🔗 **Related Story:** [STRY001080](../Stories/STRY001080/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If Audit Tasks attached to a Milestone are 20% past their planned end dates, automatically shift the Milestone's end date and all subsequent Milestones forward.

## Technical Details
* **Tables Involved:** `sn_audit_milestone`, `sn_audit_task`
* **Developer Challenge:** Cascading date math without causing endless Business Rule loops.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_milestone]
    Actor -->|Executes Action| T0
    T1[sn_audit_task]
    T0 -.->|Updates/Triggers| T1
```
