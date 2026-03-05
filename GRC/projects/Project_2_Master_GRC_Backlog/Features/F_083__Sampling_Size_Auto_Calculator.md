# F-083  Sampling Size Auto Calculator

🔗 **Related Story:** [STRY001083](../Stories/STRY001083/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If auditing an Entity Type with 10,000 entities, automatically generate exactly 100 Control Test tasks using a randomized sample script.

## Technical Details
* **Tables Involved:** `sn_audit_task`, `sn_grc_profile`
* **Developer Challenge:** Writing a randomization algorithm using GlideRecord queries.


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
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
