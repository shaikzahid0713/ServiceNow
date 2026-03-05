# F-087  Walkthrough Script Version Controller

🔗 **Related Story:** [STRY001087](../Stories/STRY001087/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Attach a standard "Walkthrough Questionnaire" to a task. If the template is updated mid-audit, do not update existing in-flight tasks.

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Deep copying data instead of using reference fields to prevent dynamic updates.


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
```
