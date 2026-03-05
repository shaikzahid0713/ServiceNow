# F-094  Out of Office Audit Task Re router

🔗 **Related Story:** [STRY001094](../Stories/STRY001094/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor is marked OOO, their open Control Tests are automatically distributed round-robin to other auditors on the engagement.

## Technical Details
* **Tables Involved:** `sn_audit_task`, `sn_audit_engagement`
* **Developer Challenge:** Writing a round-robin assignment algorithm using arrays of available users.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_task]
    Actor -->|Executes Action| T0
    T1[sn_audit_engagement]
    T0 -.->|Updates/Triggers| T1
```
