# F-077  Audit Task Prerequisite Enforcer

🔗 **Related Story:** [STRY001077](../Stories/STRY001077/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A "Control Test" Audit Task cannot be started until the "Walkthrough" Audit Task for the same control is marked "Closed Complete."

## Technical Details
* **Tables Involved:** `sn_audit_task`
* **Developer Challenge:** Building dependency logic between tasks similar to ITBM Project Tasks.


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
