# F-081  Cross Engagement Issue Deduplicator

🔗 **Related Story:** [STRY001081](../Stories/STRY001081/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an Auditor attempts to create an Issue for John Doe's "Training Control," abort if an identical open Issue exists from a separate audit engagement.

## Technical Details
* **Tables Involved:** `sn_grc_issue`
* **Developer Challenge:** Querying existing issues globally based on the Control/Entity reference fields before insert.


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
