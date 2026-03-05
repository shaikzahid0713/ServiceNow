# F-100  Audit Closeout Checklist Enforcer

🔗 **Related Story:** [STRY001100](../Stories/STRY001100/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent closing an Engagement unless: All Issues have Remediation Tasks, Timecards are approved, and the Final Report attachment exists.

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** A massive `onBefore` update Business Rule performing multiple aggregate checks across 4 different tables.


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
```
