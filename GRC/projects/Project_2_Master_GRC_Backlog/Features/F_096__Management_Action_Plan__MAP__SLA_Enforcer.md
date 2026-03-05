# F-096  Management Action Plan  MAP  SLA Enforcer

🔗 **Related Story:** [STRY001096](../Stories/STRY001096/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Remediation Tasks assigned to Executives (MAPs) have a stricter SLA. If untouched for 3 days, trigger a massive visual indicator on the Audit Workspace.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Combining SLA definitions with custom flags.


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
