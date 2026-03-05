# F-098  Audit Survey Anonymizer for Sensitive Feedback

🔗 **Related Story:** [STRY001098](../Stories/STRY001098.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When auditing "HR Practices", surveys sent to employees must anonymize the respondent. The system must track who completed it without linking their answers to their identity.

## Technical Details
* **Tables Involved:** `asmt_assessment_instance`, `asmt_metric_result`
* **Developer Challenge:** Decoupling the user reference from the result records post-submission.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[asmt_assessment_instance]
    Actor -->|Executes Action| T0
    T1[asmt_metric_result]
    T0 -.->|Updates/Triggers| T1
```
