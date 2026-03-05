# F-079  Remediation Task Extension Hard Limits

🔗 **Related Story:** [STRY001079](../Stories/STRY001079/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** A business owner can request an extension on a Remediation Task only twice. The third request automatically rejects.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Creating a counter field and validation logic upon state/date change requests.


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
```
