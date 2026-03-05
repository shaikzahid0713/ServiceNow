# F-090  Engagement Scope Creep Detector

🔗 **Related Story:** [STRY001090](../Stories/STRY001090/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If >10 Entities are added to the Engagement Scope *after* the "Fieldwork" state has started, require Lead Auditor approval via a generated Approval record.

## Technical Details
* **Tables Involved:** `sn_audit_m2m_engagement_profile`
* **Developer Challenge:** Detecting scope additions based on the parent Engagement's state.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_audit_m2m_engagement_profile]
    Actor -->|Executes Action| T0
```
