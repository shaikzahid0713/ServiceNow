# F-097  Audit Evidence Sandbox Segregation

🔗 **Related Story:** [STRY001097](../Stories/STRY001097/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Evidence uploaded to Audit Tasks must be restricted via ACL so only the assigned Auditor and Lead Auditor can view the attachments.

## Technical Details
* **Tables Involved:** `sys_attachment`
* **Developer Challenge:** Writing complex `sys_attachment` read ACLs based on parent record assignments.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sys_attachment]
    Actor -->|Executes Action| T0
```
