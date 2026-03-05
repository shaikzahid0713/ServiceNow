# F-092  Audit Rating Auto Calculator

🔗 **Related Story:** [STRY001092](../Stories/STRY001092/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** The Engagement Rating is calculated at closure: 0 Critical Issues = "Satisfactory", 1-3 = "Needs Improvement", >3 = "Unsatisfactory".

## Technical Details
* **Tables Involved:** `sn_audit_engagement`
* **Developer Challenge:** Writing the aggregation script that executes upon state change to 'Closed'.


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
