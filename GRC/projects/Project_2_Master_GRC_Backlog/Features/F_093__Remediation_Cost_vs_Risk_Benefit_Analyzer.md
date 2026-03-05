# F-093  Remediation Cost vs Risk Benefit Analyzer

🔗 **Related Story:** [STRY001093](../Stories/STRY001093/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If the estimated cost to fix a Remediation Task exceeds the Financial Impact of the related Risk, flag the task for "Risk Acceptance Consideration."

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`, `sn_risk_risk`
* **Developer Challenge:** Dot-walking through `Issue -> Control -> Risk` to compare currency values.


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
    T1[sn_risk_risk]
    T0 -.->|Updates/Triggers| T1
```
