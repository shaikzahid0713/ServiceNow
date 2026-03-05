# F-082  Auditor Independence Validator  Conflict of Interest

🔗 **Related Story:** [STRY001082](../Stories/STRY001082/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent an auditor from being assigned an Engagement if their own `sn_grc_profile` belongs to the Department being audited.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`, `sys_user`
* **Developer Challenge:** Comparing the assigned_to's HR data against the Engagement's scoped Entities.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_engagement]
    Actor -->|Executes Action| T0
    T1[sys_user]
    T0 -.->|Updates/Triggers| T1
```
