# F-085  Remediation Task Verification Workflow

🔗 **Related Story:** [STRY001085](../Stories/STRY001085/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When a manager closes a Remediation Task, it does not close the Issue. It routes to the Auditor for "Verification". If rejected, it re-opens the task.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`, `sn_grc_issue`
* **Developer Challenge:** Altering the OOB state flow to insert a QA verification step.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
    T1[sn_grc_issue]
    T0 -.->|Updates/Triggers| T1
```
