# F-095  Audit Plan Carry over Logic

🔗 **Related Story:** [STRY001095](../Stories/STRY001095/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Audit Plan ends the year with Engagements still in "Draft", auto-clone those engagements into the next year's Audit Plan.

## Technical Details
* **Tables Involved:** `sn_audit_plan`, `sn_audit_engagement`
* **Developer Challenge:** Deep cloning related records (scope, tasks) using GlideRecord.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_plan]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
