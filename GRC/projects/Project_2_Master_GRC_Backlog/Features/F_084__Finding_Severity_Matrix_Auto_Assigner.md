# F-084  Finding Severity Matrix Auto Assigner

🔗 **Related Story:** [STRY001084](../Stories/STRY001084/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate Issue severity automatically: `Severity = (Impact of Control) x (Count of related failures)`. Hide the Severity field from manual auditor input.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Data Policy lock down combined with Before Insert/Update calculation scripts.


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
