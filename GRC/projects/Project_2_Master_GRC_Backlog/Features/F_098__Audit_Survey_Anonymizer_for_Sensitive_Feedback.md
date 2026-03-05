# F-098  Audit Survey Anonymizer for Sensitive Feedback

🔗 **Related Story:** [STRY001098](../Stories/STRY001098/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When auditing "HR Practices", surveys sent to employees must anonymize the respondent. The system must track who completed it without linking their answers to their identity.

## Technical Details
* **Tables Involved:** `asmt_assessment_instance`, `asmt_metric_result`
* **Developer Challenge:** Decoupling the user reference from the result records post-submission.


### 🚨 Advanced Module Requirements (Advanced Audit)
To fulfill this feature, you MUST strictly utilize the Advanced Audit Management capabilities:
1. **Milestones:** Track engagement progress using the `sn_audit_milestone` table.
2. **Observations:** Log minor findings as Observations (`sn_audit_observation`) before escalating to full Issues.
3. **Resource Management / Time Cards:** Any financial or hourly tracking must hook into the `time_card` and SPM resource tables natively integrated into Advanced Audit.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[asmt_assessment_instance]
    Actor -->|Executes Action| T0
    T1[asmt_metric_result]
    T0 -.->|Updates/Triggers| T1
```
