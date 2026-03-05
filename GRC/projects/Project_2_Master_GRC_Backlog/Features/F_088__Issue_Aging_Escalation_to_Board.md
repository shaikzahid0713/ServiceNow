# F-088  Issue Aging Escalation to Board

🔗 **Related Story:** [STRY001088](../Stories/STRY001088/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Issues open for >180 days automatically trigger a PDF generation of the issue details and email it to the "Board of Directors" group.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Utilizing the Document Template API or PDF generator from a Scheduled Job.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_issue]
    Actor -->|Executes Action| T0
```
